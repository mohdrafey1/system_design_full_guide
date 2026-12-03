# Chapter 84: Structural Patterns: Decorator, Adapter, Facade, Proxy

## 84.1 Problem Statement

The tracking platform's carrier integration service talks to six carriers. Chapter 61 retried its calls; this chapter opens it up and looks at how the code is put together.

The seventh carrier, Meridian Express, signs in March. Its API is SOAP over XML, its status codes are two- and three-letter strings, its timestamps arrive as a local date, a local time, and a separate timezone field, and it wants parcel weights in grams as integers.

**Onboarding Meridian takes five weeks and causes four incidents.** Here is what the code looked like, and what each piece cost.

**Carrier details had leaked into the domain.** The shipment service contained `if (carrier == Carrier.COASTLINE)` in 14 places, because each earlier carrier's quirks had been handled wherever they surfaced: one carrier's "AD" code meant "arrived at depot", another's meant "attempted delivery". Meridian added a fifteenth branch in each of the 14 places. One was missed, and for nine days every Meridian parcel that reached a depot was shown to customers as "Delivery attempted, please rearrange". **Support took 6,200 calls.**

**Cross-cutting behaviour was built with inheritance.** Retry lived in `RetryingCarrierClient extends CarrierClient`. Caching came later as `CachingRetryingCarrierClient extends RetryingCarrierClient`. The booking path needed metrics but must not be cached, so someone added `MeteredRetryingCarrierClient`. **By March there were 11 subclasses**, and the retry in the base class applied to every method, including `book()`. When Meridian's endpoint timed out after accepting a booking, the retry booked again. **312 duplicate bookings in one day**, each a real collection the carrier dispatched a van for and billed.

**Three callers orchestrated booking themselves.** The web checkout, the mobile backend, and the bulk CSV importer each called address validation, rate quoting, carrier booking, label generation, insurance, and persistence in sequence. Each had been written separately. The importer's version predated insurance, so **2,300 high-value shipments booked through bulk import in one quarter had no insurance**, and nobody noticed until a claim was refused.

**And the `Shipment` entity held its label PDF as a `byte[]`.** Every list query loaded every label. A customer page of 50 shipments pulled 50 labels of about 180 KB each, **9 MB per page view**, and the service's heap was dominated by PDFs that nobody was looking at.

**None of these was an algorithm problem.** Every one was a problem of how objects are wrapped and connected: a foreign interface not translated at the edge, behaviour added by subclassing instead of wrapping, a subsystem with no single front door, and an expensive object loaded before anyone asked for it. Those four problems have four names: Adapter, Decorator, Facade, and Proxy.

## 84.2 Why This Problem Exists

**External systems do not share your vocabulary.** Every carrier, payment provider, and SDK models the world its own way. If nothing translates at the boundary, their model becomes yours by default, one `if` at a time.

**Cross-cutting concerns multiply.** Retry, caching, metrics, timeouts, and authorisation apply to many operations in many combinations. Inheritance can express one combination per class, so the classes multiply as the product of the concerns, not the sum.

**Subsystems grow faster than their entry points.** Booking started as one call. Each new step was added where the caller happened to be, so the knowledge of "how to book" was copied into every caller and then drifted.

**Cost hides behind ordinary-looking references.** A field of type `byte[]` looks the same whether it holds 0 bytes or 180 KB, and a method call looks the same whether it runs in-process or crosses a network. Nothing in the type tells the caller what it costs.

**And structure is invisible in code review.** A diff that adds one more `else if` or one more subclass looks small and safe. The damage is in the shape, which no single diff shows.

## 84.3 Real World Analogy

Four objects you have handled while travelling.

**A travel plug adapter.** Your laptop charger has a UK plug; the wall in Lisbon has a European socket. The adapter changes nothing about the electricity or the laptop. **It only changes the shape of the connection** so two things built to different standards can work together. That is Adapter.

**A phone case.** You add a case for drop protection, then a ring grip, then a card wallet. Each layer adds one capability, wraps the one inside it, and the phone is still a phone: it still fits in your hand and makes calls. You can add or remove any layer without buying a new phone, and **you did not need a phone model called "PhoneWithCaseAndGripAndWallet"**. That is Decorator.

**The hotel concierge.** You want dinner, a taxi afterwards, and theatre tickets. Behind the desk are a restaurant booking system, a taxi firm, a ticket agency, and a dozen phone numbers. You speak to one person, in one sentence. **The concierge does not stop you from calling the taxi firm yourself; it means you do not have to.** That is Facade.

**A building receptionist.** You ask to see someone. The receptionist looks like the way in, but checks your name against a list, calls ahead, may tell you to wait, and may refuse. **Same front as the real thing, with control over access.** That is Proxy.

Notice the shared shape: all four stand between you and something else. **What distinguishes them is not the shape but the intent**, and that is the single most important idea in this chapter.

## 84.4 Simple Explanation

**Structural patterns describe how objects are composed: one object wrapping or fronting others.** All four in this chapter are wrappers. They differ in what the wrapper is for.

```
ADAPTER     makes an object with the WRONG interface fit the one you need
            interface changes; behaviour does not
            "Meridian speaks SOAP; my code speaks CarrierGateway"

DECORATOR   adds behaviour to an object WITHOUT changing its interface
            interface same; behaviour added; stackable
            "retry, then measure, then cache, around any carrier"

PROXY       stands in for an object and CONTROLS ACCESS to it
            interface same; access controlled (lazy, remote, secured, cached)
            "load the label PDF only when someone reads it"

FACADE      gives a NEW, SIMPLER interface to a whole SUBSYSTEM
            new interface; many objects behind it
            "book(command) instead of six calls in the right order"
```

**The one-line test for which pattern you are looking at:**

| Question | Answer | Pattern |
|---|---|---|
| Does the wrapper change the interface to match one the caller expects? | Yes, one object | **Adapter** |
| Does it keep the interface and add behaviour, and can several stack? | Yes | **Decorator** |
| Does it keep the interface and decide whether, when, or where the real call happens? | Yes | **Proxy** |
| Does it present one simple interface over several collaborating objects? | Yes | **Facade** |

**Decorator and Proxy are structurally identical** (same interface, holds a reference, delegates). The difference is intent: a decorator's job is to add something to every call, a proxy's job is to control the call. Caching sits on the border, and different books file it under each. That is fine. The names exist to communicate intent to the next reader, not to win a classification argument.

## 84.5 Technical Deep Dive

### 84.5.1 The port the patterns plug into

All four patterns in this chapter hang off one interface that the domain owns. The shipment service should never see a carrier's types, only its own:

```java
/** The domain's view of a carrier. Every carrier, however it really works, looks like this. */
public interface CarrierGateway {
    CarrierCode carrier();
    BookingConfirmation book(BookingRequest request);
    TrackingSnapshot track(String carrierTrackingNumber);
}

public enum TrackingStatus {
    BOOKED, PICKED_UP, IN_TRANSIT, AT_DEPOT, OUT_FOR_DELIVERY,
    DELIVERY_ATTEMPTED, DELIVERED, EXCEPTION, UNKNOWN
}

public record TrackingEvent(TrackingStatus status, String location, Instant occurredAt) { }

public record TrackingSnapshot(String carrierTrackingNumber,
                               List<TrackingEvent> events,
                               Instant fetchedAt) { }
```

