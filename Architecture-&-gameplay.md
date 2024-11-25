# Architecture
Jack of spades's v0.1 consists of basic client-server architecture.
![Screenshot 2024-11-25 123227](https://github.com/user-attachments/assets/83cd7e85-1a83-4da4-a40c-f13c3a836a74)

## **The server**
Holds user management, authenticates, provides instances of `IJudgeService` for each active game. Basic RESTful API with WebSocket/HTTP client. Built with ASP.NET framework using .NET 8. Using standard RDB MSSQL with EF Core. 

### **HTTP** 
Used mostly for fundamental interaction with each client (authentication, navigation).

### **WebSocket** 
Focused entirely on gameplay. Its purpose is to provide duplex communication channel with the client in order to update the game live.

## **The client**
Built with Unity 2022.3, a mobile 2D application focused entirely on UI/UX. 

# Gameplay
This section aims to describe the flow of single game from end-to-end.

![gameplay flow](https://github.com/user-attachments/assets/5251b978-86a6-4718-95bc-80e9f7967076)

1. Client initiates a new game or join created game. Client side WebSocket client tries to create persistent connection with the server. Once created, game is registered to the DB as active and awaits for others to join.
2. Waiting scene is displayed. Updates every time a player join/leaves.
3. Once the 4th player join, the game switches to 'Playing' state. Main scene shows.
4. Every interaction of a player with game's controls initiates a new WebSocket request to the server.
5. The server resolves the request and instructs what action to be executed to each player. Based on this information different animations may be visualised.
6. Once deal is completed (either 4 passes or all cards are played), the server decides that the deal is over and updates the score. If game is not finished, initiates a new deal.
7. Steps 4-6 repeat until the first team reaches score of 151 or non-capo finish (see rules).
8. Once game is completed, the server rewards winners by updating their balances. _For real-money-rooms TBD_
9. Game is marked as 'Completed' and terminates all WebSocket connections. Redirects players to index.