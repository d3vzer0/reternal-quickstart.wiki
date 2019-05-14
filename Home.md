## Agent Overview
The main page displays all of the registered agents. By selecting the agent you'll be able to interact with the agent and schedule tasks. The screenshot below displays all of the components with alphabetical identifiers. The following chapters will describe what each individual component does.

<img width="1674" alt="all" src="https://user-images.githubusercontent.com/34250156/57739192-d5848980-76b2-11e9-8c21-6e8b8a491f7a.png">


### Q. History
The History page displays all of the agent's check-in times and dates.
<img width="1393" alt="history" src="https://user-images.githubusercontent.com/34250156/57738663-b84ebb80-76b0-11e9-97b8-fd399da1f10e.png">

### R. Tasks
The tasks page displays all of the executed tasks and to-be executed tasks.
<img width="1404" alt="state" src="https://user-images.githubusercontent.com/34250156/57738732-fc41c080-76b0-11e9-82ba-ffdf58fdb6cc.png">

<img width="1420" alt="images" src="https://user-images.githubusercontent.com/34250156/57738739-02d03800-76b1-11e9-8d6c-343b14c48d48.png">

## B. Terminal
Reternal includes a semi-interactive terminal to quickly schedule commands on a Host. Before being able to use the terminal, select the applicable agents on the main page. The Active Agent selection (F) will allow you to quickly swap between available agents when using the terminal.

<img width="1175" alt="Screenshot 2019-05-15 at 01 46 46" src="https://user-images.githubusercontent.com/34250156/57739298-5479c200-76b3-11e9-97c7-5175d7b7b1db.png">



## L. Payload Creation
When starting Reternal for the first time no Go payloads have been compiled yet. Visiting the /payloads page will display different payload types with the message that the download is not available.

![payload](https://user-images.githubusercontent.com/34250156/55690451-33c29c00-5992-11e9-9fc3-3229c119a23e.jpg)

Press the hammer button on the left to issue a task to start compiling the payloads. The UI will automatically update the progress bar when an agent has finished compiling. The download buttons will be available when completed. Don't worry, it may take a while for compilation the first time (+- 1 minute).


![payload_done](https://user-images.githubusercontent.com/34250156/55690733-75087b00-5995-11e9-95fc-3721cb6dd156.png)

## C. Play Campaign
When you finished configuring a campaign to be executed, press the Play Scenario button (C) at the top menu bar and select a date/time and name for your scenario.

<img width="613" alt="run" src="https://user-images.githubusercontent.com/34250156/57739399-c0f4c100-76b3-11e9-9b25-92abe7c95793.png">

## E. Save Campaign
When you would like to save your configured campaign for next time, press the Save Scenario button (E) at the top menu bar and provide a name for your campaign.

<img width="509" alt="save" src="https://user-images.githubusercontent.com/34250156/57739486-07e2b680-76b4-11e9-9eb4-8ab9f3cfcdd6.png">

## D. Startup Task
You can also decide to execute a configured campaign directly when an agent is seen for the first time. Select the Startup Scenarios button (D) at the top menu bar to order execution when an agent boots up (depending on the platform).

<img width="495" alt="s_startup" src="https://user-images.githubusercontent.com/34250156/57739513-2c3e9300-76b4-11e9-857a-5529ac28d9e4.png">



## A. ATTCK Navigator
Reternal includes an embedded and modified version of the ATTCK Navigator. Using your authentication token the navigator can dynamically request the tasks status of active agents. This provides a direct overview of all techniques being performed by agents. Techniques in process are coloured yellow and the metadata contains the hostnames of each agent executing the technique.

![navigator](https://user-images.githubusercontent.com/34250156/55690414-a0896680-5991-11e9-9ca4-06ddd622f6bf.jpg)


## I. Actor Mapping
During installation the MITRE ATTCK matrix will be downloaded and imported. When you create your own mapped technique (reternal-mitre repository) the relationship between actors and MITRE techniques will be visible from the actor page. This overview allows you to directly view what techniques are often used by actors and directly add them to your command recipe.

<img width="1226" alt="actor_mapping" src="https://user-images.githubusercontent.com/34250156/56099791-c5418900-5f11-11e9-8bf9-889765a4d8a9.png">