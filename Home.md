# Global: Variables

* Variable(Player): undefined

# State: Start Screen

* Music: Maintheme
* Asset: _Phone/PC Splash_ // unclear at the moment
* Text (Narrator): "Welcome to the debug game. This game is for one player."
* Text (Narrator): "Please make sure the camera is working, please check the zoomlevel and make sure it can see the playfield."
* Text (Narrator): _TBD_


# State: Calibrate Reference Frame

* Text (Narrator): "We have to prepare a few things."
* Text (Narrator): "Please remove all material from the playfield."
* Text (Narrator): "Please wait until you hear this notification bell."
* Sound: Bell
* Sleep: 3sec
* Text (Narrator): "Please empty the board."
* Pause 10sec / grab 2-3 reference frames
* Sound: Bell

# State: Calibrate colors

* Loop:
* Text (Narrator): "Please put now the color calibration card on the playfield."
* Detect: Color calibration card.
* Timeout: 20sec or goto End:
* Text (Narrator): "The color calibration card could not be detected."
* Sleep 2 sec
* Goto Loop:
* End:

# State: End calibrate colors

* Text (Narrator): "Color calibration successful. Please remove the color calibration card."
* Loop:
* Sleep 5
* Detect: Color calibration card.
* Timeout: If not detected go to End:
* Text (Narrator): "Please remove the color calibration card."
* Sleep 2 sec
* Goto Loop:
* End:

# State: Explain rules

* Music: stop
* Text (Narrator): "In this great exiting game you will be an elite soldier. Your mission is to sneak into the enemies control post."
* Text (Narrator): "You will start at a broken bridge."

# State: Detect Players

* Loop:
* Text (Narrator): "Please put your player token on the broken bridge."
* Sleep: 5 sec
* Detect: Token Red, Green, Blue - Goto End
* Timeout:
* Text (Narrator): "No Player detected" Goto Loop
* End:
* Variable(Player): 

# State: Greet player

* Text (Narrator): "Hello soldier (Red)"
* Text (Narrator): "Hello soldier (Green)"
* Text (Narrator): "Hello soldier (Blue)"
* Sleep: 3 sec
* Text (Narrator): "Being a soldier in the arctic base, requires an extraordinary constitution. You start with a stamina of three."
* Sleep: 2 sec
* Text (Narrator): "You also have a superior high-tech gear that includes a jetpack. Please keep in mind that the battery pack only gives you a single round."
* Sleep: 2 sec
* Text (Narrator): "Soldier (Red)"
* Text (Narrator): "Soldier (Green)"
* Text (Narrator): "Soldier (Blue)"
* Sleep: 2 sec
* Text (Narrator): "Please get now a jetpack token and three stamina tokens."
* Sleep: 2 sec
* Random: Current Player

# State: Birdge

* Music: Ice + Wind
* Use Current Player
* Text (Narrator): "Soldier (Red)"
* Text (Narrator): "Soldier (Green)"
* Text (Narrator): "Soldier (Blue)"
* Sleep: 2 sec
* Text (Narrator): "You see a broken bridge. The water in the arctic base is cold."
* Sleep: 2 sec
* Text (Narrator): "You can try swimming in the ice water and spend one of your stamina tokens. You can also use your jetpack."
* Sleep: 2 sec
* Text (Narrator): "Make your decision and put a stamina token or the jetpack token on the playfield."

