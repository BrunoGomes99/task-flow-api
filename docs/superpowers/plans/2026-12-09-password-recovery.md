# Password Recovery Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add `POST /api/users/forgot-password` and `POST /api/users/reset-password`, send the reset link through the existing notifications worker, and let local Compose read that link from Mailpit.

**Architecture:** The API stores only the SHA-256 hash of a 30-minute single-use token and publishes `PasswordResetRequested` to RabbitMQ. `TaskFlow.Notifications` sends the e-mail through the shared `IEmailSender`. The API answers the same way whether or not the account exists. An IP limit and a Redis cooldown both return `429` before the answer can reveal an account.

**Tech Stack:** .NET 10, MediatR, FluentValidation, MongoDB, Redis, RabbitMQ, Brevo, MailKit, Mailpit, Terraform, xUnit.

Implements [../specs/2026-12-03-password-recovery-design.md](../specs/2026-12-03-password-recovery-design.md).

## Global Constraints

- Keep the current Clean Architecture. Domain has no project references. New external dependencies are interfaces in `TaskFlow.Application/Interfaces` and implementations in Infrastructure.
- One folder per use case: `UseCases/<Area>/<UseCaseName>/` with `Command`, `CommandHandler`, and `CommandValidator`. Namespaces match folders.
- Handlers return `Result` / `Result<T>`. Expected failures use `ErrorCodes`. Controllers stay thin and map with `FromResult`.
- FluentValidation runs in `ValidationBehavior`. Field errors stay `400 request.validation_failed` with PascalCase keys.
- Handlers read time from the injected `TimeProvider`. Instants go through `UtcInstant.Normalize`.
- Copy the DueSoon AMQP pattern: manual ack, prefetch 1, an attempt header, a dead-letter queue, `AmqpTracePropagation`.
- English identifiers, `sealed` types, file name equals type name.
- Do not log a token, a password, an e-mail address, or an e-mail body. Do not put them on metric tags or span attributes.
- Application tests mock every interface. Repository tests use `MongoDbContainerFixture`. No test calls Brevo or a real RabbitMQ.
- Do not invalidate existing JWTs (spec D9).
- `POST /api/users/forgot-password` and `POST /api/users/reset-password` are `[AllowAnonymous]`. Success is `204` with no body.
- The link is `{PasswordResetEmail:WebBaseUrl}/redefinir-senha?token={url-encoded token}`.
- Token: 32 random bytes, base64url without padding. MongoDB stores lowercase hex SHA-256. Lifetime is 30 minutes. One active token per user.
- Unknown, revoked, used, and expired tokens are all `400 auth.reset_token_invalid`.
- Queues: `taskflow.password-reset` and `taskflow.password-reset.dlq`. Header `x-password-reset-attempt`. Max 5 attempts.
- IP limits: `forgot-password` 5 per 10 minutes, `reset-password` 10 per 10 minutes. E-mail cooldown: 60 seconds. Both `429` bodies use `request.rate_limited` and `Retry-After`.
- `IUserRepository.UpdateAsync` is shared with the profile plan. If it already exists, do not add a second method.

---

### Task 1: Reset token and password change in the domain

**Files:**
- Create: `src/TaskFlow.Domain/Entities/PasswordResetToken.cs`
- Modify: `src/TaskFlow.Domain/Entities/User.cs`
- Test: `tests/TaskFlow.Domain.Tests/Entities/PasswordResetTokenTests.cs`
- Test: `tests/TaskFlow.Domain.Tests/Entities/UserTests.cs`

**Interfaces:**
- Produces: `PasswordResetToken.Lifetime = TimeSpan.FromMinutes(30)`
- Produces: `PasswordResetToken(Guid userId, string tokenHash, DateTime createdAtUtc)`
- Produces: `bool IsUsable(DateTime nowUtc)`, `void MarkUsed(DateTime nowUtc)`, `void MarkEmailSent(DateTime nowUtc)`
- Produces: `User.ChangePasswordHash(string passwordHash)`

- [ ] **Step 1: Write failing domain tests**

`PasswordResetToken` sets `ExpiresAt` to `UtcInstant.Normalize(createdAt) + 30 minutes`. `IsUsable` is true before expiry and false when `nowUtc == ExpiresAt`, after `MarkUsed`, and after a rehydrated `RevokedAt`. `MarkUsed` and `MarkEmailSent` throw `InvalidOperationException` on the second call. An empty `userId` or a blank hash throws. `User.ChangePasswordHash` replaces `PasswordHash` and rejects a hash shorter than 8 or longer than 255 characters, using the same exceptions as the constructor.

- [ ] **Step 2: Run** `dotnet test tests/TaskFlow.Domain.Tests/TaskFlow.Domain.Tests.csproj --filter "PasswordResetTokenTests|UserTests"` and confirm the new tests fail to compile.

- [ ] **Step 3: Implement**

`PasswordResetToken` is an `AggregateRoot`. The constructor normalizes `createdAtUtc` and sets `ExpiresAt`. `IsUsable` is `UsedAt is null && RevokedAt is null && nowUtc < ExpiresAt`. `RevokedAt` has a private setter so the mapper can rehydrate a revoked token; there is no public revoke method. The repository sets `RevokedAt` in MongoDB.

Extract the existing password-hash checks in `User` into a private method and call it from the constructor and from `ChangePasswordHash`. The plain password never enters Domain.

- [ ] **Step 4: Re-run the filter and confirm pass.**

- [ ] **Step 5: Commit**

```bash
git add src/TaskFlow.Domain/Entities/PasswordResetToken.cs src/TaskFlow.Domain/Entities/User.cs tests/TaskFlow.Domain.Tests/Entities/PasswordResetTokenTests.cs tests/TaskFlow.Domain.Tests/Entities/UserTests.cs
git commit -m "feat: add the password reset token to the domain"
```

---

### Task 2: Too many requests on Result

