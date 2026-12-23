# Mobile Functional Testing

The project includes 7 end-to-end mobile functional tests (MOB-001 through MOB-007)
that validate the banking Android app against the real backend microservices.

## Architecture

```
Host Machine
├── Android Emulator (host process, KVM-accelerated)
│   └── App: com.banking.mobile (OkHttp + Gson)
├── Appium Server (host process, port 4723)
├── PortForwarder (port 8080 → channelsvc, 8081 → accountsvc)
└── Docker Containers
    ├── postgres
    ├── cbsmock (WireMock)
    ├── account-service
    ├── funds-transfer-service
    ├── transaction-history-service
    └── channel-service
```

The emulator and Appium run directly on the host (not inside Docker) for stability
and performance. A TCP port forwarder maps the fixed ports the APK expects (8080/8081)
to the dynamic ports assigned by Testcontainers.

## Tests

| ID | Test | What It Validates |
|----|------|-------------------|
| MOB-001 | Dashboard loads | All 5 operation buttons visible |
| MOB-002 | Balance Check | GET balance via channel-service |
| MOB-003 | Account Inquiry | GET account details via channel-service |
| MOB-004 | Funds Transfer (success) | POST transfer via channel-service, CBS mock returns SUCCESS |
| MOB-005 | Funds Transfer (insufficient funds) | Error card with ❌ shown |
| MOB-006 | Deposit | PUT balance via account-service |
| MOB-007 | Transaction History | GET mini statement via channel-service |

All 7 tests pass in ~3m15s with a single `./rebuild-and-test.sh` command.

## Key Components

### Android App (`banking-mobile-app/`)

A minimal Android app with OkHttp + Gson that makes real HTTP calls to the
channel-service and account-service. Key features:
- **Intent-based URL injection** — overrides `BuildConfig.BASE_URL` and
  `ACCOUNT_BASE_URL` at runtime via `adb shell am start -e BASE_URL http://...`
- **Error handling** — JSON parse failures, HTTP errors, and network failures
  all render distinguishable messages in result cards
- **5 API operations** — balance check, account inquiry, funds transfer, deposit,
  mini statement — mapped to screen-specific buttons and input fields

### Host-Based Emulator (`AndroidEmulatorComponent.java`)

Replaces the Docker-based `budtmo/docker-android` container:
- Starts `$ANDROID_HOME/emulator/emulator` directly as a host process
- Starts `appium` globally from npm as a host process
- Polls ADB for device readiness; restarts ADB on connection drops
- Background health-check daemon polls `adb shell echo ok` every 15s, recovers
  ADB + Appium if the bridge stalls

### Port Forwarder (`PortForwarder.java`)

A Java TCP proxy that maps fixed ports (8080, 8081) to dynamic Testcontainers ports:
- `8080` → channel-service container port
- `8081` → account-service container port
- 10s connect timeout, 30s socket timeout, daemon thread pool
- Proper shutdown with `shutdownNow()` fallback

### Resource-ID Locators (`AppiumActions.java`)

Replaces fragile XPath text matching with `By.id("com.banking.mobile:id/...")`:
- Dashboard buttons, submit buttons, and unique-hint input fields use resource IDs
- Ambiguous fields ("Account Number", "Amount") fall back to hint-based XPath,
  which is safe because screens are mutually exclusive
- New helpers: `tapByResourceId()`, `typeInFieldById()`, `waitForTextInView()`,
  `getTextByResourceId()`

### Test Suite (`MobileFunctionalSuite.java`)

Orchestrates 7 test cases using the framework's `AbstractTestSuiteDefinition`:
- Seeds test accounts in account-service during `beforeAll()`
- Starts port forwarders after services are up
- Resets CBS WireMock stubs and restarts the app between each test
- Verifies CBS mock was called exactly once in MOB-004

## How It Works End-to-End

