# Interactions

This page is about the different types of interactions and how to use them. These include:
- Slash Commands
- Application Commands
- User Commands
- Buttons
- Select Menus

## Creating Interactions

TODO: Complete this page

For now, look at the examples [here](https://github.com/SketchMaster2001/Sword/tree/master/Examples)

## Responding to Interactions

### Ephemeral

Ephemeral responses can only be seen by the person who invoked the interaction. They look like the message Clyde sends you when you set your nickname in a guild. 

Ephemeral responses have a few limitations that you should be aware about:

- Cannot be deleted by the bot
- Cannot be reacted to

You can only send ephemeral messages with interactions. The example below shows how to set ephemeral with a slash command listener, but is interchangeable with all the other interactions.

```swift
bot.on(.slashCommandEvent) { data in
    var slashCommand = data as! SlashCommandEvent

    slashCommand.setEphemeral(isEphermeral: true)
    // Rest of the code...
}
```

### Defer Reply

Deferred reply's are messages that show the `$BotName is thinking...` text. This tells the user that the bot is working on executing the command, so they know the bot didn't fail the command. 

After the deferred reply is sent, you have 15 minutes to follow up before Discord fails the interaction.

Below you can see how to defer the reply. Although the example is a slash command listener, it works with all other interactions.

```swift
bot.on(.slashCommandEvent) { data in
    var slashCommand = data as! SlashCommandEvent

    slashCommand.deferReply()
    // Rest of the code...
}
```

### Reply

The reply section details all the different ways you can reply to interaction. If you would like to make the reply ephemeral or deferred, you must call those before you call any of these functions.

The below shows all the different types of reply functions.
```swift
/// Reply to an interaction response with a regular string
reply(message: String, then completion: ((RequestError?) -> Void)? = nil)

/// Reply to an interaction response with Buttons
replyButtons(buttons: ButtonBuilder, then completion: ((RequestError?) -> Void)? = nil)

/// Reply to an interaction response with one or more Embeds
replyEmbeds(embeds: EmbedBuilder..., then completion: ((RequestError?) -> Void)? = nil)

/// Reply to an interaction response with a SelectMenu
replySelectMenu(menu: SelectMenuBuilder, then completion: ((RequestError?) -> Void)? = nil)
```

Along with responding, Sword also supports editing the interaction response. The below shows the edit commands.
```swift
/// Edits an interaction response with a regular string
edit(message: String, then completion: ((Message?, RequestError?) -> Void)? = nil)

/// Edits an interaction response with Buttons
editWithButtons(buttons: ButtonBuilder, then completion: ((Message?, RequestError?) -> Void)? = nil)

/// Edits an interaction response with one or more Embeds
editWithEmbeds(embeds: EmbedBuilder..., then completion: ((Message?, RequestError?) -> Void)? = nil)

/// Edits an interaction response with a SelectMenu
editWithSelectMenu(menu: SelectMenuBuilder, then completion: ((Message?, RequestError?) -> Void)? = nil)
```