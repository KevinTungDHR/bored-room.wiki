At its core Bored Room is a real-time web platform meant to allow for any board game to be easily integrated into it's ecosystem. While games may be played in real-time the data and game state should persist in the database. Unlike simple terminal games which can be run with a loop that waits for user input we will need a way to asynchronously handle the game logic. Here we will implement the state design pattern so that each game always knows what the current phase is and what possible future phases can occur from the current one.

**Backend: MongoDb/Express/Node.js and Socket.io (web-sockets)**

*  Each game will need to be stored as a collection (with data such as player hands, points, resources), while each document will be an individual game being played
*  The game will have a reference to it's game state file which will provide information such as description of the current phase, possible actions, next phases

Technical Challenges:
* Implementing web-sockets for real-time updates to game state as well as live-chat
* Creating a game state management system for each game. 
* Handling games where turns are simultaneous

**Frontend: React/Node.js and Framer Motion (animations)**

* Playing board games online has many negatives seeing as how most people play them for the social interaction and tactile experience. In order to make games feel more alive and like real life we need to create a website that feels responsive to our inputs. 
* Framer motion animations will enable us to try to mimic the feeling of playing a card or shuffling a deck 

Technical challenges:
* Using Framer Motion to create visually clear and lively animations
* Fetching data from our game state logic in order to display what possible actions are available and who the active player is