# Chapter 63: Service Discovery

## 63.1 Problem Statement

The booking service on the tracking platform calls the pricing service to quote every shipment. When the platform had one data centre and fixed hosts, the pricing service lived at six addresses listed in the booking service's `application.yml`. That list survived for two years. It did not survive the move to autoscaling.

**The first failure: the list goes stale.** Overnight, the autoscaling group replaces two of the six pricing instances after failed host checks. The replacements come up on new addresses. One of the old addresses is reassigned to a warehouse service instance. **For 50 minutes, a third of pricing calls go to a dead address or to the wrong service,** which returns a 404 that the booking service treats as "price not found". Fixing it means editing configuration in fourteen calling services and redeploying all of them.

The team adopts a service registry. Instances register on start-up, send heartbeats, and clients fetch the list.

**The second failure: every deploy errors.** The pricing service rolls forty instances, twenty times a day. Terminated instances stay in the registry until their lease expires (90 seconds), the registry's response cache refreshes (30 seconds), the client fetches again (30 seconds), and the client-side load balancer refreshes its own copy (30 seconds). **Worst case, a caller keeps sending traffic to a stopped instance for three minutes.** About 7 percent of pricing calls fail during each deploy, which is 20 small incidents a day that everyone has learned to ignore.

**The third failure: the registry goes down.** The registry runs on a three-node consensus cluster. A network partition separates one node and then a second suffers a long garbage collection pause. The cluster loses quorum for 14 minutes. The client library treats "cannot reach the registry" as "the service has zero instances" and empties its list. **Every service is healthy, every network path between them works, and every inter-service call fails for 14 minutes,** because the lookup that precedes each call has nowhere to look.

**The fourth failure: recovery.** When quorum returns, 1,400 instances re-register and 3,000 client processes refetch the full catalogue at the same moment. The registry's CPU saturates, requests time out, clients retry, and the outage runs six more minutes.

**Service discovery is on the path of every request between services. Its view of the world is always stale, and the design questions are how stale, who notices first when an instance dies, and what callers do when the registry itself is gone.**

## 63.2 Why This Problem Exists

**Addresses stopped being stable.** Autoscaling, containers, spot instances, and rolling deploys mean an instance's address lives for hours or minutes, not years. Any mechanism that assumes addresses are configuration breaks at the rate instances churn.

**Liveness is only knowable after the fact.** An instance that crashed cannot announce its own death. Somebody has to notice that it stopped answering, and noticing always takes time: a missed heartbeat, a failed probe, a lease that expires. During that window the registry is wrong.

**Every copy of the list is a cache,** and caches compound. The registry caches, the client caches, the load balancer inside the client caches. Section 63.1's three minutes is four 30 to 90 second intervals added together, none of which looked unreasonable alone.

**The registry is a shared dependency of everything,** so it inherits Chapter 10's arithmetic: if every call requires a registry lookup, the system's availability can be no better than the registry's. The only escape is to make sure calls do not require the registry to be up right now.

**And the registry is a coordination system,** so it faces Chapter 14's choice. A consistent registry refuses to answer during a partition. An available one answers with data that may be wrong. For discovery, which of those failures is worse is not obvious until you have lived through both.

## 63.3 Real World Analogy

A large hospital's switchboard.

**Static configuration** is a laminated card by every phone listing the extension of each doctor. It works until doctors change rooms, and then every card in the building is wrong at once, and someone has to walk the corridors replacing them.

**A registry** is the switchboard operator. Doctors call in when they arrive for a shift and when they leave. To reach cardiology, you ask the operator, who tells you who is on duty.

**Heartbeats** are the operator's rule that a doctor who has not checked in for an hour is assumed to have gone home. If a doctor leaves without saying so, callers are still put through to an empty room for up to an hour. **That hour is the lease, and it is the staleness you have chosen.**

**Client-side caching** is writing down the extension the operator gave you, so you do not call the switchboard every time. Faster, and if the doctor moves you will not know until you check again.

**The switchboard going down** is the decisive moment. A sensible nurse keeps using the extensions she wrote down this morning, because most of them are still right. A badly trained one throws her notes away because "the switchboard is the source of truth" and now cannot reach anybody. **Section 63.1's third failure was the badly trained nurse.**

**A ward receptionist** who answers on behalf of everyone on the ward, and forwards your call to whoever is free, is server-side discovery: you dial one number, and somebody else knows the current roster.

## 63.4 Simple Explanation

**Service discovery maps a logical service name to the set of instances currently able to serve it, and keeps that mapping current as instances come and go.**

**Four jobs, always:**

```
REGISTER     an instance announces itself: name, address, port, metadata
DEREGISTER   it leaves, either cleanly (shutdown) or by being noticed dead
LOOK UP      a caller asks: which instances of "pricing" exist right now?
CHOOSE       the caller (or a proxy) picks one instance and sends the request
```

**Two shapes:**

```
CLIENT-SIDE DISCOVERY
  caller --lookup--> registry
  caller --request--> chosen instance          (caller does the balancing)

SERVER-SIDE DISCOVERY
  caller --request--> load balancer / proxy / virtual IP
  proxy  --lookup--> registry
  proxy  --request--> chosen instance          (proxy does the balancing)
```

**The common implementations:**

| Mechanism | Shape | Typical use |
|---|---|---|
| DNS (A, SRV records) | Either | Universal, but caching makes it slow to change |
| Kubernetes Service (ClusterIP) | Server-side, virtual IP | Default inside a Kubernetes cluster |
| Kubernetes headless Service | Client-side via DNS | gRPC, stateful sets, clients that balance themselves |
| Consul, etcd, ZooKeeper | Client-side or via a proxy | Mixed estates, VMs, cross-platform |
| Eureka | Client-side | Spring Cloud and Netflix-style stacks |
| Service mesh control plane (xDS) | Server-side, in a sidecar | Chapter 27's mesh |