**Files:**
- Modify: `src/TaskFlow.Application/Common/Results/ApplicationResultKind.cs`
- Modify: `src/TaskFlow.Application/Common/Results/Result.cs`
- Modify: `src/TaskFlow.Application/Common/Results/ResultT.cs`
- Modify: `src/TaskFlow.Application/Common/Results/ErrorCodes.cs`
- Modify: `src/TaskFlow.Api/Http/ResultActionResultExtensions.cs`
- Test: `tests/TaskFlow.Api.Tests/Http/ResultMappingTests.cs`

**Interfaces:**
- Produces: `ApplicationResultKind.TooManyRequests`
- Produces: `Result.TooManyRequests(string code, string message, string resource, string? id = null)`
- Produces: `Result<T>.TooManyRequests(string code, string message, string resource, string? id = null)`
- Produces: `ErrorCodes.AuthResetTokenInvalid = "auth.reset_token_invalid"`
- Produces: `ErrorCodes.RequestRateLimited = "request.rate_limited"`

- [ ] **Step 1: Write a failing test** that maps `Result.TooManyRequests(ErrorCodes.RequestRateLimited, "Wait before requesting another link.", "auth")` through `ToActionResult` on a `DefaultHttpContext`. Assert status `429`, `extensions.code` equal to `request.rate_limited`, `extensions.resource` equal to `auth`, and a `traceId`. Task 11 adds `Retry-After` and updates this test to expect that header.

- [ ] **Step 2: Run** `dotnet test tests/TaskFlow.Api.Tests/TaskFlow.Api.Tests.csproj --filter ResultMappingTests` and confirm it fails.

- [ ] **Step 3: Add the enum value, both factory methods, both error codes, and a `429` "Too many requests" arm in `MapFailure`.** Mirror the existing `BadRequest` arm.

- [ ] **Step 4: Re-run the filter and confirm pass.**

- [ ] **Step 5: Commit**

```bash
git add src/TaskFlow.Application/Common/Results src/TaskFlow.Api/Http/ResultActionResultExtensions.cs tests/TaskFlow.Api.Tests/Http/ResultMappingTests.cs
git commit -m "feat: map too many requests to HTTP 429"
```

---

### Task 3: Persist a changed password

**Files:**
- Modify: `src/TaskFlow.Application/Interfaces/IUserRepository.cs`
- Modify: `src/TaskFlow.Infrastructure/Repositories/UserRepository.cs`
- Test: `tests/TaskFlow.Infrastructure.Tests/Repositories/UserRepositoryTests.cs`

**Interfaces:**
- Produces: `Task UpdateAsync(User user, CancellationToken cancellationToken = default)`

- [ ] **Step 1: If `UpdateAsync` already exists, skip to Step 4 and only add the password assertion if it is missing.**

- [ ] **Step 2: Write a failing repository test.** Insert a user, call `ChangePasswordHash` with a different valid hash, `UpdateAsync`, and `GetByIdAsync`. The loaded hash is the new one. `Name`, `Email`, and `CreatedAt` are unchanged.

- [ ] **Step 3: Run** `dotnet test tests/TaskFlow.Infrastructure.Tests/TaskFlow.Infrastructure.Tests.csproj --filter UserRepositoryTests` and confirm the new test fails.

- [ ] **Step 4: Implement `UpdateAsync` as `ReplaceOneAsync` filtered by `Id`.** `ToDocument` must keep writing every field the entity already has, including `AvatarKey` if the profile plan already added it. `IsAcknowledged` false throws `InvalidOperationException`.

- [ ] **Step 5: Re-run the filter and confirm pass.**

- [ ] **Step 6: Commit**

```bash
git add src/TaskFlow.Application/Interfaces/IUserRepository.cs src/TaskFlow.Infrastructure/Repositories/UserRepository.cs tests/TaskFlow.Infrastructure.Tests/Repositories/UserRepositoryTests.cs
git commit -m "feat: persist user updates"
```

---

### Task 4: Password reset token repository

**Files:**
- Create: `src/TaskFlow.Application/Interfaces/IPasswordResetTokenRepository.cs`
- Create: `src/TaskFlow.Infrastructure/Persistence/Documents/PasswordResetTokenDocument.cs`
- Create: `src/TaskFlow.Infrastructure/Persistence/Mappers/PasswordResetTokenMapper.cs`
- Create: `src/TaskFlow.Infrastructure/Repositories/PasswordResetTokenRepository.cs`
- Modify: `src/TaskFlow.Infrastructure/Configuration/MongoDbSettings.cs`
- Modify: `src/TaskFlow.Infrastructure/Persistence/TaskFlowMongoContext.cs`
- Modify: `src/TaskFlow.Infrastructure/Persistence/MongoIndexesInitializer.cs`
- Modify: `src/TaskFlow.Infrastructure/Extensions/ServiceCollectionExtensions.cs`
- Test: `tests/TaskFlow.Infrastructure.Tests/Repositories/PasswordResetTokenRepositoryTests.cs`
- Test: `tests/TaskFlow.Infrastructure.Tests/Persistence/MongoIndexesInitializerTests.cs`

**Interfaces:**
- Produces: `AddAsync(PasswordResetToken, CancellationToken)`
- Produces: `GetByIdAsync(Guid, CancellationToken) -> Task<PasswordResetToken?>`
- Produces: `RevokeActiveForUserAsync(Guid userId, DateTime nowUtc, CancellationToken)`
- Produces: `TryConsumeAsync(string tokenHash, DateTime nowUtc, CancellationToken) -> Task<PasswordResetToken?>`
- Produces: `MarkEmailSentAsync(Guid tokenId, DateTime nowUtc, CancellationToken)`

- [ ] **Step 1: Write failing repository tests** against `MongoDbContainerFixture`.

