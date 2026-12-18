# Pangaea

Dashboard application (Electron + React) for desktop with a backend consisting of an ASP.NET REST API and PostgreSQL database.

## What the app does

Pangaea is made for Pangaea Youth Network (PYN). PYN holds a lot of events, but it has been hard for them to see how the events actually go and what the participants think of them. The app collects this in one place.

After an event, participants scan a QR code and fill out a short feedback form on their phone. The form is anonymous, so we do not save who wrote what. The answers then show up in the desktop app.

In the dashboard you can see:

- How satisfied participants were with the events
- Attendance, including walk-ins that are entered by hand
- How things develop over time
- Which types of events work best
- How many participants come back
- Where participants heard about the event
- An estimate of how many will show up to a planned event

Events and sign-ups are copied from PYN's own database with the sync button, so nobody has to type them in twice. The numbers can be exported as an impact report (SVG, PDF or CSV), which PYN can use when they apply for funding or report to partners.

There are four roles: Admin, Event Manager, Marketing Manager and Standard User. What each role is allowed to do is described in [PERMISSIONS.md](PERMISSIONS.md).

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
