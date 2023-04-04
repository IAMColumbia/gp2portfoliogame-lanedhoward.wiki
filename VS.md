# Vertical Slice !!!!! 4/3/2023


## How did you mange dependencies and state in your game?
I tried to manage dependencies by decoupling some of the Unity logic from the POCO logic. 
The Command Input Reader and the different types of attacks are almost entirely POCO.
Almost all of the fighter character logic is run through a single Monobehavior, with calls to POCO classes.

State is used in as many places. Even the Hitboxes have states.
In the FighterMain class, state is managed with FighterState classes that each have their own EnterState(), DoState(), and ExitState() methods.

## What Systems/Patterns are used?
State machine pattern in the fightermain class.
Subclass Sandbox (from GPP) for the FighterStates.
Modified command pattern for the input buffer.
Decorator pattern for GameAttacks to determine the GameAttackConditions that allow them to be executed.

## How is the game structured and why did you structure it like that?
I tried to limit monobehaviors for performance and to limit entry points into the code. So there is really only one monobehavior for the character.

## What still doesn't work, what could work better?
There are still some bugs with using the unity animator.
Also there are still mechanics not implemented yet- blocking, more attacks, cancels.

## Explain limitations if you game has them.
Currently, attacks can only happen with one button. It would not be possible to have an attack that you trigger by pressing two buttons.

## does your structure limit your game
It makes it a bit hard to do the single responsibility principle since the FighterMain has to be able to do a lot of things. 
But it is still only in charge of the Fighter character. 

## How did certain patterns change your structure?
The state machine pattern meant I had to make some different choices about how each state should work.
EX: I decided to combine some similar states, like AirAttack and GroundAttack.

## What dependencies do you have and how do you deal with them
## are the dependencies documented.
Mostly just a lot of things are dependent on the FighterMain class

## Other gotchas that may occur in your game 
A lot of the logic is tied to FighterMain and it is not going to be an easily extensible / subclassable class.
But a little refactoring I think will make it easier.
That way I can add in other characters later (theoretically) (almost certainly not for this class)