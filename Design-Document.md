# Game Design Document: For The Village

## 1. Overview

- Game Title: For The Village
- Genre: God Game, Simulation, Strategy, Religion Simulation
- Target Audience: Players who enjoy god games, simulation games, and strategic decision-making with emergent narratives.
- Game Summary: Players assume the role of a god overseeing the development of villages. They influence these villages through divine actions, earning points through worship. Villages gather resources, level up, and may fracture or engage in conflict. The player must balance helping and hindering villages to maximize their divine influence.

## 2. Gameplay Mechanics

### Core Loop:
- Villagers gather resources (Wood, Food, Stone).
- Villages accumulate resources and level up.
- Player performs divine actions using accumulated points.
- Villages gain or lose worship based on player actions and events.
- Villages may fracture, form new villages, or engage in combat.
- Villages will gain buffs or debuffs on level ups
### Resource Gathering:
- Villagers autonomously gather Wood, Food, and Stone from randomly generated nodes.
- Resource nodes deplete when harvested.
- Players can spawn additional resources using divine actions.
### Village Progression:
- Village levels increase villager capacity.
- Leveling requires escalating amounts of varied resources.
- "Worship" level (-100 to 100) determines point gain/loss.
### Villager Mechanics:
- Villager count is determined by village level.
- Villagers engage in combat; larger villages typically win.
- Villagers can die; villages regenerate population over time.
### Defection and Conflict:
- Negative events or unrest during level-ups can cause village fractures.
- Villages can trade resources, affecting worship levels.
- Attacking villages lowers the loser's worship; the winner's changes based on their existing worship.
### Divine Actions:
- Players spend points to perform actions that help or hinder villages.
- Examples: Resource spawning, natural disasters, blessings, influencing worship.
- Villages may worship false gods, yielding no points.
### Worship:
- Positive worship generates points for the player.
- Negative worship generates no points.
- Trading and combat influence worship levels.
## 3. Game World

### Environment:
- Low-poly, randomly generated terrain.
- Resource nodes spawn randomly.
- Areas suitable for village establishment.
## 4. User Interface (UI)

### Village UI:
- Displays resource levels, village level, villager count, and worship level.
- Shows resource requirements for leveling.
### Divine Action UI:
- Displays available actions and their point costs.
- Provides feedback on action outcomes.
### Resource UI:
- Displays the amount of each resource that the player has spawned.
## 5. Sound and Visuals

- Art Style: Low-poly, primitive-based (initial iterations).
- Sound Design: To be determined.
## 6. Technical Design

- Engine: Unity
- Programming Language: C#
- AI System: Behavior Trees and Finite State Machines.
- Pathfinding: Unity's NavMesh system.
## 7. Future Considerations

- Advanced Divine Actions: More varied and complex god-like powers.
- Village Specializations: Different village types with unique traits.
- Religious Systems: More in-depth religion mechanics, including doctrines and rituals.
- Story Events: Dynamic events that impact the world and villages.
- Multiplayer: Cooperative or competitive god gameplay.
## 8. Win/Lose Conditions

- Win Condition: Reach a target point threshold through village worship.
- Lose Condition: If all villages cease to worship the player, or if the player runs out of points and cannot perform any divine actions.