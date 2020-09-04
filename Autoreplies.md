If you want to create a command-like but without the prefix, you will need to use autoreplies

# Autoreplies
**Autoreply** works as commands, but with **little differences**... <br>
To see how to create, edit, and delete, check [commands](https://github.com/christopherldo/SimpleTwitchBot/wiki/Commands)

You can create an **autoreply** that triggers in **two ways**:
* if the message is exactly the way you want;
* if the message has a phrase that will triggers the autoreply.

## Autoreply with one word
If you want that your bot **answers the user if it types one word**:
* **#autoreply add trigger response**

For example, if you want your bot to **say hello if someone types "hello"** in the chat:
* **#autoreply add hello Hello**

`Me: hello` <br>
`Bot: Hello` <br>

_It will not answers if someone types "hello" in another part of the phrase._

## Autoreply anywhere in the message
If you want that your bot answers the user if it types **a phrase anywhere in the message**: 
* You will need to put the phrase with "*" between each word
* `#autoreply add *your*trigger*phrase* response`

For example, if you want your bot to **say hello if someone types "hello" anywhere in a phrase** in the chat:
* `#autoreply add *hello* Hello`

`Me: hello` <br>
`Bot: Hello` <br>
`Me: Hey, streamer! Hello` <br>
`Bot: Hello` <br>

_It will answers if someone types "hello" in any part of the phrase._