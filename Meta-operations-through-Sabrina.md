In addition to the operations supported by Sabrina, we may want to support additional "meta operations" as voice/nl commands, in the style of a fuzzy command line to ThingEngine.

This page lists the canonical utterances.

### Configure new device

- `configure new device`
Starts interactive discovery through Bluetooth and mDNS, lists devices and guides the user through.

- `configure account <bla>` (eg, "configure Twitter")
Resolves `<bla>` as a global name on ThingPedia, then offers a link to set up the corresponding account
(on Android, just plain opens the setup page)

### Stop app

- `stop <something>` (eg, "stop Sabrina Generated Sportradar to Notify", but also "stop notifying about the warriors")
`<something>` is fuzzy matched to an app name / app description, and the corresponding app is removed

### Search for apps

- `<anything>`
Fuzzy matches on app name/description on ThingPedia, reports top 5 results.

### Create macro

- `when say <something> then $ROOT`
Associates `<something>` with the parse of $ROOT (which must be a sentence we understand), so that the user can use the short form to mean the long ones