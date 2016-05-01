The project is generally based on the MVC-concept, but it seperates the layers more strict.

#### base frame ####
The lowest layer consists of the packages util + observer, which contains the basically constants and the observer which keeps all the UI's up to date at the same time.
The util-package contains useful static methods which are often used in the controllers and it also contains the different states to describe the game.

#### model ####
The model layer includes the most important components of the game battleship like ship, player, board and gamefield.

#### controller ####
The controller layer includes all the functions which are necessary to make the game playable, which means this is the brain of the game.
It is seperated in several parts. (Just like a brain :smile:) It has a:

* ShipController
  * Controls several controllers. Is the counterpart for the master controller when there is a ship which should be placed on the field. So it's needed in the place states. It consists of: 
  * BorderController
    * Is needed in a PLACE-State. This is where the controller checks if the ship, which should be placed in that specific state, exeeds the field-border
  * CollisionController
    * Also needed in a PLACE-State to check if there are collisions between the ships which are already on the field and the ship which should be placed
* ShootController
  * Controls the whole shoot logic. So with it you can shoot on a players board and it tells you if you hit a ship or missed all of them
* WinController
  * Controls another subcontroller. Basically it checks if a player has won or lost.
  * DestroyedController
    * Is needed while playing the real game. After each turn or shot the Controller checks if there is a player in the game who only posses destroyed ships

That were all the subcontroller with a very specific task. Now we needed the master. The one who brings all the controllers together and manages them:
* MasterController
  * As mentioned he controlls all the controller above. So he is the only one which has an interface to the outer world. An UI only has to communicate with him. Also he manages the state-machine which describes the current state of the game.
* MasterDecoratorController
  * A special version of the MasterController. It only logs a message to the console before and after each function call. Internally it uses the MasterController above.


#### view ####
The view layer contains usually all the different UI's of our game. In our specific case there are for now only three of them. All of them only interchange with the MasterController.

* **TUI**
    * The text unit interface allows you to play the game on the terminal

* **GUI**
    * The graphical unit interface to play the game without a console.
    * currently deactivated to use a WUI

* **WUI**
    * To see the code for the WUI you can go for this [Repository](https://github.com/mosauter/WT_Battleship)
    * if you just want to see how it looks like when it's running you can look [here](https://mfpbattleship.herokuapp.com/)

#### persistence ####
* **CouchDB**
    You need to insert the following views in your CouchDB server:
    * Design document _design/IgameSave view name find_all_by_player
        `function(doc) {
           emit(doc.player1ID, doc);
           emit(doc.player2ID, doc);
         }`
    * Design document _design/IgameSave view name find_game_by_players
        `function(doc) {
           emit([doc.player1ID, doc.player2ID], doc);
           emit([doc.player2ID, doc.player1ID], doc);
         }`