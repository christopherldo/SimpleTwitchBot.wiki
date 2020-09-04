Okay, so now you want to create your own commands to interact with your viewers. <br>
Let's go.

# Custom Commands
After setting up your chatbot, you want to:
* **[create](https://github.com/christopherldo/SimpleTwitchBot/wiki/Commands#creating-commands)** commands;
* **[edit](https://github.com/christopherldo/SimpleTwitchBot/wiki/Commands#editing-commands)** commands;
* **[delete](https://github.com/christopherldo/SimpleTwitchBot/wiki/Commands#deleting-commands)** commands.

It is easy.

## Creating Commands
To **create a command** simple follow the step:
* **#command add _trigger response_**

Below is an example of me creating a **hello command** that answers with "Hello World!": <br>
`Me: #command add hello Hello World!` <br>
`Bot: The command "hello" was added.` <br>

So if you type now **#commands**, you will see the list of commands containing the one you just added: <br>
`Me: #commands` <br>
`Bot: Commands list: hello` <br>

Also, if you type **#hello** now, you will get the "Hello World!": <br>
`Me: #hello` <br>
`Bot: Hello World!` <br>

## Editing Commands
To **edit a command** just repeat the creation process:
* **#command add _existing_command response_**

Let's edit the **"hello"** command: <br>
`Me: #command add hello Not a Hello World Anymore...` <br>
`Bot: The command was modified.` <br>

Now, if I type **#hello**, it answers with the **new response** we just edited: <br>
`Me: #hello` <br>
`Bot: Not a Hello World Anymore...` <br>

## Deleting Commands
To **delete a command** simply follow the step:
* **#command delete _existing_command_**

Let's delete our **"hello"** command: <br>
`Me: #command delete hello` <br>
`Bot: The command "hello" was deleted.` <br>

## Special arguments
At the moment, there is just 2 **special arguments**:
* `(__COUNT__)` _(It add one **count** everytime someone triggers it)_
* `(__USER__)` _(It **answers who triggered** the command)_

You can create **special commands** and **special autoreplies** with those ones <br>

For example, everytime someone triggers the **#hello command**, the bot **says the user who triggered** and **how many times it was triggered** in general: <br>

**"Hello, @ChristopherLDO! There was 3 'hello's today"** <br>

`#command add hello Hello, @(__USER__)! There was (__COUNT__) 'hello's today` <br>
