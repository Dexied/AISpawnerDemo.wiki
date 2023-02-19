Open your AI folder. It is usually best to create this Blueprint in the same folder as your AI.


* Right-click an empty space in the **Content Browser** and click **Blueprint**

![image](https://user-images.githubusercontent.com/33525453/219949505-768031fb-e9bb-4b9f-a7fb-9373183c10c0.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* Find **AISpawnerObject** here and then click **Select**

![image](https://user-images.githubusercontent.com/33525453/219949603-2cb9eeb6-deab-45df-811f-1cf38c955206.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* Name it whatever you want. In my case I will call it **BP_RedAISpawnerObject**, since my AI is named **BP_RedAICharacter**

It is desirable to create a separate AISpawnerObject for each AI if their data is different, but you can use a single AISpawnerObject if your AIs are identical or the data being saved is the same.

![image](https://user-images.githubusercontent.com/33525453/219949644-694a479e-edf3-4438-afb2-5d1baaf116cd.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* Now open **BP_AISpawnerObject**. In an open Blueprint, you can create variables with which your AI will temporarily store data while it is unloaded.

![image](https://user-images.githubusercontent.com/33525453/219950025-390f3793-8a3f-4642-96a6-42dcdce6aa06.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* Set all your parameters that you want to be publicly accessible to InstanceEditable

* You can also use these parameters as default values. For example, for health, we set the value to 100, so that our AI appears with a default health of 100

![image](https://user-images.githubusercontent.com/33525453/219950131-5930243e-f55c-4f8b-9e06-637d67f7bd46.png)

![image](https://user-images.githubusercontent.com/33525453/219950145-bcca541a-2529-403e-a7dd-92fbfcba4fbf.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* Now click on **ClassDefaults**, there we can find all the settings for our **AISpawnerObject**. After clicking on **ClassDefaults**, you will see the settings in the **Details** panel

![image](https://user-images.githubusercontent.com/33525453/219950167-a684d25e-e4cb-416f-a6cd-10556d932882.png)

![image](https://user-images.githubusercontent.com/33525453/219950206-7af48be5-2a89-4e30-b24f-ce9dff141895.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* Specify in the **AIActorClass** of your AI Character.

* Also specify the **SpawnTransformTag**, in my case I specify **RedAI**

* Also specify in **AIHeight** the height of your **AI Character**. 

![image](https://user-images.githubusercontent.com/33525453/219950297-37ff6399-c099-4516-af38-7ac02c6126ee.png)

