# Getting Started

This section will focus on setting up the application. This includes creating the bot's application, activities and intents.

## How to create a Ping Pong Bot
### Step 1. Creating the Application

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications/)
2. Create an application by clicking the `New Application` button on the top right corner
3. Give your application a name. Optionally, you can upload a profile picture and write an about me.
4. Go to the bot tab. Click on the `Add Bot` button to create the bot user.
5. Click on the OAuth2 tab then URL Generator.
6. Click on the `bot` scope. Copy the generated link in the `Generated URL` box.
7. Visit the copied URL and select the server you would like the bot to join.

### Step 2. Connecting the bot to Discord

1. Create your Swift package by following the [README](https://github.com/SketchMaster2001/Sword#adding-sword)
2. Copy your bot token from the Bot tab in Step 1
3. Create the Sword instance then connect the bot.
```swift
import Sword

// Guild Messages intent is required for the bot to be able to listen for the message
bot.setIntents(intents: .guildMessages)

let bot = Sword(token: "Your bot token here")
bot.connect()
```

### Step 3. Creating the Message Listener Function

1. In the same file or a separate one (it doesn't matter), create the function below.
```swift
func messageListener() {
    bot.on(.messageCreate) { data in
        let msg = data as! Message

        if msg.content == "!ping" {
            msg.reply(with: "Pong!")
        }
    }
}
```
2. Call the function before you call `bot.connect()` like so:
```swift
import Sword

let bot = Sword(token: "Your bot token here")

messageListener()

bot.connect()
```
3. Open terminal, then cd into the path where your Package.swift file is. After that, run `swift run`.

## Activities

Activities is the status that will show when a user clicks on your bot's profile.

There are 6 different types of activities, and 5 statuses.

```swift
public enum ActivityType: Int, Encodable {
    case playing
    case streaming
    case listening
    case watching
    case custom
    case competing
}

public enum Status: String {
    case dnd = "dnd"
    case idle = "idle"
    case offline = "offline"
    case online = "online"
    case invisible = "invisible"
}
```

### Example on how to use Activities

All activities **except** for streaming are formatted the same. As always, place this before you call `bot.connect()`
```swift
let activity = Activities(name: "with Sword!", type: .playing)
bot.editStatus(status: .online, activity: activity)
```

If you will be using the streaming type, you will need to supply a Youtube/Twitch URL.
```swift
let activity = Activities(name: "with Sword!", type: .streaming, url: "your_url_here")
bot.editStatus(status: .online, activity: activity)
```

## Intents

Intents are the events that your bot is allowed to receive. If you do not specify a certain intent when connecting the bot to Discord, you will not receive the gateway events that are batched into that intent.

Some events are labeled as `privileged`. To use those intents, you need to enable them in your bot's application page.

All the intents and descriptions are below
```swift
public enum Intents: Int {
    /// Events on channel/guild updates, creations and deletions. This is required for events to send back the channel an event took place in.
    case guilds = 1
    
    /// Events on member join, leave and updates. This is a Privileged Intent
    case guildMembers = 2
    
    /// Ban events
    case guildBans = 4
    
    /// Emote and Stickers create, update and delete events
    case guildEmojisAndStickers = 8
    
    /// Events on creating, editing or deleting integrations.
    case guildIntegrations = 16
    
    /// Webhook events
    case guildWebhooks = 32
    
    /// Events on the creation or deletion of invites
    case guildInvites = 64
    
    /// Voice State events. Required to determine which members are in a voice channel
    case guildVoiceStates = 128
    
    /// Presence events. This is an extremely heavy intent! If you are trying to get information on members, use the `guildMembers` intent instead. This is a privileged Intent
    case guildPresences = 256
    
    /// Events on when a message in a guild is created, updated or deleted. This will become a privileged intent in 2022
    case guildMessages = 512
    
    /// Events on when a reaction is added to a message in a guild
    case guildMessageReactions = 1024
    
    /// Typing event of a member in a guild
    case guildMessageTyping = 2048
    
    case directMessages = 4096
    
    /// Events on when a reaction is added to a message in a DM
    case directMessagesReactions = 8192
    
    /// Typing event of a user in a DM
    case directMessagesTyping = 16384
    
    /// Events on when an event is created, edited or deleted in a guild
    case guildScheduledEvents = 65536
}
```

### Example on how to use Intents

Look at the below code on how to subscribe your bot to the intents you would like. As always, place this before you call `bot.connect()`
```swift
bot.setIntents(intents: .guildMessages, .guilds, .guildEmojisAndStickers, .guildVoiceStates, .guildMembers)
```