`TryConsumeAsync` returns the token and a second call returns null. A revoked, used, or expired token returns null. Two concurrent `TryConsumeAsync` calls for the same hash return one token and one null. `RevokeActiveForUserAsync` sets `RevokedAt` only on unused, unrevoked, unexpired tokens of that user. `MarkEmailSentAsync` sets `EmailSentAt`. The index list contains unique `TokenHash_1`, `UserId_1`, and `ExpiresAt_1` with `ExpireAfter` of one day.

- [ ] **Step 2: Run** `dotnet test tests/TaskFlow.Infrastructure.Tests/TaskFlow.Infrastructure.Tests.csproj --filter "PasswordResetTokenRepositoryTests|MongoIndexesInitializerTests"` and confirm the new tests fail.

- [ ] **Step 3: Implement the document, the mapper, the context property, and the repository.**

`TryConsumeAsync` is one `FindOneAndUpdate` with this filter, returning the document after the update:

```csharp
var filter = Builders<PasswordResetTokenDocument>.Filter.Eq(x => x.TokenHash, tokenHash)
    & Builders<PasswordResetTokenDocument>.Filter.Eq(x => x.UsedAt, null)
    & Builders<PasswordResetTokenDocument>.Filter.Eq(x => x.RevokedAt, null)
    & Builders<PasswordResetTokenDocument>.Filter.Gt(x => x.ExpiresAt, UtcInstant.Normalize(nowUtc));
var update = Builders<PasswordResetTokenDocument>.Update.Set(x => x.UsedAt, UtcInstant.Normalize(nowUtc));
```

`RevokeActiveForUserAsync` uses `UpdateMany` with the same usable filter plus `UserId`. Collection name setting: `PasswordResetTokensCollectionName`, default `PasswordResetTokens`. Register `IPasswordResetTokenRepository` as scoped next to `IUserRepository`.

The TTL index does not decide validity. `IsUsable` and this filter do.

- [ ] **Step 4: Re-run the filter and confirm pass.**

- [ ] **Step 5: Commit**

```bash
git add src/TaskFlow.Application/Interfaces/IPasswordResetTokenRepository.cs src/TaskFlow.Infrastructure/Persistence src/TaskFlow.Infrastructure/Repositories/PasswordResetTokenRepository.cs src/TaskFlow.Infrastructure/Configuration/MongoDbSettings.cs src/TaskFlow.Infrastructure/Extensions/ServiceCollectionExtensions.cs tests/TaskFlow.Infrastructure.Tests
git commit -m "feat: store password reset tokens"
```

---

### Task 5: Token generator

**Files:**
- Create: `src/TaskFlow.Application/Interfaces/IPasswordResetTokenGenerator.cs`
- Create: `src/TaskFlow.Infrastructure/Security/PasswordResetTokenGenerator.cs`
- Modify: `src/TaskFlow.Infrastructure/Extensions/ServiceCollectionExtensions.cs`
- Test: `tests/TaskFlow.Infrastructure.Tests/Security/PasswordResetTokenGeneratorTests.cs`

**Interfaces:**
- Produces: `sealed record PasswordResetTokenMaterial(string RawToken, string TokenHash)`
- Produces: `PasswordResetTokenMaterial Generate()`
- Produces: `string ComputeHash(string rawToken)`

- [ ] **Step 1: Write failing tests.** `Generate` returns a 43-character raw token matching `^[A-Za-z0-9_-]{43}$`. `ComputeHash(raw)` equals `TokenHash`, is 64 lowercase hex characters, and is not equal to the raw token. The same raw token always hashes to the same value. A different raw token hashes differently.

- [ ] **Step 2: Run** `dotnet test tests/TaskFlow.Infrastructure.Tests/TaskFlow.Infrastructure.Tests.csproj --filter PasswordResetTokenGeneratorTests` and confirm failure.

- [ ] **Step 3: Implement.** 32 bytes from `RandomNumberGenerator`, `Base64Url` without padding. Hash with `SHA256`, lowercase hex. Register the class as a singleton `IPasswordResetTokenGenerator` in `AddInfrastructure`.

- [ ] **Step 4: Re-run the filter and confirm pass.**

- [ ] **Step 5: Commit**

```bash
git add src/TaskFlow.Application/Interfaces/IPasswordResetTokenGenerator.cs src/TaskFlow.Infrastructure/Security/PasswordResetTokenGenerator.cs src/TaskFlow.Infrastructure/Extensions/ServiceCollectionExtensions.cs tests/TaskFlow.Infrastructure.Tests/Security/PasswordResetTokenGeneratorTests.cs
git commit -m "feat: generate hashed password reset tokens"
```

---

### Task 6: E-mail cooldown

**Files:**
- Create: `src/TaskFlow.Application/Interfaces/IPasswordResetThrottle.cs`
- Create: `src/TaskFlow.Infrastructure/Security/RedisPasswordResetThrottle.cs`
- Create: `src/TaskFlow.Infrastructure/Configuration/PasswordResetSettings.cs`
- Test: `tests/TaskFlow.Infrastructure.Tests/Security/RedisPasswordResetThrottleTests.cs`

**Interfaces:**
- Produces: `Task<bool> TryAcquireAsync(string email, CancellationToken cancellationToken = default)`
- Produces: section `PasswordReset`, property `EmailCooldownSeconds`, default `60`

- [ ] **Step 1: Write failing tests** with the same Redis test double the cache tests use, or `NSubstitute`/`Fake` around `IConnectionMultiplexer` if no shared fake exists. Look at `tests/TaskFlow.Infrastructure.Tests/Caching/RedisTaskCacheTests.cs` and follow that double.

A first call returns true. A second call for the same address, and for a different casing of that address, returns false before the TTL. A different address returns true. A Redis exception returns true. The warning log does not contain the e-mail address. The key written is `taskflow:password-reset:cooldown:` plus the lowercase hex SHA-256 of the normalized e-mail, not the address.

- [ ] **Step 2: Run** `dotnet test tests/TaskFlow.Infrastructure.Tests/TaskFlow.Infrastructure.Tests.csproj --filter RedisPasswordResetThrottleTests` and confirm failure.

