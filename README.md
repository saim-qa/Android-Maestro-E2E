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

**Verification status:**
- All eight flows have passed on the physical Redmi Note 12 during development.
- The smoke flow and all seven regression flows have passed in GitHub Actions on an Android emulator.

## Prerequisites

- **Maestro CLI** 2.14.0 and **Java 21** (versions used in this project).
- **Android Platform Tools** (`adb`) 37.0.3 on your `PATH`.
- An Android device with **Developer options** and **USB debugging** enabled. Some devices (for example Xiaomi/MIUI) need extra Developer Options permissions to install the driver.
- The **My Demo App 2.3.0 APK** on the device. The APK is git-ignored, so it is not in the repository. Download it from the official release:
  https://github.com/saucelabs/my-demo-app-android/releases/download/2.3.0/mda-2.3.0-27.apk

  Connect the phone by USB, accept the debugging prompt on the device, then list connected devices:

  ```powershell
  adb devices
  ```

  Use the listed serial (for example `9a6d3aaa`) as `<DEVICE_ID>`.

  Create an `apps\` folder, save the APK as `apps\mda-2.3.0-27.apk` and install it with `adb`:

  ```powershell
  adb -s <DEVICE_ID> install -r .\apps\mda-2.3.0-27.apk
  ```

Only Windows 10 has been verified. Other operating systems have not been tested.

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

A run passes when `maestro test` exits with code `0`.

## Application findings

### Confirmed behaviour (evidence in `docs/qa-findings.md`)

- **The Remove Item click handler contains a 5-second busy-wait loop.** One logcat capture showed the main thread occupied for about five seconds. The source location is documented in `docs/qa-findings.md`. Whether this is a defect or intentional demo behaviour remains undecided.

### Observations (not classified as defects)

- The Zip Code field accepts digits only. Flows use `89750`.
- The Review screen displays the card number unmasked.

## Test-automation notes

- Several screens reuse the same resource ID (for example `cartBt`, `paymentBtn`, `itemTV`), so selectors pair the ID with visible text.
- Tapping a sample user fills the username with its full label (for example `alice@example.com (locked out)`).
- Cart rows are tall, so controls on lower rows are off screen until scrolled. Flows scroll before using indexes.
- Regex patterns used in `text` and `id` selectors require escaping special characters (for example, `"$ 29.99"` is represented as `"\\$ 29\\.99"`).

## Continuous integration

GitHub Actions workflows in `.github/workflows/` run the flows on an Android emulator:

| Workflow | Trigger | What it does |
|---|---|---|
| `ci.yml` | Pull requests to `main` | Validates the syntax of all flows and runs the smoke test |
| `regression.yml` | Manual | Runs the seven regression flows, each separately |

Both workflows upload JUnit reports and Maestro debug logs as artifacts. Results are a working baseline, not a measure of stability: the emulator differs from the reference device.
