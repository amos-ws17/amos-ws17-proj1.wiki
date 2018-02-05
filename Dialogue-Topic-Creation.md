The creation of a new topic dialogue requires the creation of several files. As a first step it is required to set up a folder structure for the new dialogue topic.

* _workstreambot_
  * _data_
    * **\<nlu_training_data.json>**
  * **\<your_new_dialogue>**
    * **data**
      * **stories.md**
    * **domain.yml**
    * **\<action.py>**

>**Required:** The name of _your_new_dialogue_  is not allowed to consists of any white spaces.

>**Required:** Inside _your_new_dialogue_ folder a _data_ folder must exist.

>**Required:** The correct naming of _stories.md_ and _domain.yml_ is required.

>**Note:** Creating a dialogue flow chart to define the inputs of a user and the responses of the service is recommended but not required.

# Adding NLU training data
The NLU training data needs to be a file with the combined training data of all dialogues you want to use. For this you need to create a file (_nlu_training_data.json_) in the location _data/_. If you want to use all dialogues add your data to _data/nlu_training_data_full.json_.

>**Note:** Creating a file which contains only _your_new_dialogue_ NLU training data is recommended for testing.

Combining all training data of dialogues to use is required because the input given by the user needs to be analysed regarding the topic dialogue it belongs to before even choosing the topic itself. This is done by the Rasa NLU which at the moment is not able to load multiple training files.  
A training data sample is composed of `text`, `intent` and `entities`. A more detailed explanation you can find here: [Preparing the training data](http://nlu.rasa.ai/tutorial.html#preparing-the-training-data)

```
{
  "text": "show me chinese restaurants",
  "intent": "restaurant_search",
  "entities": [
    {
      "start": 8,
      "end": 15,
      "value": "chinese",
      "entity": "cuisine"
    }
  ]
}
```

The decision which dialogue the user input belongs to is done on basis of the `intent`, it distinguishes between two kinds:
* Topic switching intent
* General intent

## Topic switching intent
>**Required:** The training data must contain a topic switching intent for _your_new_dialogue_ otherwise the user cannot use it.

A topic switching intent has a specific naming pattern: `switch_<your_new_dialogue>`  
It is important that the name of the folder, your dialogue is located in, is repeated in the topic switching intent.

## General intent
General intents can exist in different dialogues and don't cause topic switching, because of that the naming is not limited by any constraints except the one: They are not allow to begin with `switch_`, because this could provoke unwanted behavior like topic switching.

# Domain and stories
The creation of domain and stories you can find the documentation:
* [Define a domain](https://core.rasa.ai/tutorial_basics.html#define-a-domain)
* [Define stories](https://core.rasa.ai/tutorial_basics.html#define-stories)  
* [Story - Checkpoints](https://core.rasa.ai/stories.html#stories-the-training-data)

# Customize your response
>**Required:** The customization of your response is required because the expected response is JSON format.

By default the responses of the service are defined in the _domain.yml_ as `templates`, to customize these it is necessary to create a python file (_action.py_). For more information take a look into [Defining Custom Actions](https://core.rasa.ai/domains.html#defining-custom-actions).  

>**Note:** The message given to `dispatcher` needs to be JSON format.

# Training and execution
For training and execution the following commands should be executed inside _workstreambot/_ and requires the installation listed in [Getting started](https://github.com/amos-ws17/amos-ws17-proj1/wiki#getting-started).

## _your_new_dialogue_ only
Training: `python -m train -d <your_new_dialogue> -n <nlu_training_data.json>`  
Execution: `python -m http-service -d <your_new_dialogue>`

## Together with other dialogues
Training: `python -m train -d <your_new_dialogue>+<other_dialogue> -n <combined nlu_training_data.json>`  
Execution: `python -m http-service -d <your_new_dialogue>+<other_dialogue>`