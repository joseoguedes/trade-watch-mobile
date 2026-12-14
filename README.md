# <img src="docs/logo.png" width="40" align="top"> Tradewatch Mobile

An Android app that shows at a glance which of the world's stock exchanges are open right now.

It started inside [Tradewatch](https://github.com/joseoguedes/trade-watch), the Windows app, and has its own repo since 2026-12-14 so it can grow on its own. It keeps its own copy of the shared core (exchanges, holidays, open/closed rules); changes made in one app don't reach the other unless copied over.

## Features

- **103 exchanges** across every region, with live status (Open / Closed / Holiday), lunch breaks and countdowns to the next open or close.
- **Holiday calendars** with holiday names and early closes, plus NYSE and NASDAQ pre-market and after-hours.
- **Next to open**: tap it to jump to that exchange.
- **Stars** and a Starred-only filter, **group by region**, an optional **timeline** of each exchange's day in your own time zone, and a choice of which exchanges to show.
- **Notifications** when exchanges open or close (all, starred or off) and heads-ups 5, 15 or 30 minutes before, even while the app is closed. One alarm is set for the next event (worked out by `MarketEvents` in `Tradewatch.Core`), so nothing runs in between.
- Dark and light themes. Android 7.0 or newer.

## Download

Get the APK from the [latest release](https://github.com/joseoguedes/trade-watch-mobile/releases/latest), open it on your phone and allow installs from that source. A newer APK installs over the old one and keeps your settings.

## Building from source

Requires the .NET 10 SDK with the MAUI Android workload (`dotnet workload install maui-android`). On a PC without an Android SDK and JDK yet, install them once with:

    dotnet build Tradewatch.Mobile -t:InstallAndroidDependencies -f net10.0-android -p:AndroidSdkDirectory="$env:LOCALAPPDATA\Android\Sdk" -p:AcceptAndroidSDKLicenses=True

A debug build for a phone connected over USB:

    dotnet build Tradewatch.Mobile -t:Run

Tests (open/closed logic against the real exchange and holiday data):

    dotnet test Tradewatch.Tests

The signed release APK (`publish\Tradewatch-<version>.apk`):

    .\build-android.ps1

Releases are signed with a permanent key kept outside this repo; every update must be signed with the same key.

## Making a release

1. Bump `ApplicationDisplayVersion` and add 1 to `ApplicationVersion` in `Tradewatch.Mobile/Tradewatch.Mobile.csproj`.
2. Run `.\build-android.ps1`, commit, and tag the commit `vX.Y.Z`.
3. Publish a GitHub release for the tag with the APK attached.

## Project layout

- `Tradewatch.Mobile/`: the Android app (.NET MAUI).
- `Tradewatch.Core/`: the exchange list, `holidays.json` and the open/closed rules (`MarketClock`, `MarketEvents`, `MarketTimeline`). No UI code.
- `Tradewatch.Tests/`: tests for `Tradewatch.Core`.
- `tools/`: `build_holidays.py` regenerates the holiday data (see [tools/README.md](tools/README.md)); `make_logo.py` draws the pocket watch icon.

## Privacy

Tradewatch Mobile makes no network connections and doesn't even ask for internet access. Exchange hours and holidays are built into the app, and nothing about you or your use of it is collected or sent anywhere. Your settings stay on your phone.

## License

[MIT](LICENSE)
