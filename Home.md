## Payload Creation
When starting Reternal for the first time no Go payloads have been compiled yet. Visiting the /payloads page will display different payload types with the message that the download is not available.

![payload](https://user-images.githubusercontent.com/34250156/55690451-33c29c00-5992-11e9-9fc3-3229c119a23e.jpg)

Press the hammer button on the left to issue a task to start compiling the payloads. The UI will automatically update the progress bar when an agent has finished compiling. The download buttons will be available when completed. Don't worry, it may take a while for compilation the first time (+- 1 minute).


![payload_done](https://user-images.githubusercontent.com/34250156/55690733-75087b00-5995-11e9-95fc-3721cb6dd156.png)

## ATTCK Navigator
Reternal includes an embedded and modified version of the ATTCK Navigator. Using your authentication token the navigator can dynamically request the tasks status of active agents. This provides a direct overview of all techniques being performed by agents. Techniques in process are coloured yellow and the metadata contains the hostnames of each agent executing the technique.

![navigator](https://user-images.githubusercontent.com/34250156/55690414-a0896680-5991-11e9-9ca4-06ddd622f6bf.jpg)


## Actor Mapping
During installation the MITRE ATTCK matrix will be downloaded and imported. When you create your own mapped technique (reternal-mitre repository) the relationship between actors and MITRE techniques will be visible from the actor page. This overview allows you to directly view what techniques are often used by actors and directly add them to your command recipe.

<img width="1226" alt="actor_mapping" src="https://user-images.githubusercontent.com/34250156/56099791-c5418900-5f11-11e9-8bf9-889765a4d8a9.png">