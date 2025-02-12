Open your AI folder. It is usually best to create this Blueprint in the same folder as your AI.


* Right-click an empty space in the **Content Browser** and click **Blueprint**

![image](https://user-images.githubusercontent.com/33525453/219949505-768031fb-e9bb-4b9f-a7fb-9373183c10c0.png)


***


* Find **AISpawnerObject** here and then click **Select**

![image](https://user-images.githubusercontent.com/33525453/219949603-2cb9eeb6-deab-45df-811f-1cf38c955206.png)


***


* Name it whatever you want. In my case I will call it **BP_RedAISpawnerObject**, since my AI is named **BP_RedAICharacter**

It is desirable to create a separate AISpawnerObject for each AI if their data is different, but you can use a single AISpawnerObject if your AIs are identical or the data being saved is the same.

![image](https://user-images.githubusercontent.com/33525453/219949644-694a479e-edf3-4438-afb2-5d1baaf116cd.png)


***


* Now open **BP_AISpawnerObject**. In an open Blueprint, you can create variables with which your AI will temporarily store data while it is unloaded.

![image](https://user-images.githubusercontent.com/33525453/219950025-390f3793-8a3f-4642-96a6-42dcdce6aa06.png)


***


* Set all your parameters that you want to be publicly accessible to InstanceEditable

* You can also use these parameters as default values. For example, for health, we set the value to 100, so that our AI appears with a default health of 100

![image](https://user-images.githubusercontent.com/33525453/219950131-5930243e-f55c-4f8b-9e06-637d67f7bd46.png)

![image](https://user-images.githubusercontent.com/33525453/219950145-bcca541a-2529-403e-a7dd-92fbfcba4fbf.png)

***

* Now click on **ClassDefaults**, there we can find all the settings for our **AISpawnerObject**. After clicking on **ClassDefaults**, you will see the settings in the **Details** panel

![image](https://github.com/user-attachments/assets/c2c74a88-0440-404c-9aae-a915096892f7)

***

* Specify in the **AIActorClass** of your AI Character.

* Also specify in **AIHeight** the height of your **AI Character**. 

* SpawnPointActor - This can be specified in the AISpawnerActor, after you select your AISpawnerObject! You need this to specify a separate spawn point for your AI! Normally this is not required as the spawn points are generated randomly in the navigation area!

![image](https://github.com/user-attachments/assets/630ecfea-957a-4e05-9920-6c48c037f987)


***

* Now inside your AISpawnerObject you can override several Events.

*** Example With Any Thread Tick (multithreaded):

![image](https://github.com/user-attachments/assets/1444325e-8843-4f45-8cbe-b41beb73a067)


*** Example with Game Thread Tick:

![image](https://github.com/user-attachments/assets/06ad6908-102d-4515-a63f-6b35032b22e4)


***


* NativeOnPreSpawnAI - called when the AI is loaded. This Event is called before BeginPlay of your AI, so this is a great place to set all the values from AISpawnerObject to your AICharacter. Your AI is not yet spawned in the world, so only set values during this event.

![image](https://github.com/user-attachments/assets/fdc9905d-efee-4bcd-86cf-c205691b41c5)


***

* NativeOnSpawnAI - called when AI has already appeared in the world. AIActor is valid at this time, and BeginPlay in Spawned AI Actor already called.

![image](https://github.com/user-attachments/assets/50d878e3-b941-4602-ab20-a15ab34816e2)

***

* NativeOnDespawnAI - called to save your AI Character data. The AI Actor is valid at this time, so you can take data from it and save it to your AISpawnerObject. Also you can activate a tick at this time, for example if your AI died we will run a tick that handles the respawn time so that your AI can spawn again in the future!

![image](https://github.com/user-attachments/assets/5763eb9c-d28d-4a3c-a2df-faace5708541)


***

* NativeBeginPlay/NativeEndPlay - are called together with AISpawnerActor BeginPlay and EndPlay!

![image](https://github.com/user-attachments/assets/d71bb42a-73b6-4c46-a86c-9d47478cae3a)


***

* NativeTick - is called in the game thread! It can be enabled with EnableTick function (or EnableTickAsync in multithreading). It can also be disabled with DisableTick (or DisableTickAsync in multithreading)!

![image](https://github.com/user-attachments/assets/1bae1fbf-59cf-4f49-ac68-037a1df82ef2)


***

* NativeTickAnyThread - is called in multithreading! It can be enabled with EnableTickAnyThread (or EnableTickAnyThreadAsync in a multithread). It can also be disabled using the DisableTickAnyThread function (or DisableTickAnyThreadAsync in multithreading)!

![image](https://github.com/user-attachments/assets/ab5066f3-28d0-4cf9-93d0-1401eeaebc08)


You can call AsyncGameThreadEvent to call your Event in GameThread from a multithreaded tick:

![image](https://github.com/user-attachments/assets/8604629d-a292-43c6-8b1a-83b80696c104)

***

* Tick and TickAnyThread are disabled by default. To enable them, you need to call EnableTick/EnableTickAnyThread functions! You can also use EnableTickAsync/EnableTickAnyThreadAsync functions in multithreading! 

![image](https://github.com/user-attachments/assets/135f0677-a955-4340-908b-06d491cc6ad0)

***

There is also the IsReadyToSpawn function, which you can use to determine whether your AI will be spawned or not.

![image](https://user-images.githubusercontent.com/33525453/219951352-0057a67e-4eb6-4f69-9283-1aeca18392ac.png)

![image](https://user-images.githubusercontent.com/33525453/219951360-0394fc47-1270-47b7-9c90-4e36f6ab8757.png)


***
***


Great, we're done setting up our AISpawnerObject, now let's specify it in our AISpawnerActor, which we placed on the level.

* Select your **BP_AISpawnerActor** that you have placed on the level and on the right side of the **Details** panel you will see the settings.

![image](https://user-images.githubusercontent.com/33525453/219951532-abd943d8-934c-4d8a-9965-5f2e845b1160.png)

![image](https://user-images.githubusercontent.com/33525453/219951586-ba6e06d9-2871-4bd5-92b1-0d87df422090.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* In the BP_AISpawnerActor settings, find AISpawnerObjects and add the item.

![image](https://user-images.githubusercontent.com/33525453/219951670-55cfa0aa-d857-4fb4-90e8-0c64bd067ae6.png)

![image](https://user-images.githubusercontent.com/33525453/219951703-297abfc5-44f1-4066-a91e-1e2dcc281abb.png)

![image](https://user-images.githubusercontent.com/33525453/219951727-f6a97568-e607-47fb-b500-26a5ade27474.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

By default, your AI will automatically look for a spawn point within the SpawnRadius. To do this, you need to add a NavMesh to the level. But if you want to specify a specific spawn point for your AI, you can add SpawnTag and SpawnTransform. 

![1s](https://user-images.githubusercontent.com/33525453/219951978-102f80ce-cf9e-4b0f-a11e-0376fa54872d.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

