This is a special feature

# Jokes
After setting up your bot, it will generate the **jokes_list.txt** file.

Let's learn how to:
* [add a joke](https://github.com/christopherldo/SimpleTwitchBot/wiki/Jokes#adding-a-joke);
* [triggers it](https://github.com/christopherldo/SimpleTwitchBot/wiki/Jokes#triggering)
* [change the trigger message](https://github.com/christopherldo/SimpleTwitchBot/wiki/Jokes#changing-the-trigger).

## Adding a joke
To add a joke follow the step:
* #joke add JOKE_CALLER / JOKE_MESSAGE

For example:
* **#joke add Last night, I dreamed I was swimming in an ocean of orange soda... / But it was just a Fanta sea**

## Triggering
The trigger way is Botnick BOTMESSAGE <br>
By default, the BOTMESSAGE is "tell me a joke"

For example: <br>
`Me: @SimpleTwitchBot tell me a joke` <br>
`Bot: Last night, I dreamed I was swimming in an ocean of orange soda...` <br>
`Bot: But it was just a Fanta sea 😂😂😂` <br>

## Changing the trigger
To **change de default trigger message**, open the file **jokes_list.txt** that is inside **twitchbotDataFiles** folder. <br>
The first line is the **trigger message** <br>

Simply **change** it the way you want, and **save** the file. <br>
Done.