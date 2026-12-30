# Per-stack realizations

The mapping is fixed (group `Rn` → one parameterized test; statement `Rn.m` → at least one labeled row); only
the *syntax* changes per stack. Pick the idiom the project already uses — never add a second.

All examples realize the canonical SBCE `checkout` group, whose two statements share the
`place-order` boundary op and deliberately mix a happy and an unhappy row:

```
### R1: Place an order
- R1.1 — When a cart with at least one item is submitted, the BC shall create and confirm an order.
- R1.2 — If the cart is empty, then the BC shall reject the request.
```

In every realization the **`R1.1` / `R1.2` id is the runner-visible trace token** (a case label),
keeping the SBCE spec↔test binding bijective. The `<response>` assertion and the fixture stay
**authored** — emit them as a failing stub, never a fabricated value, so an unwritten check shows red.
Each row carries its own response check: `R1.2` asserts the rejection, not `confirmed == false`.

## Java trace symbols — the generated `Requirement` annotation

Java stacks (`microprofile-server`, `java-cli-app`) materialize the trace tokens as **symbols**: one
generated file per BC, `Requirement.java` in the BC root package (beside `boundary/`, `control/`,
`entity/`) — a `@Documented` annotation with a nested `Rn` enum, one constant per statement, the
EARS sentence as its doc, `toString()` returning the literal spec id:

```java
package orders;

import java.lang.annotation.*;

/// Generated from the capability spec in [orders] — do not edit.
/// Marks the boundary method or test that realizes the given requirement statements.
@Documented
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Requirement {

    /// One constant per statement id in the spec's `## Requirements`.
    enum Rn {
        /// When a cart with at least one item is submitted, the BC shall create and confirm an order.
        R1_1("R1.1", "When a cart with at least one item is submitted, the BC shall create and confirm an order."),
        /// If the cart is empty, then the BC shall reject the request.
        R1_2("R1.2", "If the cart is empty, then the BC shall reject the request.");

        private final String id;
        private final String statement;
        Rn(String id, String statement) { this.id = id; this.statement = statement; }
        public String statement() { return statement; }
        @Override public String toString() { return id; }
    }

    Rn[] value();
}
```

- **The spec stays the single authored source.** The `## Requirements` section of the BC's
  `package-info.java` owns the statements; `/sbce apply` regenerates `Requirement.java` wholesale on
  every pass. Never hand-edit it — regeneration is the drift oracle.
- **Public, own file, per BC.** The BC spans layer subpackages, so the type must be `public`; a
  package-private type (e.g. one declared inside `package-info.java`) is invisible to
  `orders.boundary`. An annotation element must be typed to one concrete enum, so the annotation
  cannot be shared across BCs — each BC generates its own, and deleting the BC deletes its trace
  apparatus with it.
- **Usage.** `Rn` constants in parameterized rows (the per-statement trace); `@Requirement(R1_2)` on
  a plain single-statement test; `@Requirement({R1_1, R1_2})` on the boundary method that realizes
  the group. Never a statement list on a parameterized test method — it duplicates the rows and drifts.
- **Retirement is fail-closed.** A statement removed from the spec drops its constant on
  regeneration, and every row still referencing it becomes a compile error. The reverse direction —
  a new statement with no covering row — is an unused constant and compiles; that check stays with
  `/sbce`'s bijection pass.
- **The EARS sentence is emitted twice, on purpose.** As the `///` doc (IDE hover, javadoc constant
  summary) and as the `statement()` field (runtime access — failure messages print the violated
  requirement verbatim, `Rn.values()` is the requirements table via reflection). Both come from the
  one authored source on every regeneration, so the in-file duplication cannot drift. `toString()`
  stays the bare id — the runner label and grep depend on it; the sentence rides on `statement()` only.
- **Javadoc.** `@Documented` publishes `@Requirement({R1_1, R1_2})` on each boundary method's
  signature, hyperlinked to the enum page, whose constant summary doubles as the requirements table;
  the package spec links it with `[Requirement.Rn]`. Spec → vocabulary → realizing methods, all
  navigable in the generated site.
- **Scope ends at the unit/integration line.** The `-st` module is black box (no code dependency on
  the server) and keeps literal string labels, like the web stacks.

## JUnit 5 — `microprofile-server`

One `@ParameterizedTest` per group; at least one `@MethodSource` row per statement; the row's `Rn` constant
is the case `name` — `toString()` prints the spec id, so the runner shows `R1.1` and find-usages on the
constant lists every covering row. The last column is the row's response check, so happy and unhappy rows
share the act and still assert different things. JUnit reports every row on its own. Keep the id in the
assertion message too: Maven's console output shows `[1]` instead of the display name.

