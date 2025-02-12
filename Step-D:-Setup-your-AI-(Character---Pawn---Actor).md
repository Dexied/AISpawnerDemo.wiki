Finally, we come to the end of the plugin setup. 

Let's open the Blueprint of our AI. In my case it is **BP_RedAICharacter**

![image](https://user-images.githubusercontent.com/33525453/219952881-9e52adc6-9ee9-4af7-9d64-d536ab47484d.png)

![line](https://user-images.githubusercontent.com/33525453/219952904-8ebd6194-1268-49a5-a53b-3951249b0ea5.png)

* You need to add the two variables AISpawnerActor and AISpawnerObject

![image](https://user-images.githubusercontent.com/33525453/219952899-d243062c-942b-4844-a358-bdc2b45f2899.png)

![image](https://user-images.githubusercontent.com/33525453/219952955-039df839-661a-44ee-94d6-6f095349b254.png)

![image](https://user-images.githubusercontent.com/33525453/219952963-c4f992b5-4395-4c52-b7bd-fdaf33420d60.png)

![line](https://user-images.githubusercontent.com/33525453/219952904-8ebd6194-1268-49a5-a53b-3951249b0ea5.png)

* This is so that in our **AISpawnerObject** we can pass references to our **AISpawnerActor** and **AISpawnerObject** during **NativeOnAILoad**

**(This example code from BP_RedAISpawnerObject)**

![image](https://user-images.githubusercontent.com/33525453/219953019-6351e3d6-71c6-48b0-9c62-5ad80be50a6e.png)


***


* Now, if our AI dies, we have to tell our spawner about it. 

* Inside your AI, you can call the DespawnAI function from the AISpawnerActor variable. This function will automatically call NativeOnDespawnAI and save the data.

![image](https://github.com/user-attachments/assets/e51da8f4-1757-43a1-8d31-a67461b2bf7e)


![image](https://github.com/user-attachments/assets/b4bd9d65-2261-4ae1-a3a6-b6bece12e4ff)


***


You can also save data at any time by calling NativeOnDespawnAI from the AISpawnerObject variable. Usually this is not necessary, because most often it is enough to save data during the DespawnAI function or automatic despawning.

![image](https://github.com/user-attachments/assets/497a767b-2f09-4dd7-9d01-eac30115f40b)


***


That's all. Thank you for your purchase and good luck with it. Regards **dexied**
