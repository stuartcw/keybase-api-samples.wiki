# List Inbox

Lists your chats, with info on which ones have unread messages.

[sample](https://github.com/stuartcw/keybase-api-samples/blob/main/samples/chat/api/list)

Returns a JSON list of object which include information about a each conversation channel. Here is a breakdown of the fields in the JSON:

* "id": a unique identifier for the channel.
* "channel": an object that contains information about the channel, including its name, the type of members in the channel (in this case, a team), and the topic of the channel.
* "is_default_conv": a boolean value indicating whether this is the default conversation for the user.
* "unread": a boolean value indicating whether there are any unread messages in the channel.
* "active_at": the timestamp of when the channel was last active.
* "active_at_ms": the same timestamp as "active_at", but with millisecond precision.
* "member_status": the status of the user in the channel (in this case, "active").
* "creator_info": an object containing information about the user who created the channel, including the creation timestamp and their username.