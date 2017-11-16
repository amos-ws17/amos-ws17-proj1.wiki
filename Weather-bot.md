# Weather bot

## Purpose
The purpose of the weather bot is to answer your questions regarding the past, current or future weather in your town or a place you want to be.

## Get started
### Preparation
1. Make sure you have a working venv and python installed (to be sure check our [First Steps Guide](https://github.com/amos-ws17/amos-ws17-proj1/blob/master/Documenation/Rasa_NLU_first_steps_guide.md))
2. Checkout the master branch: https://github.com/amos-ws17/amos-ws17-proj1.git
3. Start your venv and cd to _amos-ws17-proj1/workstreambot/weather/_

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