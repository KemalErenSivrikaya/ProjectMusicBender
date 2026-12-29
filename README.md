# Music Bender

A solo, turn-based RPG prototype I built in Unity. The enemy plans its moves first. You have a limited time to queue a response, then the two sets of skills play out against each other.

## One round

[TurnManager](Assets/Scripts/Turn%20System/TurnManager.cs) runs three phases in order.

1. The [enemy](Assets/Scripts/Turn%20System/EnemyTurnHandler.cs) queues one skill per action.
2. The [player](Assets/Scripts/Turn%20System/PlayerTurnHandler.cs) picks skills before the timer runs out.
3. [ClashTurnHandler](Assets/Scripts/Turn%20System/ClashTurnHandler.cs) pairs each response with the next enemy action. Match the enemy’s move to force a draw. A mismatch ends the clash in the enemy’s favor. If the enemy runs out of actions, your remaining skills go through.

I designed the combat around the idea of playing skills to a beat. The current prototype checks skill combinations. Beat timing and the end-of-combat check are still unfinished.

Unity 6000.0.24f1 · C# · [Portfolio](https://kemaleren-dev.netlify.app/)
