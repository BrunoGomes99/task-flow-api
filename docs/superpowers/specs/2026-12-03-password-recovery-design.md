# TaskFlow — Password Recovery Design

Date: 2026-12-03  
Status: **Draft**, awaiting review. No implementation yet.

TaskFlow Web Phase 7 ([phase-7-password-recovery.md](https://github.com/BrunoGomes99/task-flow-web/blob/main/docs/specs/phase-7-password-recovery.md)) lets a person who forgot the password ask for an e-mail link and set a new password from it. The frontend froze the HTTP contract in its [planned contract](https://github.com/BrunoGomes99/task-flow-web/blob/main/docs/specs/README.md#planned-contract-phases-7-and-8) and in section 7.1 of its `PROJECT_SPEC.md`. This design specifies everything the API owns: the token, its lifetime, the e-mail, the rate limits, and how to read the link during local development.

The profile change (frontend Phase 8) is a separate design: [2026-12-03-profile-design.md](2026-12-03-profile-design.md). The two can be implemented in either order; see "Shared changes" below.

## Goal

`POST /api/users/forgot-password` sends a single-use link to the account's e-mail without revealing whether the account exists. `POST /api/users/reset-password` sets a new password from that link. The e-mail leaves through RabbitMQ and the existing `TaskFlow.Notifications` worker, so the API never holds the Brevo key and answers in the same way for known and unknown e-mails.

## Non-goals

- Changing the password while logged in (no "current password" flow).
- Invalidating JWTs that were issued before the reset. See D9.
- A code typed by the user. The e-mail carries a link only.
- A return URL sent by the client. The API builds the link from configuration.
- Account lockout after failed logins, CAPTCHA, or MFA.
- A custom sender domain or DNS authentication at Brevo.
- Changing the due reminder, except where its Brevo and settings registration is shared (D7).

## Project conventions (must hold)

The implementation keeps the structure the API already has. Nothing in this design introduces a new layer, a new project, or a new style.

- **Clean Architecture.** Domain has no project references. Application references only Domain and declares every external dependency as an interface in `Interfaces/`. Infrastructure implements those interfaces. API and the worker hosts only compose and map HTTP or AMQP to use cases.
- **Use cases.** One folder per use case under `UseCases/<Area>/<UseCaseName>/`, holding `<Name>Command.cs`, `<Name>CommandHandler.cs` and `<Name>CommandValidator.cs`, as in `UseCases/User/RegisterUser/`. Namespaces match folders.
- **Results, not exceptions.** Handlers return `Result` / `Result<T>`. Expected failures use the factory methods and a stable code in `ErrorCodes`. Controllers stay thin and map with `FromResult` / `ToActionResult`.
- **Validation.** FluentValidation in Application, run by `ValidationBehavior`. Field errors return `400 request.validation_failed` with PascalCase keys.
- **Time.** Handlers read the clock from the injected `TimeProvider`, never `DateTime.UtcNow`.
- **Workers.** The AMQP pattern of `DueSoonTopology`, `DueSoonPublisher` and `DueSoonConsumer` is the template: manual ack, prefetch 1, an attempt header, a dead-letter queue, trace propagation through `AmqpTracePropagation`.
- **Naming.** English identifiers, `sealed` classes and records, file name equals type name. Comments only for constraints the code cannot show.
- **Secrets and logs.** No token, password, e-mail address, or e-mail body in logs, metric tags, or span attributes.
- **Tests.** xUnit. Application tests mock every interface. Infrastructure repository tests use the existing `MongoDbContainerFixture`. No test calls Brevo or a real RabbitMQ.

## Contract (fixed by the frontend)

| Method and path | Body | Success | Errors |
|---|---|---|---|
| `POST /api/users/forgot-password` | `{ email }` | `204`, whether or not the account exists | `400 request.validation_failed` (`errors.Email`), `429 request.rate_limited` |
| `POST /api/users/reset-password` | `{ token, password }` | `204` | `400 auth.reset_token_invalid`, `400 request.validation_failed` (`errors.Password`, `errors.Token`), `429 request.rate_limited` |

Both routes are `[AllowAnonymous]`. The link in the e-mail is `{PasswordResetEmail:WebBaseUrl}/redefinir-senha?token={token}`, with the token URL-encoded.

## Decisions

### D1 — Token

- 32 bytes from `RandomNumberGenerator`, encoded as base64url without padding (43 characters). The raw value only exists in the request that creates it, in the RabbitMQ message, and in the e-mail.
- MongoDB stores the **SHA-256 hash** of the token (lowercase hex), never the raw value. A database read does not give a usable link.
- **Lifetime: 30 minutes.** The constant lives on the domain entity.
- **Single use.** A successful reset consumes the token.
- **One active token per user.** A new forgot-password request revokes the user's unused tokens before it stores the new one. A successful reset also revokes any other active token of that user.
- An unknown, revoked, used, or expired token is the same answer: `400 auth.reset_token_invalid`. The API does not tell which case it was.

### D2 — Domain

- New aggregate `Domain/Entities/PasswordResetToken.cs`: `Id`, `UserId`, `TokenHash`, `CreatedAt`, `ExpiresAt`, `UsedAt?`, `RevokedAt?`, `EmailSentAt?`. Constructor validates a non-empty `UserId` and hash and sets `ExpiresAt = CreatedAt + Lifetime`. Methods: `IsUsable(DateTime nowUtc)` (not used, not revoked, `nowUtc < ExpiresAt`), `MarkUsed(nowUtc)`, `MarkEmailSent(nowUtc)`. Instants go through `UtcInstant.Normalize`, like the task due date.
- `User` gains `ChangePasswordHash(string passwordHash)`, with the same hash validation as the constructor. The plain password never reaches Domain.

### D3 — Forgot password use case

`UseCases/User/ForgotPassword/`: `ForgotPasswordCommand(string Email)` → `Result`.

- **Validator:** `Email` not empty, valid address, at most 255 characters (same messages as register).
- **Handler**, in this order:
  1. `IPasswordResetThrottle.TryAcquireAsync(email)`. When it returns false: `Result.TooManyRequests(ErrorCodes.RequestRateLimited, …, resource: "auth")`. This runs **before** the user lookup, so the answer does not depend on whether the account exists.
  2. Load the user by normalized `Email`. Not found: `Result.Success()`. Nothing is stored or published.
  3. `IPasswordResetTokenRepository.RevokeActiveForUserAsync(userId, now)`.
  4. `IPasswordResetTokenGenerator.Generate()` returns the raw token and its hash. Store a new `PasswordResetToken`.
  5. `IPasswordResetPublisher.PublishAsync(new PasswordResetRequestedMessage(tokenId, userId, rawToken))`.
  6. `Result.Success()`.
- A publish failure is not caught. It becomes a `500` through the global handler and is logged there. This can only show that an account exists while the broker is down, which is accepted. The stored token is never sent and expires on its own.
- The controller answers `204` with no body on success (`NoContent()`). Success has no payload, the same as the other commands that return `Result`. The frontend contract uses `204`.

### D4 — Reset password use case

`UseCases/User/ResetPassword/`: `ResetPasswordCommand(string Token, string Password)` → `Result`.

- **Validator:** `Token` not empty and at most 128 characters. `Password` with the register rules and messages (8 to 255 characters).
- **Handler:**
  1. Hash the token with `IPasswordResetTokenGenerator.ComputeHash`.
  2. `IPasswordResetTokenRepository.TryConsumeAsync(hash, now)`. It sets `UsedAt` atomically only when the token is usable and returns it, or returns null. Two concurrent requests with the same token cannot both succeed. Null: `Result.BadRequest(ErrorCodes.AuthResetTokenInvalid, "The reset link is invalid or has expired.", resource: "auth")`.
  3. Load the user by `token.UserId`. Missing: the same `auth.reset_token_invalid`.
  4. Hash the new password with `IPasswordHasher`, call `user.ChangePasswordHash`, then `IUserRepository.UpdateAsync`.
  5. `RevokeActiveForUserAsync(userId, now)` for any other pending link.
  6. `Result.Success()` → `204`.
- The token is consumed before the password is saved. If the save fails, the person asks for a new link. This is preferred over a window where one token could reset twice.

### D5 — Rate limits (`429`)

Two layers, both independent of whether the account exists. Both answer `429` with a `ProblemDetails` that has `extensions.code = request.rate_limited`, `extensions.traceId`, and a `Retry-After` header.

- **Per IP**, ASP.NET Core rate limiter (`Microsoft.AspNetCore.RateLimiting`, in-memory, fixed window), partitioned by `HttpContext.Connection.RemoteIpAddress`:
  - policy `forgot-password`: 5 requests per 10 minutes;
  - policy `reset-password`: 10 requests per 10 minutes.
  
  The API service runs one task, so an in-memory limiter is enough. Limits come from configuration section `RateLimiting` with these defaults.
- **Per e-mail**, `IPasswordResetThrottle` in Application, implemented in Infrastructure with Redis: `SET taskflow:password-reset:cooldown:{sha256(normalized email)} 1 NX EX 60`. The e-mail is hashed so the address is not a readable Redis key. One request per address every 60 seconds (`PasswordReset:EmailCooldownSeconds`). A Redis error allows the request and logs a warning without the address, the same "Redis is optional" rule as the task cache. The IP limit still applies.
- **Client IP behind the ALB.** The API enables `UseForwardedHeaders` for `X-Forwarded-For` and `X-Forwarded-Proto`, with `ForwardLimit = 1` and known networks from `ForwardedHeaders:KnownNetworks` (the VPC CIDR on ECS, empty locally). Without this every request would come from the ALB address and share one partition. Middleware order: `UseForwardedHeaders` first, then the existing pipeline, with `UseRateLimiter` after `UseCors` and before `UseAuthentication`.

### D6 — Message and queue

- Application contract `UseCases/PasswordReset/PasswordResetRequestedMessage.cs`: `TokenId`, `UserId`, `Token` (raw). The raw token must be in the message because the hash cannot rebuild the link. The broker has no public ingress (Compose does not publish `5672`, ECS has no public path). The message body is never logged.
- Queue `taskflow.password-reset`, dead-letter queue `taskflow.password-reset.dlq`, attempt header `x-password-reset-attempt`, at most **5** attempts, prefetch 1, manual ack, persistent messages. Declared by `Messaging/PasswordResetTopology.cs`.
- `Messaging/PasswordResetPublisher.cs` implements `IPasswordResetPublisher` and is the only RabbitMQ code the API loads. It opens its connection lazily and reuses it, and injects `traceparent` like `DueSoonPublisher`.
- `DueSoonAttempts` becomes `Messaging/MessageAttempts.cs` with `Read(headers, headerName)`. DueSoon behavior does not change.

### D7 — Delivery in `TaskFlow.Notifications`

`Messaging/PasswordResetConsumer.cs` (a second `BackgroundService` in the same worker) calls `UseCases/PasswordReset/DeliverPasswordResetEmail/PasswordResetEmailDelivery.cs`:

1. Load the token by `TokenId`. If it is missing, not usable (revoked, used, or expired), or the hash of the message token does not match: ack without sending. A link that cannot work is not mailed.
2. If `EmailSentAt` is set: ack without sending. This is a redelivery of a finished send.
3. Load the user. Missing: ack without sending.
4. Compose `PasswordResetEmail` and call `IEmailSender.SendAsync`. Not accepted: retry.
5. `MarkEmailSentAsync(tokenId, now)`. A failure here is logged and still acks, like the reminder receipt (a redelivery could send a second e-mail; requeueing would send up to five).
6. Ack.

Retry follows the DueSoon consumer: republish with the attempt header incremented; after 5 attempts, nack to the dead-letter queue. An unreadable body or an empty id is nacked without requeue.

Outcome and result types mirror the reminder: `Enums/PasswordResetDeliveryOutcome.cs` (`Acknowledge`, `Retry`) and `PasswordResetDeliveryResult`. Metrics: counter `taskflow.password_reset.delivery` on meter `TaskFlow.PasswordReset`, tag `result` of `sent`, `skipped`, `already_sent`, `requeue`, `dead_letter`, `discarded`. No user or token tag.

### D8 — E-mail

- `IEmailSender` gains `Task<bool> SendAsync(PasswordResetEmail email, CancellationToken)`. `BrevoEmailSender` and the new SMTP sender (D10) implement both overloads.
- `PasswordResetEmail` (Application): `To`, `Subject` ("Redefinição de senha do TaskFlow"), `Name`, `Token`, `ExpiresAtUtc`.
- `Email/PasswordResetEmailRenderer.cs` with the embedded template `Email/Templates/PasswordReset.html`, same placeholder engine and HTML encoding as `ReminderEmailRenderer`, same visual header and logo. Body in Portuguese: greeting with the name, a button "Redefinir senha", the expiry in minutes ("O link vale por 30 minutos."), and "Se você não pediu a troca de senha, ignore este e-mail." A plain-text part carries the same text and the full link.
- Settings `Configuration/PasswordResetEmailSettings.cs`, section `PasswordResetEmail`: `WebBaseUrl` and `LogoUrl`, both absolute http(s) URLs checked at startup like the reminder. They are separate from `ReminderEmail` so neither feature depends on the other's naming. Terraform and Compose pass the same values to both.
- Brevo settings and the `IEmailSender` registration move out of `AddDueSoonNotifications` into one shared `AddTaskFlowEmail(configuration)` that both the reminder and the password reset registrations call once.

### D9 — Existing sessions

A reset does **not** invalidate JWTs already issued. The API has no refresh token and access tokens live `Jwt:AccessTokenLifetimeSeconds` (3600 s). A stolen session can keep working for up to one hour after the reset. The frontend clears the session of the browser that performed the reset. This limitation is recorded in the guidelines' "Known Deviations". A later change can add `User.PasswordChangedAt` and reject tokens whose `iat` is older.

### D10 — Reading the link during local development

The frontend's real E2E test needs the link without a real inbox, and its spec asks this repository to name the mechanism. The decision is **Mailpit** in local Compose:

- `IEmailSender` gets a second implementation, `Email/SmtpEmailSender.cs` (MailKit), selected by `Email:Provider` (`Brevo` or `Smtp`). Production keeps `Brevo`. Section `Smtp`: `Host`, `Port`, `SenderEmail`, `SenderName`.
- Local `docker-compose.yml` adds `mailpit` (pinned tag), SMTP on the Compose network only, web UI and HTTP API on host port `8025`. `EMAIL_PROVIDER` defaults to `Smtp` locally, so a fresh clone sends reminders and reset e-mails to Mailpit without a Brevo key. Setting `EMAIL_PROVIDER=Brevo` plus the Brevo variables in `.env` restores real delivery.
- The frontend E2E reads the latest message for its unique address from Mailpit's API (`GET http://localhost:8025/api/v1/search?query=to:{email}`) and extracts the `token` query parameter from the link.
- This reverses the Phase 3 non-goal "Mailpit or another local capture server" for local Compose only. No API route exposes tokens, in any environment.

### D11 — Persistence

- Collection `PasswordResetTokens`: `Persistence/Documents/PasswordResetTokenDocument.cs`, `Persistence/Mappers/PasswordResetTokenMapper.cs`, `Repositories/PasswordResetTokenRepository.cs`, property on `TaskFlowMongoContext`.
- `IPasswordResetTokenRepository` (Application): `AddAsync`, `GetByIdAsync`, `RevokeActiveForUserAsync(userId, nowUtc)`, `TryConsumeAsync(tokenHash, nowUtc)` (one `FindOneAndUpdate` filtered on hash, `UsedAt` null, `RevokedAt` null, `ExpiresAt > now`), `MarkEmailSentAsync(tokenId, nowUtc)`.
- Indexes in `MongoIndexesInitializer`: unique `TokenHash_1`; `UserId_1`; TTL `ExpiresAt_1` with `expireAfterSeconds` of one day, so old tokens disappear without a job. The code never relies on the TTL for validity; `IsUsable` and the consume filter check `ExpiresAt`.
- `IUserRepository` gains `UpdateAsync(User user)` (replace by id). Shared with the profile design.

### D12 — API surface

- `Contracts/UserContracts.cs`: `ForgotPasswordRequest(string Email)`, `ResetPasswordRequest(string Token, string Password)`.
- `UsersController`: `ForgotPassword` and `ResetPassword`, `[AllowAnonymous]`, `[EnableRateLimiting("forgot-password")]` / `[EnableRateLimiting("reset-password")]`, `ProducesResponseType` for every status in the contract table.
- `Result`: `ApplicationResultKind.TooManyRequests`, `Result.TooManyRequests(...)`, `Result<T>.TooManyRequests(...)`. `ResultActionResultExtensions` maps it to `429` "Too many requests".
- `ErrorCodes`: `AuthResetTokenInvalid = "auth.reset_token_invalid"`, `RequestRateLimited = "request.rate_limited"`.
- `Extensions/RateLimitingExtensions.cs` (`AddTaskFlowRateLimiting`) and `Extensions/ForwardedHeadersExtensions.cs` (`AddTaskFlowForwardedHeaders`), in the style of `CorsExtensions`.
- Registration: `Program.cs` calls `AddPasswordResetPublishing(configuration)` (RabbitMQ settings, publisher, throttle, token generator). `TaskFlow.Notifications/Program.cs` calls `AddPasswordResetNotifications(configuration)`. Both live in `Extensions/PasswordResetServiceCollectionExtensions.cs`.
- Readiness: the API's `GET /health/ready` adds RabbitMQ as **degraded**, not unhealthy. Only forgot-password needs the broker; tasks and login keep working without it. Scheduler and notifications keep RabbitMQ as unhealthy.
- `RequestLoggingMiddleware` already logs the route template, not the body. Nothing new may log the request body of these two routes.

### D13 — Infrastructure (Compose and ECS)

- **Local Compose:** the API gets `RabbitMq__*` and `depends_on: rabbitmq: service_healthy`. Notifications gets `PasswordResetEmail__WebBaseUrl` (default `http://localhost:4200`), `PasswordResetEmail__LogoUrl`, `Email__Provider`, `Smtp__*`. Add `mailpit`. Update `.env.example`.
- **ECS:** the API container gets `RabbitMq__Host=rabbitmq`, `RabbitMq__Port`, `RabbitMq__User`, secret `RabbitMq__Password`, and `ForwardedHeaders__KnownNetworks__0` = VPC CIDR. Security group rule `rabbit_from_api` (5672 from the API group); the RabbitMQ group description changes to "workers and API". The API service gains `depends_on` on the RabbitMQ service. Notifications gets `PasswordResetEmail__WebBaseUrl` (`var.web_base_url`) and `PasswordResetEmail__LogoUrl` (the logo output), and `Email__Provider=Brevo`.
- **Rollout caveat:** `aws_ecs_task_definition.dotnet` ignores `container_definitions`, and CD copies the live revision. New environment variables and secrets therefore do not reach running tasks through `terraform apply` alone. The implementation plan must include the one-time step (for example `terraform apply -replace='module.ecs.aws_ecs_task_definition.dotnet["api"]'` and the same for `notifications`, followed by a CD deploy of the current `github.sha`) and document it in `infra/README.md`.

## Shared changes with the profile design

Whichever design is implemented first adds these; the second one reuses them:

- `IUserRepository.UpdateAsync` and its MongoDB implementation.
- `UserDocumentMapper` updates for new `User` fields.
- New actions in the same `UsersController` and records in the same `Contracts/UserContracts.cs`.

## Breaking changes

- The API process now connects to RabbitMQ (degraded readiness when the broker is down). This reverses Phase 3 decision D3 ("API stays out") for one publisher.
- Local Compose sends e-mail to Mailpit by default instead of Brevo.
- Rollout on ECS needs the task definition step in D13.

## Testing

- **Domain:** `PasswordResetTokenTests` (expiry, used, revoked, `MarkUsed` twice), `UserTests` for `ChangePasswordHash`.
- **Application** (mocks only): forgot-password returns success for an unknown e-mail without storing or publishing; throttled returns `TooManyRequests` before the user lookup; a known e-mail revokes, stores the hash (not the raw token) and publishes the raw token. Reset: unknown, used, revoked and expired all return `auth.reset_token_invalid`; success hashes the new password, saves the user and revokes the rest. Delivery: each step of D7, including retry when the sender refuses. Validators for both commands.
- **Infrastructure:** token repository against the Mongo container (atomic consume, revoke, TTL index exists); token generator (length, base64url alphabet, hash is deterministic and differs from the raw value); renderer (HTML-encoded name, link with encoded token, plain-text link); Redis throttle (second call within the window is refused, Redis failure allows); `MessageAttempts` keeps the DueSoon cases; registration tests for the provider switch.
- **API:** `429` from the IP limiter has the `ProblemDetails` shape and `Retry-After`; forgot-password returns `204` with no body; OpenAPI contains both operations with their request schemas.

## Success criteria

- [ ] `POST /api/users/forgot-password` returns `204` with no body for known and unknown e-mails, `400` on an invalid e-mail, and `429 request.rate_limited` above the IP limit or within 60 s for the same address.
- [ ] Only a SHA-256 hash of the token is stored. A new request revokes the previous link. A token lives 30 minutes and works once.
- [ ] The e-mail is sent by `TaskFlow.Notifications` from queue `taskflow.password-reset`, with retries and the `.dlq` after 5 attempts. A redelivery after a send does not mail again. A revoked or expired token is not mailed.
- [ ] The link is `{WebBaseUrl}/redefinir-senha?token=…`. The e-mail is HTML and plain text, in Portuguese, with the logo.
- [ ] `POST /api/users/reset-password` returns `204` and the new password logs in while the old one does not. Unknown, used, revoked or expired tokens return `400 auth.reset_token_invalid`. Password rules match register.
- [ ] Behind the ALB the IP limit partitions by the client address from `X-Forwarded-For`.
- [ ] No token, password or e-mail address appears in logs, metrics or spans.
- [ ] Local Compose delivers both reset and reminder e-mails to Mailpit, and the link can be read from Mailpit's API.
- [ ] ECS: the API reaches RabbitMQ, the notifications task has the new settings, and the rollout step is documented.
- [ ] `ENGINEERING_GUIDELINES.md` gains a section for this feature and the known deviation from D9. The OpenAPI document contains both operations, so the frontend can refresh its snapshot.