- [ ] **Step 3: Implement.** Normalize with `Email.Create(email).Value` before hashing. One command:

```csharp
db.StringSetAsync(key, "1", TimeSpan.FromSeconds(cooldownSeconds), When.NotExists);
```

`true` from Redis means acquired. Catch `RedisException` and return `true` after `LogWarning` with no address. Do not register the throttle yet; Task 12 registers it with the publisher.

- [ ] **Step 4: Re-run the filter and confirm pass.**

- [ ] **Step 5: Commit**

```bash
git add src/TaskFlow.Application/Interfaces/IPasswordResetThrottle.cs src/TaskFlow.Infrastructure/Security/RedisPasswordResetThrottle.cs src/TaskFlow.Infrastructure/Configuration/PasswordResetSettings.cs tests/TaskFlow.Infrastructure.Tests/Security/RedisPasswordResetThrottleTests.cs
git commit -m "feat: cool down password reset requests per email"
```

---

### Task 7: Forgot and reset use cases

**Files:**
- Create: `src/TaskFlow.Application/UseCases/PasswordReset/PasswordResetRequestedMessage.cs`
- Create: `src/TaskFlow.Application/Interfaces/IPasswordResetPublisher.cs`
- Create: `src/TaskFlow.Application/UseCases/User/ForgotPassword/ForgotPasswordCommand.cs`
- Create: `src/TaskFlow.Application/UseCases/User/ForgotPassword/ForgotPasswordCommandHandler.cs`
- Create: `src/TaskFlow.Application/UseCases/User/ForgotPassword/ForgotPasswordCommandValidator.cs`
- Create: `src/TaskFlow.Application/UseCases/User/ResetPassword/ResetPasswordCommand.cs`
- Create: `src/TaskFlow.Application/UseCases/User/ResetPassword/ResetPasswordCommandHandler.cs`
- Create: `src/TaskFlow.Application/UseCases/User/ResetPassword/ResetPasswordCommandValidator.cs`
- Test: `tests/TaskFlow.Application.Tests/UseCases/ForgotPasswordTests.cs`
- Test: `tests/TaskFlow.Application.Tests/UseCases/ResetPasswordTests.cs`

**Interfaces:**
- Consumes: `IPasswordResetThrottle`, `IPasswordResetTokenRepository`, `IPasswordResetTokenGenerator`, `IUserRepository`, `IPasswordHasher`, `TimeProvider`
- Produces: `ForgotPasswordCommand(string Email) : IRequest<Result>`
- Produces: `ResetPasswordCommand(string Token, string Password) : IRequest<Result>`
- Produces: `sealed record PasswordResetRequestedMessage(Guid TokenId, Guid UserId, string Token)`
- Produces: `Task PublishAsync(PasswordResetRequestedMessage message, CancellationToken cancellationToken = default)`

- [ ] **Step 1: Write failing handler tests** with mocks. Use `tests/TaskFlow.Application.Tests/Support/FixedTimeProvider.cs`.

Forgot password:

- An unknown e-mail returns success. The repository is not asked to add or revoke, and the publisher is not called. The throttle is called first: a throttle `false` returns `TooManyRequests` with `request.rate_limited` and the user repository is not called.
- A known e-mail revokes active tokens, stores a token whose hash equals `ComputeHash` and whose hash is not the raw token, and publishes `PasswordResetRequestedMessage` with that raw token and the stored token id.
- A publisher exception propagates. The test does not catch it.

Reset password:

- Unknown, used, revoked, and expired are the same path: `TryConsumeAsync` returns null, the result is `BadRequest` with `auth.reset_token_invalid`, and `UpdateAsync` is not called.
- `TryConsumeAsync` returns a token whose user is missing: the same `auth.reset_token_invalid`.
- Success hashes the new password with `IPasswordHasher`, calls `ChangePasswordHash`, `UpdateAsync`, then `RevokeActiveForUserAsync`. The consumed token is not usable afterwards.

Validator tests, using FluentValidation's `TestValidate`: forgot e-mail empty, invalid, and longer than 255; reset token empty and longer than 128; password empty, shorter than 8, and longer than 255. Messages match `RegisterUserCommandValidator`.

- [ ] **Step 2: Run** `dotnet test tests/TaskFlow.Application.Tests/TaskFlow.Application.Tests.csproj --filter "ForgotPasswordTests|ResetPasswordTests"` and confirm failure.

- [ ] **Step 3: Implement the handlers in the spec order.**

Forgot: throttle, then `Email.Create`, then `GetByEmailAsync`. Not found returns `Result.Success()`. Otherwise revoke, `Generate()`, `new PasswordResetToken(user.Id, material.TokenHash, clock.GetUtcNow().UtcDateTime)`, `AddAsync`, `PublishAsync`, `Result.Success()`.

Reset: `ComputeHash`, `TryConsumeAsync`. Null or a missing user returns `Result.BadRequest(ErrorCodes.AuthResetTokenInvalid, "The reset link is invalid or has expired.", resource: "auth")`. Then hash, `ChangePasswordHash`, `UpdateAsync`, revoke, `Result.Success()`.

The message record lives in `UseCases/PasswordReset/` because the publisher and the delivery handler both use it. The publisher interface has no RabbitMQ types.

- [ ] **Step 4: Re-run the filter and confirm pass.**

- [ ] **Step 5: Commit**

```bash
git add src/TaskFlow.Application tests/TaskFlow.Application.Tests/UseCases/ForgotPasswordTests.cs tests/TaskFlow.Application.Tests/UseCases/ResetPasswordTests.cs
git commit -m "feat: add forgot and reset password use cases"
```

---

### Task 8: Reset e-mail and the shared sender

