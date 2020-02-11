
![spacewar architecture diagram](https://github.com/markcornwell/spacewar/blob/master/doc/spacewar-v4-Page-1.png)

# Overview #
Our system is made up of a set of services that interact with the user through a web browser and each other. The system is composed of decomposed the following components:

## Welcome Server ##
__Function:__ The entry URL for the user.  Visiting this URL sends an App that runs in the user's browser to provide a responsive interface.  

__Notes:__ Because the function of the welcome server is to simply deliver the App, it can be served as static content from an economical cloud service such as Amazon S3.

## Welcome App ##
__Function:__  The welcome app manages the user interface.  Is responsible for rendering the list of games available to the user.  It provides buttons, icons, and panels that the user manipulates to browse, create, and join games.  

__Notes:__ The app functions by manipulating the DOM tree and by communicating out to cloud based services.  We leverage React -- a modern client side javascript framework -- made open source by Facebook.

## Matchmaker Service ##
__Function:__  Manages the pairing of users.  Keeps track of user games created, games joined by other players.  Manages filling in the game cards for play, passes completed cards on to the instance manager, and connects the users to the executing game instances.  The matchmaker serializes its state out to the Game database.  

__Notes:__ This should help it to scale be more resilient.

## Instance Manager ##
__Function:__  Accepts the completed pairings from the matchmaker and starts game instances in containers associated with each pairing.  Instances will persist for a time long as one user is present, but will exit and be removed when both users leave.  

__Notes:__ We separated the instance manager from the Matchmaker as a simplification.  The Matchmaker only needs to concern itself with pairing users.  The Instance manager only needs to concern itself with managing containers for paired users.

## Game Server ##
__Function:__  (Labelled Spacewar Server in the diagram). Manages the physics of the game.  The locations of the ships, physics, movement of missiles, collisions, etc.  Sends the state of the game to the game clients at about 60 frames a second to match the browser refresh rate.  Uses websockets for this communication.  Also receives the commands from the user's controls as communicated by the game clients executing in the browser.  

__Notes:__ The Game Server was originally written in an Object Oriented style.  It was entirely re-written in a functional style for the transition to multiplayer.  It became significantly simpler and shorter as a result.

## Game Database ##
__Function:__ A MongoDB based record of the games both requested and in progress to support the functions of the Matchmaker and Instance Manager.  

__Notes:__ Intent is that the Instance Manager and Matchmaker can be stateless persisting anything they need in the MongoDB.  Also open the way to sharding the data if we need to scale.

## Game Client ##
__Function:__ (Labelled Spacewar Client in the diagram). Manages the rending of the ships on the screen on the reading of the controls.  Accepts the state -- the positions, and orientations of the ships, stars, missiles on the screen and renders them in a canvas element in the browser.  Sends the control positions to the Game Server about 20 to 60 times a second to maintain the feel of direct control of the ships.  

__Notes:__ A protection against cheating, no sensitive game state resides on the clients.  They simply render and sense the controls.  All physics and object locations are maintained on the server safe from unscrupulous clients.

## Docker ##
__Function:__  Manages containerized game clients.  Game client images are started up as needed to support a large population of users.  

__Notes:__ This should be able to about 1000 simultaneous users.  This could scale to 50,000 with proper orchestration.  Containerized services managed by Kubernetes with an ISTIO service mesh is our target architecture for full scale operation.  In this case Docker will need to manage and scale containerized versions of all the services appropriately.  Hence the desire to maintain statelessness much as we can.



