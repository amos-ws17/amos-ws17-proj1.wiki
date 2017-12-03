# Connect via HTTP

## Enable HTTP
The default [HTTP connection of Rasa Core](https://core.rasa.ai/http.html) is nice to have but we want extend it a little bit and customize it for our uses.

1. Added the bot.py (_amos-ws17-proj1/workstreambot/base_rasa_core/channels/_) to Rasa Core channels (_venv/lib/python2.7/site-packages/rasa_core/channels_)

2. Replace the run.py (_amos-ws17-proj1/workstreambot/base_rasa_core_) of Rasa Cire (_venv/lib/python2.7/site-packages/rasa_core_)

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
curl -X POST http://localhost:5002/bot/default/execute?query=hey | python -mjson.tool
```
If the bot is nice he will greet back
```
Hey there!
How can I help you?
```
Of course the bot is able to talk to your friends as well. Changing `default` in the url will change the discussion. The state of the old discussion is saved so you can switch back to it later.  