**Files:**
- Create: `src/TaskFlow.Application/UseCases/PasswordReset/PasswordResetEmail.cs`
- Modify: `src/TaskFlow.Application/Interfaces/IEmailSender.cs`
- Create: `src/TaskFlow.Infrastructure/Email/Templates/PasswordReset.html`
- Create: `src/TaskFlow.Infrastructure/Email/PasswordResetEmailRenderer.cs`
- Create: `src/TaskFlow.Infrastructure/Configuration/PasswordResetEmailSettings.cs`
- Create: `src/TaskFlow.Infrastructure/Configuration/EmailSettings.cs`
- Create: `src/TaskFlow.Infrastructure/Configuration/SmtpSettings.cs`
- Create: `src/TaskFlow.Infrastructure/Email/SmtpEmailSender.cs`
- Modify: `src/TaskFlow.Infrastructure/Email/BrevoEmailSender.cs`
- Modify: `src/TaskFlow.Infrastructure/Extensions/DueReminderServiceCollectionExtensions.cs`
- Modify: `src/TaskFlow.Infrastructure/TaskFlow.Infrastructure.csproj`
- Test: `tests/TaskFlow.Infrastructure.Tests/Email/PasswordResetEmailRendererTests.cs`
- Test: `tests/TaskFlow.Infrastructure.Tests/Mail/BrevoEmailSenderTests.cs`
- Test: `tests/TaskFlow.Infrastructure.Tests/Configuration/ReminderEmailConfigurationTests.cs`

**Interfaces:**
- Produces: `sealed record PasswordResetEmail(string To, string Subject, string Name, string Token, DateTime ExpiresAtUtc)`
- Produces: `PasswordResetEmail.Compose(string to, string name, string rawToken, DateTime expiresAtUtc, string webBaseUrl)` is not on the record. The delivery handler builds the record. Subject is `Redefinição de senha do TaskFlow`.
- Produces: `IEmailSender.SendAsync(PasswordResetEmail email, CancellationToken cancellationToken = default)`
- Produces: `Email:Provider` of `Brevo` or `Smtp`. `Smtp:Host`, `Smtp:Port`, `Smtp:SenderEmail`, `Smtp:SenderName`.

- [ ] **Step 1: Write failing renderer tests.** The HTML encodes `<b>` in the name, contains `{{` nowhere, contains the URL-encoded token in `href`, and contains `O link vale por 30 minutos.` and `Se você não pediu a troca de senha, ignore este e-mail.` The plain-text part contains the same sentences and the full link. A token with `+` or `/` cannot occur because the token is base64url; still encode with `Uri.EscapeDataString`.

- [ ] **Step 2: Extend `BrevoEmailSenderTests`.** `SendAsync(PasswordResetEmail)` posts `htmlContent` and `textContent` and returns true only for a success status. Add a failing registration test: `Email:Provider=Smtp` with SMTP settings resolves `IEmailSender` as `SmtpEmailSender` and does not require `Brevo:ApiKey`. `Email:Provider=Brevo` still fails startup without the Brevo key.

- [ ] **Step 3: Run those filters and confirm failure.**

- [ ] **Step 4: Implement.**

Add the second `SendAsync` to `IEmailSender`. `BrevoEmailSender` gains `PasswordResetEmailRenderer` and posts the same Brevo JSON shape it uses for reminders.

Move the placeholder engine out of `ReminderEmailRenderer` only if both renderers would copy it. A private shared static class `EmailTemplate` in `Email/` is the right split: `Load(resourceName)` and `Apply(template, values)`. Both renderers call it. Do not change the reminder output.

`PasswordReset.html` copies the reminder header (`#5211A5`, `{{logoUrl}}`) and uses placeholders `name`, `resetUrl`, `logoUrl`. The button label is `Redefinir senha`. Embed the file the same way as `DueReminder.html`.

`AddTaskFlowEmail(configuration)` owns Brevo settings, SMTP settings, both renderers, and the sender registration. `AddDueSoonNotifications` calls it once and stops registering Brevo itself. `AddPasswordResetNotifications` does not call it again. Notifications `Program.cs` keeps calling `AddDueSoonNotifications` before `AddPasswordResetNotifications`, so one sender serves both features. Provider `Smtp` registers `SmtpEmailSender` (MailKit, no authentication). Provider `Brevo` keeps the current HttpClient registration. An unknown provider throws `InvalidOperationException`. Add the package with `dotnet add src/TaskFlow.Infrastructure/TaskFlow.Infrastructure.csproj package MailKit`.

`PasswordResetEmailSettings` (`WebBaseUrl`, `LogoUrl`) is validated with the same absolute http(s) check as `ReminderEmailSettings`, but only when password-reset notifications are registered (Task 12). This task only adds the settings type and the renderer.

- [ ] **Step 5: Re-run the renderer, Brevo, and registration tests. Reminder renderer tests still pass.**

- [ ] **Step 6: Commit**

```bash
git add src/TaskFlow.Application/Interfaces/IEmailSender.cs src/TaskFlow.Application/UseCases/PasswordReset/PasswordResetEmail.cs src/TaskFlow.Infrastructure tests/TaskFlow.Infrastructure.Tests
git commit -m "feat: render the password reset email"
```

---

### Task 9: Publish the reset message

**Files:**
- Create: `src/TaskFlow.Infrastructure/Messaging/PasswordResetTopology.cs`
- Create: `src/TaskFlow.Infrastructure/Messaging/PasswordResetPublisher.cs`
- Modify: `src/TaskFlow.Infrastructure/Messaging/DueSoonAttempts.cs` (replace with `MessageAttempts.cs`)
- Modify: `src/TaskFlow.Infrastructure/Messaging/DueSoonConsumer.cs`
- Test: `tests/TaskFlow.Infrastructure.Tests/Messaging/DueSoonAttemptsTests.cs`

**Interfaces:**
- Consumes: `IPasswordResetPublisher`, `PasswordResetRequestedMessage`
- Produces: `PasswordResetTopology.Queue = "taskflow.password-reset"`
- Produces: `PasswordResetTopology.DeadLetterQueue = "taskflow.password-reset.dlq"`
- Produces: `PasswordResetTopology.AttemptHeader = "x-password-reset-attempt"`
- Produces: `PasswordResetTopology.MaxAttempts = 5`, `Prefetch = 1`
- Produces: `MessageAttempts.Read(IDictionary<string, object?>? headers, string headerName) -> int`

