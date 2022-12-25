## Creating a Discord Bot
before you can start writing EZDiscord code for your bot, you must first create the discord bot. This can be done via the Discord Developer Portal:
- create an application
  - note the `APPLICATION ID`. You will need this later
- create a bot under your application
  - note your bot's `TOKEN`. You will also need this later
- Add your bot to servers via the `URL Generator` that is under the `OAuth2` tab
  - **IMPORTANT:** make sure you give your bot the scopes `bot` and `applications.command` when generating the URL

[For more information on creating a bot in discord](https://discordpy.readthedocs.io/en/stable/discord.html)

[Where to get a Discord Server Id (needed for later)](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-#:~:text=Obtaining%20Server%20IDs%20-%20Mobile%20App,name%20and%20select%20Copy%20ID.)

## Using EZDiscord
Now that you have your bot you can now start coding the functionality of your bot with EZDiscord

To start off, create a file called `bot.ezd` in the root of the project. This file will contain the code for your bot.

The first step towards writing your discord bot is to initialize the bot's Token and IDs.
```js
Token = 'th15-15_4_dummy_t0k3n' // this is your bot's token
ClientID = '123456789012345678' // this is your application id
GuildID = ['123456789012345678'] // this is the id of the server(s) that your bot is in
```

The next step is to create a slash command. This is done by creating a function with the `command` keyword.

```js
command hello() {
    reply('Hello World!')
}
```

The `hello` function will be called when the user types `/hello` in the chat. The `reply` function will send a message to the channel the command was called in. In this case, it will send `Hello World!`.

You can also create a function that takes arguments. This is done by adding the arguments to the function declaration.

```js
command add(a: number, b: number) {
    var sum = a + b
    reply(sum)
}
```

You **NEED** to provide types for any arguments passed to commands.

In the above example, the `add` function will be called when the user types `/add 1 2`. The `reply` function will send a message to the channel the command was called in. In this case, it will send `3`.

Variables can be created by using the `var` keyword. They can be created in the global scope where they can be accessed by any command, or they can be created within a block - `{ // block }` and only be accessed in that block.

```js
Token = 'th15-15_4_dummy_t0k3n'
ClientID = '123456789012345678'
GuildID = ['123456789012345678']

var a = [1, 2, 3]

command sum_a() {
    // sum is only accessible in this block
    var sum = 0
    for (elem in a) {
        sum = sum + elem
    }
    reply('sum: ', sum)
}
```

The above example will send the following message to the channel the command is called in.

```
sum: 6
```

Now that you have a basic understanding of how to write EZDiscord code, you can start writing your own bot! You can find more information on the language [here](./Language-Documentation).
