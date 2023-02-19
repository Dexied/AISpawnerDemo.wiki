* Right-click on an empty space in the Content Browser and select Blueprint

![image](https://user-images.githubusercontent.com/33525453/219907968-3eed6862-2c5d-4dd8-aae4-ad491cc0c049.png)

![line](https://user-images.githubusercontent.com/33525453/219908053-d6eb752a-dde7-42a1-be02-fa9f1253288f.png)

* In the window that appears, find **AISpawnerActor**, then **Select** it.

![image](https://user-images.githubusercontent.com/33525453/219908000-36bb7782-203a-4f16-8c0e-6520d7f72d08.png)

![line](https://user-images.githubusercontent.com/33525453/219908053-d6eb752a-dde7-42a1-be02-fa9f1253288f.png)

* Name it whatever you want. I'll call it **BP_AISpawnerActor**

![image](https://user-images.githubusercontent.com/33525453/219908030-5696fd83-da7f-4e2a-92c9-0207502088c3.png)

![line](https://user-images.githubusercontent.com/33525453/219908053-d6eb752a-dde7-42a1-be02-fa9f1253288f.png)

* Now drag and drop the **BP_AISpawnerActor** to the level

![image](https://user-images.githubusercontent.com/33525453/219908095-0109f363-c860-47b9-8267-9671b675c73e.png)

![line](https://user-images.githubusercontent.com/33525453/219908053-d6eb752a-dde7-42a1-be02-fa9f1253288f.png)

* On the right side of the **Details** panel you will see the **BP_AISpawnerActor** settings, which you can use to adjust the spawning of your AIs 

![image](https://user-images.githubusercontent.com/33525453/219908117-c4e108ac-edc7-4cab-abe8-8e32c8ce5817.png)

![line](https://user-images.githubusercontent.com/33525453/219908053-d6eb752a-dde7-42a1-be02-fa9f1253288f.png)

* Specify in **DetectActorClassess** all classes to which the spawner will react!

![image](https://user-images.githubusercontent.com/33525453/219952033-858041ee-de45-4145-afda-ebbce44cf126.png)

![line](https://user-images.githubusercontent.com/33525453/219908053-d6eb752a-dde7-42a1-be02-fa9f1253288f.png)

* MakeDespawnCheckNearAI - If enabled, an additional check will be called near each AI in the DespawnCheckRadius radius in order for the AIs to be destroyed. If at least one of the DetectActorClassess classes is in this radius, the AI will not be destroyed. This is necessary so that the AIs can live even after they leave the spawner area.

* **DespawnInterval** - the frequency of checking for the destruction of all AI. Do not make this value too small. Usually this value is between 10 and 100.

![image](https://user-images.githubusercontent.com/33525453/219952136-ed947fa3-5856-4d5c-ad72-f9756c276d14.png)

