The creation of a new topic dialogue requires the creation of several files. As a first step it is recommended to create a dialogue flow chart to define the inputs of a user and the responses of the service even if the diagram is not required for training or execution.  

For training and execution the following files are required:
* domain.yml
* stories.md
* _nlu_training_data.json_

>**Note:** In the process of adding training data for NLU have the constraints for this action in mind. You can find them below: [Adding NLU training data](https://github.com/amos-ws17/amos-ws17-proj1/wiki/Separation-of-topics-(micro-service-approach)#adding-nlu-training-data)

## Folder structure of a topic
Another important aspect of creating a new topic dialogue is the location of files. The folder structure and location of this folder should look like this:

* _workstreambot_
  * _data_
    * \<nlu_training_data.json>
  * **\<your dialogue>**
    * **\<data>**
      * stories.md
    * domain.yml

## Adding NLU training data
The NLU training data needs to be a combined file with training data of all other dialogues you want to use. For this you need to create a file (_nlu_training_data.json_) in the location _data/_. We recommend you create a file for your dialogue training data only so you can do first test using only your dialogue. If you want to use all dialogues add your data to _data/nlu_training_data_full.json_.  
Combining all training data of dialogues to use is required because the input given by the user needs to be analysed regarding the topic dialogue it belongs to. This is done by the Rasa NLU which at the moment is not able to load multiple training files.  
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

A topic switching intent has a specific naming pattern: `switch_<your dialogue>`  
It is important that the name of the folder, your dialogue is located in, is repeated in the topic switching intent.

### General intent
General intents can exist in different dialogues and don't cause topic switching, because of that the naming is not limited by any constraints except the one: They are not allow to begin with `switch_`, because this could provoke unwanted behavior like topic switching.

>**Note:** Handling general intents from other topic dialogues which are not used by our own should be provided.

## Domain and stories
The creation of domain and stories stays the same like in a one dialogue approach. Here you can find the documentation:
* [Define a domain](https://core.rasa.ai/tutorial_basics.html#define-a-domain)
* [Define stories](https://core.rasa.ai/tutorial_basics.html#define-stories)  
* [Story - Checkpoints](https://core.rasa.ai/stories.html#stories-the-training-data)

## Customize your response
>**Note:** The customization of your response is required because the expected response is of in JSON format.

By default the responses of the service are defined in the _domain.yml_ as `templates`, to customize these it is necessary to create a python file. For more information take a look into [Defining Custom Actions](https://core.rasa.ai/domains.html#defining-custom-actions).  
>**Note:** The message given to `dispatcher` needs to be in JSON format.

# Training and execution
For training and execution the following commands should be executed inside _workstreambot/_ and requires the installations listed in [README](https://github.com/amos-ws17/amos-ws17-proj1/blob/master/README.md).
## Your dialogue only
Training: `python -m train -d <your dialogue> -n <nlu_training_data.json>`  
Execution: `python -m http-service -d <your dialogue>`

## Together with other dialogues
Training: `python -m train -d <your dialogue>+<other dialogue> -n <combined nlu_training_data.json>`  
Execution: `python -m http-service -d <your dialogue>+<other dialogue>`
