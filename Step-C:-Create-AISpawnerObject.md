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

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* Now inside your AISpawnerObject you can override several Events.

![image](https://user-images.githubusercontent.com/33525453/219950550-14cebc10-5626-4cd1-85ec-29a0b862fd69.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* NativeOnAILoad - called when the AI is loaded. This Event is called before BeginPlay of your AI, so this is a great place to set all the values from AISpawnerObject to your AICharacter. Your AI is not yet spawned in the world, so only set values during this event.

![image](https://user-images.githubusercontent.com/33525453/219950616-108876c2-2bd1-4b14-835f-f1a220e07b3d.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* NativeOnAISpawned - called when AI has already appeared in the world. AIActor is valid at this time.

![image](https://user-images.githubusercontent.com/33525453/219950697-41964878-a6d1-4012-ab19-72738958dba5.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* NativeOnAISave - called to save your AI Character data. The AI Actor is valid at this time, so you can take data from it and save it to your AISpawnerObject.

![image](https://user-images.githubusercontent.com/33525453/219950896-9d7a452f-40ef-447c-94a8-4f392e4808ba.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* NativeTick is a normal Tick inside your AISpawnerObject, usually used to regulate the respawn of your AICharacter after it has died. But you can think of another purpose for it. 

* By default, NativeTick is disabled. To enable it you must override the NativeIsTickable function.

![image](https://user-images.githubusercontent.com/33525453/219951123-92cc4b43-8fdd-4d90-b713-415b4ef06a0d.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

* NativeIsTickable - with this function you can define when NativeTick will work. By default, NativeTick is disabled. 

* As an example, I made NativeTick work when the AI is not spawn in AISpawnerActor and when the AI died in AISpawnerObject

![image](https://user-images.githubusercontent.com/33525453/219951181-aa29e286-b5d8-49d6-bf35-a0f53393976e.png)

![image](https://user-images.githubusercontent.com/33525453/219951191-3df442c5-24c6-4922-a6bc-691c2c134383.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

There is also the IsReadyToSpawn function, which you can use to determine whether your AI will be spawned or not.

![image](https://user-images.githubusercontent.com/33525453/219951352-0057a67e-4eb6-4f69-9283-1aeca18392ac.png)

![image](https://user-images.githubusercontent.com/33525453/219951360-0394fc47-1270-47b7-9c90-4e36f6ab8757.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

![line](https://user-images.githubusercontent.com/33525453/219949538-4f185dc8-8b5c-406d-9689-019c3d6ac578.png)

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

