- [x] User Authorization
  * Back-end validations for signing up and logging in (valid email, password, handle)
  * Use JSON web token for checking an authorized user
  * Store JSON web token in local storage so that our front-end state will be initialized with a user if they are logged in
- [x] User Profiles - CRUD
  * Create user profiles that can be edited (Display name, email, bio, avatar)
  * Profile page can show friendships, friend requests, pending requests and blocked users
  * Can request to add a user on their profile page
- [x] Game Rooms/Tables - CRUD
  * Allow users to create rooms that other players can join before starting the game
  * Live chat with other users in a room
- [x] Game Logic
  * Complete game logic for a single game
  * Game logic works separately from any front-end code
  * Games can be updated through a single route
  * Have demo games to showcase the game and allow an individual user to try out games
- [x] Websockets
  * Real-time game state updates and live chat
  * Lobby and rooms will update whenever a user sits down or leaves

### Bonus Features ###
- [x] Add two additional games for a total of three for users to choose from
- [x] Player Ratings/Elo System
  *  Win/Lose points based on if you won or lost
  *  Elo rating for individual games
	