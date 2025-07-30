# Welcome to the GameRpg wiki!

## **Summary**
1. Commands & controls.
2. Screenshots and gameplay explanations.
3. Project's structure.
4. Setup for the game.
5. History of the project.
6. Future ideas...

# **1. Commands & controls**

***

To move, you can use the arrow keys on your keyboard. 
* I will add WASD and ZQSD in a future update.

You can move in any direction: Left, up, down, and right.

To be able to play you just have to press SPACE in the title screen. You can pause the game at any moment by pressing the key ESCAPE. To quit pause mode, press again ESCAPE.

If you have a Game Over, press ENTER to quit the game.

***
# **2. Screenshots and gameplay**

***
## The Title screen.

<img width="629" height="470" alt="image" src="https://github.com/user-attachments/assets/378d1472-e6f0-4feb-a4c9-b2b3ea145afd" />

## The Game Board:

<img width="756" height="755" alt="image" src="https://github.com/user-attachments/assets/b50c2e13-c2e9-46b0-b79c-4d25c84716c7" />

* The **player** spawns at the center of the board.
* The **enemies** spawn randomly on the board with the **Sword** item.
* You can see here a **Heal potion**. This heal potion spawns **only** if the player have low Hp.
* At the top right of the screen, more information about the player and the board is displayed.
* You can see here only one enemy. If **all** the enemy are dead, **3** more enemies will **always** spawn randomly with stats based on the player's **level**.

***

## **3. Project's structure**

***

The main project's folder is like this:

<img width="281" height="509" alt="image" src="https://github.com/user-attachments/assets/c982a078-d45b-4578-be2a-2ba45771aeab" />

* **.vscode/** contains Visual studio code stuff.
* **assets/** contains **fonts/** and **images/**.
> **fonts/** contains all the fonts used for texts and **images/** all the textures of the player and other entities.
* The folder **headers/** contains all the headers files __(.h / .hpp)__ for the **src/** folder.
* **include/** is for all the headers file necessary for SDL2.
> same for **lib/**.
* **src/** contains the source code and mains files (.cpp) for the game.
> all others files are necessary for SDL2 or are complements for the game, like the Makefile.

***

# **3. Setup for the game**

***
TODO