**And the three numbers that decide whether it works:**

```
DETECTION TIME     how long until a dead instance is noticed
PROPAGATION TIME   how long until every caller has heard
FAILURE BEHAVIOUR  what callers do when the registry is unreachable

The first two add up to the window in which callers send traffic to
instances that no longer exist. The third decides whether a registry
outage is an inconvenience or a total outage.
```

## 63.5 Technical Deep Dive

### 63.5.1 What a registry holds

A registry entry is more than an address:

```json
{
  "service": "pricing",
  "instanceId": "pricing-7f9c4d-x2kqp",
  "address": "10.42.17.83",
  "port": 8080,
  "status": "UP",
  "lastHeartbeat": "2026-12-03T10:41:07Z",
  "leaseSeconds": 30,
  "metadata": {
    "zone": "eu-west-1b",
    "version": "2026.11.28-3",
    "protocol": "http",
    "weight": "100"
  }
}
```

**The metadata is what makes discovery more than a phone book.** Zone lets callers prefer instances in their own availability zone, which cuts latency and cross-zone transfer cost. Version lets a router send 5 percent of traffic to a canary. Weight lets a newly started instance receive a reduced share while it warms up, which is Chapter 30's slow start.

**Registration happens one of two ways:**

| Pattern | Who registers | Strength | Weakness |
|---|---|---|---|
| **Self-registration** | The instance itself, via a client library | Simple; the instance knows when it is ready | Every language needs the library; a hung process keeps heartbeating |
| **Third-party registration** | The platform (Kubernetes, an agent, the orchestrator) | No library in the service; the platform knows when it killed something | Depends on the platform's view of health |

**Third-party registration is the modern default,** because the platform that starts and stops instances is the component that knows first. Kubernetes does not wait for a heartbeat to learn that it deleted a pod: it removes the pod from the Service's endpoints as part of deleting it.

### 63.5.2 Client-side and server-side discovery

**Client-side discovery** puts the instance list in the caller. In Spring Cloud this is the `DiscoveryClient` plus Spring Cloud LoadBalancer:

```java
@Configuration
public class PricingClientConfig {

    // "pricing" is a logical name. The @LoadBalanced builder resolves it
    // against the registry on each request and picks an instance.
    @Bean
    @LoadBalanced
    public RestClient.Builder loadBalancedRestClientBuilder() {
        return RestClient.builder();
    }

    @Bean
    public RestClient pricingClient(RestClient.Builder builder) {
        return builder
                .baseUrl("http://pricing")
                .build();
    }
}

@Service
public class QuoteService {

    private final RestClient pricing;

    public QuoteService(RestClient pricingClient) {
        this.pricing = pricingClient;
    }

    public Quote quote(ShipmentRequest req) {
        return pricing.post()
                .uri("/v1/quotes")
                .body(req)
                .retrieve()
                .body(Quote.class);
    }
}
```

```yaml
spring:
  application:
    name: booking
  cloud:
    consul:
      host: localhost          # the local Consul agent, not the servers
      port: 8500
      discovery:
        prefer-ip-address: true
        health-check-path: /actuator/health/readiness
        health-check-interval: 5s
        health-check-critical-timeout: 60s   # deregister if critical this long
        instance-zone: ${ZONE}
    loadbalancer:
      zone: ${ZONE}             # prefer instances in the caller's own zone
      cache:
        ttl: 5s                 # the client's copy of the list
```

**Server-side discovery** hides the list behind something with a stable address. A Kubernetes Service is the most common example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: pricing
  namespace: tracking
spec:
  selector:
    app: pricing           # every Ready pod with this label is an endpoint
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

The caller uses `http://pricing.tracking.svc.cluster.local`. DNS returns one stable virtual IP. `kube-proxy` on every node programs iptables or IPVS rules that rewrite connections to that IP into connections to a current pod, chosen from the Service's EndpointSlices.

| | Client-side | Server-side |
|---|---|---|
| Who balances | The caller | A proxy, virtual IP, or load balancer |
| Extra hop | None | Sometimes (a central balancer); none for kube-proxy or a sidecar |
| Language support | A library per language | Nothing in the caller |
| Balancing quality | Can be smart: least request, zone-aware, per request | Often per connection (kube-proxy), which Chapter 30 showed breaks gRPC |
| Caller complexity | Higher | Minimal |

**The per-connection problem is the one that bites.** kube-proxy chooses a backend when a connection is opened. An HTTP/2 or gRPC client holds one connection for hours, so every request lands on the same pod. **For gRPC, use a headless Service and balance in the client, or put a layer 7 proxy (a mesh sidecar) in the path:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: pricing-grpc
spec:
  clusterIP: None          # headless: DNS returns every pod IP, no virtual IP
  selector:
    app: pricing
  ports:
    - name: grpc
      port: 9090
