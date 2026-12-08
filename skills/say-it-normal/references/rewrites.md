# Before and After Rewrites

Worked examples showing how `say-it-normal` keeps technical truth while cutting jargon, fluff, and AI tells.

## 1. Technical explanations

**Before (jargon + padding):**
> The API gateway facilitates centralized orchestration of downstream microservice communication while abstracting heterogeneous service interfaces, ensuring seamless scalability across the distributed landscape.

**After:**
> The API gateway gives clients one address for all requests. It routes each request to the right backend service so clients do not need to track individual service URLs.

**Before (unexplained terms):**
> Idempotency guarantees deterministic state transitions during transient network partitions by deduplicating retried mutations via client-supplied keys.

**After:**
> An idempotent request produces the same result whether it runs once or three times. The client sends a unique `Idempotency-Key` header with the request; if the network drops and the client retries, the server sees the matching key and returns the saved result instead of charging or creating twice.

## 2. Status updates and technical proposals

**Before (preamble + weak buried lead):**
> Great news! We took a deep dive into the checkout latency issue and explored several avenues across the payment pipeline. It is important to note that while database connection pooling plays a crucial role in overall throughput, we uncovered that synchronous webhook verification was blocking the response thread. Moving forward, we can elevate performance by offloading verification.

**After:**
> Checkout `POST /api/orders` p95 latency dropped from 1.8s to 240ms in local load tests after moving webhook verification to a background job (`verify-order-webhook`). Production deployment needs one migration (`0042_webhook_queue`) and assumes verification can lag order creation by up to 5 seconds.

## 3. AI tell cleanup

| Pattern | Rewrite |
| :--- | :--- |
| "It is not just a linter, it is a guardrail for your entire engineering culture." | "The linter blocks spacing and import regressions in CI." |
| "**Performance:** Performance improved by 40% across all endpoints, underscoring the value of caching." | "Response times fell 40% after adding Redis caching on `/api/feed`." |
| "In order to utilize this feature, simply navigate to Settings > Billing > Invoices." | "To turn this on, open [Invoice settings](/settings/billing)." |
| "The module serves as the canonical source of truth, boasting rich diagnostics." | "The module owns the canonical state and exposes diagnostic counters." |

## 4. Product UI copy

| Surface | Avoid | Use |
| :--- | :--- | :--- |
| Primary action | `OK!`, `Let's go!`, `Supercharge workflow` | `Save changes`, `Create project` |
| Link | `Click here`, two `Learn more` links | `Read export limits`, `Compare plans` |
| Toggle | `Don't send weekly digests` | `Send weekly digests` |
| Validation error | `Invalid input! Oops, something went wrong.` | `Enter a start date before the end date.` |
| Empty / confirmation | `Are you sure you want to archive?` (on reversible item) | Archive immediately and show `Project archived. Undo` |
