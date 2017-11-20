----------

RASA Core - Supervised learning tutorial
-------------

In this example we will create a restaurant search bot, by training a neural net on example conversations. A user can contact the bot with something close to "I want a mexican restaurant!" and the bot will ask more details until it is ready to suggest a restaurant.
Let's start by cloning the [Github repository of RASA Core] [1] somewhere on the hard disk. After that we should create an examples/ directory
in Python36/Lib/site-packages/. The project folder of the restaurant search bot is in the rasa_core/examples/ directory of the cloned
RASA Core Github repository. Copy the folder restaurantbot/ in Python36/Lib/site-packages/examples/.

**1. Creating the Domain**

Our restaurant domain contains a couple of slots as well as a number of intents, entities, utterance templates and actions.
The domain definition for this example is already in the folder restaurantbot/, which we copied from the Github repository of RASA Core.

Our Domain has clearly defined **slots** (in our case criterion for target restaurant) and **intents** (what the user can send).
It also requires **templates** to have text to use to respond given a certain **action**.

Each of these **actions** must either be named after an utterance (dropping the **utter_** prefix) or must be a module path to an action. 
Here is the code for one of the two custom actions:

	from rasa_core.actions import Action

	class ActionSearchRestaurants(Action):
		def name(self):
			return 'search_restaurants'

		def run(self, dispatcher, tracker, domain):
			dispatcher.utter_message("here's what I found")
			return []
			
The **name** method is to match up actions to utterances, and the **run** command is run whenever the action is called. 
This may involve api calls or internal bot dynamics.

But a domain alone doesn’t make a bot, we need some training data to tell the bot which actions it should execute at what point in time. 
So lets create some stories!

**2. Creating Training Data**

The training data for this example is located in restaurantbot/data/babi_stories.md .Here’s an example conversation snippet:

	## story_07715946
	* _greet[]
	 - action_ask_howcanhelp
	* _inform[location=rome,price=cheap]
	 - action_on_it
	 - action_ask_cuisine
	* _inform[cuisine=spanish]
	 - action_ask_numpeople
	* _inform[people=six]
	 - action_ack_dosearch
	 ...

**3. Training your bot**

We can go directly from data to bot with only a few steps:

1. train a Rasa NLU model to extract intents and entities. Read more about that in the NLU docs.
2. train a dialogue policy which will learn to choose the correct actions.

**NLU model**
To train our Rasa NLU model, we need to create a configuration first. This configuration is already present in
the restaurantbot/nlu_model_config.json.

We can train the NLU model using

	python -m rasa_nlu.train -c nlu_model_config.json --fixed_model_name current
	
This line must be called from the examples/restaurantbot/ folder.

**Dialogue Policy**

Now our bot needs to learn what to do in response to these messages. We do this by training one or multiple Rasa Core policies.
We use the policy that is already defined in the bot.py script inside of restaurantbot/. The policy itself is represented by
the class RestaurantPolicy. The function train_dialogue in the bot.py is used to train the policy. To train the dialogue policy
from command prompt, run

	python bot.py train-dialogue
	
This line must be called from the examples/restaurantbot/ folder.

**4. Start the trained bot**

In order to start the trained bot you need to run

	python bot.py run
	
This line must be called from the examples/restaurantbot/ folder.

----------

  [1]: https://github.com/RasaHQ/rasa_core

----------

RASA Core - HTTP Server
-------------

Before you can use the server, you need to define a domain, create training data, and train a model. 
You can then use the trained model for remote code execution! See [Building a Simple Bot][1] for an introduction.

**Overview**

The general idea is to run the actions within your code (arbitrary language), instead of python. 
To do this, Rasa Core will start up a web server where you need to pass the user messages to. 
Rasa Core on the other side will tell you which actions you need to run. 
After running these actions, you need to notify the framework that you executed them and tell the model about 
any update of the internal dialogue state for that user. All of these interactions are done using a HTTP REST interface.

To activate the remote mode, include

	action_factory: remote
	
within your domain.yml in path/Lib/site-packages/examples/moodbot. When you add the **action_factory** you need to train the NLU model and the
Core model again. If it is not successful, then you should delete the "models" folder and train it again. The training steps are
described in [Building a Simple Bot][1].

**Running the server**

You can run a simple http server that handles requests using your models with

	python -m rasa_core.server -d examples/moodbot/models/dialogue -u examples/moodbot/models/nlu/current -o out.log
	
called from path/Lib/site-packages/ folder.

The different parameters are:

	-d, which is the path to the Rasa Core model.
	-u, which is the path to the Rasa NLU model.
	-o, which is the path to the log file.
	
**Starting a conversation**

You need to do a POST to the /conversation/<sender>/parse endpoint. 
<sender> is the conversation id (e.g. default if you just have one user, or the facebook user id or any other identifier).

	curl -i -XPOST http://localhost:5005/conversations/default/parse -d "{\"query\":\"hello there\"}" (on Windows)
	curl -XPOST http://localhost:5005/conversations/default/parse -d '{"query":"hello there"}' (on Linux/macOS)
	
The server will respond with either a particular next action that you should take or with an "action_listen" response. This
depends on the training of the bot and his domain. The following snippet represents a response from a restaurant search bot:

	{
	  "next_action": "utter_ask_howcanhelp",
	  "tracker": {
		"slots": {
		  "info": null,
		  "cuisine": null,
		  "people": null,
		  "matches": null,
		  "price": null,
		  "location": null
		},
		"sender_id": "default",
		"latest_message": {
		  ...
		}
	  }
	}

The next action that the user should take is "utter_ask_howcanhelp". 
After you finished running the mentioned action, you need to notify Rasa Core about that:
	
	curl -i -XPOST http://localhost:5005/conversations/default/continue -d \
    "{\"executed_action\": \"utter_ask_howcanhelp\", \"events\": []}" (on Windows)
	
	curl -XPOST http://localhost:5005/conversations/default/continue -d \
    '{"executed_action": "utter_ask_howcanhelp", "events": []}' (on Linux/macOS)
	
Here the API should respond with:

	{
	  "next_action":"action_listen",
	  "tracker": {
		"slots": {
		  "info": null,
		  "cuisine": null,
		  "people": null,
		  "matches": null,
		  "price": null,
		  "location": null
		},
		"sender_id": "default",
		"latest_message": {
		  ...
		}
	  }
	}
	
This response tells you to wait for the next user message. 
You should not call the continue endpoint after you received a response containing "action_listen" as the next action. 
Instead, wait for the next user message and call /conversations/default/parse again 
followed by subsequent calls to /conversations/default/continue until you get "action_listen" again.

----------

  [1]: https://core.rasa.ai/tutorial_basics.html#tutorial-basics