```

The service mesh of Chapter 27 is server-side discovery with the server moved into a sidecar: the proxy receives the full endpoint list from the control plane over Envoy's xDS protocol (EDS, the Endpoint Discovery Service, carries the instance list) and balances per request. **The caller's code sees a stable name, and the proxy gets client-side quality balancing.** That combination is a large part of why meshes exist.

### 63.5.3 DNS as discovery

DNS is the oldest discovery system and still the most widely used, because every language and tool already speaks it. Chapter 31 covered its caching layers; for discovery, three details decide whether it works.

**SRV records carry ports and weights,** which A records do not:

```
_grpc._tcp.pricing.tracking.svc.cluster.local. 30 IN SRV 0 50 9090 10-42-17-83.pricing.tracking.svc.cluster.local.
_grpc._tcp.pricing.tracking.svc.cluster.local. 30 IN SRV 0 50 9090 10-42-9-12.pricing.tracking.svc.cluster.local.
```

**The JVM caches DNS answers, and the TTL in the record is not what it uses.** The JVM's cache is controlled by the `networkaddress.cache.ttl` security property. With no security manager, which is the normal case today, the default is 30 seconds; with one installed, successful lookups were historically cached forever. Set it explicitly so nobody has to remember which applies:

```java
// Before any lookup, e.g. at the top of main(), or in java.security.
// 10 seconds is short enough to follow pod churn and long enough that
// the resolver is not hammered.
java.security.Security.setProperty("networkaddress.cache.ttl", "10");
java.security.Security.setProperty("networkaddress.cache.negative.ttl", "2");
```

**Resolving once and connecting forever defeats DNS entirely.** A client that resolves `pricing` at start-up, opens a connection pool, and keeps those connections for a day never sees a new instance regardless of TTL. Connection pools need a maximum connection lifetime (a few minutes) so that re-resolution actually changes where traffic goes.

| DNS discovery strength | DNS discovery weakness |
|---|---|
| Universal; nothing to install in the caller | Caches at several layers, some outside your control |
| Scales well; resolvers are cheap | No health in the answer beyond what the server filters |
| Works across platforms and languages | Clients that cache forever, or never re-resolve |
| | Large record sets truncate over UDP |

**DNS is a good discovery mechanism when the platform owns the records and keeps TTLs short**, which is exactly what Kubernetes does. It is a poor one when the records are edited by hand.

### 63.5.4 Liveness: how dead instances leave the list

This is the arithmetic that produced Section 63.1's second failure.

**Every path from "instance died" to "callers stop sending to it" is a sum:**

```
Eureka-style defaults, the Section 63.1 pipeline:

  instance dies (no clean shutdown)
  + lease expiry                 90 s   (3 missed 30 s heartbeats)
  + registry eviction task        up to 60 s   (runs on a timer)
  + registry response cache       30 s
  + client registry fetch         30 s
  + client load balancer cache    30 s
  ------------------------------------------
  worst case                    ~ 4 minutes of traffic to a dead instance

Kubernetes, pod deleted by the platform:

  pod marked Terminating
  + endpoints controller removes it from EndpointSlices     ~ milliseconds to 1 s
  + kube-proxy / sidecars receive the update                 ~ 1 to a few s
  ------------------------------------------
  a few seconds, because the platform deleted it and did not wait to notice

Kubernetes, node dies:

  + node heartbeat missed, node marked NotReady             ~ 40 to 50 s (default)
  + pods evicted after the toleration (default 300 s)
  ------------------------------------------
  minutes, unless readiness or outlier detection removes them sooner
```

**Two conclusions follow.** Planned removals (deploys, scale-in) should never depend on expiry: the platform or the instance must deregister first. And unplanned failures will always leave a window, so callers need their own protection: short timeouts (Chapter 61), retries to a different instance, and outlier detection that ejects an instance after consecutive failures (Chapter 30). **The registry tells you who might be alive. Your own failed requests tell you who is not, faster than any registry can.**

**Graceful shutdown is an ordering problem.** The instance must leave the list, the list must propagate, in-flight requests must finish, and only then may the process stop:

```yaml
# Kubernetes pod spec, the pricing service
spec:
  terminationGracePeriodSeconds: 45
  containers:
    - name: pricing
      lifecycle:
        preStop:
          exec:
            # Keep serving while the endpoint removal propagates to every
            # kube-proxy and sidecar. Without this, the process stops while
            # callers still have it in their lists.
            command: ["sh", "-c", "sleep 10"]
      readinessProbe:
        httpGet:
          path: /actuator/health/readiness
          port: 8080
        periodSeconds: 5
        failureThreshold: 2
```

```yaml
# application.yml: Spring Boot stops accepting new requests, lets
# in-flight ones finish, then exits. The total must fit inside
# terminationGracePeriodSeconds along with the preStop sleep.
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 25s
```

```
t=0     pod marked Terminating; removed from EndpointSlices
t=0     preStop sleep starts; the pod is STILL SERVING
t=0..3  kube-proxy and sidecars drop the pod from their lists
t=10    sleep ends; SIGTERM; Spring stops accepting, drains in-flight
t=35    drained (25 s budget); process exits
t=45    hard kill if anything is still running (never reached)
```

**The preStop sleep looks like a hack and is the documented fix.** Kubernetes removes the endpoint and sends SIGTERM concurrently, not in sequence, so without a delay the process can stop before callers have heard it is leaving.

**Readiness and liveness are different questions.** Readiness ("should I receive traffic?") controls registry membership. Liveness ("should I be restarted?") controls the process. Chapter 30's rule applies to both: **check instance-local conditions only.** A readiness check that pings the shared database removes every instance from the registry when the database blips, which is a self-inflicted total outage.

### 63.5.5 Consistent or available: what the registry should choose

**The registry is a replicated store, and during a partition it must choose.**

| Registry | Model | During a partition |
|---|---|---|
| ZooKeeper | CP (ZAB consensus) | The minority side cannot read or write; sessions expire, ephemeral nodes vanish |
| etcd | CP (Raft) | Minority side refuses linearizable reads; serializable reads may return stale data |
| Consul servers | CP (Raft) | Minority refuses writes; `stale` reads can be served by any server |
| Eureka | AP (peer replication) | Every node keeps answering with what it has; self-preservation stops expiry |
| Kubernetes | CP (etcd), but data is pushed to node-local caches | API server unavailable means no updates, existing rules keep working |

**For discovery, a slightly stale answer is almost always better than no answer.** If the registry says pricing has twelve instances and one has just died, a caller using that list fails a fraction of requests and retries elsewhere. If the registry refuses to answer, the caller has no instances at all. This is the argument Netflix made in designing Eureka as an AP system, and it is the argument in Knewton's widely read post on why ZooKeeper is a poor fit for discovery.

**Eureka's self-preservation mode** is that reasoning made explicit. If the registry suddenly stops receiving a large fraction of the expected heartbeats, it assumes the problem is the network rather than mass instance death, and stops expiring leases. Callers may route to some dead instances, and client-side retries handle it. The alternative, evicting most of the fleet because the registry is on the wrong side of a partition, is Section 63.1's third failure.

**A CP registry is fine for discovery if the clients make it AP.** The fix is not to replace ZooKeeper or Consul. It is to make sure no caller's ability to send a request depends on reaching the registry right now:

```java
// Fail static: keep using the last known good list when the registry
// is unreachable or returns something implausible.
public class FailStaticInstanceCache {

