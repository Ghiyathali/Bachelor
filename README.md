# Pangaea

Dashboard application (Electron + React) for desktop with a backend consisting of an ASP.NET REST API and PostgreSQL database.

## Download

| Platform | Installer |
| --- | --- |
| macOS (Apple Silicon) | [Pangaea-0.1.0-arm64.dmg](https://github.com/Ghiyathali/Bachelor/releases/download/Electron-app/Pangaea-0.1.0-arm64.dmg) |
| Windows (x64) | [Pangaea-0.1.0-win-x64-setup.exe](https://github.com/Ghiyathali/Bachelor/releases/download/Electron-app/Pangaea-0.1.0-win-x64-setup.exe) |

All versions are listed on the [Releases page](https://github.com/Ghiyathali/Bachelor/releases).

The installers are unsigned:

- **macOS:** open the DMG and drag Pangaea to Applications. On first launch, right-click the app and choose **Open**, or allow it under **System Settings → Privacy & Security**.
- **Windows:** if SmartScreen appears, choose **More info → Run anyway**.

The app connects to the database automatically on first launch.

## Project structure

- [`electron-react-app/`](electron-react-app/) — desktop app; see its README for building installers
- [`rest-server/`](rest-server/) — ASP.NET REST API
- [`rest-server.Tests/`](rest-server.Tests/) — API tests
- [`feedback-form/`](feedback-form/) — feedback form (React)
