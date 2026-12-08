# Worked transformations

Before and after pairs for the most common failure modes.


### Jargon-heavy

Bad:

> The API gateway facilitates centralized orchestration of downstream microservice communication while abstracting heterogeneous service interfaces.

Better:

> The API gateway gives clients one place to send requests. It forwards each request to the correct service and hides differences between those services.

### Circular definition

Bad:

> Authentication is the process of authenticating a user.

Better:

> Authentication checks who the user is, usually with a password, passkey, code, or security token.

### Empty abstraction

Bad:

> Caching enhances application performance by optimizing resource utilization.

Better:

> Caching saves a result and reuses it later. This avoids repeating the same database query or network request.

### Oversimplified

Bad:

> Encryption makes data impossible to read.

Better:

> Encryption changes readable data into ciphertext that should be unreadable without the correct key. Its safety depends on the algorithm, key handling, and implementation.

### Unmapped analogy

Bad:

> Kubernetes is like an orchestra conductor.

Better:

> Kubernetes manages containers across several machines. It starts replacements when containers fail, spreads workloads across machines, and exposes services to the network. A conductor is a rough analogy because Kubernetes coordinates many parts, but it also monitors and repairs the system automatically.

