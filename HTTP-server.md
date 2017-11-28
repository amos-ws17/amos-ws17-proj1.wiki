# HTTP server

## Default implementation
Using Rasa Core enables us to use HTTP for communication by default. For this we need to execute 
```
python -m rasa_core.server -d project/dialogue -u project/nlu/current (for weather bot)
python -m rasa_core.server -d models/dialogue -u models/nlu/current (for sightseeing bot)
```
**Hint:** Of course the bot needs to be trained first (see [Weather](https://github.com/amos-ws17/amos-ws17-proj1/wiki/Weather-bot#get-started) or [Sightseeing](https://github.com/amos-ws17/amos-ws17-proj1/blob/master/workstreambot/sightseeing/Demo%20README.md#demo-setup))and the command needs to be executed in _workstreambot/weather_ or _workstreambot/sightseeing_.

If we start talking to the **weather bot** with
```
curl -X POST http://localhost:5005/conversations/default/parse -d '{"query":"hey"}'
```
it responds with the next action to execute
```
{"next_action": "utter_greet", "tracker": {"slots": {"location": null, "time": null}, "sender_id": "default", "latest_message": {"entities": [], "intent": {"confidence": 0.86341239978552864, "name": "greet"}, "text": "hey", "intent_ranking": [{"confidence": 0.86341239978552864, "name": "greet"}, {"confidence": 0.1212106306737117, "name": "goodbye"}, {"confidence": 0.015376969540759476, "name": "inform"}]}}}
```
Continuing the conversation could be done by telling the bot that the next action `utter_greet` is executed
```
curl -XPOST localhost:5000/conversations/default/continue -d '{"executed_action":"utter_greet", "events": []}'
```
He will again tell us which action we should execute (see [Rasa Core documentation](https://core.rasa.ai/http.html#starting-a-conversation)).

## Enable HTTP for our case
The default HTTP connection above is nice to have but of course we want to the execution of action is done by the bot itself. For this we need to add and change something.

### Changing Rasa Core
First step to enable HTTP is to add the bot.py, you can find in _workstreambot/base_rasa_core/channels_, to your rasa core channels (_venv/lib/python2.7/site-packages/rasa_core/channels_).  
Second you need to replace the run.py (_workstreambot/base_rasa_core_) in _venv/lib/python2.7/site-packages/rasa_core_.

### Start the server
Now we can start the server, of course training the models before is required:
```
python -m rasa_core.run -d project/dialogue -u project/nlu/current -c bot
```
The arguments of the run command are
* `-d` which is the path to the Rasa Core model **(required)**
* `-u` which is the path to the Rasa NLU model **(required)**
* `-c` which specifies the connector we added before **(required)**
* `-o` which is the path to the log file
* `-p` which customizes the port (5002 by default)

### Talking to the bot
Let's greet the bot
```
curl -X POST http://localhost:5002/bot/default/execute?query=hey
```
If the bot is nice he will greet back
```
Hey there!
How can I help you?
```
Of course the bot is able to talk to your friends as well. Changing `default` in the url will change the discussion. The state of the old discussion is saved so you can switch back to it later.  