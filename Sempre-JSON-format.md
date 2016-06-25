## Supported operations

- Special: special commands that drive the conversation, like help or cancel/never mind
- Question: a SPARQL query on the semantic database
- Answer: a single value, as an answer to some Sabrina question
- Action: a single action to be executed immediately
- Rule: a single IFTTT rule
- Command: a short phrase for Thingengine specific actions

### Special

Format: `{"special":{"id":"<special token>"}}`.
Special tokens are:

- `tt:root.special.failed`: special token that indicates SEMPRE analysis has been bypassed for testing; Sabrina eats the message and does nothing
- `tt:root.special.hello`: Sabrina says "Hi, \<name\>!"
- `tt:root.special.debug`: Sabrina outputs the name of the current dialog, and what she is expecting, if any
- `tt:root.special.help`: Sabrina outputs some predefined help text
- `tt:root.special.thankyou`, `tt:root.special.cool`, `tt:root.special.sorry`: Easter eggs that trigger canned responses from Sabrina
- `tt:root.special.nevermind`: cancels the current dialog and resets the Sabrina state to default; Sabrina responds "Ok forget it"
- `tt:root.special.yes`, `tt:root.special.no`: yes/no answers

### Question

Format: `{"question":"<sparql>"}`

### Answer

Format: `{"answer":{"type": "<value type>", "value": <value> }}`

### Action

Format: `{"action":{"name": <action name>, "args": [<action argument>*] }}`

`<action name>` is a json object with a string id as `tt:` followed by a ThingPedia kind (eg. `twitter` or `thermostat`) followed by an action name

### Rule

Format:

    {"rule": {
       "trigger": {"name": <trigger name>, "args": [<trigger argument>*] },
       "action": {"name": <action name>, "args": [<action argument>*] }
     }

`<trigger name>` follows the same structure as `<action name>`.

## Commands

Format: `{"command": {"type":"<command type>", "value":<command value>}`

The following `<command type>` values are currently supported:

- `List`: Value is `{"value": <listing>}` where the `<listing>` can be "generic", "devices", "commands", "queries"
- `Discover`: Value is `{"id": <device>}` where the `<device>` is `tt:device.<device name>` which can be twitter, nest, slack, etc
- `Help`: Value is `{"value": "generic"}` for generic information text or `{"id": <device>}` for a device specific help menu
- `Configure`: Value is `{"value": <device>}`
- `Action`: Value is similar to the action value explained above `{"name": <action name>, "args": [<action argument>*]}`

## Arguments

Format: `{"name": "<argument name>", "type": "<value type>", "value": <value>, "operator": "<op>"}`

`<argument name>` is a json object with a string id as `tt:param.` followed by an argument name of the trigger/action according to the schema definition (see <https://thingengine.stanford.edu/thingpedia/schemas/by-id/_type_>)

`<op>` can be `is` for equality, `contains` for case insensitive substring matching, and `has` for array element membership.

## Names

Format: `{"name": {"id": "<name value>"}}`

`<name value>` is usually a string that starts with tt: for ThingTalk types.

## Values

A value is an object with properties `type`, `value` and optionally `unit`.
The following value types are recognized:

- `List`: value is an array of values
- `Measure`: value is a number (formatted as a string), `unit` indicates the unit
- `Number`: value is a number (formatted as a string), there is no unit
- `String`: value is a string
- `Time`: value is a string of the form `(date -1 -1 -1 <hour> <minute> <second>)`
- `Date`: value is a string of the from `(date <year> <month> <day>)` or `(date <year> <month> <day> <hour> <minute> <second>)`
- `Bool`: value is `true` or `false`
- `Choice`: value is an integer number corresponding to the choice number