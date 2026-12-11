# Technical documentation

How to run, configure, test, deploy and change JOYRIDR. The big picture is in [architecture.md](architecture.md); product behaviour is in [functional.md](functional.md).

## Repositories

| Repo | What | Stack |
|---|---|---|
| [yesssirskii/joyridr](https://github.com/yesssirskii/joyridr) | Backend API | .NET 10, ASP.NET Core controllers, EF Core 10, PostgreSQL, Stripe.net, JWT |
| [yesssirskii/joyridr-ios](https://github.com/yesssirskii/joyridr-ios) | iPhone app | SwiftUI, iOS 26+, Observation, MapKit/CoreLocation, Stripe PaymentSheet (SPM) |

Both are public: secrets never go in git. Branches: `main` (future production) ← `dev` (Railway Dev, TestFlight) ← `feature/*`.

## Backend

### Running locally

You need the .NET 10 SDK and PostgreSQL (Homebrew is fine).

```bash
brew services start postgresql@18
createuser -s postgres          # once: the connection string uses the "postgres" role
dotnet run --project joyridr
```

In Development the API creates the database, applies migrations and seeds demo data. It listens on `http://*:5105` so a real iPhone on the same Wi-Fi can reach it at `http://<your-mac>.local:5105`.

- API: http://localhost:5105 · Swagger: `/swagger` · Scalar: `/scalar` · OpenAPI: `/openapi/v1.json` (Development only)
- Log in with `POST /api/auth/login`, then **Authorize** with the `accessToken`.

Demo accounts (password `Password123!` locally; on Dev it's the Railway secret `Database__DemoPassword`): `rider@joyridr.dev`, `driver@joyridr.dev`, `driver2@joyridr.dev`, `admin@joyridr.dev`.

### Project layout

```
joyridr/
├── Controllers/   HTTP layer, one service call per action
├── Services/      Business logic; throws ApiException
├── Interfaces/    IPaymentProvider, IPushSender, IEmailSender, IFileStorage
├── DTOs/          Request/response records
├── Models/        EF entities (+ Enums/)
├── Data/          AppDbContext, Configurations/, Migrations/, DevSeeder
├── Common/        Options classes, ApiException, Geo, helpers
└── Program.cs     DI, auth, JSON, OpenAPI, which implementation to use
joyridr.Tests/     xUnit unit tests
docs/              This documentation
```

Inside Controllers, Services, Interfaces, DTOs and Models, files are grouped per feature (Auth, User, Driver, Car, Schedule, Ride, Payment, Chat, Notification, Moderation, Admin, Storage, Email, Health). Namespaces stay flat (`Joyridr.Services`, ...).

### Configuration

Settings come from `appsettings.json`, then `appsettings.{Environment}.json`, then user-secrets (Local) or environment variables (Railway; `Section__Key`).

| Section | Keys | Notes |
|---|---|---|
| `ConnectionStrings` | `Default` | Railway builds it from `${{Postgres.PG*}}` references |
| `Jwt` | `Issuer`, `Audience`, `SigningKey` (≥ 32 chars, secret), `AccessTokenMinutes` (15), `RefreshTokenDays` (30) | |
| `Rides` | `MinLeadTimeMinutes` 120, `MaxAdvanceDays` 60, `Min/MaxDurationMinutes` 30/240, `StepMinutes` 30, `DriverResponseHours` 24, `DriverReminderMinutes` 60, `PaymentWindowMinutes` 15, `FreeCancellationHours`, `AutoCompleteAfterMinutes` 60, `TimedOutVisibleDays` 7 | `RideOptions` |
| `Stripe` | `SecretKey`, `PublishableKey`, `WebhookSecret`, `ApplePayMerchantId` (`merchant.org.joyridr`), `MerchantCountryCode` (HR), `MerchantDisplayName` | No `SecretKey` → `FakePaymentProvider` |
| `Email` | `ResendApiKey`, `From` | No key → `LoggingEmailSender` |
| `Database` | `MigrateOnStartup`, `SeedDemoData`, `DemoPassword` | On in Development and Dev |
| `BackgroundJobs` | `Enabled` (true) | Turns `RideExpiryWorker` off |
| `RateLimiting` | `AuthPermitsPerMinute` (10) | Login/register per IP |

User-secrets ids: `joyridr-api` (Local), `joyridr-api-dev` (the Dev launch profile on the Mac, which talks to the Railway database through `railway connect Postgres --tunnel-only`).

### Database and migrations

- Tables are `snake_case`; enums are strings; `rides.xmin` is a concurrency token.
- `ex_rides_driver_no_overlap` (hand-written in `AddRideOverlapConstraint`) prevents overlapping active rides per driver. If `Ride.BlockingStatuses` changes, update that SQL too.

```bash
dotnet ef migrations add AddSomething --project joyridr -o Data/Migrations
dotnet ef database update --project joyridr     # or just run the app in Development
```

### API map

All endpoints except `/api/auth/*` and `/health` need `Authorization: Bearer <accessToken>`. Errors are RFC 7807 ProblemDetails with a `code` (e.g. `slot_unavailable`, `outside_service_area`).

| Area | Endpoints |
|---|---|
| Auth | `POST /api/auth/register` · `login` · `refresh` · `forgot-password` · `reset-password` · `logout` |
| Me | `GET/PUT /api/me` · `PUT /api/me/rider-profile` · `POST /api/me/avatar` · `POST /api/me/delete` |
| Drivers | `GET/PUT /api/drivers/me` · `GET /api/drivers/me/cars` · `GET /api/drivers/{id}` |
| Schedule | `GET/PUT /api/drivers/me/schedule` · `GET/POST/DELETE /api/drivers/me/time-off` · `GET /api/drivers/{id}/schedule` · `GET /api/cars/{id}/slots` |
| Cars | `GET /api/cars/nearby` · `GET /api/cars/{id}` · `POST/PUT/DELETE /api/cars` · `POST/DELETE /api/cars/{id}/photos` |
| Rides | `POST /api/rides` · `GET /api/rides?view=` · `GET /api/rides/{id}` · `GET …/payment-sheet` · `POST …/payment/sync` · `POST …/confirm` · `decline` · `cancel` · `start` · `complete` · `PUT …/meeting-point` · `POST …/reviews` |
| Chat | `GET/POST /api/conversations` · `GET …/unread-count` · `GET …/{id}` · `GET/POST …/{id}/messages` · `POST …/{id}/read` |
| Notifications | `GET /api/notifications` · `GET …/unread-count` · `POST …/{id}/read` · `POST …/read-all` · `POST/DELETE /api/devices` |
| Moderation | `GET/POST/DELETE /api/blocks` · `POST /api/reports` |
| Admin | `GET /api/admin/cars` · `cars/all` · `rides` · `POST …/cars/{id}/approve` · `reject` · `POST …/drivers/{id}/verify` · `GET …/reports` · `POST …/reports/{id}/dismiss` · `remove-content` · `POST …/users/{id}/ban` |
| Webhooks | `POST /api/payments/stripe/webhook` |

JSON is camelCase, enums are camelCase strings, dates are ISO 8601 (possibly with fractional seconds).

### Payments (Stripe)

- `POST /api/rides` inserts the ride, then creates a PaymentIntent with `capture_method=manual` (idempotency key `ride-{id}-authorize`).
- The app shows Stripe's PaymentSheet (`GET …/payment-sheet`), then calls `POST …/payment/sync`. The webhook does the same on the server, so either path moves the ride to Requested.
- Confirm → capture. Decline / expiry / rider cancel before confirm → cancel the intent. Cancellation after capture → refund (full or none, see functional docs).
- Webhook events: `payment_intent.amount_capturable_updated`, `payment_intent.payment_failed`, `payment_intent.canceled`, signed with `Stripe__WebhookSecret`.
- Test cards: `4242 4242 4242 4242`, `4000 0025 0000 3155` (3-D Secure), `4000 0000 0000 0002` (declined).
- Apple Pay works in test mode with merchant `merchant.org.joyridr`; live mode needs its own Apple Pay certificate in the live Stripe account.

### Background jobs

`RideExpiryWorker` runs `RideService.ExpireStaleAsync` every minute: expires unpaid bookings and unanswered requests (releasing holds), sends driver reminders, cancels confirmed rides never started (full refund) and auto-completes started rides. `EmailDispatcher` sends queued emails.

### Tests and CI

```bash
dotnet test
```

xUnit unit tests (`joyridr.Tests`) cover scheduling, geo and pricing. GitHub Actions (`.github/workflows/ci.yml`) builds, tests and builds the Docker image on pushes and PRs to `dev` and `main`.

### Deployment (Railway Dev)

- Railway project "joyridr-db", environment "dev" (EU West). Services: `Postgres` (private only) and the API, built from the root `Dockerfile`, deploying branch `dev` after CI passes ("Wait for CI").
- Variables: `ASPNETCORE_ENVIRONMENT=Dev`, `ConnectionStrings__Default`, `Jwt__SigningKey`, `Database__DemoPassword`, `Stripe__*`, `Email__*`.
- Volume at `/app/wwwroot/uploads` for photos. Domain: https://joyridr-dev.up.railway.app.
- Docker isn't installed on the Mac, so the Dockerfile is only checked by CI and Railway.

## iOS app

### Running

1. Start the backend locally.
2. Open `joyridr-ios.xcodeproj`, choose the **JOYRIDR Local** scheme and run on a Simulator. Set a location near the demo cars (Features › Location › Custom Location… `45.8131, 15.9775`).
3. Log in with a demo account.

### Build configurations and schemes

| Configuration | Flags | `JOYRIDR_API_URL` | Used by |
|---|---|---|---|
| Local | `DEBUG LOCAL` | `http://M2-MacBook-Air.local:5105` (Simulator uses `localhost:5105`) | JOYRIDR Local scheme |
| Dev | `DEBUG` | `https://joyridr-dev.up.railway.app` | JOYRIDR Dev scheme (run) |
| Release | — | `https://joyridr-dev.up.railway.app` | Archives of both schemes (TestFlight) |

Bundle id `net.joyridr-ios`, team `5H7T3AKKZY`. Entitlements: Apple Pay (`merchant.org.joyridr`). A `JOYRIDR_API_URL` environment variable in the scheme overrides the URL.

### Layout

```
joyridr-ios/
├── App/            Entry point, RootView (auth vs rider vs driver)
├── Core/           Networking (APIClient), Auth (TokenStore, SessionStore), Location, Localization, Images, AppConfig
├── Models/         Codable mirrors of the API's JSON
├── Services/       One struct per API area; every endpoint call lives here
├── DesignSystem/   Theme, fonts, components
├── Localization/   en.json, hr.json
└── Features/       Auth, Rider, Booking, Driver (Cars, Schedule, Location, Rides), Chat, Notifications, Profile, Moderation, Admin
```

A screen owns an `@Observable` model, the model calls a service, the service calls `APIClient`. `APIClient` refreshes the access token once on a 401.

### Localization

Strings live in `Localization/en.json` and `hr.json` (nested keys, `{{name}}` placeholders, one/few/other plurals) and are read with `t("section.key", [args])`. English is the fallback. Don't use String Catalogs.

### Tests

`joyridr-iosTests` (Swift Testing) and `joyridr-iosUITests`. Run them from Xcode or `xcodebuild test -scheme "JOYRIDR Local" -destination 'platform=iOS Simulator,name=iPhone 17'`.

## Renaming the app

A rename (for example to "TORQ") is being considered on `feature/rename-torq`. Nothing has been renamed yet.

**Check first:** the name is free on the App Store (names are unique), the trademark is clear, a domain is available.

**Easy (user-facing):** display name and wordmark (`CFBundleDisplayName`, `RootView`, `AuthFlowView`, `Components`), the en/hr JSON strings, Stripe `MerchantDisplayName`, the email sender name and reset-email text, the API title, the App Store Connect app name, the legal pages.

**Moderate:**
- GitHub: `gh repo rename` for both repos (GitHub redirects the old URLs), then `git remote set-url origin …` locally and re-check Railway's repo connection.
- Local folders (`JOYRIDR/`, `joyridr/`, `joyridr-ios/`); Claude's project memory is keyed to the folder path and moves with it.
- Backend code: `Joyridr` namespaces (~110 files and the strings in EF migration designer files), csproj/sln names, `Dockerfile` (`joyridr.dll`), the CI image tag, user-secrets ids (copy the secrets over).
- iOS code: target, module, folder and scheme names in `project.pbxproj`, `JoyridrApp`, the `JOYRIDR_API_URL` setting, the `joyridr://` URL scheme.
- Infrastructure: Railway project/service names and a new `*.up.railway.app` domain (keep the old one until no TestFlight build uses it), a new domain in Cloudflare, Resend domain verification, the support@/privacy@ mailboxes, URLs in the privacy policy and terms, demo emails `@joyridr.dev`.

**Keep (invisible to users, costly to change):** bundle id `net.joyridr-ios` (fixed for the App Store Connect record, and the APNs topic), Apple Pay merchant `merchant.org.joyridr` (a new one needs a new Stripe certificate), Keychain service `com.joyridr.auth` (changing it signs everyone out), JWT issuer/audience (changing them invalidates tokens), the database name.
