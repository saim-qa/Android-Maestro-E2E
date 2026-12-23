# QA findings

## Remove Item click handler occupies the main thread for about five seconds

**Status:** Open observation. Observed once in logcat and matched to the app source. Not classified as a defect.

**App under test:** Sauce Labs My Demo App (Android), `com.saucelabs.mydemoapp.android`, versionName `2.3.0`, versionCode `27` (from `adb shell dumpsys package`).
**Device:** Redmi Note 12, adb model string `23021RAAEG`, MIUI.

### Summary

Tapping **Remove Item** on the My Cart screen removes the item. On the one captured interaction, logcat shows the Remove Item click handler occupying the app's main thread for about five seconds (`MIUIScout` reported 5003 ms), with 299 frames skipped. The empty-cart state was seen on screen about 10 s after the tap. Its exact first appearance was not captured.

### Observed evidence

Everything in this section was seen directly on the device or in captured Logcat output.

- **Removal works.** One tap on `removeBt` ("Remove Item") emptied the cart. About 10 s later the screen showed "No Items", "Oh no! Your cart is empty. Fill it up with swag to complete your purchase." and a "Go Shopping" button. The Backpack and the cart badge were gone.
- **The listener ran.** Logcat for the app process shows, in order (device clock):

  | Time | Log line (shortened) |
  |---|---|
  | 14:56:37.216 / .221 | `MIUIInput` `ACTION_DOWN` then `ACTION_UP` on `MainActivity` |
  | 14:56:37.231 | `V Network : Sending GET request to https://my-demo-app.net/api/remove-item?id=4` |
  | 14:56:39.723 | `MIUIScout App: Enter APP_SCOUT_WARNING State (duration=2501ms ... c=android.view.View$PerformClick)` |
  | 14:56:39.727 | Main-thread backtrace begins `at com.saucelabs.mydemoapp.android.view.adapters.CartItemAdapter$2.onClick(CartItemAdapter.java:81)` |
  | 14:56:42.226 | `MIUIScout App: Enter APP_SCOUT_HANG state (duration=5003ms ...)` and `Choreographer: Skipped 299 frames!` |
  | 14:56:42.267 | `HWUI: Davey! duration=5016ms` |

- **Request:** `GET https://my-demo-app.net/api/remove-item?id=4` was sent once, from a worker thread, 10 ms after the tap was released. `id=4` is the product id in this test (Sauce Labs Backpack).
- **Main-thread time:** `MIUIScout` reported the main thread inside `View$PerformClick` for about 5003 ms, and `Choreographer` reported 299 skipped frames.
- **No crash and no Android ANR dialog.** No exception, `FATAL EXCEPTION`, `ANR in` or `not responding` line appeared in the device-wide warnings-and-errors log (584 lines, 0 matches), and no ANR dialog showed in the screenshot.
- **Input timing:** the device clock ran about 1.8 s ahead of the host clock that sent the tap. Only the device-clock times above should be compared with each other.

### Source location (from source inspection, not from logcat)

Official source at Git tag `2.3.0` (identical to `main` for this file when compared):

- `app/src/main/java/com/saucelabs/mydemoapp/android/view/adapters/CartItemAdapter.java`
- Inside the `removeBt` click listener (`onBindViewHolder`), lines 80-81, a busy-wait loop. It spins on the system clock, so the main thread keeps running the loop. It is not suspended or sleeping:

  ```java
  long end = System.currentTimeMillis() + 5000;
  while (System.currentTimeMillis() < end) {
  ```

- The comment above it says the UI thread is blocked "for 2 seconds", but the code uses 5000 ms. The comment says the delay is for testing purposes (to show up as high UI latency in monitoring tools), and the commit history for this file includes "Added a delay when clicking Remove From Cart" (2022-04-26). The source comment and commit history indicate that this delay was intentionally added as a testing measure in the demo app. Whether it is still intended to remain is unknown.

The Logcat backtrace (`CartItemAdapter$2.onClick(CartItemAdapter.java:81)`) matches this source location.

### Unknown: earlier taps were inconsistent

Before the successful run, one Maestro tap, one Maestro tap with `retryTapIfNoChange: false`, and one `adb shell input tap 810 1195` all left the Backpack in the cart. Screenshots and hierarchies up to about a minute later showed no change. The final `adb shell input tap 810 1195` worked, with the same coordinates and the same screen.

- **Cause: unknown.** No Logcat was running during the failed attempts, so there is no evidence of what happened to those taps.
- We have not ruled in or out a delivery problem, a timing problem, or something else, and we make no claim about it here.
- **The five-second loop is not offered as an explanation for these taps.** No evidence connects them to it.

### Evidence limitations

- Only one successful removal was captured in logcat. We have not measured how consistent the five-second delay is across runs.
- We did not capture when the empty-cart view first appeared. We saw it at about 14:56:46. The 5003 ms hang report was logged at about 14:56:42.
- The cause of the earlier ineffective taps is not established (see above).
- Whether this is a defect for the product team or intended demo behaviour is not decided here. The source comment says the delay is deliberate and for testing. Whether it should remain is unknown.

### Impact on test automation

- Assertions made immediately after tapping Remove Item can fail or read stale screen contents, because the main thread was occupied for about five seconds on the captured interaction.
- The regression flow `flows/regression/remove-product-from-cart.yaml` waits up to 15 seconds for "No Items" instead of asserting at once.
