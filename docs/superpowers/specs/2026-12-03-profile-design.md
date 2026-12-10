# TaskFlow — Profile Update Design

Date: 2026-12-03  
Status: **Draft**, awaiting review. No implementation yet.

TaskFlow Web Phase 8 ([phase-8-profile.md](https://github.com/BrunoGomes99/task-flow-web/blob/main/docs/specs/phase-8-profile.md)) adds a screen where a logged-in person changes the name and the profile photo. The frontend froze the HTTP contract in its [planned contract](https://github.com/BrunoGomes99/task-flow-web/blob/main/docs/specs/README.md#planned-contract-phases-7-and-8) and in section 7.1 of its `PROJECT_SPEC.md`. This design specifies the API side: the use case, the photo storage, the public URL, and the infrastructure.

Password recovery (frontend Phase 7) is a separate design: [2026-12-03-password-recovery-design.md](2026-12-03-password-recovery-design.md).

## Goal

`PATCH /api/users/me` changes the name and, in the same request, replaces or removes the photo. `GET /api/users/me` and the `PATCH` response carry `avatarUrl`, a public URL that loads in an `<img>` without `Authorization` and changes whenever the photo changes. Photos live in S3 in AWS and in MinIO in local Compose, behind one Application interface.

## Non-goals

- Changing the e-mail or the password on this route.
- Cropping, resizing or re-encoding the image. The frontend crop produces a 512×512 JPEG (frontend ADR 0010). The API also accepts a PNG. It checks the file but does not decode it.
- Image moderation or malware scanning.
- Private photos or signed URLs. The photo is public to anyone who has the URL.
- A CDN, CloudFront, or a custom domain for photos.
- Cleaning up orphan objects left by a failed best-effort delete (D5).
- Showing photos in e-mails.

## Project conventions (must hold)

The implementation keeps the structure the API already has. Nothing in this design introduces a new layer, a new project, or a new style.

- **Clean Architecture.** Domain has no project references. Application references only Domain and declares every external dependency as an interface in `Interfaces/`. Infrastructure implements those interfaces; the AWS SDK appears only there. API maps HTTP to the use case and has no business rule.
- **Use cases.** One folder per use case under `UseCases/<Area>/<UseCaseName>/`, holding `<Name>Command.cs`, `<Name>CommandHandler.cs` and `<Name>CommandValidator.cs`, as in `UseCases/User/RegisterUser/`. Namespaces match folders.
- **Results, not exceptions.** Handlers return `Result<T>`. Expected failures use the factory methods and a stable code in `ErrorCodes`. Controllers use `FromResult`.
- **Validation.** FluentValidation in Application, run by `ValidationBehavior`. Field errors return `400 request.validation_failed` with PascalCase keys.
- **No ASP.NET types in Application.** `IFormFile` stops at the controller. The command carries plain bytes.
- **UserId from the JWT only.** The route is `me`; the id comes from `User.GetUserId()`.
- **Naming.** English identifiers, `sealed` classes and records, file name equals type name. Comments only for constraints the code cannot show.
- **Tests.** xUnit. Application tests mock every interface. Infrastructure tests use the existing `MongoDbContainerFixture`; storage tests do not call AWS.

## Contract (fixed by the frontend)

| Method and path | Body | Success | Errors |
|---|---|---|---|
| `GET /api/users/me` | — | `200 UserDto`, now with `avatarUrl: string \| null` | `401`, `404 user.not_found` |
| `PATCH /api/users/me` | `multipart/form-data`: `name` (required), optional file `avatar` (JPEG or PNG), optional `removeAvatar=true` | `200 UserDto` (the updated profile) | `400 request.validation_failed` (`errors.Name`, `errors.Avatar`, `errors.RemoveAvatar`), `401`, `404 user.not_found`, `413` |

`UserDto` becomes `{ id, name, email, createdAt, avatarUrl }`. `avatarUrl` is always present; `null` means no photo.

## Decisions

### D1 — Domain

`User` gains:

- `AvatarKey` (`string?`): the storage key of the current photo, not a URL. The URL is derived (D4), so a change of bucket or host does not rewrite users.
- `Rename(string name)`: the same trim and validation as the constructor (required, at most 255 characters after trim).
- `SetAvatar(string avatarKey)`: not empty, at most 255 characters.
- `RemoveAvatar()`: sets `AvatarKey` to null.

The constructor stays as it is; a new user has no photo.

### D2 — Update use case

`UseCases/User/UpdateUserProfile/`:

- `UpdateUserProfileCommand(Guid UserId, string Name, AvatarUpload? Avatar, bool RemoveAvatar)` → `Result<UserDto>`.
- `AvatarUpload(byte[] Content, string ContentType)` in the same folder.
- **Validator:**
  - `UserId` not empty.
  - `Name`: register rules and messages ("Name is required.", at most 255 characters).
  - `Avatar` and `RemoveAvatar` together: error on `RemoveAvatar`, "Send either an avatar or removeAvatar, not both."
  - When `Avatar` is present: `ContentType` is `image/jpeg` or `image/png`; length between 1 byte and **1 MiB** (`1_048_576`); the content matches that type. A JPEG starts with `FF D8 FF`. A PNG starts with `89 50 4E 47 0D 0A 1A 0A`. A declared type that does not match the signature is rejected. Errors on `Avatar`: "The avatar must be a JPEG or PNG image." and "The avatar must not exceed 1 MB."
  - 1 MiB is generous for a 512×512 JPEG at quality 0.9 and for a PNG of the same size, and keeps the whole file in memory safely. The pixel size is not checked, because that needs an image library and the frontend already crops.
- **Handler**, in this order:
  1. Load the user by `UserId`. Missing: `Result<UserDto>.NotFound(ErrorCodes.UserNotFound, …, resource: "user")`.
  2. `user.Rename(name)`.
  3. Keep `previousKey = user.AvatarKey`.
  4. With `Avatar`: `newKey = await IAvatarStorage.SaveAsync(userId, content, contentType)`, then `user.SetAvatar(newKey)`. With `RemoveAvatar`: `user.RemoveAvatar()`. With neither: the photo does not change.
  5. `IUserRepository.UpdateAsync(user)`. If it throws and a new object was uploaded, delete `newKey` best-effort, then rethrow (global handler, `500`).
  6. If `previousKey` is not null and differs from the current `AvatarKey`, delete `previousKey` best-effort.
  7. Return `UserDto.FromDomain(user, avatarUrl)`.
- **Best-effort delete:** a storage failure is logged at Warning with the key (keys contain the user id and a random name, not personal data) and does not fail the request. The orphan stays in the bucket.
- `removeAvatar=true` for a user who has no photo is a success with no storage call.
- The upload happens before the database write, so the database never points to a key that does not exist.

### D3 — Storage interface

`Interfaces/IAvatarStorage.cs`:

- `Task<string> SaveAsync(Guid userId, byte[] content, string contentType, CancellationToken)` stores a new object and returns its key. The key is `avatars/{userId:N}/{Guid.NewGuid():N}.jpg` for `image/jpeg` and `.png` for `image/png`. A new key per upload is what makes the URL change when the photo changes; the browser never shows a cached previous photo.
- `Task DeleteAsync(string key, CancellationToken)`. Deleting a missing key is not an error.
- `string GetPublicUrl(string key)`: `{AvatarStorage:PublicBaseUrl}/{key}`.

### D4 — `avatarUrl` in the profile

- `DTOs/UserDto.cs` gains `string? AvatarUrl`. `FromDomain(User user, string? avatarUrl)`; callers pass `user.AvatarKey is null ? null : storage.GetPublicUrl(user.AvatarKey)`.
- `GetUserProfileQueryHandler` injects `IAvatarStorage` only for `GetPublicUrl`. It does not call S3.
- **OpenAPI:** `avatarUrl` must be listed in `required` and be `nullable: true` in the `UserDto` schema, so the frontend's generated type is `avatarUrl: string | null` (its step 8.8 depends on that). Use a targeted mechanism on `UserDto` (an attribute or a schema filter). Do **not** turn on a global "non-nullable as required" option, which would change every other schema in the frontend snapshot. A test locks the shape, like the enum test from the prerequisites design.

### D5 — S3 implementation

- `Storage/S3AvatarStorage.cs` in Infrastructure, package `AWSSDK.S3`.
- `PutObject` with `ContentType` equal to the uploaded type (`image/jpeg` or `image/png`) and `CacheControl = public, max-age=31536000, immutable` (keys never change content).
- Settings `Configuration/AvatarStorageSettings.cs`, section `AvatarStorage`: `BucketName`, `PublicBaseUrl` (absolute http(s), no trailing slash after trim), optional `ServiceUrl` and `ForcePathStyle` for MinIO. Missing or invalid values stop startup with a clear message, like the reminder settings.
- Credentials come from the default AWS chain: the ECS task role in AWS, `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` in local Compose. No key in appsettings or in git.
- Registration: `Extensions/AvatarStorageServiceCollectionExtensions.cs` with `AddAvatarStorage(configuration)`, called only by the API `Program.cs`. The scheduler and notifications workers do not load S3.
- Readiness does not check storage (Brevo is not checked either). A storage outage only fails photo uploads.

### D6 — Persistence

- `UserDocument` gains `AvatarKey` (`string?`). Existing documents without the field map to null. `UserDocumentMapper` sets it in both directions.
- `IUserRepository.UpdateAsync(User user)` replaces the document by id. Shared with the password recovery design.
- No new index.

### D7 — API surface

- `Contracts/UserContracts.cs`: `UpdateProfileRequest` bound with `[FromForm]`: `Name` (`string`), `Avatar` (`IFormFile?`), `RemoveAvatar` (`bool`, default false). Form field names are `name`, `avatar`, `removeAvatar`.
- `UsersController.UpdateProfile`: `[HttpPatch("me")]`, `[Authorize]`, `[Consumes("multipart/form-data")]`, `[RequestSizeLimit(2 MiB)]` and `[RequestFormLimits(MultipartBodyLengthLimit = 2 MiB)]`. It copies the file to a `byte[]` (bounded by the limit), builds the command with the id from the JWT, and returns `FromResult`. No checks in the controller.
- The 2 MiB request limit sits above the 1 MiB file rule so an oversized file normally reaches the validator and gets a field error. A body above 2 MiB is rejected by the server with `413`; `GlobalExceptionHandler` must turn that into a `ProblemDetails` with status `413` and code `request.too_large` (new `ErrorCodes.RequestTooLarge`), not a `500`.
- `ProducesResponseType`: `200 UserDto`, `400`, `401`, `404`, `413`.
- CORS needs no change: `PATCH` and `Content-Type` are already allowed, and the browser sets the multipart boundary.

### D8 — Infrastructure

**AWS (Terraform):**

- In module `s3`, a second bucket `{name_prefix}-user-assets-{account_id}`, with the same public access block, ownership controls and SSE as the e-mail bucket, and a bucket policy that allows public `s3:GetObject` only on `avatars/*`. `force_destroy = true`, consistent with the destroyable study environment.
- Module outputs: `avatars_bucket_name`, `avatars_bucket_arn`, `avatars_public_base_url` (`https://{bucket}.s3.{region}.amazonaws.com`).
- Module `ecs`: a new task role `aws_iam_role.api_task` with `s3:PutObject` and `s3:DeleteObject` on `{bucket_arn}/avatars/*` only. `task_role_arn` is set on the API task definition only. Today the .NET task definitions have no task role.
- API container environment: `AvatarStorage__BucketName`, `AvatarStorage__PublicBaseUrl`.
- **Rollout caveat:** `aws_ecs_task_definition.dotnet` ignores `container_definitions`, and CD copies the live revision. New environment variables do not reach the running API through `terraform apply` alone. The implementation plan must include the one-time step (for example `terraform apply -replace='module.ecs.aws_ecs_task_definition.dotnet["api"]'`, then a CD deploy of the current `github.sha`) and document it in `infra/README.md`. If password recovery ships in the same window, do both replacements once.

**Local Compose:**

- `minio` (pinned tag), with the S3 API on host port `9000` (the browser loads photos from it) and the console on `9001`. Credentials from `.env` with local defaults.
- `minio-init` (pinned `minio/mc` tag), a one-shot container that creates bucket `taskflow-avatars` and allows anonymous download on the `avatars/` prefix only.
- API environment: `AvatarStorage__BucketName=taskflow-avatars`, `AvatarStorage__ServiceUrl=http://minio:9000`, `AvatarStorage__ForcePathStyle=true`, `AvatarStorage__PublicBaseUrl=http://localhost:9000/taskflow-avatars`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`. The API `depends_on` `minio-init` completing successfully.
- `.env.example` documents the new variables.

## Shared changes with the password recovery design

Whichever design is implemented first adds these; the second one reuses them:

- `IUserRepository.UpdateAsync` and its MongoDB implementation.
- `UserDocumentMapper` updates for new `User` fields.
- New actions in the same `UsersController` and records in the same `Contracts/UserContracts.cs`.

## Breaking changes

- `UserDto` gains the required, nullable `avatarUrl`. Additive for JSON clients; the frontend regenerates its types in step 8.8.
- The API task gains an IAM task role and S3 settings. Startup fails if `AvatarStorage` is missing, so the rollout step in D8 must run before the first deploy of this code.

## Testing

- **Domain:** `UserTests` for `Rename` (trim, empty, too long), `SetAvatar`, `RemoveAvatar`.
- **Application** (mocks only): name only does not touch storage; a new JPEG and a new PNG each save, update the user, delete the previous key, and return the new URL; removal deletes the previous key and returns `avatarUrl` null; a failed update deletes the new key and rethrows; a failed old-key delete still succeeds; user not found returns `404`. Validator: both parts, wrong content type, empty file, over 1 MiB, a JPEG signature on a PNG and a PNG signature on a JPEG, name rules. `GetUserProfile` returns `avatarUrl` null and a URL.
- **Infrastructure:** user repository round-trip of `AvatarKey` and `UpdateAsync` against the Mongo container, including a document without the field; `S3AvatarStorage` key format, content type, cache header and public URL with a mocked `IAmazonS3`; settings validation.
- **API:** OpenAPI marks `avatarUrl` as required and nullable and the `PATCH` as `multipart/form-data` with `name`, `avatar` and `removeAvatar`; a body above 2 MiB returns `413` `ProblemDetails`.

## Success criteria

- [ ] `GET /api/users/me` returns `avatarUrl`, `null` when there is no photo, for existing users without migration.
- [ ] `PATCH /api/users/me` with `name` only renames and does not touch storage.
- [ ] `PATCH` with a valid JPEG stores `avatars/{userId}/{id}.jpg` as `image/jpeg`. `PATCH` with a valid PNG stores `avatars/{userId}/{id}.png` as `image/png`. Both return `200` with a new `avatarUrl` and delete the previous object.
- [ ] `PATCH` with `removeAvatar=true` returns `avatarUrl` null and deletes the object.
- [ ] Both parts together, a type other than JPEG or PNG, a signature that does not match the declared type, an empty file, or a file over 1 MiB return `400 request.validation_failed` with the field key; a body over 2 MiB returns `413`.
- [ ] The returned URL loads without `Authorization` in AWS and in local Compose. Only `avatars/*` is public.
- [ ] Only the API task can write to the bucket, and only under `avatars/*`.
- [ ] The OpenAPI document describes `avatarUrl` as required and nullable, so the frontend can refresh its snapshot.
- [ ] Local Compose runs MinIO with the bucket created automatically. The rollout step for ECS is documented.
- [ ] `ENGINEERING_GUIDELINES.md` gains a section for this feature.
