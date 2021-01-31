Make sure to follow the instructions on [How to Create a Command](https://github.com/TimmyRB/SydneyBot/wiki/Creating-your-First-Command) before continuing.

First, let's modify our imports
```ts
import { Permissions, MessageEmbed } from "discord.js";
import { Command, Prompt } from "../../lib/models/bot";
```

Next, we'll create a Prompt in our Command's callback
```ts
callback: (msg, args, dbUser) => {
    let prompt = new Prompt({
        content: [
            new MessageEmbed()
        ]
    })
}
```
* content - An Array of [MessageEmbed](https://discord.js.org/#/docs/main/stable/class/MessageEmbed)s that will each be used as one page

Let's add some info to our Embed & run `.show()` to send our Prompt to the same channel the User ran the Command
```ts
callback: (msg, args, dbUser) => {
    let prompt = new Prompt({
        content: [
            new MessageEmbed({
                title: 'Page 1'
            })
        ]
    })

    prompt.show(msg.channel, msg.author.id)
}
```

![](https://i.imgur.com/oJwcJMF.png)

As we can see, running the Command sends the prompt to the channel

Now let's try adding more pages
```ts
callback: (msg, args, dbUser) => {
    let prompt = new Prompt({
        content: [
            new MessageEmbed({
                title: 'Page 1'
            }),
            new MessageEmbed({
                title: 'Page 2'
            }),
            new MessageEmbed({
                title: 'Page 3'
            })
        ]
    })

    prompt.show(msg.channel, msg.author.id)
}
```

![](https://i.imgur.com/jSDYWs7.png)

Now when we send the Command, since there is more than one page, arrow reactions appear and pressing them changes the page!