- [ ] **Step 1: Rename the attempt tests to `MessageAttemptsTests`.** They pass the DueSoon header name and keep the current assertions. Add one assertion that a different header name reads that header.

- [ ] **Step 2: Run** `dotnet test tests/TaskFlow.Infrastructure.Tests/TaskFlow.Infrastructure.Tests.csproj --filter MessageAttemptsTests` and confirm failure.

- [ ] **Step 3: Replace `DueSoonAttempts` with `MessageAttempts`.** Update `DueSoonConsumer` to pass `DueSoonTopology.AttemptHeader`. Behavior of DueSoon does not change.

`PasswordResetPublisher` copies `DueSoonPublisher`: lazy connection, one channel, persistent message, `traceparent` through `AmqpTracePropagation`, activity name `PasswordReset publish`. Declare `PasswordResetTopology` before the first publish. On failure, log `Failed to publish password reset {TokenId}` and rethrow. Do not log `message.Token`.

- [ ] **Step 4: Re-run `MessageAttemptsTests` and the DueSoon unit tests. Both pass.**

- [ ] **Step 5: Commit**

```bash
git add src/TaskFlow.Infrastructure/Messaging tests/TaskFlow.Infrastructure.Tests/Messaging
git commit -m "feat: publish password reset requests"
```

---

### Task 10: Deliver the reset e-mail

**Files:**
- Create: `src/TaskFlow.Application/Enums/PasswordResetDeliveryOutcome.cs`
- Create: `src/TaskFlow.Application/UseCases/PasswordReset/DeliverPasswordResetEmail/PasswordResetDeliveryResult.cs`
- Create: `src/TaskFlow.Application/UseCases/PasswordReset/DeliverPasswordResetEmail/PasswordResetDeliveryReasons.cs`
- Create: `src/TaskFlow.Application/UseCases/PasswordReset/DeliverPasswordResetEmail/PasswordResetEmailDelivery.cs`
- Create: `src/TaskFlow.Application/Observability/PasswordResetMetrics.cs`
- Create: `src/TaskFlow.Infrastructure/Messaging/PasswordResetConsumer.cs`
- Test: `tests/TaskFlow.Application.Tests/PasswordReset/PasswordResetEmailDeliveryTests.cs`

**Interfaces:**
- Consumes: `IPasswordResetTokenRepository`, `IUserRepository`, `IPasswordResetTokenGenerator`, `IEmailSender`, `PasswordResetEmailSettings`, `TimeProvider`
- Produces: `PasswordResetDeliveryOutcome.Acknowledge` and `Retry`
- Produces: `PasswordResetDeliveryResult(PasswordResetDeliveryOutcome Outcome, string Reason)`
- Produces: reasons `sent`, `skipped`, `already_sent`
- Produces: `PasswordResetEmailDelivery.DeliverAsync(PasswordResetRequestedMessage message, CancellationToken cancellationToken)`

- [ ] **Step 1: Write failing delivery tests.**

Ack without sending, reason `skipped`: missing token, token not usable, hash of `message.Token` different from the stored hash, missing user. Ack without sending, reason `already_sent`, when `EmailSentAt` is set. Sender returns false: outcome `Retry`, and `MarkEmailSentAsync` is not called. Sender returns true: `MarkEmailSentAsync` is called and the outcome is `Acknowledge` / `sent`. `MarkEmailSentAsync` throwing after a true send is logged and still returns `Acknowledge` / `sent`. No test asserts an e-mail address in a log.

- [ ] **Step 2: Run** `dotnet test tests/TaskFlow.Application.Tests/TaskFlow.Application.Tests.csproj --filter PasswordResetEmailDeliveryTests` and confirm failure.

- [ ] **Step 3: Implement `PasswordResetEmailDelivery` in the spec D7 order.** Build `PasswordResetEmail` with subject `Redefinição de senha do TaskFlow`. The renderer owns the URL.

`PasswordResetMetrics` copies `ReminderMetrics`: meter `TaskFlow.PasswordReset`, counter `taskflow.password_reset.delivery`, tag `result`. Allowed tag values are `sent`, `skipped`, `already_sent`, `requeue`, `dead_letter`, `discarded`. No other tags.

`PasswordResetConsumer` copies `DueSoonConsumer` onto `PasswordResetTopology`. Unreadable body or empty `TokenId` / `UserId`: metric `discarded`, nack without requeue. `Acknowledge` acks and records the delivery reason. Otherwise republish with `x-password-reset-attempt` incremented. At `MaxAttempts`, metric `dead_letter` and nack without requeue. A republish records `requeue`. Do not log the message body.

- [ ] **Step 4: Re-run the delivery tests and confirm pass.**

- [ ] **Step 5: Commit**

```bash
git add src/TaskFlow.Application src/TaskFlow.Infrastructure/Messaging/PasswordResetConsumer.cs tests/TaskFlow.Application.Tests/PasswordReset/PasswordResetEmailDeliveryTests.cs
git commit -m "feat: send the password reset email from the notifications worker"
```

---

### Task 11: HTTP endpoints, IP limit, and forwarded headers

**Files:**
- Modify: `src/TaskFlow.Api/Contracts/UserContracts.cs`
- Modify: `src/TaskFlow.Api/Controllers/UsersController.cs`
- Create: `src/TaskFlow.Api/Configuration/RateLimitingSettings.cs`
- Create: `src/TaskFlow.Api/Extensions/RateLimitingExtensions.cs`
- Create: `src/TaskFlow.Api/Configuration/ForwardedHeadersSettings.cs`
- Create: `src/TaskFlow.Api/Extensions/ForwardedHeadersExtensions.cs`
- Modify: `src/TaskFlow.Api/Program.cs`
- Modify: `src/TaskFlow.Api/appsettings.json`
- Modify: `src/TaskFlow.Api/appsettings.Development.json`
- Test: `tests/TaskFlow.Api.Tests/RateLimiting/RateLimiterTests.cs`
- Test: `tests/TaskFlow.Api.Tests/Http/ForwardedHeadersTests.cs`