```java
import static orders.Requirement.Rn.*;

@ParameterizedTest(name = "{0}")
@MethodSource("placeOrderCases")
void placeOrder(Requirement.Rn requirement, Cart cart, Response response) {
    response.verify(requirement + " — " + requirement.statement(),
        () -> checkout.placeOrder(cart));   // shared act — the group's boundary op
}

static Stream<Arguments> placeOrderCases() {
    return Stream.of(
        row(R1_1, Cart.of(item("duke-sticker")), CheckoutTest::confirms),   // When item present → confirm
        row(R1_2, Cart.empty(),                  CheckoutTest::rejects)     // If empty → reject
    );
}

// authored per response — a new row starts with CheckoutTest::unwritten:
static void confirms(String statement, Supplier<Order> placeOrder) {
    assertThat(placeOrder.get().isConfirmed()).as(statement).isTrue();
}

static void rejects(String statement, Supplier<Order> placeOrder) {
    assertThatThrownBy(placeOrder::get, statement).isInstanceOf(IllegalArgumentException.class);
}

static void unwritten(String statement, Supplier<Order> placeOrder) {
    fail("assertion not written — " + statement);
}

interface Response {
    void verify(String statement, Supplier<Order> placeOrder);
}

static Arguments row(Requirement.Rn requirement, Cart cart, Response response) {
    return arguments(requirement, cart, response);
}
```

When several rows cover one statement, add a `String sample` column and use `name = "{0} — {1}"`.

A statement removed from the spec removes its constant, and the stale `row(...)` fails to
compile — retirement is enforced by the compiler, not by grep. For a single-statement group, a plain
`@Test` annotated `@Requirement(R1_2)` is fine.

## zunit — `java-cli-app`

