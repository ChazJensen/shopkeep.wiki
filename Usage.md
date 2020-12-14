So far, the bot can only be used as a rudimentary way to keep track of currency.
This is what has been prepared so far:


`sk ping` will send a 'ping' to shopkeep to see if he's online at the moment.
This is important to do before transactions in order to ensure they're recorded.


`sk points` will send a message containing how many points the user that sent the message currently has.


`sk points <tag> [set|add|remove] [value]` is the points system.
Every message sent will receive a point, mods are expected to track spammers and punish accordingly at this point.

- `<tag>` is an optional argument so that you can modify someone else's points.
Unregulated use of this is permitted at this point because of the minuscule development team.
`tag` must be formatted as a discord ping, `@ChazJensen` would modify user with name `ChazJensen`'s points.
By default, if `tag` is not passed, the operation will be performed on the user sending the message to sk.


- `set` is used to set the points of `tag` to a certain value.
Unregulated use of this is permitted at this point because of the minuscule development team.


- `add` is used to add points to `tag`'s current points.
Unregulated use of this is permitted at this point because of the minuscule development team.


- `remove` is used to subtract points from `tag`'s current points.
Unregulated use of this is permitted at this point because of the minuscule development team.


- `value` is the amount of points involved with the indicated operation.
Make sure you know what your current value is before and after a transaction in order to audit it.


##### PS: please do not break the bot!