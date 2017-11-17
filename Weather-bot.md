# Weather bot
The purpose of the weather bot is to answer your questions regarding the past, current or future weather in your town or a place you want to be.

## Current state
Currently the bot welcomes you after greeting him (hey, hello, etc.), he will answer your weather question, for example _What will the weather be in Berlin?_ and wishes you a nice day if you don't need his help anymore.  
You can provide to input parameter to the bot to influence the weather search. First parameter is the location the bot should look for, he will ask you for the location if you don't provide one in first place. You can enter the location by using a city name or German zip code. Second parameter is the date you are looking for. If you don't provide it the bot will look up the current days weather. You can enter the date in the format _dd-MM-YYYY_.  
The bot remembers the last location and date input, you can simply override it by asking for a different location or day.

**Hint:** At the moment the bot is not able to return real weather data, instead he will answer with: _Here's what the wheather looks like_

## Get started
### NLU Training
Now you can start training Rasa NLU:

    python -m rasa_nlu.train -c nlu_model_config.json --fixed_model_name current

The NLU is using the train_small.json in the data folder for training. After you trained the Rasa NLU you will find a new folder called _models/nlu/current_ where the trained models of the NLU are located.

### Core Training
Now let's train the actual bot:

    python -m rasa_core.train -s data/weather_stories.md -d weather_domain.yml -o models/dialogue

How the bot reacts to user input is defined in data/weather_stories.md, resulting dialogues of this reactions are generated in _models/dialogue_.

### Starting the bot
If the NLU and core of the bot are trained it is time to start the bot, this is the command:

    python -m rasa_core.run -d models/dialogue -u models/nlu/current

### Using the NLU only
**Hint:** Using the NLU only is currently not working well

Start the NLU server after NLU training:

    python -m rasa_nlu.server -c nlu_model_config.json

Now it is possible to run commands in the terminal

    curl -XPOST localhost:5000/parse -d '{"project":"nlu","q":"hey"}' | python -mjson.tool

or using your browser: [http://localhost:5000/parse?project=nlu&q=hey](http://localhost:5000/parse?project=nlu&q=hey)