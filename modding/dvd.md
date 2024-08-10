The .dvd file contain mission data. The DvdParser object in dvd_parser.py is in charge to read dvd sections from the file bytes stream. A dvd section is always composed as follows:

```
section_name     char[4];
size             int32;
data             bytes[size];
```
Note that `data` always starts with `section_version  int32;`

Here are the different sections of each dvd file (in order):

| section Name | Meaning       | Version<br/>(steam release)  | Contains                           |
|--------------|---------------|------------------------------|------------------------------------|
| MISC         | Miscellaneous | 6                            | Generic parameters                 |
| BGND         | Background    | 4                            | Minimap image                      |
| MOVE         | Movement      | 1                            | Movable areas and obstacles        |
| SGHT         | Sight         | 6                            |                                    |
| MASK         | Mask          | 4                            | Binary masks                       |
| WAYS         | Waypoints     | 1                            |                                    |
| ELEM         | Elements      | 28                           | Actors, enemies, animations, ...   |
| FXBK         |               | 3                            |                                    |
| MSIC         | Music         | 6                            |                                    |
| SND          | Sound         | 7                            |                                    |
| PAT          | Patch         | 10                           |                                    |
| BOND         | Bonds         | 2                            | Trigger lines                      |
| MAT          | Materials     | 4                            | Material area (grass, water, ...)  |
| LIFT         | Lift          | 2                            | Ascend areas (stairs, ladder, ...) |
| AI           | AI            | 2                            |                                    |
| BUIL         | Buildings     | 4                            | Buildings and doors                |
| SCRP         | Scripts       | 1                            |                                    |
| JUMP         | Jump          | 1                            | On horse jump location             |
| CART         | Carts         | 5                            |                                    |
| DLGS         | Dialogues     | 4                            |                                    |


