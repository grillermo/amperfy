# CarPlay with our custom Amperfy

Status as of 2026-12-08: **CarPlay entitlement granted and shipped.** Apple assigned the CarPlay
Audio App entitlement to team `Q3WS4MWCW3` on 2026-12-08, and release 2.4.0 (amperfy-ota-v2.4.0)
is the first fork build signed with `com.apple.developer.carplay-audio` (checked in the published
.ipa). Amperfy should now show on the CarPlay home screen; not yet confirmed in the car.

## History

Commit `9095d71f` (2026-10-22, "sign with personal team as me.chiq.amperfy") removed the
entitlement because the team didn't have it, and keeping the key would have stopped the ad hoc
profiles from being issued. Without it iOS never connects the CarPlay scene (`AppDelegate`
`configurationForConnecting` → `CarPlaySceneDelegate`), so none of `Amperfy/CarPlay/*` ran.
Commit `dcc64595` put it back.

## How it was turned on (for a new bundle ID or team)

1. Request the entitlement (Audio category): https://developer.apple.com/contact/carplay/
   Apple answered by email ("CarPlay Audio App (CarPlay framework) entitlement confirmation").
2. It is a *managed capability*: Xcode's `-allowProvisioningUpdates` will not enable it. Until it is
   enabled by hand the archive fails with "Entitlement com.apple.developer.carplay-audio not found
   and could not be included in profile". Enable it at Certificates, Identifiers & Profiles →
   Identifiers → `me.chiq.amperfy` → Additional Capabilities → CarPlay Audio App → Save.
3. `com.apple.developer.carplay-audio` = true in `Amperfy/Amperfy.entitlements`.
4. `./build-ios.sh`; the new ad hoc profile includes the entitlement.

## Lesson from 2026-12-08

A "smart playlist loads forever in CarPlay" report took an hour to debug before it turned out
the CarPlay screen was **Apple's Music app**, not Amperfy. For any CarPlay report, first confirm
which app's icon was tapped on the CarPlay home screen.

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
