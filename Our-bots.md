# Our bots
Currently we have two different bots in development, you can find their [current state](https://github.com/amos-ws17/amos-ws17-proj1/wiki/Our-bots#current-state) below. First let's take a look into training and executing them.

## Get started
Before start training a bot make sure you're in the right location.
* **Weather bot:** _amos-ws17-proj1/workstreambot/weather/_
* **Sightseeing bot:** _amos-ws17-proj1/workstreambot/sightseeing/_
* **Restaurant bot:** _amos-ws17-proj1/workstreambot/restaurant/_

### NLU Training
Now you can start training Rasa NLU:

    python -m rasa_nlu.train -c nlu_model_config.json --fixed_model_name current

The NLU is using the train_full.json in the data folder for training. After you trained the Rasa NLU you will find a new folder called _project/nlu/current_ where the trained models of the NLU are located.

### Core Training
Now let's train the actual bot:

    python -m rasa_core.train -s data/stories.md -d domain.yml -o project/dialogue

How the bot reacts to user input is defined in data/stories.md, resulting dialogues of this reactions are generated in _project/dialogue_.

### Starting the bot
If the NLU and core of the bot are trained it is time to start the bot, this is the command:

    python -m rasa_core.run -d project/dialogue -u project/nlu/current

### Using the NLU only
**Hint:** Using the NLU only is currently not working well

Start the NLU server after NLU training:

    python -m rasa_nlu.server -c nlu_model_config.json

Now it is possible to run commands in the terminal

    curl -XPOST localhost:5000/parse -d '{"project":"nlu","q":"hey"}' | python -mjson.tool

or using your browser: [http://localhost:5000/parse?project=nlu&q=hey](http://localhost:5000/parse?project=nlu&q=hey)

### HTTP instead of command line
If you want to use a HTTP connection instead of command lines here it you find how it's done: [Enable HTTP](https://github.com/amos-ws17/amos-ws17-proj1/wiki/Connect-via-HTTP)  

## Current state

### Weather bot
Currently the bot welcomes you after greeting him

    You: Hey  
    Bot: Hey there!  
    Bot: How can I help you?

He will answer your weather question, for example

    You: What will the weather be in Berlin?
    Bot: I'm on it!
    Bot: Ok let me see what I can find.
    Bot: Yahoo! Weather for Berlin, BE, DE  
    Bot: Condition: Showers  
    Bot: The currrent temperature is 5 degree  
    Bot: Last updated Mon, 20 Nov 2017 06:00 PM CET

and wishes you a nice day if you don't need his help anymore

    Bot: Is there anything more that I can help with?  
    You: No, thanks  
    Bot: Aloha

You can provide two input parameters to the bot to influence the weather search. First parameter is the location the bot should look for, he will ask you for the location if you don't provide one in first place. A valid city name is required like _Berlin_. 

**Hint:** At the moment the bot can only search for weather of cities their name consists of one word, cities like _New York_ are not supported for now.

The second parameter is the date you are looking for. If you don't provide it the bot will look up the current days weather (see above). You can enter the date in the [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format _yyyy-MM-dd_:

    You: What will the weather be in Berlin on 2017-11-22?
    Bot: I'm on it!
    Bot: Ok let me see what I can find.
    Bot: Yahoo! Weather for Berlin, BE, DE on 22 Nov 2017  
    Bot: Condition: Rain
    Bot: The temperature is between 5 and 9 degree

or by asking for a day of the week:

    You: What will the weather be in Berlin next Saturday?
    Bot: I'm on it!
    Bot: ...

The bot remembers the last location and date input, you can simply override it by asking for a different location or day.

[//]: # (### Sightseeing bot)
[//]: # (*Demo chat 1*)
[//]: # (hello)
[//]: # (can you recommend me a monument in berlin?)
[//]: # (i don't like it)
[//]: # (nice i like it)
[//]: # (what's its opening time?)
[//]: # (thanks)

[//]: # (*Demo chat 2*)
[//]: # (hi)
[//]: # (i need some recommendations for outdoor places in berlin)
[//]: # (cheap)
[//]: # (nice)
[//]: # (when is it opened?)
[//]: # (thank you)