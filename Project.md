# Dota 2 (Video Game) Fantasy League

## Problem Statement
Create a SPA that implements a Fantasy League for an eSports Videogame

## Description
This project aims to create a fantasy league where users can draft a team from a pool of players and can score points based on the player's performance in every match. Professional dota teams can have between one to nine matches per day. By utilizing the Steam Web API and the Pandascore API, it is possible to create a fantasy league application that provides player, team, match and tournament information.

The application will show leagues, match details, player performances, team stats, upcoming matches and user performance details. It will calculate points based on player performances and provide rankings for all users in a league.

### Domain Objects
The domain objects can be grouped into the following:
1. Teams - Teams are created by users and consist of players and are a part of a league
2. Leagues - Leagues are created by League Managers and consist of other users and their teams
3. Players - Players are picked by users to be a part of their team and participate in matches
4. Matches - Players participate in Matches, users can pick/drop players based on upcoming matches and player performance

### Human users

1. **Users**
Users will be grouped into leagues and will compete with other users in the same league. Users will be able to create teams, select players from a pool, trade players. They will also be able to request to join leagues. Players can be traded with other users or be traded back to the pool. They can also comment on matches and comment on the league page. They will be able to see the upcoming matches for each player. They will also have the privileges of Anonymous Users.

2. **League Manager**
Leagues can be created by any user who will then have the additional role of league manager. The league manager will be able to add/remove users, set team size and team roles, pool of players etc.

3. **Anonymous Users**
These users will be able to browse various leagues, matches and users. They will have to option of registering/logging in and creating/editing profiles.

4. **Admins**
Admins will be able to create/delete/edit leagues. They can delete users and comments. They can edit user details and statistics. They can also ban players ,i.e, make them unavailable from any league.