**This is the interface Section 84.1 was missing.** Without it, each carrier's vocabulary flowed into the shipment service and had to be interpreted there, in 14 places. With it, there is exactly one place per carrier where foreign meaning becomes domain meaning, and the shipment service has no `if` on carrier at all.

This is Chapter 81's dependency inversion: the domain defines the interface it needs, and the infrastructure conforms to it. Chapter 85 builds the same shape for persistence.

### 84.5.2 Adapter: translate at the edge, once

The adapter implements the domain's interface by calling the foreign one:

```java
@Component
class MeridianCarrierAdapter implements CarrierGateway {

    private static final Logger log = LoggerFactory.getLogger(MeridianCarrierAdapter.class);
    private static final DateTimeFormatter MERIDIAN_TIME = DateTimeFormatter.ofPattern("HHmmss");

    private final MeridianSoapClient soap;      // generated from Meridian's WSDL
    private final MeterRegistry meters;
    private final Clock clock;

    MeridianCarrierAdapter(MeridianSoapClient soap, MeterRegistry meters, Clock clock) {
        this.soap = soap;
        this.meters = meters;
        this.clock = clock;
    }

    @Override public CarrierCode carrier() { return CarrierCode.MERIDIAN; }

    @Override
    public TrackingSnapshot track(String trackingNumber) {
        TraceConsignmentResponse response =
            soap.traceConsignment(new TraceConsignmentRequest(trackingNumber, "EN"));

        List<TrackingEvent> events = response.getScans().stream()
            .map(this::toEvent)
            .sorted(Comparator.comparing(TrackingEvent::occurredAt))
            .toList();

        return new TrackingSnapshot(trackingNumber, events, clock.instant());
    }

    @Override
    public BookingConfirmation book(BookingRequest request) {
        CreateConsignmentRequest soapRequest = new CreateConsignmentRequest(
            request.idempotencyKey(),                       // Meridian's "clientReference"
            toMeridianAddress(request.sender()),
            toMeridianAddress(request.recipient()),
            Math.toIntExact(request.weight().toGrams()),    // Meridian wants integer grams
            request.serviceLevel() == ServiceLevel.EXPRESS ? "EXP" : "STD");

        CreateConsignmentResponse response = soap.createConsignment(soapRequest);
        return new BookingConfirmation(CarrierCode.MERIDIAN,
                                       response.getConsignmentNumber(),
                                       response.getLabelUrl());
    }

    private TrackingEvent toEvent(MeridianScan scan) {
        Instant at = LocalDate.parse(scan.getScanDate(), DateTimeFormatter.BASIC_ISO_DATE)
            .atTime(LocalTime.parse(scan.getScanTime(), MERIDIAN_TIME))
            .atZone(ZoneId.of(scan.getTimezone()))
            .toInstant();
        return new TrackingEvent(mapStatus(scan.getStatusCode()), scan.getDepotName(), at);
    }

    TrackingStatus mapStatus(String code) {
        return switch (code) {
            case "PU", "PUC"   -> TrackingStatus.PICKED_UP;
            case "IT", "DP"    -> TrackingStatus.IN_TRANSIT;
            case "AD"          -> TrackingStatus.AT_DEPOT;        // NOT "attempted delivery"
            case "OD"          -> TrackingStatus.OUT_FOR_DELIVERY;
            case "NH", "CA"    -> TrackingStatus.DELIVERY_ATTEMPTED;
            case "DL", "POD"   -> TrackingStatus.DELIVERED;
            case "RTS", "DMG"  -> TrackingStatus.EXCEPTION;
            default -> {
                // An unknown code is data, not a crash. Count it so a new
                // code from the carrier shows up on a dashboard, not in support calls.
                meters.counter("carrier.status.unmapped",
                               "carrier", "MERIDIAN", "code", code).increment();
                log.warn("Unmapped Meridian status code {}", code);
                yield TrackingStatus.UNKNOWN;
            }
        };
    }
}
```

**Everything Meridian-specific is in this one class:** the SOAP types, the code table, the three-field timestamp, the grams, the service level names. The `"AD"` collision that caused 6,200 support calls is now a single line, next to every other code, under a unit test.

**What an adapter should translate:**

```
TYPES        foreign DTOs -> domain records; foreign types never escape
VOCABULARY   status codes, enums, service levels -> domain enums
UNITS        grams, pounds, centimetres, local time + zone -> domain value objects
ERRORS       SOAP faults, HTTP codes, vendor exceptions -> domain outcomes
IDENTITY     their reference numbers <-> your idempotency keys
```

**Errors are the row most often forgotten.** If the adapter lets `MeridianSoapFaultException` escape, every caller has to know about Meridian again. Translate them into the retryable and permanent outcomes from Chapter 3's `SendResult`, or into a small domain exception hierarchy such as `CarrierUnavailableException` and `CarrierRejectedBookingException`.

**Unknown values must not throw.** A carrier adds a status code without telling you, which happens routinely. Mapping it to `UNKNOWN` with a counter means a dashboard tells you within the hour. Throwing means every tracking lookup for affected parcels fails until someone deploys a fix.

**Object adapter, not class adapter.** The classic catalogue describes two forms: a class adapter that inherits from the foreign class, and an object adapter that holds a reference to it. In Java, with single inheritance and generated client classes you do not control, **the object adapter is almost always the right choice**: it composes, it can wrap a final class, and it can be tested with a fake client.

**At service scale this is an anti-corruption layer**, the term Eric Evans uses in *Domain-Driven Design* for a translation layer that stops another system's model from corrupting yours. A carrier integration service whose whole job is to present one model over seven carriers is an anti-corruption layer deployed as a service.

### 84.5.3 Decorator: add behaviour by wrapping, not by subclassing

Section 84.1's inheritance tree had a structural flaw, and it is worth doing the arithmetic:

```
Cross-cutting concerns:   retry, cache, metrics          = 3
Combinations per carrier: each on or off                 = 2^3 = 8
Carriers:                                                = 7
Subclasses to express every combination by inheritance:  = 56

With decorators:   7 adapters + 3 decorators             = 10 classes
                   any combination, chosen at wiring time
```

**Inheritance fixes behaviour at compile time, one combination per class.** Composition chooses the combination at runtime from independent pieces. That is the core of "favour composition over inheritance" from Chapter 80, and Decorator is its most direct application.

A decorator implements the same interface and holds a reference to another implementation of it:

