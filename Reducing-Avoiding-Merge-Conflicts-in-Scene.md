The Unity scene file (/Assets/Scenes/SampleScene.unity) contains the environment and menu data for our game. It is a large file, and almost all feature additions, removals, or bug fixes will result in changes to the data in the file.

This is a problem for collaborative development, because a merge conflict **will** result unless developers only make their changes successively, rather than concurrently. While there is a merge tool provided by Unity to help alleviate this, I noticed it is not reliable.

Going forward, we should try to use prefabs for all object and feature additions. This will take the information that would otherwise be in the scene file, and package it into a prefab - or a separate file containing scene data. Here's a short example on that:

Here, I have added two super important cubes to the project:

![image](https://github.com/user-attachments/assets/4cec3186-992e-4a0b-98b4-8e05fed0f49e)

Now, I'll make a new empty GameObject by right-clicking on the scene in the hierarchy:

![image](https://github.com/user-attachments/assets/28be6d43-a7cf-4d3c-96b0-1ae08a66b0e0)

Then, I'll rename it, and drag-and-drop my two cube objects under it:

![image](https://github.com/user-attachments/assets/d5ba2b97-cd14-4463-baa8-e378b909b869)

Then, I'll drag-and-drop the GameObject to Assets:

![image](https://github.com/user-attachments/assets/ca034676-d522-4ae0-b189-f906779510a0)

Now, the GameObject Cubez is a prefab! Its data is now stored in /Assets/Cubez.prefab

Finally, I'll just remove the GameObject from the scene hierarchy:

![image](https://github.com/user-attachments/assets/c55ac78c-5f4c-47f9-a1d8-14f7ce67ce82)

This part is important. It means that **no** new data is stored in the scene file, completely eliminating any merge conflicts there.
However, obviously it removes the object(s) from the project, and they're now just stored in the prefab files. This should always be done before committing changes, and you should make note of which prefab(s) contain your changes in the pull request, so future developers can just drag-and-drop your prefabs into the scene.

Periodically, we can add all prefabs to the scene and merge to main.

If this is done consistently, we should have zero merge conflicts and be able to improve the project concurrently.