**Interfaces:**
- Consumes: `ForgotPasswordCommand`, `ResetPasswordCommand`, `Result.TooManyRequests`
- Produces: `ForgotPasswordRequest(string Email)`, `ResetPasswordRequest(string Token, string Password)`
- Produces: policies `forgot-password` and `reset-password`

- [ ] **Step 1: Write failing tests.**

The `forgot-password` policy permits 5 requests per 10 minutes for one IP and rejects the 6th. The `reset-password` policy permits 10. Rejection writes status `429`, `Content-Type` problem JSON, `extensions.code` `request.rate_limited`, `extensions.traceId`, and `Retry-After`. Build the services with `AddTaskFlowRateLimiting` and invoke the limiter the way `CorsPolicyTests` builds a policy, using `DefaultHttpContext`.

`AddTaskFlowForwardedHeaders` with `ForwardedHeaders:KnownNetworks:0` = `10.0.0.0/16` and `ForwardLimit` 1: a connection from `10.0.1.5` and header `X-Forwarded-For: 203.0.113.9, 198.51.100.4` leaves `RemoteIpAddress` equal to `198.51.100.4`. A connection from `203.0.113.8`, which is not in the known network, leaves that address and ignores the header. An empty known-network list trusts no proxy.

Reflection on `UsersController`: `ForgotPassword` and `ResetPassword` have `AllowAnonymous`, `EnableRateLimiting` with those policy names, and `ProducesResponseType` for `204`, `400`, and `429`.

- [ ] **Step 2: Run** `dotnet test tests/TaskFlow.Api.Tests/TaskFlow.Api.Tests.csproj --filter "RateLimiterTests|ForwardedHeadersTests"` and confirm failure.

- [ ] **Step 3: Implement.**

`RateLimitingSettings`, section `RateLimiting`: `ForgotPasswordPermitLimit` 5, `ForgotPasswordWindowSeconds` 600, `ResetPasswordPermitLimit` 10, `ResetPasswordWindowSeconds` 600. Partition by `RemoteIpAddress?.ToString() ?? "unknown"`. `OnRejected` writes the `ProblemDetails` used by `ResultActionResultExtensions` and sets `Retry-After` from the rejection metadata, in whole seconds, minimum 1.

`ForwardedHeadersSettings`, section `ForwardedHeaders`, property `KnownNetworks` (`string[]`). Clear `KnownNetworks` and `KnownProxies` before adding the configured CIDRs. `ForwardedHeaders` are `XForwardedFor | XForwardedProto`. `ForwardLimit = 1`.

`Program.cs` order: `UseForwardedHeaders` first, then the current pipeline, and `UseRateLimiter` after `UseCors` and before `UseAuthentication`.

Controller actions call `mediator.Send` and `FromResult`. `FromResult` already turns `Result.Success()` into `204`. For `TooManyRequests`, `ToActionResult` sets `Retry-After` to `PasswordReset:EmailCooldownSeconds` (default 60), read from `httpContext.RequestServices.GetRequiredService<IConfiguration>()`. Update `ResultMappingTests` so the 429 assertion expects that header. Do not log the request body.

`appsettings.json` holds the default limits and `ForwardedHeaders:KnownNetworks: []`. Development keeps the empty list.

- [ ] **Step 4: Re-run the filter and confirm pass.**

- [ ] **Step 5: Commit**

```bash
git add src/TaskFlow.Api tests/TaskFlow.Api.Tests
git commit -m "feat: expose password recovery endpoints"
```

---

### Task 12: Wire publishing, delivery, and degraded RabbitMQ

**Files:**
- Create: `src/TaskFlow.Infrastructure/Extensions/PasswordResetServiceCollectionExtensions.cs`
- Modify: `src/TaskFlow.Api/Program.cs`
- Modify: `src/TaskFlow.Notifications/Program.cs`
- Modify: `src/TaskFlow.Infrastructure/Extensions/HealthCheckServiceCollectionExtensions.cs`
- Test: `tests/TaskFlow.Infrastructure.Tests/Configuration/PasswordResetRegistrationTests.cs`
- Test: `tests/TaskFlow.Infrastructure.Tests/Health/HealthCheckRegistrationTests.cs`

**Interfaces:**
- Consumes: every password-reset interface from the earlier tasks
- Produces: `AddPasswordResetPublishing(IConfiguration)`
- Produces: `AddPasswordResetNotifications(IConfiguration)`

- [ ] **Step 1: Write failing registration tests.**

`AddPasswordResetPublishing` registers `IPasswordResetPublisher`, `IPasswordResetThrottle`, and `TimeProvider`. `AddPasswordResetNotifications` registers `PasswordResetEmailDelivery` and `PasswordResetConsumer` as a hosted service. Missing `PasswordResetEmail:WebBaseUrl` throws. The API health registration includes RabbitMQ with failure status `Degraded`. Scheduler and notifications still register RabbitMQ as unhealthy. Extend `HealthCheckRegistrationTests`; do not weaken the existing assertions.

- [ ] **Step 2: Run those filters and confirm failure.**

- [ ] **Step 3: Implement the two extension methods.**

`AddPasswordResetPublishing` requires RabbitMQ the same way `RequireRabbitMq` does, registers `TimeProvider.System` when it is not already registered, and registers the publisher and the Redis throttle. It does not register Brevo.

`AddPasswordResetNotifications` does not call `AddTaskFlowEmail`. It requires `PasswordResetEmail:WebBaseUrl` and `PasswordResetEmail:LogoUrl`, registers the delivery class as scoped, the metrics as a singleton, and `AddHostedService<PasswordResetConsumer>()`. Notifications `Program.cs` calls `AddDueSoonNotifications` first, which is the one call to `AddTaskFlowEmail`.

