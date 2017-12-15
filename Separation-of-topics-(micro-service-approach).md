Creating a complex dialogue with multiple different topics can be done in two ways. One approach is a big combined dialogue which contains all topics, the other is to create for each topic an own dialogue and connect them to each other as a kind of a micro service.  
The first approach has two major disadvantages:  
* growing complexity of the dialogue means creating thousands of conversation scenarios
* adding new steps into the dialogue can affect multiple topics which means scenario refactoring for all affected topics

# Creating a topic dialogue
The creation of a new topic dialogue requires the creation of several files. As a first step it is recommended to create a dialogue flow chart to define the inputs of a user and the responses of the service even if the diagram is not required for training or execution.  
For training and execution the following files are required:
* domain.yml
* stories.md

Additional to this files training data for NLU is required, add this data to the file _workstreambot/data/nlu_training_data.json_.

>**Note:** In the process of adding training data for NLU have the constraints for this action in mind. You can find them below: [Adding NLU training data](https://github.com/amos-ws17/amos-ws17-proj1/wiki/_new#adding->nlu-training-data)

## Folder structure of a topic
Another important aspect of creating a new topic dialogue is the location of files. The folder structure and location of this folder should look like this:

* _workstreambot_
  * _data_
    * _nlu_training_data.json_
  * **\<your dialogue>**
    * **\<data>**
      * stories.md
    * domain.yml

## Adding NLU training data
The NLU is the only combined part in this approach. The reason for this is that the input given by the user needs to be analysed regarding the topic dialogue it belongs to. This is done by the Rasa NLU which at the moment is not able to load multiple training files.  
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

### Topic switching intent
>**Note:** The training data must contain a topic switching intent for your dialogue otherwise the user cannot use it.

A topic switching intent has a specific naming pattern: `inform_<your dialogue>`  
It is important that the name of the folder, your dialogue is located in, is repeated in the topic switching intent.

### General intent
General intents can exist in different dialogues and don't cause topic switching, because of that the naming is not limited by any constraints except the one: They are not allow to begin with `intent_`, because this could provoke unwanted behavior like topic switching.

>**Note:** Handling general intents from other topic dialogues which are not used by our own should be provided.

## Domain and stories
The creation of domain and stories stays the same like in a one dialogue approach. Here you can find the documentation:
* [Define a domain](https://core.rasa.ai/tutorial_basics.html#define-a-domain)
* [Define stories](https://core.rasa.ai/tutorial_basics.html#define-stories)  
* [Story - Checkpoints](https://core.rasa.ai/stories.html#stories-the-training-data)

## Customize your response
By default the responses of the service are defined in the _domain.yml_ as `templates`, to customize these it is necessary to create a python file. For more information take a look into [Defining Custom Actions](https://core.rasa.ai/domains.html#defining-custom-actions).

# Training and execution
Training: `python train.py -d <your dialogue>`  
Execution: `python run.py -d <your dialogue>`
