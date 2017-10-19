# Design
## UML Diagram
![Class Diagram](https://i.imgur.com/mFB6rYq.png)

### Description
Users such as the Admin, League Manager, User and Anonymous User inherit respectively in order to show that each user has the abilities of the previous one available to it  
Each user can join multiple leagues and create **one team per league**. The created team can have players from the  player pool associated to it.  
Player pools are created by league Managers (1 Player pool per league) and can consist of one or more players. Players can be part of multiple player pools (i.e, Multiple Leagues).  
League Managers also create leagues in addition to selecting the player pool.  
Admins can perform admin duties on all objects (avoided associations here to reduce the clutter in the diagram)  
Each League can have only one league manager, one player pool and multiple teams. They also subscribe to matches which are then used to calculate points and provide rankings to each User in the League