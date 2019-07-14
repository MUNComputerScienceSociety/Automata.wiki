# PrivateChannels

Provides private channel functionality similar to that found within Slack.

## Creating a new private channel

To create a private channel, simply use the following command:

```text
!privatechannel create CHANNELNAME
```
Where "CHANNELNAME" is replaced with your channel name. Note that the channel name must be all one word, and must be all lowercase.

**Note:** Users can only create private channels if they have a verified MUN account, and users are limited to 5 private channels each. Additionally, due to restrictions on how permission overrides can function within Discord, the "MUN Computer Science Society" Discord account (used for managing the server) will always be able to see your messages. If you want a *truly* private channel, with no chance of anyone else seeing your messages. We suggest you use Discord's group chat functionality.

## Deleting a private channel

To delete a private channel, you can follow the same process as creating a private channel, just replace "create" with "delete".

## Managing a private channel

By default, the creator of a private channel is granted "Manage permissions" permission for their channel. This allows them to customize permissions of all users in their channel however they wish. However, there do exist commands to simplify the management of users.

### Inviting a user to a channel

To invite a user to a private channel, the owner of the channel can run the following command:

```text
!privatechannel invite CHANNELNAME USER
```

Where "CHANNELNAME" is the channel name and "USER" is the user you wish to invite, which can be a wide variety of formats including a Discord mention, or simply the user's nickname (provided there is only one of them in the server).

### Kicking a user from a channel

To kick a user from a private channel, much like with deleting a channel, the owner can simply run the same command they used to invite the user, but replace "invite" with "kick"

