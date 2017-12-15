# Separation of topics (micro service approach)
Creating a complex dialogue with multiple different topics can be done in two ways. One approach is a big combined dialogue which contains all topics, the other is to create for each topic an own dialogue and connect them to each other as a kind of a micro service.  
The first approach has two major disadvantages:  
* growing complexity of the dialogue means creating thousands of conversation scenarios
* adding new steps into the dialogue can affect multiple topics which means the scenario refactoring of all affected topics

## Creating a topic
The creation of a new dialogue topic requires the creation of several files. As a first step it is recommended to create a dialogue flow chart to define the inputs of a user and the responses of the service even if the diagram is not required for training or execution.  
For training and execution the following files are required:
* domain.yml
* stories.md

Additional to this files training data for NLU is required, add this data to the file _workstreambot/data/nlu_training_data.json_.

>**Note:** In the process of adding training data for the NLU have the constraints for this action in mind. You >can find them below: [Adding NLU training data](https://github.com/amos-ws17/amos-ws17-proj1/wiki/_new#adding->nlu-training-data)

### Folder structure of a topic
Another important aspect of creating a new dialogue topic is the location of files. The folder structure and location of this folder should look like this:

* _workstreambot_
  * _data_
    * _nlu_training_data.json_
  * **\<your dialogue>**
    * **\<data>**
      * stories.md
    * domain.yml

### Adding NLU training data

### Domain and stories

### Customize your response

## Training and execution
Training: `python train.py -d <topic>`  
Execution: `python run.py -d <topic>`
