# Events
Superbot adds some events in [addition to the ones Discordia has](https://github.com/SinisterRectus/Discordia/wiki/Events) so you can preform things before the default systems take place.<br>
You can use registerEvent(SCOPE,EVENT,FUNCTION) to register an event
Currently there's only one event but more are planned
## beforeCommand | Passed parameters: Message,Args
This is triggered before a command is recognised/executed.<br>
You can use this to modify a message's arguments or contents before a command is recognised<br>
Message: Message object from messageCreate<br>
Args: A table with message.content split