JSON-created diseases are new as of DiseaseCraft 2. This new feature allows for modpack/map creators or anyone create/remove diseases for/from their game to create their own diseases for whatever they so choose.

The diseases JSON file is an array of JSON objects with the following properties:

| JSON Property | What It Means | Examples | Default |
| ------------- | ------------- | -------- | ------- |
| name          | This is what the disease is referred to in code | exampleDisease [STRING] ||
| level         | Unused, but is for doctor mob's detection (Doctor mob was removed in 2.2) | 1, 2, 3... [INTEGER] | |
| minVersion    | The minimum version of DiseaseCraft this disease will work on (mostly for preventing new features from causing crashes, set to version created in) | 2.0, 2.1, 2.2 [DOUBLE] | |
| effects       | An array of the effects given every tick from a disease. Positive numbers are potion effects, negative numbers are defined as different effects (including hydrophobia, sneezing, coughing, death, etc.) | 1 (speed), 3 (haste), -4 (death), -3 (hydrophobia) [INTEGER ARRAY] | |
| contracting   | How people are able to get said disease. This is a whole JSON object of its own, making it require its own table | (see other table) | |
| deathRate     | The chance of player's death (if effect -4 exists) out of 100 | 50, 75, etc. [INTEGER] | -1 |
| lore          | What appears on the first page of the medical journal when the disease's tab is open (currently the strings aren't split, so you will need to line break it yourself) | "I was only nine\n years old.\n\nI loved Shrek so much, \nI owned all the movies\n and merchandise..." [STRING] | "" |
| isJoke        | Determined so it would be counted as a joke disease for journal config options | false, true [BOOLEAN] | false |
