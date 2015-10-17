JSON-created diseases are new as of DiseaseCraft 2. This new feature allows for modpack/map creators or anyone create/remove diseases for/from their game to 

| JSON Property | What It Means | Examples |
| ------------- | ------------- | -------- |
| name          | This is what the disease is referred to in code | exampleDisease [STRING] |
| level         | Unused, but is for doctor mob's detection (Doctor mob was removed in 2.2) | 1, 2, 3... [INTEGER] |
| minVersion    | The minimum version of DiseaseCraft this disease will work on (mostly for preventing new features from causing crashes, set to version created in) | 2.0, 2.1, 2.2 [DOUBLE] |
| effects       | An array of the effects given every tick from a disease. Positive numbers are potion effects, negative numbers are defined as different effects (including hydrophobia, sneezing, coughing, death, etc.) | 1 (speed), 3 (haste), -4 (death), -3 (hydrophobia) [INTEGER ARRAY] |
| contracting   | How people are able to get said disease. This is a whole JSON object of its own, making it require its own table | (see other table) |
