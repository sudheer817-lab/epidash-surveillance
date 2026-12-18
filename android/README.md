# EPIDASH Android wrapper

This folder uses Capacitor to wrap the running Streamlit dashboard in an Android WebView.

## Development

1. Start EPIDASH with `./run.sh`.
2. For an Android emulator, the default server address `10.0.2.2:8501` reaches the host computer.
3. For a physical device, change `server.url` in `capacitor.config.json` to `http://YOUR_LAN_IP:8501`.
4. Install dependencies with `npm install`.
5. Generate the Android project with `npm run android:add`.
6. Sync and build with `npm run android:build`.

The backend and frontend must both remain running for the app to work.
