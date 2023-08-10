# Welcome to the LuckyCommands wiki!
## Permissions
### luckycommands.command.executerandomly
Required permission to execute /executeRandomly (default OP)
### luckycommands.command.executerandomlyjson
Required permission to execute /executeRandomlyJSON (default OP)
***
## Commands
### /executeRandomly
This command allows you to execute a basic random condition. The usage is the following:
- /executeRandomly <[Executor](https://github.com/AnonymousDr/LuckyCommands/wiki/Home#executor)> <[Probability](https://github.com/AnonymousDr/LuckyCommands/wiki/Home#probability)> \<Command> [@ELSE \<Command if unlucky>]
@ELSE is an optional parameter.

Here you go some samples:
- /executeRandomly @ 0.15 money give PLAYER_NAME 100
- /executeRandomly Anonymous_Dr 0.05 say PLAYER_NAME won the lottery! @ELSE say PLAYER_NAME won nothing!
### /executeRandomlyJSON
This is an advanced command that allows you to execute commands in chain with multiple executors at once.
Here you go some samples:
- /executeRandomlyJSON {probability:0.15,commandIfSuccess:[{executeAs:"@",command:"money give PLAYER 10"},{executeAs:"PLAYER",command:"say I WON THE LOTTERY!"}],commandIfUnsuccess:[{executeAs:"@",command:"money take PLAYER 1"}]}

[Click here to see the structure of the JSON](https://github.com/AnonymousDr/LuckyCommands/blob/master/src/main/java/com/anderhurtado/java/spigot/luckycommands/data/ExecutableConditionalCommands.java)
## Arguments
### Executor
Executor can be the name of a online player, or can be the console if you set the executor as "@"
### Probability
Is a number that should be between 0 and 1.
0 or less means 0% of success, 1 or more means 100% probability of success.
0.5 means 50% of success.