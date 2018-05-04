# The SceneDirector script

***
The scene director is loaded from the start and keeps running for the full duration of the program. It's tasked with changing the face of the robot every once in a while.

It picks a random time between 2 and 10 minutes for each face, then plays a transition, and loads the face.
Once the time is up, another transition is played, and a new (or same) face is loaded.

It also provides developer functions like listening on the function keys (F1-F6) and changing the face to one of the 6 faces, as selected with the function key.