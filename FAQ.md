# Does it work for offline mode servers?

Yes.

# Why does SuperbVote show `%player%`?

SuperbVote keeps its own mapping of usernames to UUIDs. If your server is offline mode, SuperbVote has to cache mappings by itself. The fact that these placeholders are not replaced indicates SuperbVote could not find a player's username.

If you use BungeeCord and your BungeeCord server is online-mode, set `votes.force-online-mode` to true in your SuperbVote config.yml and restart. This will tell SuperbVote to always assume that online mode is being used.

**Note**: This issue is resolved in SuperbVote 0.4 or above.

# How do I configure a top voter sign?

Place down a sign. The first line should be `[topvoter]` and the second line the position to show as a number. For instance, "1" shows the top-most player, "2" shows the second-top-most, ...