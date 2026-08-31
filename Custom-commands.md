With \[\\\], you can make custom server-specific commands that add and/or remove certain roles from members.

# Table of contents
*  [**Custom role commands**](#custom-role-commands)
*  - [Adding a custom role command](#adding-a-custom-role-command)
*  - [Preconditions](#preconditions)
*  [**Custom alias commands**](#custom-alias-commands)
*  - [Adding a custom alias command](#adding-a-custom-alias-command)

# Custom role commands
Some notes about the possibilities of custom role commands:
*  Custom role commands can give one or more roles, remove one or more roles, or both at the same time.
*  A command can be set to apply these role changes to the one who issues the command, or a member chosen by them when running the command
*  A precondition can be specified, allowing the command to be used only if the caller or the target is (or isn't) an admin or a moderator, has (or doesn't have) certain roles, has been on Discord or on the server for longer or shorter than a specified amount of time, and any combination of those you can think of, and more.

## Adding a custom role command
You can add a custom role command with the `\addcustomrolecommand` command. Usage is as follows:
```
\addcustomrolecommand <name> <target> <expiry> <condition> <giveroles> <takeroles>
```
This will add a command named `<name>` that gives roles `<giveroles>` and removes roles `<takeroles>` to/from `<target>` if `<condition>`.

`<target>` can be either `self` or `input`. If `self`, then the command caller will have their own roles changed, if `input`, then the caller can input a member representation.

`<expiry>` handles whether an expiry timer will be set and for how long. It can either be `no`, `command`, `input`, `input_strict`, or a relative time in the format `[#d][#h][#m][#s]` (such as `7d12h`, `1h`, `1d`, `1d2h3m4s`, `1d20s`). If set to `no` or `command`, then no expiry timer will be set. If set to `input` or `input_strict`, then the first argument of the custom command will be a relative time in either the aforementioned format, or `forever`, `infinity`, `inf`, `none`, `x`, `∞` or `no` to not set an expiry timer. If set to `input_strict`, this argument must always be given (even if it is set not to expire), if set to `input`, the argument is optional, and when not given, an expiry timer will not be set (so it will not be set to expire).

The difference between `no` and `command` is that if `command` is used, the target member will be remembered when using the command, so you can use `\expires` afterwards to set an expiry timer for that member without giving the member again (This also happens when using `input` or a relative time)

`<giveroles>` and `<takeroles>` are lists, surrounded with square brackets, and entries must be separated with commas.

`<condition>`: the precondition which must be true for the command to work. More on this below.

So let's say you want to add a `\roleban` command. It would allow moderators (and nobody else) to give misbehaving members a "Banned" role, which has ID `98765`, which mutes them from sending messages. You also want moderators themselves to be immune from being banned. This would be the way to do it:
```
\addcustomrolecommand roleban input input caller.mod&~target.mod [98765] []
```
Now to roleban "CaqCtUsS0444444" for 2 days, you can send something like this:
```
\roleban 2d caqctuss044
```
If you want an `\unban` command, you can add it this way:
```
\addcustomrolecommand unban input no caller.mod [] [98765]
```
And run it, for example, as follows:
```
\unban caqctuss044
```

## Preconditions
The precondition is an expression that must be true for the command to work. Here are some more examples of preconditions you might want to use.

Use case | Expression
--- | ---
Simply, only moderators (and administrators) may use this command | `caller.mod`
Anyone with the role with ID `12345` may use this command | `caller.12345`
Anyone who does not have the role with ID `12345` may use this command | `~caller.12345`
Moderators may use this command, but only if the targeted member doesn't have the role with ID `12345` | `caller.mod&~target.12345`
Anyone with role ID `12345` or `24680` (or both) may use this command, but only if they do not have role `77777` | <code>(caller.12345&#124;caller.24680)&~caller.77777</code>
Anyone whose account is at least 30 days old and has been on the server at least 2 hours may use this command | <code>caller.aa>30d&caller.js>2h</code>
Moderators may use this command, but cannot use it on other staff members - however, administrators can | <code>caller.admin&#124;caller.mod&~target.mod</code>

For the last one, you may also want to write <code>caller.admin&#124;(caller.mod&~target.mod)</code>, or even <code>caller.admin&#124;(caller.mod&(~target.mod))</code> for clarity. Also, please note that `c.` can always be used instead of `caller.`, and `t.` instead of `target.`, so instead of `caller.mod`, you can also write `c.mod`.

Want more flexibility? These are all the possible terms:

Term | When is this true? (otherwise it is false) | Example
--- | --- | ---
`any` | Always
`true` | Always
`false` | Never
`self` | If the caller is the same person as the targeted member
`caller.mod` | If the caller is a moderator (has the permission to manage messages)
`c.mod` | If the caller is a moderator (`c.` is always identical to `caller.`)
`target.mod` | If the target member is a moderator
`t.mod` | If the target member is a moderator (`t.` is always identical to `target.`)
`caller.admin` | If the caller is an administrator (has the "Administrator" permission)
`target.admin` | If the target member is an administrator (of course, `t.admin` is identical)
`target.bot` | If the target member is a bot (and yes, `caller.bot` also exists)
`caller.12345` | If the caller has a role with ID `12345` | `c.263530245859180547`
`target.12345` | If the target member has role with ID `12345` | `t.263530245859180547`
`caller.aa>1d2h3m4s` | If the caller's Discord **a**ccount **a**ge is at least 1 day, 2 hours, 3 minutes and 4 seconds old | `caller.aa>30d`
`caller.aa<1d2h3m4s` | If the caller's Discord account age is less than 1d2h3m4s old | `caller.aa<2d12h`
`target.aa>1d2h3m4s` | If the target's Discord account age is at least 1d2h3m4s
`caller.js>1d2h3m4s` | If the time since the caller **j**oined this **s**erver is at least 1d2h3m4s
`target.js<1d2h3m4s` | You get the idea that any combination of `caller`/`target`, `aa`/`js` and `<`/`>` works
`~TERM` | If `TERM` is false - because `TERM` is inverted. | `~c.mod` returns true if the caller is **not** a moderator
`TERMA&TERMB` | If both `TERMA` and `TERMB` evaluate to true. | `c.admin&t.bot` returns true if the caller is an administrator **and** the target member is a bot.
<code>TERMA&#124;TERMB</code> | If either `TERMA` or `TERMB` evaluates to true (or both) | <code>c.admin&#124;t.bot</code> returns true if the caller is an administrator **or** the target member is a bot

The order of operations is standard boolean logic: `~`, then `&`, then `|`. You can use brackets (parentheses, not square or curly ones) to evaluate what is within them first. For example, `~(c.mod|t.mod)` first checks whether either the caller or target is a moderator, and then inverts the result of that. `~c.mod|t.mod` checks whether either the caller is not a mod or the target member **is** a mod. Just like `(~c.mod)|t.mod` if you prefer.

Admins are always counted as moderators as well. If you want a something to apply to moderators but not to administrators, you can use `c.mod&~c.admin` or `t.mod&~t.admin`.

These are some more examples to get how the system works:

Example | When is this true?
--- | ---
`caller.admin&~target.mod&~self` | If the caller is an administrator, the target member is not a moderator, and the caller isn't targeting themself
<code>c.mod&(t.12345&#124;t.24680)</code> | If caller is a moderator **and** target member has role `12345` or `24680` (or both)
<code>c.mod&((t.12345&~t.24680)&#124;(~t.12345&t.24680))</code> | If caller is a moderator **and** target member has role `12345` or `24680` (but not both)
<code>(caller.aa>365d&caller.js>7d)&#124;caller.js>14d</code> | If caller joined the server at least two weeks ago, unless their account is at least a year old, in which case they only need to have joined the server a week ago
`c.mod&false` | Never
`c.mod&~c.mod` | Never
<code>c.mod&#124;~c.mod</code> | Always

# Custom alias commands
If you want to have more than one name for the same custom command, you can make an alias. Please note that aliases can only be made for *custom* commands, not built-in \[\\\] commands.

## Adding a custom alias command
You can add a custom alias command with the `\addcustomaliascommand` command, as follows:
```
\addcustomaliascommand <name> <aliasof>
```
`<name>` is the name of the command you're making now, `<aliasof>` is the name of the command you want to run.