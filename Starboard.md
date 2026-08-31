\[\\\] has a starboard feature similar to the one seen in other bots (I know of at least two), but aims to have more configuration flexibility, adds permalinks to messages on the starboard, and, importantly, implements the ability to have a "nostar" emote work (after a certain, configurable, threshold).

# General feature descriptions and design choices
## "nostar" emotes
Sometimes people star things that others rather find disappointing or even infuriating, and normally there's no way for _any_ amount of people to keep a message off the starboard if at least the star threshold is reached, even if many more people think a message really doesn't deserve to get on the starboard. Therefore, you can configure a "nostar" emote that will weigh against the stars.

First, the amount of nostars set by `starboard_nostar_barrier` has to be reached (by default this is 2), after that, nostars will start subtracting from stars. For example: a message with 5 stars and 4 nostars will be counted as having 3 stars, because 2 nostars fulfill the nostar barrier, then 2 nostars are left to subtract from the amount of stars.

If configured as such, then if a user nostars their own message, it cannot be starboarded at all (because maybe the author would rather delete the message altogether than have it be starboarded by others?). Note that this veto cannot be undone by the sender, to prevent this from being abused by users to "bump" their own messages to the bottom of the starboard, by nostarring the message and then removing the nostar. \[\\\] itself will add a nostar to confirm that the sender has nostarred their message. The veto can then only be lifted by moderators, by removing this reaction, after removing the original sender's nostar.

It is also possible to make nostars by message authors count like anyone else's nostar, or to prevent users from nostarring their messages altogether.

## Reaction "bouncing"
When someone stars their own message (or in certain other cases), the added :star: reaction misleadingly makes it look like a message has a higher amount of stars than what actually counts (and as a result, people may send messages like "don't star your own messages"). Therefore, \[\\\] will, if it has the "manage messages" permission, immediately remove "fake" reactions like this, so if someone tries to star their own message, the reaction disappears right after they placed it, making it clear that it won't count. Note that if the poster of a message can use a nostar reaction to veto it from being starboarded, star reactions will not be removed.

The only cases when a specific reaction will be removed upon placement are as follows:
* A user stars their own message
* A user nostars their own message if `starboard_author_nostar_mode` is set to `2` (nostarring own message forbidden)
* A bot stars/nostars a message
* A message on the starboard is starred/nostarred (this is not supported for plenty of reasons, see below)
* A user stars/unstars a message while being banned from starring

That means, in the following cases, reactions will **not** be removed:
* All of the above cases, if \[\\\] does not have the "manage messages" permission
* Nearly all of the above cases if the message is too old to be added to or removed from the starboard anyway (older than set in `starboard_timelimit`)
* A message is starred in an ignored channel (channel is in `starboard_ignoredchannels`)
* The starboard is not enabled or inactive (obviously)
* \[\\\] doesn't have access to the channel at all (duh)

## Anti star/unstar spamming
Sometimes users repeatedly add and remove the last star required to get a message on the starboard, which would cause the message to be repeatedly added and removed from the starboard as well, which might be annoying especially if you have notifications on. To prevent this, there's a 10 second waiting time before messages really get deleted from the starboard, which will be canceled by the minimum star threshold being reached again.

## Configuration flexibility
TODO, including setting custom emotes

For reference, these are all the config settings that have to do with the starboard:

Setting key | Key for `\starboard set` | Brief description if necessary
--- | --- | ---
`starboard_active` | - | `False` if suspended. Use `\starboard suspend` and `\starboard unsuspend` to change
`starboard_channel` | - | The starboard channel ID. Suspend starboard and use `\starboard init <CHANNEL>` if you need to change it.
`starboard_threshold` | `threshold` | .
`starboard_star` | `star` | .
`starboard_nostar` | `nostar` | .
`starboard_nostar_barrier` | `nostar_barrier` | .
`starboard_timelimit` | `timelimit` | .
`starboard_ignoredchannels` | - | .
`starboard_author_nostar_mode` | `author_nostar_mode` | .
`starboard_bans` | - | .
`starboard_permalink` | `permalink` | .

## TODO title: Uses raw events, doesn't rely solely on cache
TODO (come on, even R. Danny doesn't seem to do this)

## Stars not counting on the starboard
Other bots may allow adding stars to messages via the starboard itself, but I think there are many reasons not to support this:
* Other bots don't add permalinks so the original message is harder to get to, \[\\\] does add permalinks so it's really easy to just star the original message
* Not many people do it anyway
* More complex to program (always having to retrieve two messages and count both, having to reverse lookup in certain conditions, etc)
* It's more misleading when looking at the number of reactions on the message
* What happens if a message goes under the limit despite having extra stars on the starboard? "Whoops, 1 star too few, make that 3 too few now"
* It may make the starboard channel look a bit less orderly

## TODO title: general design choices/decisions?
TODO Mainly like, things that don't fit into other categories but are still design choices. Like, bots not being able to vote.

## Starboard-bans
If a user is shitstarring, they can be banned from interacting with the starboard. They will not be able to star or nostar messages anymore, however, old stars and nostars they placed will be unaffected.

# Migrating from another bot
Migrating from R. Danny (or any bot that posts starboard messages the same way) can be done as smoothly as possible as follows:
* Configure \[\\\]'s starboard to use the previous bot's starboard channel, while that bot is still in use, but leave \[\\\]'s starboard suspended. So: `\starboard init #starboard`, if that's your starboard channel, and do any further configuration you want. (\[\\\] itself doesn't *make* a starboard channel, you should set it up with the relevant permissions and then configure \[\\\] to use that.)
* Once you're ready to switch over, run `\starboard scan_danny #starboard 00000000000000000`. The ID argument should be the ID of your existing bot. If everything went well, it should say 200 messages were matched (or close to 200, if people sometimes send messages in the starboard, and of course this is limited by the total amount of messages in the channel as well); if the amount is 0, then something went wrong. Messages are scanned to make sure \[\\\] ignores the messages announced there, so they won't be sent to the starboard a second time.
* If scanning went well, revoke the old's bot permission to send messages in the starboard (but leave it able to read, and don't run its starboard lock command), and unsuspend \[\\\]'s starboard. **Don't forget to grant \[\\\] permission to send messages in the starboard**, along with link embeds, read messages, manage messages, and reading message history if necessary. Also, if you grant manage messages in other channels, the bot will be able to auto-remove bad stars like selfstars, as detailed above.
* Once the time since the previous step exceeds the starboard timelimit in the old bot (usually a week), you can run `?star lock` in the old bot.

The end result: messages put on the starboard before the migration are still handled by the old bot, and will be edited by it where numbers of stars still increase or decrease. Any message that had not yet been starred will be starboarded by the new bot.

The only thing that is not accounted for is the old bot deleting starboard messages because they drop under the star threshold *after* the scan, and then go above the threshold again. Such messages will not be reposted, but that's probably an acceptable risk. You might consider lowering the star threshold on the old bot after the switch, so that it takes more people to unstar an old message before it will be removed from the starboard permanently.