```
┌──────────────────────────────────────────────────────────────────┐
│  MobileFunctionalSuite (JUnit 5 / TestOrchestrator)              │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Phase 1: Docker Network Setup                                   │
│  └─ Creates Docker network for service containers                │
│                                                                  │
│  Phase 2: Deploy 7 Components                                    │
│  ├─ postgres (Testcontainers)                                    │
│  ├─ cbsmock (WireMock — CBS simulator)                          │
│  ├─ transaction-history-service (Tomcat)                        │
│  ├─ account-service (Tomcat, port 8081 dynamic)                 │
│  ├─ funds-transfer-service (Tomcat, calls CBS mock)             │
│  ├─ channel-service (Tomcat, port 8080 dynamic)                 │
│  └─ android-emulator → host process:                            │
│       ├─ $ANDROID_HOME/emulator/emulator -avd test_device ...    │
│       ├─ adb wait-for-device → boot_completed → install APK      │
│       ├─ appium --address 0.0.0.0 --port 4723                    │
│       └─ Health-check daemon (15s interval)                      │
│                                                                  │
│  Phase 3: beforeAll()                                            │
│  ├─ Seed test accounts via HTTP POST to account-service          │
│  ├─ Parse dynamic container ports (8080→channelsvc, 8081→acctsvc)│
│  └─ Start PortForwarder on 0.0.0.0:8080/8081                    │
│                                                                  │
│  Phase 4: Execute Tests (7 sequenced)                            │
│  ├─ MOB-001: Dashboard loads (5 buttons visible)                 │
│  ├─ MOB-002: Balance Check (GET /api/v1/accounts/{id}/balance)   │
│  ├─ MOB-003: Account Inquiry (GET /api/v1/accounts/{id})         │
│  ├─ MOB-004: Funds Transfer SUCCESS (POST to CBS mock)           │
│  ├─ MOB-005: Funds Transfer insufficient funds (❌ shown)        │
│  ├─ MOB-006: Deposit (PUT balance via account-service)           │
│  └─ MOB-007: Transaction History (GET mini statement)            │
│                                                                  │
│  Phase 5: Teardown                                               │
│  ├─ Quit Appium driver                                           │
│  ├─ Stop PortForwarder                                           │
│  └─ Cleanup Docker containers & network                          │
└──────────────────────────────────────────────────────────────────┘
```

Each test in Phase 4:
1. `beforeEach()` resets WireMock stubs and restarts the app via
   `driver.activateApp()`
2. UI interactions use resource-ID locators (falling back to hint-based XPath
   for ambiguous fields)
3. Assertions wait for expected result text in result cards
4. MOB-004 additionally verifies the CBS mock received exactly 1 POST

## Benefits & Trade-offs

| Aspect | Docker-based (previous) | Host-based (current) |
|--------|------------------------|----------------------|
| **Boot time** | 8-15 min with SwiftShader | 20-35s with KVM + `-gpu host` |
| **GPU stability** | Segfault on Mesa Intel UHD (exit 139) | Stable native OpenGL/Vulkan |
| **ADB connectivity** | No recovery | Auto-recovery health check (15s interval) |
| **Port mapping** | None needed (same network) | PortForwarder required (8080/8081) |
| **UI locators** | N/A (dummy app) | Resource-ID based, XPath fallback |
| **Config injection** | N/A | Intent extras at runtime |
| **CI complexity** | Single container | Two host processes + service containers |

**Trade-offs:**
- Requires KVM (`/dev/kvm`) on the host — not available on cloud CI runners
  without nested virtualization
- Port forwarding adds ~1ms per request, negligible for functional tests
- Two host processes to manage (emulator, Appium) vs one Docker container
- Only tested on Fedora 38 with x86_64; Appium version pinned to global npm install

## Running

```bash
# Prerequisites
export ANDROID_HOME="$HOME/Android/Sdk"
export JAVA_HOME="/usr/lib/jvm/java-17-openjdk"
npm install -g appium
appium driver install uiautomator2

# Create the emulator AVD (one-time)
echo no | $ANDROID_HOME/cmdline-tools/latest/bin/avdmanager \
  create avd -n test_device -k "system-images;android-35;google_apis;x86_64" \
  -d pixel_6_pro

# Full build + test (mobile + API)
./rebuild-and-test.sh

# Mobile tests only
SKIP_API=true ./rebuild-and-test.sh

# Individual suite (if services are already running)
mvn verify -pl mobile-functional-tests -am \
  -Dit.test=MobileFunctionalIT \
  -Dapk.path=$(pwd)/banking-mobile-app/app/build/outputs/apk/debug/app-debug.apk \
  -Dfailsafe.failIfNoSpecifiedTests=false
```

## Prerequisites

- Linux with KVM support (`/dev/kvm`)
- Android SDK (API 35), emulator AVD named `test_device`
- Java 17, Maven 3.9+, Docker, Node.js
- `appium` (global npm install) with `uiautomator2` driver

## Remaining Items / Future Improvements

| Item | Impact | Suggestion |
|------|--------|------------|
| Replace dummy APK with production app | High | The current `banking-mobile-app/` was built from scratch to match test expectations. Validating against the real app would catch regressions before deployment |
| Skip long-running `docker build --no-cache` | Medium | Switch to `--cache-from` in CI or skip Docker build entirely if images already exist |
| Add Appium session retry in test harness | Medium | Currently fails fast if Appium drops mid-suite; wrap driver in a retry proxy |
| Parallelize independent tests | Low | MOB-002/003/004/005/006 are independent after MOB-001; could run in parallel with separate device instances |