zunit tests use no annotations, and a plain `assert` ends the file at the first failure. Requirement-based
tests therefore use [zears](https://github.com/AdamBien/zears): one source file, copied unchanged into the
test tree, that keeps a verdict per statement. Copy it when it is missing; update by overwriting, never edit it:

```bash
curl -sf https://raw.githubusercontent.com/AdamBien/zears/main/test/airhacks/zears/Ears.java -o test/airhacks/zears/Ears.java --create-dirs
```

One method per group, one `shall` per row, each carrying its `Rn` constant. The `@Requirement` annotation
still marks the realizing method in `src`.

```java
import static orders.Requirement.Rn.*;
import airhacks.zears.Ears;
import orders.boundary.Checkout;

void main() {
    Ears.verify(this::placeOrder);
}

/// R1: Place an order
void placeOrder(Ears ears) {
    ears.shall(R1_1, R1_1.statement(), this::confirmsTheOrder);     // When item present → confirm
    ears.shall(R1_2, R1_2.statement(), this::rejectsAnEmptyCart);   // If empty → reject
}

// authored per row:
void confirmsTheOrder() {
    var order = Checkout.placeOrder(Cart.of(item("duke-sticker")));
    assert order.confirmed() : "expected a confirmed order but got " + order;
}

void rejectsAnEmptyCart() {
    Ears.rejects(IllegalArgumentException.class, () -> Checkout.placeOrder(Cart.empty()));
}
```

- **One `verify` per file.** With several groups in a file, call every group method inside the same `verify`:
  `Ears.verify(ears -> { placeOrder(ears); cancelOrder(ears); })`. With one `verify` per group, the first
  failing group hides the rest.
- **Unwritten assertions:** emit `ears.unwritten(R1_2, R1_2.statement())`. It stays red until `shall` replaces it.
- **Rejections:** `Ears.rejects` only where the BC throws. When it answers with a result, assert that result.
- **Messages:** every `assert` names the expected and the actual value. `Ears` adds the id, the statement, and
  the location, so do not repeat them.
- **Boolean results:** a check that returns `false` fails. When the result does not matter, use a block:
  `() -> { Files.deleteIfExists(path); }`.
- **Several rows for one statement:** loop over the samples and append what tells them apart:
  `ears.shall(R2_1 + " — " + sample, R2_1.statement(), () -> …)`.
- **Placement:** test files sit directly in `test/`; in a subfolder the launcher does not find `airhacks.zears`.

## Measured rows — limits on time and load

The rules are in SKILL.md, "Measured rows". The examples cover two more statements of the `checkout` group:

```
- R1.3 — When a cart is submitted, the BC shall confirm the order within 2 seconds.
- R1.4 — While the BC receives 200 carts per second, the BC shall confirm 99 % of the orders within 500 ms.
```

### JUnit 5 — load, in the `-st` module

A system test (`*IT`) in the black-box module, so the label is a literal string. `orders` is the module's
rest client for the resource.

```java
static final Duration MISSED = Duration.ofDays(1);             // counts as a sample above every limit

@Test
@DisplayName("R1.4 — 99 % of the orders within 500 ms at 200 carts per second")
void confirmsOrdersUnderLoad() {
    placeOrders(200, Duration.ofSeconds(10));                  // warm-up, discarded
    var durations = placeOrders(200, Duration.ofSeconds(30));  // 6000 samples
    var withinLimit = durations.stream()
            .filter(duration -> duration.toMillis() <= 500)
            .count();
    assertThat(100.0 * withinLimit / durations.size())
            .as("R1.4 — %% of %d orders confirmed within 500 ms", durations.size())
            .isGreaterThanOrEqualTo(99.0);
}

/// Constant rate: no request waits for an earlier answer.
List<Duration> placeOrders(int perSecond, Duration period) {
    var start = System.nanoTime();
    var answers = new ArrayList<Future<Duration>>();
    try (var requests = Executors.newVirtualThreadPerTaskExecutor()) {
        for (var request = 0L; request < perSecond * period.toSeconds(); request++) {
            var scheduled = start + request * 1_000_000_000L / perSecond;
            answers.add(requests.submit(() -> placeOrder(scheduled)));
        }
    }
    return answers.stream().map(Future::resultNow).toList();
}

/// Measured from the scheduled start, so a request that starts late counts its delay.
Duration placeOrder(long scheduled) throws InterruptedException {
    TimeUnit.NANOSECONDS.sleep(scheduled - System.nanoTime());
    try (var response = orders.placeOrder(CART)) {
        return response.getStatus() == 201
                ? Duration.ofNanos(System.nanoTime() - scheduled)
                : MISSED;
    } catch (RuntimeException failed) {
        return MISSED;
    }
}
```

- **Constant rate.** Senders that wait for the previous answer slow down with the server and hide the overload.
- **A failure is a miss.** A rejected or timed-out request stays in the samples as `MISSED`. Dropping it improves
  the result of a failing server.
- **The client is not the bottleneck.** Give the rest client a read timeout, and a connection pool larger than the
  expected number of concurrent requests. Otherwise the test measures its own queue.

### zunit — a single call, in `LimitsIT.java`

For a CLI application the limit covers the whole call, JVM startup included, because that is what the user
experiences. A load limit belongs to a server and the JUnit example.

```java
import static orders.Requirement.Rn.*;
import airhacks.zears.Ears;

static final Duration TIMEOUT = Duration.ofSeconds(10);

void main() {
    Ears.verify(this::placeOrder);
}

/// R1: Place an order
void placeOrder(Ears ears) {
    ears.shall(R1_3, R1_3.statement(), this::confirmsWithinTwoSeconds);
}

void confirmsWithinTwoSeconds() throws Exception {
    submitCart();                                       // warm-up, discarded
    var slowest = Duration.ZERO;
    for (var sample = 0; sample < 10; sample++) {
        var duration = submitCart();
        slowest = duration.compareTo(slowest) > 0 ? duration : slowest;
    }
    assert slowest.toMillis() <= 2000
            : "expected at most 2000 ms but the slowest of 10 took " + slowest.toMillis() + " ms";
}

Duration submitCart() throws Exception {
    var jar = System.getProperty("java.class.path");    // the application JAR, set by zunit
    var start = System.nanoTime();
    var process = new ProcessBuilder("java", "-jar", jar, "place-order", "duke-sticker")
            .redirectErrorStream(true)
            .redirectOutput(ProcessBuilder.Redirect.DISCARD)
            .start();
    if (!process.waitFor(TIMEOUT)) {
        process.destroyForcibly();
        throw new AssertionError("expected an answer but got none within " + TIMEOUT.toSeconds() + " s");
    }
    var duration = Duration.ofNanos(System.nanoTime() - start);
    assert process.exitValue() == 0 : "expected exit code 0 but got " + process.exitValue();
    return duration;
}
```

- **One file for all measured rows.** zunit runs `*IT.java` after the unit tests, but all `*IT.java` files at the
  same time. Rows in one `Ears.verify` run one after the other, rows in two files distort each other. When the
  project has other `*IT.java` files, report that the measurement shares the machine with them.
- **Own timeout.** zunit waits for a hanging test without limit.
- **Leave it out of quick builds** with `post.build.hook=zunit -skip-it` in `.zb`. A full `zunit` run in the
  reference environment stays the oracle: a skipped limit is not verified.

## Playwright — web stacks

No symbols in plain JS — the literal `Rn.m` string stays the trace token, leading the test title
(visible in reports, grep-visible against the spec). One `test.describe` per group; iterate a cases
array to emit one `test(...)` per statement. The suite around these tests — layout, configuration,
locators, and the green oracle — is `web-system-tests`.

```js
const placeOrderCases = [
  // authored per row — expectResponse asserts what the user sees:
  { req: 'R1.1', cart: [{ id: 'duke-sticker' }],                        // When item present → confirm
    expectResponse: page => expect(page.getByRole('status')).toContainText('confirmed') },
  { req: 'R1.2', cart: [],                                              // If empty → reject
    expectResponse: page => expect(page.getByRole('alert')).toContainText('empty') },
];

test.describe('R1: place an order', () => {
  for (const { req, cart, expectResponse } of placeOrderCases) {
    test(`${req} — place order`, async ({ page }) => {
      await placeOrder(page, cart);   // shared act
      await expectResponse(page);
    });
  }
});
```

For an unwritten assertion use `expectResponse: () => { throw new Error('assertion not written') }`.
`test.fixme` skips the test and `test.fail` expects it to fail, so neither shows red.
