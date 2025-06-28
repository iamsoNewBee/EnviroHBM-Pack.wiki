Today I finally know how to upload huge files to Github and I happended to fix most of bugs (mainly because of the update of the saltymod. It changed its old itemNames). So it's the first release for the Github!
Then lets see what have I done XD.

The Part 0: Know Yourself
======================================

The Quest Line
--------------

Nothing is quicker than starting with the questbook! For now, I basically finished the first page. It could be seen as the *part 0* because it is about things that you should know *before* you strat entering the world! At the same time, it is also the *clue* running through the whole main line.
here is the quest line for part 0:

![image](https://github.com/user-attachments/assets/3c883c11-4e9b-4e59-86f6-6b444b20a3a9)

The part 0 is called Get to Know Yourself. As you can see, it is individed into 7 parts, which are the things you should concern during all your playtime! They are Tempture, Hydration, Air Quality, Sanity, Somnus, Inventory, Nutrition and your Backhand! Pretty complex, right? Dont worry, they are  *what they should be*. They are just in the line with reality. And with the quest line, you could quickly get to understand them and live easier and better with the development of technology.

Works for Compatibility 
-----------------------
As we must concern about Hydration and Temperture, and so on, every item and block have been specially designed via *CustomProperties* files. Take *vanilla* for exsample, mushroom soup could raise your body temperture and restore moisture now. And you will be thirsty if eating too much bread. Stand on the ice made you feel cold while magma block (backport by ETF) on the contrary. I have tried my best to made every items and blocks (mods or vanilla) effects you in a reasonable way. Although there may be omissions, most of them have been completed (I will keep making repairs at any time in the future).
How's it look like:

![image](https://github.com/user-attachments/assets/0225d9fe-cf93-4ff1-85ff-78eb3fde6ed7)

part of configs:

![image](https://github.com/user-attachments/assets/43f52113-cb2a-48b6-9777-a2e26f64a7ef)

Maybe you have also noticed that the nutrients. Yes, every food provide you with diffirent nution components (as mentioned above)! I configured them all by myself. There are five components: Sugar, Salt, Fruit, Grain, Protein, Vegetable. They are recorded as a percentage.
The gui:

![image](https://github.com/user-attachments/assets/5dd0ac05-0b23-43ac-b3af-13a14d2374de)

My favorite food:

![image](https://github.com/user-attachments/assets/d5cb3205-8e14-426a-88af-4bb2e5e98e92)

Salty food increase your salt in body!

![image](https://github.com/user-attachments/assets/fdfb38be-2f61-4996-9cf5-5cce05a899fa)

Yeah, because of the update of the saltymod, they changed every itemNames! So I have spent a lot time to reconfigured. Finally, everything works well. I almost rewritten all those things!

![image](https://github.com/user-attachments/assets/314a44ba-c0a7-4bc4-b586-4bbeffb49fe1)

Meanwhile, to prevent you from relying too much on one *universal food*, I added SOL for balance. Dont worry, it's the carrot version. So You won't be negatively affected by picky eating.


Things about saltymod compatibility are actually what I shoud say in today's *changelog*. However, this version is not the *first version*. I had done a lot works before. But I didnt write changelogs so that I always forgot what had I done. So I said something that *belongs to the old version* (as a compensation XD). In the next version, I will try to compat those  *Compressed Block* with the spoiling system. For this, I plan to make a simple Mod which add something like a store room where those compressed blocks could be placed (To keep them from expiring). And of course, keep writing the quest line! The part 1 will be about the beautiful and brand-new world. Please look forward :).