    private final RegistryClient registry;
    private final ConcurrentMap<String, List<ServiceInstance>> lastKnownGood =
            new ConcurrentHashMap<>();
    private final MeterRegistry metrics;

    public List<ServiceInstance> instances(String service) {
        try {
            List<ServiceInstance> fresh = registry.lookup(service);

            List<ServiceInstance> previous = lastKnownGood.get(service);
            // Plausibility check: an empty list, or a list that lost most of
            // its members in one refresh, is more likely a registry problem
            // than a real event. Keep the old list and alert.
            if (previous != null && fresh.size() < previous.size() / 2) {
                metrics.counter("discovery.suspicious_shrink", "service", service).increment();
                return previous;
            }
            lastKnownGood.put(service, List.copyOf(fresh));
            return fresh;

        } catch (RegistryUnavailableException e) {
            metrics.counter("discovery.registry_unavailable", "service", service).increment();
            List<ServiceInstance> cached = lastKnownGood.get(service);
            if (cached != null) {
                return cached;          // stale, and far better than empty
            }
            throw e;                    // cold start with no cache: nothing to do
        }
    }
}
```

**Persist the last known good list to disk** as well, so that an instance restarting during a registry outage can still start serving. Envoy-based meshes behave this way by default: if the control plane disappears, every proxy keeps its current configuration and endpoints until it reconnects. **That is the property that makes a mesh control plane outage (Chapter 27) an inconvenience rather than an incident.**

### 63.5.6 The registry as a dependency at scale

Section 63.1's fourth failure is a registry that survived the outage and then fell over during recovery.

**Pull versus push:**

| Model | How | Load | Freshness |
|---|---|---|---|
| **Polling** | Every client fetches every N seconds | Clients x services / N, constant | Up to N seconds stale |
| **Watch / long poll** | Clients hold a request open; the registry responds on change | Proportional to change rate | Near immediate |
| **Push (xDS streams)** | The control plane pushes deltas | Proportional to change rate x subscribers | Near immediate |

**Watches are efficient in steady state and dangerous at recovery.** When the registry restarts, every watcher reconnects and requests a full snapshot at once. With 3,000 clients each fetching the full catalogue of 38 services and 1,400 instances, that is millions of entries serialised in seconds.

**The mitigations are the ones from Chapter 61, applied to the registry's own clients:**

- **Jittered reconnects** with exponential backoff, so 3,000 clients arrive over a minute rather than a second.
- **Incremental fetches** (Eureka's delta fetch, xDS incremental updates, Consul's blocking queries with an index), so a reconnect asks "what changed since version N" rather than "everything".
- **Subscribe only to what you call.** The booking service needs pricing, shipments, and customers, not all 38 services. Kubernetes and Istio both let you scope what a proxy receives, and on large clusters it is a major reduction in control plane load.
- **A local agent per host** (Consul's client agent, a node-local DNS cache, a sidecar) so that one host's thirty processes make one upstream request, not thirty.

**Zone awareness belongs in discovery,** not in every caller's code. Prefer instances in the caller's zone, spill to other zones only when local capacity is insufficient, and keep a minimum fraction of traffic cross-zone so that a zone with too few instances does not overload them. Kubernetes topology-aware routing and Envoy's zone-aware load balancing both implement this, and both include the spill-over rule, because pure zone affinity sends all of a zone's traffic to its two remaining instances after the other ten die.

### 63.5.7 Beyond the cluster

**Discovery across clusters and regions** is the same problem with longer propagation times and stronger reasons to fail static. The common shapes are: a global name that resolves to the nearest healthy region through DNS (Chapter 31's latency routing), a gateway per cluster that exposes a stable address for each service, or a mesh federated across clusters. **The design rule is the same at every level: local lookups for local calls, and a remote dependency only for genuinely remote traffic.**

**External dependencies** (a carrier's API, a payment provider) are discovered by DNS whether you like it or not. Treat them as Section 63.5.3 describes: respect TTLs, bound connection lifetimes, and never pin an IP address in configuration, because the provider will move it.

## 63.6 Architecture Diagram

```mermaid
graph TB
    subgraph Platform["Platform (third-party registration)"]
        K[Orchestrator<br/>starts and stops instances<br/>KNOWS FIRST]
    end

    K -->|register on Ready<br/>deregister BEFORE stop| R[(Registry<br/>name -> instances + metadata<br/>CP store is fine IF clients fail static)]

    subgraph Caller["Booking service host"]
        B[Booking service]
        P[Sidecar / client library<br/>LAST KNOWN GOOD cache<br/>zone-aware, per-request balancing<br/>outlier detection]
        B --> P
    end

    R -->|watch / incremental push<br/>jittered reconnect| P

    P -->|request| I1[pricing #1<br/>zone b]
    P -->|request| I2[pricing #2<br/>zone b]
    P -.->|spill over only| I3[pricing #3<br/>zone c]

    X[Registry unreachable] -.->|keep serving from cache<br/>NEVER empty the list| P
```

```
                ORCHESTRATOR  (knows first: it started and stopped the instance)
                     |
                     | register when READY, deregister BEFORE stop
                     v
                 REGISTRY   name -> [instances + zone, version, weight]
                     |      CP is fine, as long as clients FAIL STATIC
                     |
                     | watch / incremental deltas, jittered reconnect
                     v
   +---------------- booking host ------------------+
   |  booking service                                |
   |       |                                         |
   |  sidecar or client library                      |
   |    - LAST KNOWN GOOD list (also on disk)        |
   |    - registry down -> keep the list, alert      |
   |    - zone-aware, per-request balancing          |
   |    - outlier detection: own failures eject      |
   +-------|------------------|----------------------+
           v                  v                 . . spill over only
      pricing #1          pricing #2           pricing #3
      zone b              zone b               zone c

  staleness window = detection + propagation; planned removals must
  deregister first so the window is only paid for unplanned failures
```

## 63.7 Request Flow

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant R as Registry
    participant S as Booking sidecar
    participant P1 as pricing #1
    participant P2 as pricing #2

    O->>P2: start
    P2-->>O: readiness probe passes
    O->>R: register pricing #2 (zone b)
    R-->>S: delta: +pricing #2
    S->>P2: requests now balanced across #1 and #2

    Note over O,P2: rolling deploy replaces pricing #1
    O->>R: deregister pricing #1 FIRST
    R-->>S: delta: -pricing #1
    O->>P1: preStop sleep, then SIGTERM
    P1-->>O: drains in-flight, exits
    Note over S,P1: no request reached a stopped process

    Note over R,S: registry loses quorum
    S->>R: watch reconnect
    R--xS: unavailable
    S->>P2: keep routing from the LAST KNOWN GOOD list
    Note over S,P2: calls continue; an alert fires for the registry

    Note over P2: pricing #2 crashes without warning
    S->>P2: request
    P2--xS: connection refused
    S->>S: outlier detection ejects #2 after consecutive failures
    S->>P1: retry on another instance (if any remain)
```

1. **An instance enters the list only after it is ready,** not when its process starts.
2. **Planned removal deregisters first,** waits for propagation, then stops the process.
3. **Callers receive deltas,** not full snapshots, and reconnect with jitter.
4. **When the registry is unreachable, callers keep the last known good list,** so a registry outage does not stop traffic.
5. **Unplanned deaths are caught by the caller's own failures** through outlier detection and retries, faster than any lease can expire.

## 63.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Registry store | Holds name to instance mappings | Loses quorum; becomes unavailable | Clients fail static; registry is not on the hot path |
| Registration | Adds instances | Instance listed before it can serve | Register on readiness, not on process start |
| Deregistration | Removes instances | Process stops before callers hear | Deregister first, preStop delay, graceful drain |
| Liveness detection | Notices unclean deaths | Long leases leave dead entries for minutes | Short leases plus caller-side outlier detection |
| Health checks | Decide readiness | Test shared dependencies, remove the whole fleet | Instance-local checks only |
| Client cache | Avoids a lookup per request | Emptied on registry failure | Last known good, persisted to disk |
| Plausibility check | Rejects bad updates | A sudden empty list is accepted | Refuse large shrinks; alert instead |
| Watch / push channel | Propagates changes | Reconnect storm after recovery | Jitter, backoff, incremental fetch |
| Scope | What each caller receives | Every caller receives the whole catalogue | Subscribe only to called services |
| Metadata | Zone, version, weight | Ignored, so traffic crosses zones needlessly | Zone-aware balancing with spill-over |
| Connection lifetime | Lets re-resolution take effect | Pools hold connections for days | Maximum connection age of minutes |
| DNS cache | Caches lookups in the runtime | JVM caches longer than intended | Set `networkaddress.cache.ttl` explicitly |

## 63.9 Production Example

**Netflix Eureka** is the best documented AP registry. Netflix built it for an AWS environment where instances churn constantly and network partitions between availability zones are expected, and its design choices follow from that: clients cache the full registry locally and keep working if every Eureka server disappears, servers replicate to each other without consensus, and self-preservation mode stops lease expiry when heartbeats drop suddenly, on the assumption that the network is more likely to be broken than most of the fleet. The cost is the staleness pipeline of Section 63.5.4, which Netflix's own documentation acknowledges can take minutes to propagate, and which their client-side retries and load balancer were built to absorb.

**Airbnb's SmartStack** (Nerve and Synapse) is the clearest published example of moving discovery out of application code. Nerve ran beside each service and registered it in ZooKeeper based on local health checks. Synapse ran beside each caller, watched ZooKeeper, and rewrote a local HAProxy configuration, so applications called `localhost` and HAProxy balanced across the current instances. If ZooKeeper became unavailable, HAProxy kept its last configuration. That is fail static by construction, and it is recognisably the ancestor of the sidecar mesh.

**Kubernetes** made third-party registration the default for a generation of systems. The platform that creates and deletes pods maintains EndpointSlices directly, so planned removals propagate in seconds without waiting for heartbeats, and kube-proxy keeps its programmed rules if the API server is briefly unreachable. Its documented rough edge is exactly Section 63.5.4's ordering problem: endpoint removal and SIGTERM happen concurrently, which is why preStop delays appear in so many production manifests.

**Envoy and the xDS protocol** separate the data plane from discovery entirely. A control plane (Istio, or a custom one, as several large companies have built) streams endpoint updates to every proxy, the proxy balances per request with zone awareness and outlier detection, and the proxy keeps serving on its last configuration when the control plane is gone. Envoy also implements a panic threshold: if too few hosts in a cluster are healthy, it ignores health status and balances across all of them, on the same reasoning as Chapter 30.

**Google's Borg paper** describes the Borg Name Service, which writes each task's hostname and port into Chubby (Google's lock and naming service) so that clients and load balancers can find tasks by name. The pattern of a consistent store as the source of truth, with clients caching aggressively so they do not depend on it per request, is the one Section 63.5.5 recommends.

## 63.10 Advantages

- **Instances can come and go freely,** which autoscaling, rolling deploys, and spot capacity require.
- **No configuration edits when topology changes,** removing Section 63.1's first failure class entirely.
- **Metadata enables smarter routing:** zone affinity, canaries by version, weighted warm-up.
- **Health becomes part of addressing,** so unready instances receive no traffic.
- **Third-party registration needs no code** in the service, so it works for every language.
- **Server-side discovery hides all of it from callers,** who use one stable name.
- **The same registry feeds load balancers, meshes, and monitoring,** giving one view of what is running.

## 63.11 Limitations

- **The list is always stale** by detection time plus propagation time.
- **The registry is a dependency of every call** unless clients cache and fail static.
- **Unclean deaths cannot be detected instantly** by any registry; only caller-side failures detect them quickly.
- **DNS-based discovery is subject to caches** you do not control, including the runtime's.
- **Connection-level balancing (virtual IPs)** pins long-lived HTTP/2 and gRPC connections to one instance.
- **Watches create reconnect storms** after a registry restart.
- **Cross-cluster and cross-region discovery** adds latency and complexity, and needs its own failure handling.

## 63.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Registry instead of static config | Topology can change freely | A new critical dependency | Config edits and redeploys for every change |
| Client-side discovery | Per-request, zone-aware balancing; no extra hop | A library per language; logic in every caller | Rely on a proxy's balancing quality |
| Server-side discovery | Nothing in the caller | Possible extra hop; often per-connection balancing | Every caller carries discovery logic |
| Third-party registration | Platform knows first; no library | Depends on the platform's health view | Hung processes keep heartbeating |
| Short leases | Faster detection of unclean deaths | More heartbeat traffic; more false expiries under load | Minutes of traffic to dead instances |
| CP registry | One consistent view | Unavailable during partitions | Stale or divergent answers |
| AP registry | Always answers | Answers may be wrong | Refusal during partitions |
| Fail static | Registry outage is not an outage | Callers may use stale lists for a while | Section 63.1's 14 minute outage |
| Watches / push | Near-immediate propagation | Reconnect storms; server state per watcher | Polling load and polling staleness |

The trade at the centre: **you accept a bounded window in which callers may send requests to instances that no longer exist, in exchange for discovery that keeps working when its own infrastructure does not.** The window is handled by timeouts, retries, and outlier detection in the caller. A registry outage that stops every call has no equivalent remedy.

## 63.13 Common Mistakes

- **Addresses in configuration files,** which break the first time an instance is replaced.
- **Emptying the instance list when the registry is unreachable,** turning a registry outage into a total outage.
- **Accepting an implausible update,** such as an empty list, without question.
- **Registering on process start** rather than on readiness.
- **Stopping the process before deregistration has propagated,** causing errors on every deploy.
- **Health checks that test shared dependencies,** which deregister the whole fleet together.
- **Relying on lease expiry for planned removals,** paying the staleness window on every deploy.
- **Stacked caches nobody has added up:** registry cache plus client fetch plus balancer cache.
- **Resolving DNS once and holding connections forever,** so new instances never receive traffic.
- **Leaving the JVM DNS cache at whatever it defaults to** without checking.
- **kube-proxy virtual IPs for gRPC,** pinning each client's traffic to one pod.
- **Every client subscribing to the entire catalogue,** making control plane load grow with the square of the estate.
- **Reconnecting without jitter** after a registry restart.

## 63.14 Interview Questions

1. Compare client-side and server-side discovery. When would you choose each?
2. An instance crashes without warning. Walk through how long callers keep sending it traffic, and how to shorten that.
3. Why does a rolling deploy produce errors, and what ordering fixes it?
4. Should a service registry be CP or AP? Defend the answer.
5. The registry is down. What should callers do?
6. Why does a Kubernetes ClusterIP Service balance gRPC traffic badly, and what are the fixes?
7. What is the difference between self-registration and third-party registration?
8. How does DNS-based discovery fail, and how do you make it work?
9. What is Eureka's self-preservation mode and why does it exist?
10. A registry with 3,000 watchers restarts. What happens and how do you prevent it?
11. How should discovery handle multiple availability zones?

## 63.15 Production Best Practices

- **Prefer third-party registration by the platform** that starts and stops instances.
- **Register on readiness, and deregister before stopping,** with a delay long enough for propagation.
- **Configure graceful shutdown** so the drain fits inside the platform's termination grace period.
- **Keep readiness checks instance-local.**
- **Make clients fail static:** keep the last known good list in memory and on disk, and never empty it because the registry is unreachable.
- **Reject implausible updates,** such as a list that shrank by more than half in one refresh, and alert.
- **Add caller-side outlier detection and retries to a different instance,** because callers notice deaths before any registry does.
- **Add up the staleness pipeline** end to end and write the number down.
- **Use watches or incremental push, with jittered reconnects,** and scope subscriptions to the services actually called.
- **Use a headless Service or a mesh for gRPC** rather than a connection-level virtual IP.
- **Set the runtime DNS cache TTL explicitly** and cap connection lifetimes.
- **Use zone-aware balancing with spill-over.**
- **Monitor the registry itself:** registrations per minute, watch count, update latency, and suspicious-shrink events.

## 63.16 Summary

Service discovery maps a logical name to the instances currently able to serve it, and it exists because instance addresses stopped being stable. Section 63.1's first failure is what happens without it: a list of six addresses in configuration became wrong overnight when autoscaling replaced two hosts, a third of calls went to a dead address or the wrong service, and fixing it took fourteen redeploys. Any mechanism that treats addresses as configuration fails at the rate instances churn, and modern platforms churn instances constantly.

**A registry's view is always stale, and the staleness is a sum.** An instance that dies without warning is noticed only when a lease expires or a probe fails, and the news then passes through the registry's cache, the client's fetch interval, and the client load balancer's own cache. Section 63.1's deploy errors came from four reasonable intervals adding up to three minutes. The fixes are to make planned removals explicit, so that the instance or the platform deregisters first, waits for propagation, then drains and stops, and to accept that unplanned deaths will always leave a window that the caller must cover itself with timeouts, retries to a different instance, and outlier detection. A caller's own failed requests detect a dead instance faster than any registry can.

**The registry's own failure is the decision that matters most.** A consistent registry refuses to answer during a partition, and an available one answers with data that might be wrong. For discovery, a slightly stale list is almost always better than no list, which is why Eureka was designed as an AP system and why self-preservation stops lease expiry when heartbeats drop suddenly. But the registry's consistency model matters less than the client's behaviour. A CP registry is perfectly usable if callers fail static, keeping their last known good list in memory and on disk, refusing implausible updates such as a sudden empty list, and never treating "registry unreachable" as "zero instances". Section 63.1's 14 minute outage had healthy services and working networks; the only thing broken was a client library that threw away its list.

Finally, discovery has to survive its own recovery and fit the protocols in use. Watches and push channels are efficient in steady state and produce reconnect storms after a restart, so clients need jittered backoff, incremental fetches, and subscriptions scoped to the services they actually call. DNS works well for discovery when the platform owns the records and keeps TTLs short, and badly when runtimes cache answers or pools hold connections indefinitely. And connection-level balancing, which is what a Kubernetes virtual IP provides, pins each long-lived gRPC connection to one instance, so gRPC needs a headless Service with client-side balancing or a sidecar that balances per request, which is where Chapter 27's mesh and this chapter meet.

## 63.17 Quick Revision Notes

- **Discovery = name to current instances,** kept current as instances churn.
- **Four jobs:** register, deregister, look up, choose.
- **Client-side** (caller balances, library per language) vs **server-side** (proxy or virtual IP balances, nothing in caller). A mesh sidecar is server-side with client-side quality.
- **Third-party registration by the platform is the default:** it knows first.
- **Staleness = detection + propagation.** Add up every cache in the pipeline.
- **Planned removal: deregister FIRST, wait, drain, stop.** preStop sleep plus graceful shutdown.
- **Unplanned death: the caller detects it first** via timeouts, retries elsewhere, outlier detection.
- **Readiness controls membership, liveness controls restarts.** Both instance-local.
- **CP vs AP:** for discovery, stale beats empty. Eureka is AP with self-preservation.
- **FAIL STATIC:** registry unreachable means keep the last known good list. Never empty it.
- **Reject implausible updates** (a list that halves in one refresh).
- **Watches cause reconnect storms:** jitter, incremental fetch, scoped subscriptions.
- **DNS:** short TTLs, set the JVM's `networkaddress.cache.ttl`, cap connection lifetime.
- **gRPC + ClusterIP = one pod per connection.** Use headless plus client balancing, or a sidecar.
- **Zone-aware with spill-over.**

## 63.18 Mini Quiz

1. Why did Section 63.1's static configuration fail, and why would editing it faster not have fixed the problem?
2. A Eureka-style client keeps sending traffic to a terminated instance for several minutes. Where does that time come from?
3. Why does a Kubernetes deploy cause errors without a preStop delay?
4. The registry is a three-node Raft cluster and it loses quorum. What should callers do, and why?
5. Why is a CP store acceptable for a registry if clients are built correctly?
6. Why does a ClusterIP Service distribute gRPC traffic unevenly?
7. A registry restarts and immediately falls over again. Why, and what prevents it?

**Answers**

1. Because it treated instance addresses as stable facts when autoscaling made them temporary ones. Two instances were replaced, their successors came up on new addresses, and one old address was reused by a different service, so a third of calls went either nowhere or to the wrong place. Editing faster does not help because the problem is structural: every change in topology requires a human to notice, edit configuration in every calling service, and redeploy all of them, and topology now changes many times a day without any human involved. The fix is to make the instance list data that the platform maintains automatically, rather than configuration that people maintain by hand.

2. From several caches and timers in series, each reasonable alone. The instance stopped without deregistering, so the registry waits for its lease to expire, which with 30 second heartbeats and three missed heartbeats is 90 seconds, plus up to the interval of the eviction task. The registry then serves responses from a cache refreshed every 30 seconds, the client fetches the registry every 30 seconds, and the client's load balancer refreshes its own copy every 30 seconds. Added together the worst case is several minutes. The fixes are to deregister explicitly on shutdown so planned removals skip the lease entirely, shorten the intervals where the load allows, and add outlier detection in the caller so that its own failures eject the dead instance within a few requests.

3. Because Kubernetes removes the pod from the Service's endpoints and sends SIGTERM to the container at the same time, rather than one after the other. The endpoint removal takes a moment to reach every kube-proxy and sidecar, and during that moment callers still route new requests to the pod. If the application stops accepting connections as soon as SIGTERM arrives, those requests fail. A preStop sleep of a few seconds keeps the process serving normally while the removal propagates, and only then does SIGTERM arrive and graceful shutdown drain the in-flight requests. The total of the sleep and the drain must fit within the pod's termination grace period, or the process is killed before it finishes.

4. Keep sending requests using the last known good instance list, and alert on the registry failure. Every pricing instance is still running and every network path to it still works, so the only thing that has changed is that the list cannot be refreshed. Discarding it, as Section 63.1's client did, converts a registry problem into a total outage of every inter-service call. Using the cached list means that for the duration of the outage new instances are not discovered and dead ones are not removed, which is a small and bounded degradation that caller-side retries and outlier detection absorb. The list should also be persisted to disk so that an instance restarted during the outage can still find its dependencies.

5. Because the CP property only constrains what the registry does during a partition: it refuses to answer rather than answer inconsistently. That refusal is harmful only if callers need an answer on every request. If they cache the instance list, refresh it in the background, and keep using the cached version when a refresh fails, the registry's unavailability affects only how fresh the list is, not whether calls can be made. In effect the client turns a CP store into an AP system for the read path, while registration and deregistration still benefit from a single consistent view. That is how SmartStack used ZooKeeper and how Kubernetes uses etcd.

6. Because kube-proxy balances connections, not requests. When a client opens a connection to the Service's virtual IP, iptables or IPVS rules pick one pod and every packet on that connection goes there. gRPC runs over HTTP/2, which multiplexes many concurrent requests over a single long-lived connection, so a client that opens one connection sends all its requests to one pod for as long as the connection lives, potentially hours. With a few clients and many pods, a handful of pods receive all the traffic. The fixes are a headless Service, so DNS returns every pod address and a gRPC client-side balancer spreads requests across them, or a layer 7 proxy such as a mesh sidecar that balances each request individually.

7. Because every client reconnects at the same moment and asks for a full snapshot. Thousands of watchers that were cut off simultaneously all retry when the registry returns, and each requests the entire catalogue, so the registry must serialise millions of entries within seconds, saturates, times requests out, and the clients retry again. It is Chapter 61's retry storm with the registry as the victim. The prevention is jittered exponential backoff on reconnect so arrivals spread over a minute, incremental fetches that ask only for changes since a known version, subscriptions scoped to the services each caller actually uses, and a local agent per host so that many processes share one upstream connection.

## 63.19 Hands-on Exercise

**Part 1: break static configuration.** Run three instances of a pricing service and a booking client configured with their addresses. Replace one instance with a new one on a different port. Measure the error rate and how long it persists.

**Part 2: add a registry.** Run Consul (or Eureka) and switch the client to discover pricing by name with Spring Cloud LoadBalancer. Repeat Part 1 and confirm the client follows the change.

**Part 3: measure the staleness pipeline.** Kill an instance with `kill -9` so it cannot deregister. Measure how long the client keeps sending it requests. Write down each interval contributing to that time, then shorten them and measure again.

**Part 4: fix deploy errors.** Run the service in Kubernetes (kind or minikube is enough) with a load generator calling it. Do a rolling restart without a preStop hook and count errors. Add the preStop sleep and graceful shutdown and repeat.

**Part 5: take the registry away.** Stop the registry while traffic flows. With the default client behaviour, observe what happens. Implement the fail static cache from Section 63.5.5 and repeat. Confirm calls continue.

**Part 6: cause a reconnect storm.** Start 200 simulated watchers against the registry, restart it, and graph its CPU and request latency. Add jittered backoff to the watchers and compare.

**Part 7: see the gRPC imbalance.** Deploy a gRPC service with five replicas behind a ClusterIP Service and two clients. Graph requests per pod. Switch to a headless Service with client-side round robin and graph again.

## 63.20 Further Reading

- The Netflix Eureka wiki and source, particularly the pages on self-preservation and on the client's caching behaviour.
- "Eureka! Why You Shouldn't Use ZooKeeper for Service Discovery", Knewton engineering blog, for the AP argument.
- Airbnb's engineering post introducing SmartStack, for sidecar-based discovery before service meshes.
- Kubernetes documentation on Services, EndpointSlices, headless Services, topology-aware routing, and pod termination.
- Envoy documentation on xDS, EDS, zone-aware load balancing, outlier detection, and panic thresholds.
- HashiCorp Consul documentation on the agent model, health checks, and blocking queries.
- Verma et al., "Large-scale cluster management at Google with Borg", EuroSys 2015, for the Borg Name Service.
- Chapter 27 of this book for the service mesh, Chapter 30 for load balancing and health checks, Chapter 31 for DNS, Chapter 14 for the CAP trade-off, Chapter 61 for jittered retries, and Chapter 64 for monitoring the registry itself.

---

**Next chapter: Chapter 64, Observability.** How you find out what a running system is actually doing: logs, metrics, and traces as three signals with different costs, why one careless metric label can take down the monitoring system mid-incident, and how SLOs turn "is it working?" into a number that alerts can be built on.
