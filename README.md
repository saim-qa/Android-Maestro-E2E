# Android Maestro E2E

End-to-end UI regression tests for the **Sauce Labs My Demo App (Android)**, written as declarative [Maestro](https://maestro.mobile.dev) YAML flows. They run locally on a physical Android device and in GitHub Actions on an Android emulator.

- **App under test:** `com.saucelabs.mydemoapp.android`, version `2.3.0` (versionCode `27`)
- **Reference device:** Redmi Note 12 (MIUI), connected over USB
- **Execution:** local runs on the device, plus GitHub Actions workflows on an emulator (see [Continuous integration](#continuous-integration)).

## Objectives

- Protect the core shopper journeys: browse, sort, cart, login and checkout.
- Keep flows readable and stable by selecting elements by resource ID and visible text, not by coordinates.
- Record application findings, with evidence, in [docs/qa-findings.md](docs/qa-findings.md).

## Technology stack

| Area | Tool / version |
|---|---|
| Test framework | Maestro CLI 2.14.0 (YAML flows) |
| Runtime | Java 21 |
| Device access | Android Debug Bridge, Platform Tools 37.0.3 |
| Application | Sauce Labs My Demo App 2.3.0 |
| CI | GitHub Actions |
| CI device | Android emulator (API 34, Pixel 6 profile) |
| Local operating system verified | Windows 10 |

## Project structure

```text
.github/workflows/    GitHub Actions workflows
apps/                 App binary (git-ignored)
docs/qa-findings.md   Application findings with evidence
flows/smoke/          Smoke test
flows/regression/     Regression flows
test-results/         Local run output (git-ignored)
```

## Test coverage

Every flow starts from a clean app (`launchApp` with `clearState: true`) and uses resource IDs prefixed with `com.saucelabs.mydemoapp.android:id/`.

| Flow | Type | What it verifies |
|---|---|---|
| `flows/smoke/my-demo-app-launch.yaml` | Smoke | App launches; Products screen, first product title and price are shown |
| `flows/regression/product-details-navigation.yaml` | Regression | Catalogue to product detail (name, price, quantity, Add to cart) and back |
| `flows/regression/remove-product-from-cart.yaml` | Regression | Add a product, remove it; empty-cart state ("No Items", "Go Shopping") and badge cleared |
| `flows/regression/cart-quantity-update.yaml` | Regression | Cart plus/minus; quantity, item count, total and badge update; minus at 1 empties the cart |
| `flows/regression/product-sorting.yaml` | Regression | Name (A-Z, Z-A) and Price (low-high, high-low) sorting; first product checked for each order |
| `flows/regression/complete-checkout-journey.yaml` | Regression | Login, add product, shipping, payment, order review (address, shipping `$5.99`, total `$ 35.98`), place order, "Checkout Complete", Continue Shopping |
| `flows/regression/multi-product-cart-calculations.yaml` | Regression | Two products at different prices, quantity change on one, removal of the other; item counts, totals (`$ 37.98`, `$ 45.97`, `$ 15.98`) and badge |
| `flows/regression/login-and-validation.yaml` | Regression | Saved-user login; locked-out user message; empty-username and empty-password inline validation |

**Not covered:** WebView, QR scanner, geolocation, drawing, biometrics, virtual USB, About, Reset App State, the visual user, and negative-path checkout validation.

**Verification status:**
- All eight flows have passed on the physical Redmi Note 12 during development.
- The smoke flow and all seven regression flows have passed in GitHub Actions on an Android emulator.

## Prerequisites

- **Maestro CLI** 2.14.0 and **Java 21** (versions used in this project).
- **Android Platform Tools** (`adb`) 37.0.3 on your `PATH`.
- An Android device with **Developer options** and **USB debugging** enabled. Some devices need additional Developer Options permissions. On the Xiaomi/MIUI device used here, these included **Install via USB** and **USB debugging (Security settings)**; without them, Maestro's driver install failed with `INSTALL_FAILED_USER_RESTRICTED`.
- The **My Demo App 2.3.0 APK** on the device. The APK is git-ignored, so it is not in the repository. Download it from the official release:
  https://github.com/saucelabs/my-demo-app-android/releases/download/2.3.0/mda-2.3.0-27.apk

  Save it as `apps\mda-2.3.0-27.apk` and install it with `adb` (syntax from `adb help`):

  ```powershell
  adb -s <DEVICE_ID> install -r .\apps\mda-2.3.0-27.apk
  ```

Only Windows 10 has been verified. Other operating systems have not been tested.

## Connect a device

1. Connect the phone by USB and accept the debugging prompt on the device.
2. Confirm it is listed:

   ```powershell
   adb devices
   ```

3. Use the listed serial (for example `9a6d3aaa`) as `<DEVICE_ID>`.

## Run the tests

Check syntax (no device needed):

```powershell
maestro check-syntax flows/regression/login-and-validation.yaml
```

Run a single flow:

```powershell
maestro test --device <DEVICE_ID> flows/smoke/my-demo-app-launch.yaml
maestro test --device <DEVICE_ID> flows/regression/product-sorting.yaml
```

Run a flow and keep diagnostics:

```powershell
maestro test --device <DEVICE_ID> --test-output-dir .\test-results\run-1 flows/regression/complete-checkout-journey.yaml
```

## Interpret results

- **Pass:** exit code `0` (`$LASTEXITCODE` in PowerShell) and every command completed.
- **Test failure:** the CLI reports the failing command and selector (for example `Element not found: Id matching regex ...`) and exits non-zero.
- **Diagnostics:** `--test-output-dir` writes `commands.json` (per-command status and duration), `manifest.json` and `logs/` (Maestro log, device logcat). Without it, Maestro writes `maestro.log` under `~/.maestro/tests/<timestamp>/`. If the terminal shows no error but the exit code is non-zero, read that log.

In CI, results are JUnit XML plus Maestro debug logs (see [Continuous integration](#continuous-integration)). There is no HTML report.

## Application findings

### Confirmed behaviour (evidence in `docs/qa-findings.md`)

- **Remove Item blocks the UI thread for about 5 seconds.** Reproduced and captured in logcat, with the source location identified. Whether it is a defect or intentional demo behaviour is not decided. Flows wait for the result instead of asserting immediately.

### Observations (not classified as defects)

- The Zip Code field accepts digits only. Flows use `89750`.
- The Review screen displays the card number unmasked.

## Test-automation notes

- Several screens reuse the same resource ID (for example `cartBt`, `paymentBtn`, `itemTV`), so selectors pair the ID with visible text.
- Tapping a sample user fills the username with its full label (for example `alice@example.com (locked out)`).
- Cart rows are tall, so controls on lower rows are off screen until scrolled. Flows scroll before using indexes.
- Run time on the device varies. The checkout flow took about 175 s in two runs and over 600 s in one.

## Continuous integration

GitHub Actions workflows in `.github/workflows/` run the flows on an Android emulator:

| Workflow | Trigger | What it does |
|---|---|---|
| `ci.yml` | Pull requests to `main` | Validates the syntax of all flows and runs the smoke test |
| `regression.yml` | Manual | Runs the seven regression flows, each separately |

Both workflows upload JUnit reports and Maestro debug logs as artifacts. Results are a working baseline, not a measure of stability: the emulator differs from the reference device.

## Roadmap

Not yet implemented:

- Scheduled (weekly) regression run. The trigger is written but disabled.
- Repeated runs to measure flakiness.
- A readable test report (for example HTML) instead of raw JUnit and logs.

## Conventions

- `id` plus `text` selectors; regex-sensitive text is escaped (`"\\$ 29\\.99"`).
- Every flow resets the app with `clearState: true`.
