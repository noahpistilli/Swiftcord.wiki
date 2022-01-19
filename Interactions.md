# Interactions

This page is about the different types of interactions and how to use them. These include:
- Slash Commands
- Application Commands
- User Commands
- Buttons
- Select Menus

## Creating Interactions

For full examples, go to the [examples folder](https://github.com/SketchMaster2001/Sword/tree/master/Examples)

### Slash Commands
Slash Commands have existed for a long time in Discord. An example of # slash commands are the `/nick` and `/tableflip` commands. They have some limitations, which can be found in this [gist](https://gist.github.com/MinnDevelopment/b883b078fdb69d0e568249cc8bf37fe9) by MinnDevelopment

To create your own slash commands, you will need to upload them to Discord. Sword is able to handle this for you.

There are 2 types of slash commands you can create. They are **Global** commands and **Guild** commands. 

- Global: Commands that appear in every guild your bot is in, as well as Direct Messages. **DO NOT USE THIS FOR TESTING** These commands take an hour to show up in every guild. Use guild commands as they appear instantly.

- Guild: Commands that only appear in the guild you registered it in. The upside to these commands is that they appear instantly.

**Registering Slash Commands**

First of all make sure your bot's invite link has `applications.commands` scope as well as the `bot` scope.

To register global slash commands, you must call the `uploadSlashCommand(commandData, completion?)` command on a `Sword` instance. In my examples, this will be the `bot` variable.

To register guild slash commands, you must call the `uploadSlashCommand(commandData, completion?)` command on a `Guild` instance.

The `commandData` argument takes a `SlashCommandBuilder` class. This handles all creating a slash command with multiple options.

**Example:**
```swift
// The option you will add to the Slash Command. I am not sure what the limit is, but you can add multiple.
let option = ApplicationCommandOptions(name: "user", description: "User to select", type: .user)
    // By default all commands are set not be required. Call this to make it required
    .setRequired(true)

// The builder that we will send to Discord. Here you choose your name and description as well as add your options.
let command = SlashCommandBuilder(name: "test", description: "Testing slash commands in Sword")
    .addOption(option: option)

// Creates a Global Slash Command
bot.uploadSlashCommand(commandData: command)

// Creates a Guild Slash Command
bot.guilds[750581992223146074].uploadSlashCommand(commandData: command)
```

Below are all the types you can pass to `ApplicationCommandOptions`
```swift
public enum ApplicationCommandType: Int, Encodable {
    // The first two are not supported yet.
    case subCommand = 1, 
    case subCommandGroup, 

    // String value
    case string, 

    // Any integer between -2^53 and 2^53
    case int, 
    
    // True or False value
    case bool, 

    // Sends a User and Member object if possible
    case user, 

    // Includes all channel types + categories
    case channel, 
 
    // Sends a role object
    case role, 

    // Both role and channel types
    case mentionable, 

    // Any double between -2^53 and 2^53
    case number
}
```

If you would like have the user pick from a selection of options, you will call the `addChoice(name, value)` command.
```swift
let option = ApplicationCommandOptions(name: "console", description: "Console you want to see", type: .string)
    // `name` is what the user will see on the command. `value` is what will be send back to you
    .addOption(name: "PS3", value: "ps3")
    .addOption(name: "Wii", value: "wii")
    .addOption(name: "Xbox 360", value: "xbox360")
```

### Message Commands

Message Commands appear when you right click a message and hover over `Apps`. These commands send back the `Message` the command was executed on and the `Member` and `User` object of the person who invoked the command.

**Registering Message Commands**
To register global message commands, you must call the `uploadMessageCommand(commandData, completion?)` command on a `Sword` instance. In my examples, this will be the `bot` variable.

To register guild message commands, you must call the `uploadMessageCommand(commandData, completion?)` command on a `Guild` instance.

```swift
let command = MessageCommandBuilder(name: "Test")

// Creates a Global Slash Command
bot.uploadMessageCommand(commandData: command)

// Creates a Guild Slash Command
bot.guilds[750581992223146074].uploadMessageCommand(commandData: command)
```

### User Commands

User Commands appear when you right click a user and hover over `Apps`. These commands send back the `User` and `Member` object that the command was executed on and the `User` and `Member` object of the person who executed the command.

**Registering User Commands**
To register global user commands, you must call the `uploadUserCommand(commandData, completion?)` command on a `Sword` instance. In my examples, this will be the `bot` variable.

To register guild user commands, you must call the `uploadUserCommand(commandData, completion?)` command on a `Guild` instance.

```swift
let command = UserCommandBuilder(name: "Test")

// Creates a Global Slash Command
bot.uploadUserCommand(commandData: command)

// Creates a Guild Slash Command
bot.guilds[750581992223146074].uploadUserCommand(commandData: command)
```

### Buttons

Buttons are, well buttons. They can be sent with every message type. Buttons can be disabled and enabled and have 4 possible colours. 

![](https://raw.githubusercontent.com/DV8FromTheWorld/JDA/52377f69d1f3bfba909c51a449ac6b258f606956/assets/wiki/interactions/ButtonExamples.png)

Buttons are sent in `ActionRow`s. Each `ActionRow` can contain 3 buttons, and each message can contain 5 `ActionRow`s.

**Example**

```swift
// `ActionRow` with one Button. This button contains an Emoji.
let actionRow1 = ActionRow(components: Button(customId: "test", style: .green, label: "Button with Emoji", emoji: Emoji("🎟️")))

// `ActionRow` with multiple Buttons.
let actionRow2 = ActionRow(components: Button(
                                              customId: "test_2",
                                              style: .blurple,
                                              label: "Blurple Button"
                                             ),
                                       Button(
                                              customId: "test_3",
                                              style: .red,
                                              label: "Danger!"
                                             ))

// `message` is the message above the buttons. You can either pair this with an embed, or use only an embed.
let button = ButtonBuilder(message: "Testing Buttons!")
    .addComponent(component: actionRow1)
    .addComponent(component: actionRow2)
```

### Select Menus

Select Menus are drop down menus that give users options. 

Much like buttons, they are sent with `ActionRow`s. You can send multiple Select Menu's per message, but you should be adding options instead.

Adding options are handled with `SelectMenuOptions(label, value, description)`. Each value and label must be different. 

**Example**

```swift
let option = SelectMenuOptions(label: "Testing with Sword", value: "test_section", description: "We are testing a select menu with Sword")

let menu = ActionRow(components: SelectMenu(customId: "test", placeholder: "Test 1", options: option))
```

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