`AddTaskFlowHealthChecks(Api)` adds `RabbitMqHealthCheck` with `failureStatus: HealthStatus.Degraded`. That check stays unhealthy for scheduler and notifications. Call `AddPasswordResetPublishing` before `AddTaskFlowHealthChecks` in the API `Program.cs`, because the check needs `RabbitMqSettings`.

- [ ] **Step 4: Re-run the filters and confirm pass.** `dotnet test` for the solution stays green.

- [ ] **Step 5: Commit**

```bash
git add src/TaskFlow.Infrastructure/Extensions src/TaskFlow.Api/Program.cs src/TaskFlow.Notifications/Program.cs tests/TaskFlow.Infrastructure.Tests
git commit -m "feat: register password reset publishing and delivery"
```

---

### Task 13: Local Compose and Mailpit

**Files:**
- Modify: `docker-compose.yml`
- Modify: `.env.example`

- [ ] **Step 1: Add `mailpit`.** Image `axllent/mailpit:v1.21.8`. SMTP stays on the Compose network at port `1025`. Publish only `8025:8025`. No extra environment.

- [ ] **Step 2: Point the API at RabbitMQ.** Add `RabbitMq__Host=rabbitmq`, `RabbitMq__Port=5672`, `RabbitMq__User`, and `RabbitMq__Password` from the existing variables. `depends_on` gains `rabbitmq: service_healthy`. Do not publish `5672`.

- [ ] **Step 3: Point notifications at Mailpit by default.** `Email__Provider: ${EMAIL_PROVIDER:-Smtp}`, `Smtp__Host=mailpit`, `Smtp__Port=1025`, `Smtp__SenderEmail: ${SMTP_SENDER_EMAIL:-no-reply@taskflow.local}`, `Smtp__SenderName: ${BREVO_SENDER_NAME:-TaskFlow}`. Add `PasswordResetEmail__WebBaseUrl` default `http://localhost:4200` and `PasswordResetEmail__LogoUrl` from `REMINDER_EMAIL_LOGO_URL`. `depends_on` gains `mailpit` started. `EMAIL_PROVIDER=Brevo` plus the existing Brevo variables restores real delivery.

- [ ] **Step 4: Document the variables in `.env.example`.** State that the frontend E2E reads `GET http://localhost:8025/api/v1/search?query=to:{email}` and takes the `token` query parameter from the link. No API route returns a token.

- [ ] **Step 5: Commit**

```bash
git add docker-compose.yml .env.example
git commit -m "feat: capture local email in Mailpit"
```

---

### Task 14: ECS, the rollout note, and the guidelines

**Files:**
- Modify: `infra/modules/security/main.tf`
- Modify: `infra/modules/ecs/variables.tf`
- Modify: `infra/modules/ecs/tasks.tf`
- Modify: `infra/modules/ecs/services.tf`
- Modify: `infra/main.tf`
- Modify: `infra/README.md`
- Modify: `docs/ENGINEERING_GUIDELINES.md`

- [ ] **Step 1: Allow the API to reach RabbitMQ.** Add `rabbit_from_api` for TCP `5672` from the API security group. Change the RabbitMQ group description to `RabbitMQ tasks. Ingress is the workers and the API.`

- [ ] **Step 2: Pass `vpc_cidr` into the ECS module** as `ForwardedHeaders__KnownNetworks__0` on the API container only. API environment also gains `RabbitMq__Host=rabbitmq`, `RabbitMq__Port=5672`, `RabbitMq__User`, and secret `RabbitMq__Password` from `var.secret_arns["rabbitmq"]`. `aws_ecs_service.api` `depends_on` includes `aws_ecs_service.rabbitmq`.

- [ ] **Step 3: Notifications environment** gains `PasswordResetEmail__WebBaseUrl` from `var.web_base_url`, `PasswordResetEmail__LogoUrl` from `var.reminder_email_logo_url`, and `Email__Provider=Brevo`.

- [ ] **Step 4: Document the rollout in `infra/README.md`.** `lifecycle.ignore_changes` on `container_definitions` means a later `terraform apply` does not push these variables into a task that already exists. A destroyed stack has no problem: the first apply creates the full definition. A stack that is still in the state needs one replace, then a CD deploy of the current `github.sha`:

```bash
terraform apply -replace='module.ecs.aws_ecs_task_definition.dotnet["api"]' -replace='module.ecs.aws_ecs_task_definition.dotnet["notifications"]'
```

If the profile plan ships in the same window, replace the API task definition once for both features.

- [ ] **Step 5: Add a Password Recovery section to `docs/ENGINEERING_GUIDELINES.md` before Checklist Summary.** Record the two routes, the 30-minute single-use hash, the queue, Mailpit, and this known deviation: a reset does not invalidate JWTs, which live for `Jwt:AccessTokenLifetimeSeconds` (3600). Add a row to the summary table.

- [ ] **Step 6: Run** `dotnet test TaskFlow.slnx` and `terraform validate` from `infra/`. Both succeed.

- [ ] **Step 7: Commit**

```bash
git add infra docs/ENGINEERING_GUIDELINES.md
git commit -m "feat: connect the API to RabbitMQ for password reset"
```

---

## Spec coverage

- D1 token: Tasks 1 and 5
- D2 domain: Task 1
- D3 forgot password: Task 7, HTTP `204` in Task 11
- D4 reset password: Task 7
- D5 rate limits and forwarded headers: Tasks 6 and 11
- D6 queue and publisher: Task 9
- D7 delivery: Task 10
- D8 e-mail: Task 8
- D9 sessions: Task 14 guidelines only, no invalidation code
- D10 Mailpit: Tasks 8 and 13
- D11 persistence: Tasks 3 and 4
- D12 API and degraded readiness: Tasks 11 and 12
- D13 Compose and ECS: Tasks 13 and 14
