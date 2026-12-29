# TradeLab Android Demo — Live Crypto Quotes

An Android WebView app wrapper with a locally bundled trading simulator UI.

## Included
- English interface and USD display.
- Personal simulated portfolio for Ngô Hoàng Tú.
- BTC / LTC / ETH portfolio allocation with live mark-to-market valuation.
- Live crypto quotes via Binance public market-data WebSocket, with REST polling fallback.
- Local-only demo order panel.
- Illustrative historical account timeline from Nov 30, 2025 to Mar 15, 2026.
- Vietcombank profile displays only a masked account suffix.

## Live data behavior
- Requires an internet connection.
- Connects to Binance public market-data endpoints for BTCUSDT, ETHUSDT and LTCUSDT.
- If WebSocket is unavailable, it attempts REST polling every 15 seconds.
- Prices may be delayed, unavailable, or blocked by network/region. This is not an execution connection.
- Forex and metals are placeholders, not live feeds.

## Important
All account balances, historical performance, deposits, withdrawals, and fills are simulated illustrative data. No real deposits, withdrawals, bank access, order execution, or exchange account connection. TradeLab is not Mitrade or Binance and is not affiliated with them.

## Build APK
1. Open this folder in Android Studio (Hedgehog or newer).
2. Allow Gradle sync and install Android SDK Platform 35 if prompted.
3. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

The current build environment does not include Android SDK / Gradle, so an APK cannot be compiled in this session. The Android Studio project is provided for building on a machine with Android Studio and the Android SDK.


## Build from a phone using GitHub Actions (cloud build)
1. Create a GitHub account and a new empty repository named `TradeLab`.
2. Upload the contents of this project folder to the repository root (including `.github/workflows/build-apk.yml`).
3. Open the repository's **Actions** tab and select **Build TradeLab APK**.
4. Tap **Run workflow** (or wait for the first push build to finish).
5. Open the completed workflow run, find **Artifacts**, and download `TradeLab-debug-apk`.
6. Extract the ZIP artifact and install `app-debug.apk` on your Android phone. Android may ask permission to install unknown apps for the browser or file manager.

This creates a debug APK for personal testing, not a Play Store release. The cloud workflow compiles the project; it does not validate the app as a financial product.