```java
/** Retries the operations that are safe to retry, and only those. */
public final class RetryingCarrierGateway implements CarrierGateway {

    private final CarrierGateway delegate;
    private final Retry retry;                 // Resilience4j

    public RetryingCarrierGateway(CarrierGateway delegate, Retry retry) {
        this.delegate = delegate;
        this.retry = retry;
    }

    @Override public CarrierCode carrier() { return delegate.carrier(); }

    @Override
    public TrackingSnapshot track(String trackingNumber) {
        // A read: safe to repeat.
        return Retry.decorateSupplier(retry, () -> delegate.track(trackingNumber)).get();
    }

    @Override
    public BookingConfirmation book(BookingRequest request) {
        // A write. Retrying it is only safe because the adapter sends our
        // idempotency key as the carrier's clientReference (Chapter 20).
        // For a carrier with no such field, this method must NOT retry.
        return request.idempotencyKey() != null && supportsIdempotentBooking(delegate.carrier())
            ? Retry.decorateSupplier(retry, () -> delegate.book(request)).get()
            : delegate.book(request);
    }

    private static boolean supportsIdempotentBooking(CarrierCode carrier) {
        return carrier.supportsClientReference();
    }
}
```

**This is where Section 84.1's 312 duplicate bookings came from, and why it cannot recur here.** The base-class retry applied to every method because inheritance gives you everything the parent does. A decorator makes a decision per method, in one visible place, and the decision for writes is tied to idempotency, which is Chapter 20 and Chapter 61's rule.

```java
/** Records latency and outcome for every call that passes through. */
public final class MeteredCarrierGateway implements CarrierGateway {

    private final CarrierGateway delegate;
    private final MeterRegistry registry;
    private final String layer;   // "attempt" or "caller": where in the stack we are measuring

    public MeteredCarrierGateway(CarrierGateway delegate, MeterRegistry registry, String layer) {
        this.delegate = delegate;
        this.registry = registry;
        this.layer = layer;
    }

    @Override public CarrierCode carrier() { return delegate.carrier(); }

    @Override
    public TrackingSnapshot track(String trackingNumber) {
        return timed("track", () -> delegate.track(trackingNumber));
    }

    @Override
    public BookingConfirmation book(BookingRequest request) {
        return timed("book", () -> delegate.book(request));
    }

    private <T> T timed(String op, Supplier<T> call) {
        Timer.Sample sample = Timer.start(registry);
        String outcome = "success";
        try {
            return call.get();
        } catch (RuntimeException e) {
            outcome = e.getClass().getSimpleName();
            throw e;
        } finally {
            sample.stop(registry.timer("carrier.calls",
                "carrier", delegate.carrier().name(), "op", op,
                "layer", layer, "outcome", outcome));
        }
    }
}
```

```java
/** Serves recent tracking lookups from memory. Bookings are never cached. */
public final class CachingCarrierGateway implements CarrierGateway {

    private final CarrierGateway delegate;
    private final Cache<String, TrackingSnapshot> cache;   // Caffeine

    public CachingCarrierGateway(CarrierGateway delegate, Duration ttl, long maxEntries) {
        this.delegate = delegate;
        this.cache = Caffeine.newBuilder()
            .expireAfterWrite(ttl)
            .maximumSize(maxEntries)
            .build();
    }

    @Override public CarrierCode carrier() { return delegate.carrier(); }

    @Override
    public TrackingSnapshot track(String trackingNumber) {
        return cache.get(trackingNumber, delegate::track);
    }

    @Override
    public BookingConfirmation book(BookingRequest request) {
        return delegate.book(request);   // pass straight through
    }
}
```

