# Welcome to the Sword wiki!

Sword is a wrapper for Discord's Bot API. It aims to be clean and simple as possible.

Here you can find examples on how to use the many features Sword provides.

> If you would like to contribute to the wiki, contact Sketch#4374 on Discord.

## Basic Message Listener
```swift
import Sword

let bot = Sword(token: "Super secret token here")

bot.setIntents(intents: .guilds, .guildMessages)

bot.on(.messageCreate) { data in
    let msg = data as! Message

    if msg.content = "+test" {
        msg.reply(with: "Testing message listener with Sword!")
    }
}

bot.connect()
```

## More Examples
More in depth examples can be found [here](https://github.com/SketchMaster2001/Sword/tree/master/Examples)