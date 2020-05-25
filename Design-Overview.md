# Purpose
This application serves as a central node for clients to connect to in order to play Dungeons and Dwarves: Arena synchronously across the internet. 
## General Features
* Multi-platform through usage of Node JS
* Can be hosted independently as a dedicated server or can connect to a Matchmaking server for authoritative game reporting. 
* Dockerized
* Easily extensible for use as a game server for other real-time games

# How it Works
## Lobby Client
### Notes
Not a great name for this class.
### Responsibilities
Maintains a connection with the Matchmaking (Lobby) Server in order to retrieve game settings and send a game report at the end of the match. Settings include various options that may be applied to the session, but most importantly the player information such as names, ids, etc.
### Protocol Definition
The Lobby Server Interface contains the protocol used between the Game Server and Matchmaking Server. These versions must match for the Game Server to be a valid session host.
## Game Server
### Responsibilities
Listens for Game Client connections and maintains the loose Game State (cached values of player information).
### Protocol Definition
The Game Server Interface contains the protocol used between the Game Server and Game Clients. These version must match for Game Clients to establish authentication and begin participation.