Each decorator is small, has one sentence of responsibility (Chapter 3's test), and is tested with a fake `CarrierGateway`. None of them knows which carrier it wraps or what else is in the stack.

**The wiring is where the combination is chosen:**

```java
@Configuration
class CarrierGatewayConfig {

    @Bean
    CarrierGatewayRegistry carrierGateways(List<CarrierGateway> adapters,
                                           RetryRegistry retries,
                                           MeterRegistry meters) {
        Map<CarrierCode, CarrierGateway> decorated = adapters.stream()
            .collect(Collectors.toUnmodifiableMap(
                CarrierGateway::carrier,
                adapter -> decorate(adapter, retries, meters)));
        return new CarrierGatewayRegistry(decorated);
    }

    private CarrierGateway decorate(CarrierGateway adapter, RetryRegistry retries,
                                    MeterRegistry meters) {
        CarrierGateway g = adapter;
        g = new MeteredCarrierGateway(g, meters, "attempt");          // innermost: each real call
        g = new RetryingCarrierGateway(g, retries.retry(adapter.carrier().name()));
        g = new MeteredCarrierGateway(g, meters, "caller");           // what the caller experienced
        g = new CachingCarrierGateway(g, Duration.ofSeconds(60), 100_000);  // outermost
        return g;
    }
}
```

**Order is behaviour, so it must be deliberate.** Read the stack from the outside in:

```
caller
  -> Caching          hit? return immediately: no retry, no carrier call, no carrier metric
  -> Metered(caller)  one sample per logical call, including all retries
  -> Retrying         up to N attempts
  -> Metered(attempt) one sample per REAL network call
  -> Adapter          SOAP
  -> Meridian

Swap Caching and Retrying, and every retry re-checks a cache that just missed.
Put Metered only outside Retrying, and you cannot see that 30% of calls needed 3 attempts.
Put Metered only inside Retrying, and you cannot see what latency callers actually got.
```

**Measuring at both layers is a small trick with a large payoff.** When carrier p99 latency at the caller layer jumps while the attempt layer is flat, the cause is retries, not the carrier getting slower, and the two need opposite responses.

**Java's own I/O library is the textbook decorator.** `new BufferedReader(new InputStreamReader(new GZIPInputStream(new FileInputStream(f)), UTF_8))` stacks decompression, decoding, and buffering around a byte source, each layer adding one capability to the same family of interfaces. Resilience4j's `Decorators` builder, shown in Chapter 3, is the same idea applied to resilience.

### 84.5.4 Proxy: control access to the real thing

A proxy has the same interface as the subject and decides **whether, when, or where** the real work happens. Five kinds cover nearly every use:

| Kind | Controls | Tracking platform example |
|---|---|---|
| **Virtual (lazy)** | When the real object is created or loaded | Load the label PDF only when it is read |
| **Remote** | Where the work runs | A gRPC stub that looks like a local `RatingService` (Chapter 70) |
| **Protection** | Whether the caller may call it | Check that the caller's tenant owns the shipment (Chapter 66) |
| **Caching** | Whether the real call is needed at all | Section 84.5.3's `CachingCarrierGateway` is arguably this |
| **Smart reference** | Bookkeeping around access | Count accesses, release a pooled connection on close |

**The virtual proxy for Section 84.1's labels:**

```java
public interface LabelDocument {
    String labelKey();
    byte[] pdf();
}

/** Looks like a label. Holds only its key until someone reads the bytes. */
final class LazyLabelDocument implements LabelDocument {

    private final String labelKey;
    private final ObjectStore store;          // S3 or equivalent
    private volatile byte[] loaded;           // volatile: safe publication across threads

    LazyLabelDocument(String labelKey, ObjectStore store) {
        this.labelKey = labelKey;
        this.store = store;
    }

    @Override public String labelKey() { return labelKey; }

    @Override
    public byte[] pdf() {
        byte[] result = loaded;
        if (result == null) {
            synchronized (this) {
                result = loaded;
                if (result == null) {
                    loaded = result = store.get(labelKey);
                }
            }
        }
        return result;
    }
}
```

The list page now builds 50 proxies holding a 40-byte key each. The PDF is fetched only when someone downloads it, and the 9 MB per page view becomes a few kilobytes. **The caller's code did not change**: it still holds a `LabelDocument` and still calls `pdf()`. That is the point of a proxy having the subject's interface.

**You use proxies every day without writing one, because Spring is built on them.** When a bean has `@Transactional`, `@Cacheable`, `@Async`, `@Retryable`, or `@PreAuthorize`, Spring does not inject your class. It injects a generated proxy that runs the cross-cutting behaviour and then calls your method:

```java
// Roughly what Spring generates for a @Transactional method.
// JDK dynamic proxy if the bean implements an interface and proxyTargetClass is false;
// otherwise a CGLIB subclass (Spring Boot's default since 2.0).
Object invoke(Method method, Object[] args) throws Throwable {
    TransactionStatus tx = txManager.getTransaction(definition);
    try {
        Object result = method.invoke(target, args);
        txManager.commit(tx);
        return result;
    } catch (RuntimeException | Error e) {
        txManager.rollback(tx);
        throw e;
    }
}
```

**Which explains the most common Spring bug there is: self-invocation.**

```java
@Service
public class ShipmentImportService {

    public void importBatch(List<BookingRequest> batch) {
        for (BookingRequest r : batch) {
            importOne(r);     // this.importOne(...): a plain Java call on the TARGET,
        }                     // not through the proxy. No transaction is started.
    }

    @Transactional
    public void importOne(BookingRequest r) { /* ... */ }
}
```

The annotation is on the method, but the behaviour is on the proxy, and a call from inside the object never passes through the proxy. Chapter 16 covers the transactional consequences. **The fix is structural:** move `importOne` into a separate bean so the call crosses a proxy boundary, rather than reaching for tricks like self-injection.

**Hibernate's lazy associations are virtual proxies too.** `shipment.getCarrier()` on a lazy `@ManyToOne` returns a generated subclass of `Carrier` holding only the id. Touching any other field triggers a query. Touch it after the session closes and you get `LazyInitializationException`. Touch it in a loop over 50 shipments and you get 50 queries, the N+1 problem that Chapter 57 removes with read models. **A proxy hides cost, which is exactly why it is useful and exactly why it bites.**

**Writing a proxy by hand, generically**, uses `java.lang.reflect.Proxy`:

```java
/** Wraps any interface so that every method call is timed. */
@SuppressWarnings("unchecked")
public static <T> T timed(T target, Class<T> iface, MeterRegistry registry) {
    InvocationHandler handler = (proxy, method, args) -> {
        Timer.Sample sample = Timer.start(registry);
        try {
            return method.invoke(target, args);
        } catch (InvocationTargetException e) {
            throw e.getCause();             // unwrap so callers see the real exception
        } finally {
            sample.stop(registry.timer("calls",
                "type", iface.getSimpleName(), "method", method.getName()));
        }
    };
    return (T) Proxy.newProxyInstance(iface.getClassLoader(), new Class<?>[] { iface }, handler);
}
```

Use this sparingly in application code. A hand-written decorator is longer but readable, debuggable, and checked by the compiler; a reflective proxy is short and opaque. **Reach for dynamic proxies when you are building a framework, not a feature.**

**The pattern scales up to infrastructure.** A reverse proxy (Chapter 29) and a service mesh sidecar (Chapter 27) are proxies in exactly this sense: same protocol as the real service, with control over routing, security, and retries placed in front of it.

### 84.5.5 Facade: one front door for a subsystem

Booking a shipment involves six collaborators in a specific order with specific rules. Section 84.1 had that sequence copied into three callers, and the copies drifted. A facade puts it in one place:

```java
/**
 * The one way to book a shipment. Web checkout, the mobile backend,
 * and the bulk importer all call this; none of them call the steps directly.
 */
@Service
public class ShipmentBookingFacade {

    private final AddressValidator addresses;
    private final RateQuoter rates;
    private final CarrierGatewayRegistry carriers;
    private final InsurancePolicy insurance;
    private final LabelService labels;
    private final ShipmentRecorder recorder;

    public ShipmentBookingFacade(AddressValidator addresses, RateQuoter rates,
                                 CarrierGatewayRegistry carriers, InsurancePolicy insurance,
                                 LabelService labels, ShipmentRecorder recorder) {
        this.addresses = addresses;
        this.rates = rates;
        this.carriers = carriers;
        this.insurance = insurance;
        this.labels = labels;
        this.recorder = recorder;
    }

    public BookedShipment book(BookShipmentCommand cmd) {
        ValidatedAddress destination = addresses.validate(cmd.destination());
        Quote quote = rates.cheapest(cmd.parcels(), cmd.origin(), destination, cmd.serviceLevel());

        // Remote call: deliberately OUTSIDE any database transaction (Chapter 16).
        BookingConfirmation confirmation = carriers.get(quote.carrier())
            .book(BookingRequest.of(cmd, destination, quote));

        Optional<InsuranceCover> cover = insurance.requiresCover(cmd.declaredValue())
            ? Optional.of(insurance.insure(confirmation, cmd.declaredValue()))
            : Optional.empty();

        LabelDocument label = labels.store(confirmation);

        // One local transaction: shipment row plus outbox event (Chapter 56).
        Shipment shipment = recorder.recordBooked(cmd, confirmation, quote, cover, label);
        return BookedShipment.from(shipment, label);
    }
}
```

**The insurance rule now exists once.** The bulk importer gets it automatically, and the 2,300 uninsured shipments from Section 84.1 cannot happen because there is no second copy of the sequence to forget a step in.

**What a facade is not:**

- **Not a god class.** The facade coordinates; it does not validate addresses or compute rates. If `ShipmentBookingFacade` grows a private method that formats an address, the responsibility is in the wrong place. Keep it a thin sequence, like Chapter 3's `Dispatcher`.
- **Not a wall.** Classic Facade does not forbid direct access to the subsystem. An admin tool that only needs a rate quote may call `RateQuoter` directly. If you need to forbid it, use package-private visibility or module boundaries, and know that you have made a design decision rather than applied a pattern.
- **Not an abstraction over everything.** A facade with forty methods mirroring forty subsystem methods is pass-through code that adds a file and hides nothing. A facade earns its place by **reducing** the number of concepts a caller must understand.
- **Not the right place for failure recovery to hide.** If the label step fails after the carrier booked, someone must cancel the booking. That compensation is a saga (Chapter 59). The facade is a fine place to start one, and a bad place to bury one in a `catch` block.

**At system scale the facade is an API gateway or a backend for frontend** (Chapter 28): one endpoint that hides the internal services a client would otherwise have to orchestrate. SLF4J, the *Simple Logging Facade for Java*, carries the pattern in its name: one small logging API in front of Logback, Log4j 2, or `java.util.logging`.

### 84.5.6 Using them together, and telling them apart

In the carrier integration service, all four patterns appear in one call path, and each does one job:

```
ShipmentBookingFacade.book(cmd)            FACADE     one front door for six steps
  -> CarrierGatewayRegistry.get(MERIDIAN)
  -> CachingCarrierGateway                 DECORATOR  (or caching PROXY; same shape)
  -> MeteredCarrierGateway("caller")       DECORATOR
  -> RetryingCarrierGateway                DECORATOR
  -> MeteredCarrierGateway("attempt")      DECORATOR
  -> MeridianCarrierAdapter                ADAPTER    domain interface -> SOAP
  -> MeridianSoapClient                    REMOTE PROXY (generated stub)
  -> network -> Meridian
```

**Choosing, from the problem rather than from the catalogue:**

| Symptom in the code | Pattern |
|---|---|
| Vendor types, codes, or units appear outside one class | **Adapter** at the boundary |
| `if (vendor == X)` in business logic | **Adapter** per vendor behind one interface |
| Subclasses named `RetryingCachingMeteredX` | **Decorator** per concern |
| The same try/finally for timing or logging around many calls | **Decorator**, or an AOP proxy if it is truly everywhere |
| An expensive object loaded whether or not it is used | **Virtual proxy** |
| Authorisation checks copied into every method | **Protection proxy** (in Spring, `@PreAuthorize`) |
| Several callers each orchestrating the same multi-step sequence | **Facade** |
| Clients calling five internal services to render one screen | **Facade** at system scale: a BFF or gateway |

**And the reverse test from Chapter 3: what breaks if you remove it?** If a facade has one caller and two steps, removing it loses nothing. If an adapter wraps a client whose types already match your domain, it is a pass-through. If a decorator stack has one decorator that will never be combined with anything, a plain method may be clearer. Patterns earn their place by the change they absorb.

### 84.5.7 What wrappers cost

**Stack depth and debuggability.** Five layers of wrapper put five frames between the caller and the work. Name every wrapper class clearly, keep each one tiny, and use the metrics layer names so a trace (Chapter 65) shows which layer the time went to.

**Identity and equality.** A proxy is not the object it stands for. `proxy == target` is false, `getClass()` returns the generated class, and Hibernate proxies famously break `equals` implementations that compare `getClass()`. Compare entities by identifier, and use `instanceof` rather than class equality.

**Leaky wrappers.** A decorator that forgets to delegate a method, typically a new method added to the interface later, silently drops behaviour. Making decorators `final` classes that implement the interface directly, rather than extending a base, means the compiler forces you to handle every new method in every decorator.

**Performance is almost never the issue.** One extra virtual call per layer is nanoseconds against a carrier call measured in hundreds of milliseconds. The real performance risk is the opposite: a proxy that hides an expensive operation behind a cheap-looking call, which is the N+1 problem.

## 84.6 Architecture Diagram

```mermaid
classDiagram
    class ShipmentBookingFacade {
        +book(BookShipmentCommand) BookedShipment
    }
    class CarrierGateway {
        <<interface>>
        +carrier() CarrierCode
        +book(BookingRequest) BookingConfirmation
        +track(String) TrackingSnapshot
    }
    class CachingCarrierGateway {
        -CarrierGateway delegate
        -Cache cache
    }
    class RetryingCarrierGateway {
        -CarrierGateway delegate
        -Retry retry
    }
    class MeteredCarrierGateway {
        -CarrierGateway delegate
        -MeterRegistry registry
    }
    class MeridianCarrierAdapter {
        -MeridianSoapClient soap
        +mapStatus(String) TrackingStatus
    }
    class CoastlineCarrierAdapter {
        -CoastlineRestClient rest
    }
    class MeridianSoapClient {
        <<generated remote proxy>>
    }
    class LabelDocument {
        <<interface>>
        +pdf() byte[]
    }
    class LazyLabelDocument {
        -String labelKey
        -byte[] loaded
    }

    ShipmentBookingFacade --> CarrierGateway : uses
    ShipmentBookingFacade --> LabelDocument : returns
    CarrierGateway <|.. CachingCarrierGateway
    CarrierGateway <|.. RetryingCarrierGateway
    CarrierGateway <|.. MeteredCarrierGateway
    CarrierGateway <|.. MeridianCarrierAdapter
    CarrierGateway <|.. CoastlineCarrierAdapter
    CachingCarrierGateway o--> CarrierGateway : wraps
    RetryingCarrierGateway o--> CarrierGateway : wraps
    MeteredCarrierGateway o--> CarrierGateway : wraps
    MeridianCarrierAdapter --> MeridianSoapClient : translates to
    LabelDocument <|.. LazyLabelDocument
```

```
  web checkout     mobile backend     bulk importer
        \                |                /
         +---------------+---------------+
                         |
             ShipmentBookingFacade            FACADE: the only booking sequence
             validate -> quote -> book -> insure -> label -> record
                         |
              CarrierGatewayRegistry  (Map<CarrierCode, CarrierGateway>)
                         |
        +----------------+-----------------+  every box below implements
        |  CachingCarrierGateway           |  CarrierGateway: same interface,
        |    MeteredCarrierGateway(caller) |  wrapped one inside the next
        |      RetryingCarrierGateway      |  DECORATORS, order chosen in
        |        MeteredCarrierGateway(att)|  one @Configuration class
        +----------------+-----------------+
                         |
        +----------------+-----------------+
        |                                  |
  MeridianCarrierAdapter          CoastlineCarrierAdapter      ADAPTERS: foreign
   SOAP types, "AD" -> AT_DEPOT    REST/JSON types              model stops HERE
        |                                  |
  MeridianSoapClient (generated stub)   RestClient              REMOTE PROXY
        |                                  |
     Meridian                          Coastline

  Shipment list page -> LabelDocument = LazyLabelDocument      VIRTUAL PROXY
                        (key only; PDF fetched on first pdf())
```

## 84.7 Request Flow

A tracking lookup for a Meridian parcel on a cache miss, where the first attempt times out:

```mermaid
sequenceDiagram
    participant API as Tracking API
    participant C as CachingCarrierGateway
    participant MC as Metered(caller)
    participant R as RetryingCarrierGateway
    participant MA as Metered(attempt)
    participant A as MeridianCarrierAdapter
    participant M as Meridian SOAP

    API->>C: track("MX40921")
    C->>C: cache miss
    C->>MC: track("MX40921")
    MC->>R: track (start caller timer)
    R->>MA: attempt 1
    MA->>A: track
    A->>M: TraceConsignment
    M--xA: timeout after 2 s
    A-->>MA: CarrierUnavailableException
    MA-->>R: record attempt: outcome=timeout
    R->>R: wait 200 ms (backoff with jitter)
    R->>MA: attempt 2
    MA->>A: track
    A->>M: TraceConsignment
    M-->>A: scans [PU, IT, AD]
    A->>A: map codes, merge date+time+zone into Instant
    A-->>MA: TrackingSnapshot [PICKED_UP, IN_TRANSIT, AT_DEPOT]
    MA-->>R: record attempt: success
    R-->>MC: snapshot
    MC-->>C: record caller: success, 2.4 s
    C->>C: store for 60 s
    C-->>API: snapshot
    Note over API,C: the next lookup within 60 s returns from<br/>the cache: no retry, no carrier call
```

1. **The cache is outermost,** so a hit costs nothing below it: no retries, no carrier quota.
2. **The caller-layer meter sees one call of 2.4 seconds,** which is what the tracking API experienced.
3. **The attempt-layer meter sees two calls,** one timeout and one success, which is what Meridian experienced.
4. **Retry is applied to `track` because it is a read.** The same stack passes `book` through without retry unless an idempotency key makes it safe.
5. **The adapter turns `AD` into `AT_DEPOT`.** Nothing above it knows Meridian has its own vocabulary.
6. **The snapshot that reaches the API contains only domain types,** so the API's code is identical for all seven carriers.

## 84.8 Internal Components

| Component | Pattern | Responsibility | Failure mode | Guard |
|---|---|---|---|---|
| `CarrierGateway` | Port | The domain's view of any carrier | Shaped like one vendor's API | Designed from domain needs, before any adapter |
| `MeridianCarrierAdapter` | Adapter | Translate types, codes, units, errors | Foreign types or exceptions leak out | Only domain types in its public signatures |
| Status code table | Adapter detail | Vendor vocabulary to domain enum | Unknown code throws | Map to `UNKNOWN`, count, alert |
| `RetryingCarrierGateway` | Decorator | Retry safe operations | Retries non-idempotent writes | Per-method decision tied to idempotency keys |
| `MeteredCarrierGateway` | Decorator | Latency and outcome per call | Only one layer measured | Measure at caller and attempt layers |
| `CachingCarrierGateway` | Decorator or caching proxy | Serve recent reads | Caches writes or errors | Pass writes through; cache only successful reads |
| Wiring configuration | Composition | Choose and order the stack | Order chosen by accident | One method, commented, from outside in |
| `LazyLabelDocument` | Virtual proxy | Defer loading the PDF | Not thread safe; loads twice or publishes half | `volatile` plus double-checked lock |
| Spring AOP proxies | Proxy | Transactions, caching, security | Self-invocation bypasses them | Cross-bean calls for proxied behaviour |
| `ShipmentBookingFacade` | Facade | The single booking sequence | Grows into a god class | Coordinate only; logic lives in collaborators |

## 84.9 Production Example

**The Java standard library is the best reference implementation of all four.** `java.io` is built on Decorator: `BufferedInputStream`, `DataInputStream`, and `GZIPInputStream` each wrap another stream and add one capability. `InputStreamReader` is an Adapter from the byte-stream interface to the character-stream interface. `Collections.unmodifiableList` and `Collections.synchronizedList` wrap a list with the same interface and control access to it. `Arrays.asList` adapts an array to the `List` interface.

**Spring Framework's AOP is proxy-based by design,** and its reference documentation describes the self-invocation limitation directly. `@Transactional`, `@Cacheable`, `@Async`, and Spring Security's method security all work by wrapping your bean in a JDK dynamic proxy or a CGLIB subclass. Understanding Section 84.5.4 is understanding why these annotations sometimes do nothing.

**Hibernate's lazy loading** returns generated proxy subclasses for lazy associations, which is the virtual proxy at scale, and its documentation on fetching strategies is largely a guide to the costs Section 84.5.7 describes.

**Resilience4j, and Netflix's Hystrix before it,** apply Decorator to resilience: circuit breaker, retry, bulkhead, rate limiter, and time limiter each wrap a call, and the library's documentation is explicit that the order of decoration changes behaviour.

**SLF4J** is a facade by name and by design: application code logs against one small API, and the binding to Logback or Log4j 2 is chosen at deployment.

**At the architecture level,** Eric Evans's anti-corruption layer is Adapter applied between bounded contexts, and Microsoft's Azure Architecture Center documents it as a cloud design pattern for exactly the integration problem in Section 84.1. Netflix's published account of its API layer, where device-specific adapters run server-side in front of internal services, is Facade at system scale, and is the lineage of the backend-for-frontend pattern in Chapter 28. Envoy, as a sidecar or edge proxy (Chapters 27 and 29), is Proxy deployed as infrastructure.

## 84.10 Advantages

- **Vendor change stays in one class.** A new carrier is a new adapter; existing code does not change.
- **Cross-cutting behaviour composes.** Three decorators cover every combination that 56 subclasses would have needed.
- **Behaviour is chosen per operation,** so retry can apply to reads and not to writes.
- **Expensive work is deferred** until someone actually needs it.
- **One booking sequence for every caller,** so a business rule cannot be forgotten by one of them.
- **Each wrapper is small and testable** with a fake of the same interface.
- **The domain stays in its own vocabulary,** so code review reads like the business, not like seven vendor manuals.

## 84.11 Limitations

- **Indirection has a reading cost.** Following a call through five wrappers is harder than reading one method.
- **Order dependence is invisible at the call site.** A decorator stack built in the wrong order compiles and runs, and behaves differently.
- **Proxies hide cost,** which turns into N+1 queries and lazy loading surprises.
- **Proxy-based frameworks have blind spots,** such as self-invocation and `final` methods that CGLIB cannot override.
- **Adapters can only translate what exists.** If a carrier has no idempotency field, no adapter can make its booking idempotent.
- **A facade can calcify into a god class** if logic accumulates in it instead of in its collaborators.
- **Pattern labels invite over-application,** producing wrappers that wrap nothing of value.

## 84.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Adapter per external system | Foreign model contained in one class | One more class and a mapping to maintain | Vendor conditionals spread through the domain |
| Decorators for cross-cutting concerns | Any combination, chosen at wiring time | Stack order to reason about | Subclass explosion, or concerns tangled into business code |
| Spring AOP instead of hand-written decorators | Annotation, no wiring code | Proxy blind spots; behaviour invisible in the class | Explicit wrappers, more code, fully visible |
| Virtual proxy | Pay only for what is used | Hidden cost when it is used; thread safety needed | Eager loading of everything, always |
| Remote proxy (generated stub) | Remote call looks local | Remote call looks local, so latency and failure are easy to forget | Hand-written HTTP plumbing at every call site |
| Facade over a subsystem | One sequence, one place for its rules | A layer that must stay thin | Each caller orchestrates, and the copies drift |
| Object adapter over class adapter | Composes; works on final and generated classes | One extra reference | Tied to the adaptee's inheritance hierarchy |

The trade at the centre: **every wrapper buys a seam at the price of a hop.** The hop is cheap at runtime and expensive for readers, so a wrapper is worth it exactly when the seam absorbs change that would otherwise touch working code. Seven carriers, three concerns, and three booking callers justify every wrapper in this chapter. One carrier with no cross-cutting needs and one caller would justify none of them.

## 84.13 Common Mistakes

- **Letting vendor types escape the adapter,** usually through exceptions or a "convenience" getter.
- **Throwing on unknown vendor codes,** so a carrier's silent API change becomes your outage.
- **Using inheritance for cross-cutting concerns,** producing `RetryingCachingMeteredClient`.
- **Retrying every method in a decorator,** including non-idempotent writes.
- **Building decorator stacks without thinking about order,** so retries re-check a cache or metrics hide retries.
- **Caching failures or writes** in a caching decorator.
- **Calling a `@Transactional` or `@Cacheable` method from the same class** and expecting the annotation to work.
- **Assuming a lazy proxy is free,** then iterating it in a loop and generating N+1 queries.
- **Comparing entities with `getClass()` in `equals`,** which proxies break.
- **A facade that mirrors every subsystem method,** adding a layer and hiding nothing.
- **A facade that grows business logic,** becoming the god class it was meant to prevent.
- **Using reflective dynamic proxies in feature code** where a ten-line decorator would be clear.
- **Arguing about whether something is a decorator or a proxy** instead of describing what it does.

## 84.14 Interview Questions

1. What do Adapter, Decorator, Proxy, and Facade have in common, and what distinguishes them?
2. Decorator and Proxy have the same structure. How do you tell them apart?
3. Why is Decorator preferable to inheritance for cross-cutting concerns? Quantify it.
4. You are integrating a vendor API whose status codes do not match yours. Where does the translation live, and what must it handle?
5. Why does a `@Transactional` method called from the same class not start a transaction?
6. How does the order of decorators change behaviour? Give a concrete example.
7. Which operations should a retry decorator wrap, and why?
8. What is a virtual proxy, and what problem can it introduce?
9. When does a facade become an anti-pattern?
10. How do these patterns appear at the system level rather than the class level?
11. What is an anti-corruption layer?

## 84.15 Production Best Practices

- **Define the domain interface first,** then write adapters to it. Never shape the interface after one vendor.
- **Keep every vendor type, code, unit, and exception inside its adapter.**
- **Map unknown vendor values to an explicit `UNKNOWN`,** count them, and alert on the count.
- **Unit test every adapter's mapping table,** including the codes that collide between vendors.
- **Use decorators, not subclasses, for cross-cutting behaviour,** and make them `final` classes implementing the interface.
- **Decide retry per operation,** and retry writes only with an idempotency key the far side honours.
- **Wire decorator stacks in one place,** ordered from outside in, with a comment explaining the order.
- **Measure at the caller layer and the attempt layer** so retries are visible.
- **Know which Spring annotations are proxy-based,** and never rely on them through self-invocation.
- **Make lazy proxies thread safe,** and watch query counts for N+1 behaviour.
- **Keep facades as thin sequences;** push logic into the collaborators they coordinate.
- **Route every caller of a multi-step operation through the facade,** including batch jobs.
- **Apply the removal test** to every wrapper: what change does it absorb?

## 84.16 Summary

Structural patterns describe how objects are wrapped and connected, and all four in this chapter share one shape: an object standing between a caller and something else. **They are distinguished by intent, not structure.** An adapter changes the interface so a foreign object fits the one you need. A decorator keeps the interface and adds behaviour, and decorators stack. A proxy keeps the interface and controls whether, when, or where the real work happens. A facade presents one new, simpler interface over a whole subsystem.

Section 84.1's carrier integration service showed what happens without them. **With no adapter,** each carrier's vocabulary leaked into the domain until fourteen conditionals interpreted carrier codes, and one missed branch told nine days of customers that their parcels had failed delivery. The fix is a domain-owned `CarrierGateway` interface and one adapter per carrier that translates types, codes, units, timestamps, and errors at the edge, maps unknown codes to an explicit unknown value rather than throwing, and never lets a vendor type escape. At service scale this is Evans's anti-corruption layer.

**With inheritance instead of decoration,** three cross-cutting concerns across seven carriers implied fifty-six subclasses, and a retry inherited by every method rebooked collections that had already succeeded. Decorators reduce that to ten small classes combined at wiring time, and they let retry be decided per operation, so reads retry freely and writes retry only when an idempotency key makes it safe. **The order of a decorator stack is behaviour:** cache outermost so hits skip everything, and metrics both outside and inside the retry so that retries are visible rather than hidden.

**Proxies are everywhere in Spring and Hibernate,** which is why every Java engineer needs to understand them even without writing one. `@Transactional` and its relatives work by wrapping your bean, so a call from inside the bean bypasses them; lazy associations are virtual proxies that hide a query behind a getter, which is the source of N+1 problems. A hand-written virtual proxy for the label PDF removed nine megabytes per page view without changing a single caller. **And a facade gives the booking sequence one home,** so every caller, including the bulk importer that forgot insurance, gets every rule. The facade must stay a thin coordinator, and its failure recovery belongs in a saga, not a catch block. Every wrapper buys a seam at the price of a hop; it is worth it when the seam absorbs real change.

## 84.17 Quick Revision Notes

- **All four are wrappers. Intent distinguishes them.**
- **Adapter:** wrong interface to right interface. One adaptee. Translates types, vocabulary, units, errors, identity.
- **Decorator:** same interface, added behaviour, **stackable**. Composition over inheritance.
- **Proxy:** same interface, **controls access**: virtual (lazy), remote, protection, caching, smart reference.
- **Facade:** new, simpler interface over a **subsystem**. Coordinates; does not do the work.
- **Decorator vs Proxy:** identical structure. Adds behaviour vs controls the call.
- **Inheritance for N concerns is 2^N subclasses per type.** Decorators are N classes.
- **Decorator order is behaviour.** Cache outermost; meter outside AND inside retry.
- **Retry reads freely; retry writes only with an idempotency key** (Chapter 20).
- **Unknown vendor codes map to UNKNOWN and a counter,** never an exception.
- **Spring annotations are proxies. Self-invocation bypasses them** (Chapter 16).
- **Lazy proxies hide queries:** `LazyInitializationException`, N+1.
- **Facade at system scale = API gateway / BFF** (Chapter 28). **Proxy at system scale = reverse proxy, sidecar** (Chapters 27, 29). **Adapter at system scale = anti-corruption layer.**
- **Removal test:** a wrapper must absorb real change, or it is only a hop.

## 84.18 Mini Quiz

1. A wrapper implements `CarrierGateway`, holds another `CarrierGateway`, and logs every call. Which pattern is it, and why?
2. A carrier sends a status code your adapter has never seen. What should happen?
3. Why did the inheritance-based retry in Section 84.1 cause duplicate bookings, and how does the decorator design prevent it?
4. A team puts the caching decorator inside the retry decorator. What changes?
5. A `@Cacheable` method is called from another method in the same bean and is never cached. Why?
6. A shipment list page issues 51 database queries. What pattern is involved, and what happened?
7. Your booking facade has grown to 900 lines. What went wrong?

**Answers**

1. Decorator. It keeps the same interface, delegates every call to the wrapped object, and adds a behaviour (logging) without changing what the call does or whether it happens. It is not a proxy because it does not control access: it never decides to skip the call, defer it, route it elsewhere, or refuse it. It is not an adapter because the interface is unchanged. The practical value of naming it correctly is that the next reader knows it is safe to stack with other decorators and that removing it changes observability but not behaviour.

2. The adapter maps it to an explicit `UNKNOWN` domain status, increments a counter tagged with the carrier and the raw code, logs it, and returns normally. Throwing would turn a routine, unannounced change on the carrier's side into a failure of every tracking lookup for affected parcels until someone deploys a fix. Mapping silently to a nearby status is worse still, because it shows customers something false, which is exactly the "attempted delivery" incident in Section 84.1. The counter means a dashboard or alert surfaces the new code within minutes, someone adds the mapping and a test, and no customer saw an error in the meantime.

3. Because inheritance gives a subclass everything its parent does, so a retry implemented in a base class applied to every method of every subclass, including `book()`, which is a non-idempotent write. When Meridian timed out after accepting a booking, the retry sent a second booking, and the carrier dispatched a second collection. The decorator design makes the retry decision per method in one visible class: `track()` retries because reads are safe to repeat, and `book()` retries only when the request carries an idempotency key that the carrier honours, so a repeated booking is recognised as the same booking. Where the carrier has no such field, the decorator passes the call straight through and the timeout surfaces to the caller, which is the correct, if less convenient, outcome.

4. Every retry attempt now goes through the cache first. On a miss, the cache calls the adapter; if that fails, the retry decorator outside it calls the cache again, which misses again, so the behaviour is mostly the same but each attempt pays a cache lookup. More importantly, a cache hit no longer skips the retry layer and anything else outside the cache, such as the caller-level metrics, which now count cache hits as calls and distort latency figures downward. And if the caching decorator were ever changed to cache errors, the retry would read back the cached failure and never reach the carrier at all. The outermost position for the cache is the deliberate choice because a hit should cost nothing below it.

5. Because Spring implements `@Cacheable` with a proxy around the bean, and the caching logic lives in the proxy, not in your class. A call from one method of the bean to another is a plain Java call on `this`, which is the target object, so it never passes through the proxy and the annotation is ignored. The same is true of `@Transactional`, `@Async`, and method security. The structural fix is to move the cached method into a different bean so the call crosses a proxy boundary; workarounds like injecting the bean into itself work, but they hide the reason and are easy to break.

6. Virtual proxy, via Hibernate's lazy loading. The page loaded 50 shipments in one query, and each shipment's lazy association, such as its carrier or its label, was a proxy holding only an identifier. The template touched a field on each proxy, which triggered one query per shipment: 1 plus 50 is 51. The proxy did exactly what it is designed to do, deferring the load until it was needed, and the cost it hid was paid 50 times in a loop. The fix is to fetch what the page needs in one query, with a join fetch, an entity graph, or better, a read-model query that returns flat rows as Chapter 57 describes.

7. Logic has migrated into the coordinator. A facade should be a short, readable sequence: validate, quote, book, insure, label, record, each step a call to a collaborator that owns that responsibility. At 900 lines it has almost certainly absorbed address formatting, rate rules, insurance thresholds, error recovery, and special cases per caller, which makes it a god class and recreates the problem it was introduced to solve. The fix is to push each piece of logic back into the collaborator it belongs to, move any compensation for partial failure into an explicit saga, and if different callers truly need different sequences, give them different facades rather than one with flags.

## 84.19 Hands-on Exercise

**Part 1: write two adapters.** Define `CarrierGateway` and `TrackingStatus` as in Section 84.5.1. Write adapters for two fake carriers with deliberately colliding codes (both use `"AD"`, meaning different things), different time formats, and different weight units. Write a table-driven unit test for each mapping.

**Part 2: break it with an unknown code.** Feed each adapter a code it does not know. First make it throw and observe what a tracking endpoint returns. Then map to `UNKNOWN` with a counter, and confirm the endpoint degrades gracefully and the counter increments.

**Part 3: count the subclasses.** Implement retry, caching, and metrics by inheritance for one carrier, covering every combination. Count the classes. Then implement the three as decorators and count again.

**Part 4: get the order wrong.** Build the decorator stack in three different orders. With a fake carrier that fails the first attempt and succeeds the second, record the metrics each order produces and how many carrier calls each makes for ten lookups of the same tracking number.

**Part 5: duplicate a booking.** Make a fake carrier that accepts a booking and then times out. Wrap it in a retry that covers `book()`, and count the bookings created. Add an idempotency key that the fake honours and confirm one booking results.

**Part 6: defeat a Spring proxy.** Create a bean with a `@Transactional` method called from another method of the same bean. Prove with a log of transaction boundaries that no transaction starts. Move the method to another bean and confirm it does.

**Part 7: write a virtual proxy and race it.** Implement `LazyLabelDocument` without `volatile` or locking, call `pdf()` from 50 threads at once, and count how many times the store is hit. Add the double-checked lock and repeat.

**Part 8: extract a facade.** Write three callers that each orchestrate a four-step booking. Introduce a new mandatory step and see how many places you must change. Extract a facade, repeat the change, and compare.

## 84.20 Further Reading

- *Design Patterns: Elements of Reusable Object-Oriented Software*, Gamma, Helm, Johnson, and Vlissides. The original catalogue entries for Adapter, Decorator, Facade, and Proxy, including the discussion of how they differ in intent.
- *Head First Design Patterns*, Freeman and Robson, second edition. The most approachable treatment of Decorator, using Java I/O as the worked example.
- *Domain-Driven Design*, Eric Evans, for the anti-corruption layer, and Microsoft's Azure Architecture Center pattern page on the same topic.
- *Effective Java*, Joshua Bloch, third edition, the item on favouring composition over inheritance, which builds a forwarding wrapper step by step.
- The Spring Framework reference documentation, the section on AOP proxying mechanisms and the self-invocation limitation.
- The Hibernate ORM user guide, chapters on fetching and proxies.
- The Resilience4j documentation on decorators and the order in which they are applied.
- Chapter 3 of this book for seams and the axes of change, Chapter 80 for composition versus inheritance, Chapter 81 for dependency inversion, Chapter 16 for transactional self-invocation, Chapters 20 and 61 for safe retries, Chapter 28 for facades at system scale, Chapters 27 and 29 for proxies as infrastructure, and Chapter 59 for compensating a partly completed booking.

---

**Next chapter: Chapter 85, Repository and Dependency Injection.** How to keep persistence out of business logic and construction out of the objects that do the work: a domain-shaped repository interface in front of PostgreSQL, constructor injection and the Spring container, and the contract tests that make an in-memory fake trustworthy.
