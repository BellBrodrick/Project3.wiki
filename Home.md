```diff
-Description
+Documentation:
```
[Design Doc](https://github.com/TBrodrick/Project3/blob/master/Project3DesignDocs/Proposal%20Document.pdf)
```diff
+State of System:
```
Our original idea of building a full RPG while we were all working and going to school full time was a little over ambitious, so we had to reduce or design to a more manageable workload.

The Good:
Overall we built a working RPG that mostly follows our original design. We implemented Battle, Shop, Event, and Rest floors all of which work as we originally intended (with the exception of events, more on that later). Our game design is fairly intuitive with simple designs and choices, but we are now focusing on making the game more focused on when the player decides to change floors rather than combat focused. Our original idea for event floors was to have multiple possible events each with several possible outcomes based on the player's actions. This had to be reduced for time. Now, instead we have one event that allows you to mine gold at the cost of time.

The Bad:
The main part of the game we simplified was how characters functioned. Originally each had several attributes and would level up as the game progressed to get stronger. Instead players now only have health, attack, and defense; and instead of leveling up with xp gained from combat, the players gain power from buying items in shops.

The Ugly:
None of us are art or digital design majors and it felt weird to ask other people to help with homework for a class they weren't in. This means that our sprites and backgrounds were pulled from google, and we did the best we could with what we got. It's not very pretty, but it's serviceable. If we were to release this app to the public, we would need to hire someone to do proper art for us.

```diff
-Documentation:
+Code Documentation:
```
[Link to JavaDoc Index](http://csweb01.csueastbay.edu/~kk9229/Project3JavaDoc/)
```diff
+Scrum
```
![](https://github.com/TBrodrick/Project3/blob/master/Project3DesignDocs/ZenHub.png)
![](https://github.com/TBrodrick/Project3/blob/master/Project3DesignDocs/ZenHub2.png)

Ryan: Item Class Design, Character Class Design, Database lead, Balance Design

Tristan: Code Review, UI and Backend Integration, Database Assist

Jordan: All Floor Classes, Balance Assist

Chongyuan: UI design

Example of the start of a work session:
[Work session](https://youtu.be/bKPhzaQrLFM)

```diff
+Comunications
```
Android Studio:
![](https://github.com/TBrodrick/Project3/blob/master/Project3DesignDocs/ProofOfAndroidStudio.png)

JUnit: 
![](https://github.com/TBrodrick/Project3/blob/master/Project3DesignDocs/JUnitOutput.png)

Git/github: We have a github repository up with multiple commits shown

ZenHub:
![](https://github.com/TBrodrick/Project3/blob/master/Project3DesignDocs/ProofOfZenHub.png)

Slack: We used discord instead
Work session [here](https://youtu.be/bKPhzaQrLFM)
![](https://github.com/TBrodrick/Project3/blob/master/Project3DesignDocs/ProofOfDiscordUse.png)

```diff
-Working and Testing:
+Testing:
```
We have Junit testing in the tests folder for the Item, Character, and various floor classes. After those were tested, the CreateNewGame class (Essentially a driver) was tested by repeated compilation.

```diff
+Work Instances:
```
![Game Start](https://github.com/TBrodrick/SE2020Project3/blob/master/Screenshot_20200430-172654_DungeonCrawlerGame.jpg)
![Game Login](https://github.com/TBrodrick/SE2020Project3/blob/master/Screenshot_20200430-172702_DungeonCrawlerGame.jpg)
![Game Tutorial](https://github.com/TBrodrick/SE2020Project3/blob/master/Screenshot_20200430-172724_DungeonCrawlerGame.jpg)
![Beginning Shop Floor](https://github.com/TBrodrick/SE2020Project3/blob/master/Screenshot_20200430-172734_DungeonCrawlerGame.jpg)
![Shop Floor Equip Screen](https://github.com/TBrodrick/SE2020Project3/blob/master/Screenshot_20200430-172746_DungeonCrawlerGame.jpg)
![Shop Floor Item Purchased](https://github.com/TBrodrick/SE2020Project3/blob/master/Screenshot_20200430-172757_DungeonCrawlerGame.jpg)
![Beginning Battle Floor](https://github.com/TBrodrick/SE2020Project3/blob/master/Screenshot_20200430-172816_DungeonCrawlerGame.jpg)
![Battle Floor Complete Screen](https://github.com/TBrodrick/SE2020Project3/blob/master/Screenshot_20200430-172824_DungeonCrawlerGame.jpg)
![Rest Floor](https://github.com/TBrodrick/SE2020Project3/blob/master/Screenshot_20200430-172917_DungeonCrawlerGame.jpg)
![Mining Event Floor](https://github.com/TBrodrick/SE2020Project3/blob/master/Screenshot_20200430-173046_DungeonCrawlerGame.jpg)
![Game Over Screen](https://github.com/TBrodrick/SE2020Project3/blob/master/Screenshot_20200430-173201_DungeonCrawlerGame.jpg)
```diff
+Database Instance
```
Before Entry
![](https://github.com/TBrodrick/Project3/blob/master/Project3DesignDocs/PreEntryDatabase.png)

As you can see "ForEample" was added with a score of 4
![](https://github.com/TBrodrick/Project3/blob/master/Project3DesignDocs/PostEntryDatabase.png)

```diff
-Demonstration:
```
[Install](https://youtu.be/MRayDZkiArs)
[Demo](https://youtu.be/pUbO1uDECJA)