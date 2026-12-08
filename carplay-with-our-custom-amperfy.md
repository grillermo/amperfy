# CarPlay with our custom Amperfy

Status as of 2026-12-08: **Amperfy does not appear in CarPlay on the phone.** Playback through
the car works; browsing on the car screen does not. The next step is waiting on Apple.

## Why

Commit `9095d71f` (2026-10-22, "sign with personal team as me.chiq.amperfy") removed
`com.apple.developer.carplay-audio` from `Amperfy/Amperfy.entitlements`. Apple grants that
entitlement per developer team, team `Q3WS4MWCW3` doesn't have it, and keeping the key would
have stopped the ad hoc profiles from being issued.

Without the entitlement, iOS never connects the CarPlay scene (`AppDelegate`
`configurationForConnecting` → `CarPlaySceneDelegate`), so none of `Amperfy/CarPlay/*` runs.
The CarPlay code is still upstream's, unchanged. Confirmed on 2026-12-08: a debug build that
logged every CarPlay callback to a file logged nothing while CarPlay Simulator was connected.

## Lesson from 2026-12-08

A "smart playlist loads forever in CarPlay" report took an hour to debug before it turned out
the CarPlay screen was **Apple's Music app**, not Amperfy (Amperfy isn't on the car screen at all).
For any CarPlay report, first confirm which app's icon was tapped on the CarPlay home screen.

## What works without the entitlement (from the code, not yet tried in the car)

- Audio from Amperfy plays through the car over CarPlay like any audio app.
- The car's Now Playing screen and the steering-wheel buttons should work
  (`MPNowPlayingInfoCenter` / `AmperfyKit/Player/RemoteCommandCenterHandler.swift`).
- Siri: "play <song/album> in Amperfy" (`Amperfy/Intents/PlayMediaIntentHandler.swift`,
  `com.apple.developer.siri` entitlement is present).

## To get Amperfy into CarPlay

1. Request the entitlement (Audio category, bundle `me.chiq.amperfy`):
   https://developer.apple.com/contact/carplay/
   Apple publishes no timeline; a personal build of an open-source app not on the App Store
   may be declined.
2. After approval: Certificates, Identifiers & Profiles → Identifiers → `me.chiq.amperfy`,
   enable the CarPlay audio capability (probably under Additional Capabilities; unverified).
3. Put this back in `Amperfy/Amperfy.entitlements`:
   ```xml
   <key>com.apple.developer.carplay-audio</key>
   <true/>
   ```
4. Deploy with `./build-ios.sh` (signs with `-allowProvisioningUpdates`, so the new ad hoc
   profile includes the entitlement). Success = Amperfy icon on the CarPlay home screen.

Step-by-step page sent to the phone:
https://files.chiq.me/files/69043302-9fc3-47cd-a2db-18c328e8d0e5-amperfy-carplay-entitlement.html

## Testing CarPlay at the desk (what worked on the immunemac)

- **CarPlay Simulator.app** from Apple's "Additional Tools for Xcode" download, with the real
  iPhone on USB-C. A charge-only cable shows "No Devices Connected"; it needs a data cable.
- Xcode 27's **Device Hub** replaced Simulator.app; its "CarPlay Simulator" menu item stayed
  greyed out (only iOS 26.3 sim runtime installed, and it doesn't work with physical phones).
- Building a Debug build for the phone needs an Apple Account in Xcode → Settings → Accounts.
  Build with `-destination id=<phone UDID>` and `-allowProvisioningUpdates`, install with
  `xcrun devicectl device install app`.
- Getting app logs off the phone: `devicectl ... process launch --console` did not show the
  app's output. What worked: append debug lines to `Documents/<name>.log` in the app, then
  `xcrun devicectl device copy from --device <UDID> --domain-type appDataContainer
  --domain-identifier me.chiq.amperfy --source Documents/<name>.log --destination <file>`.
- After relaunching the app from the Mac, reconnect CarPlay (open Amperfy from the CarPlay home
  screen, or replug) so the car screen talks to the new process.
- The phone was left with a Debug build of 2.3.7; reinstall the release from
  https://files.chiq.me/files/amperfy-install.html
