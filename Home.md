Welcome to the MurderHeCoded wiki!

This application generates a murder story using emerging agents and is part of NaNoGenMo.

Obs! One generated story is included under the temp folder called "Murder over Mars" and its 83063 words long.

The input should be the description/premise of the story,

Phase 1
Generate locations, items and character. Decide who is murderer, victim and detective.

Phase 2
Simulate the story. Each character is an agent that has personality, goals and memory.
The agent can move between locations and execute actions:

MOVE: Specify targetLocationId from the available locations.
TALK: Specify targetAgentId (must be a character currently present in this room) and sharedKnowledge.
SEARCH: Thoroughly investigate the room for clues or hidden items.
ALTER_ENVIRONMENT: Change the room state and leave a traceDescription for others to discover.
MANIPULATE_ITEM: Set targetItemId and interaction (TAKE, DROP, or HIDE).
OBSERVE: Lay low, stay quiet, and observe the surroundings or other people. (COOLDOWN RULE: If you have already observed in this room, OBSERVE is on cooldown! You must choose an active action).
REFLECT: Ponder clues, consider suspicions, or plan next moves internally. (COOLDOWN RULE: Cannot be repeated consecutively).
CASUAL_INTERACT: Blend in with normal conversation or idle social activity.
MURDER: (Only allowed if you are the murderer): Specify targetAgentId and optional weaponItemId with lethal details.
ACCUSE: (Only allowed if you are the detective): Specify targetAgentId and deduction details.
There is also a director agent who is responsible for the dramatic curve. The director injects into the characters template to manipulate them. For example increasing force on the murdere to murder, making the victim more and more paranoid and setting the mood for each scene. The director can also create global events that the character must react to; black out, dinner etc.

So there is on event generated for each location exceot when noone is present.

This will iterate a fixed number of steps or until he murder is resolved.

Phase 3
The editor agent now puts together the events/steps to individual scenes and chooses which scenes should be keept and which is not neccessery.

Phase 4
The writer agent writes the prose for each scene.

What on earth could go wrong with this approach?1

Technincal
I will run this agains my local ollama server.
These are the models I will use
Phase 1: muse-glimmer:latest
Phase 2: gemma4:latest
Phase 3: not decided
Phase 4: richardyoung/hemmingway-1:latest

I will create a JavaFx application so I can step forwards and backwards in time and see the state of everything. I think that would a good debug tool.
