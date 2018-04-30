### Thermometers Domain
The Thermometers domain is a domain (technically, a pair of domains) inspired by the Android application Thermometers Puzzles.  In this game (and domain) the player sees a board with overlaid with thermometers of different lengths and orientations, and needs to determine how full or empty each thermometer is based on a set of row/column constraints and the constraint that thermometers must be filled starting from the bulb.  The domain takes place on a 2D grid, and currently  is set up to handle puzzles that are 5 tiles by 5 tiles (A zip folder containing 168,000 premade puzzles is included with the domain for convenience).  Also included is are AI Demonstrators which can solve every board in the included puzzle set, one for each domain (and theoretically, any board which has only one solution). An image of a completed board is below, where red means the tile is filled and bluish white means the tile is marked as empty:
 
![A picture of a completed Thermometers board.](https://www.cs.drexel.edu/~btp36/FullBoard.png)


***

### Complex Thermometers versus Simple Thermometers
This domain is split into two domains: Simple Thermometers (left) and Complex Thermometers (right).  In the Complex Thermometers domain, the entire board can be seen at once.  In the Simple Thermometers domain, however, only a single row or column can be seen at any given time, and the rest of the board is hidden.  It is worth noting that any board which is solvable with the Complex Thermometers representation is also solvable with the Simple Thermometers representation.

![An image of the Simple Thermometers domain.](https://www.cs.drexel.edu/~btp36/SimpleTherms.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![A picture of a completed Thermometers board.](https://www.cs.drexel.edu/~btp36/FullBoard.png)

                        

***

### Constraint Examples: 
Examples of boards which fulfill the constraint that thermometers must be filled from the bulb outwards, but violate the column constraint:

![Thermometers Image](https://www.cs.drexel.edu/~btp36/GoodConstraints1) 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![Thermometers Image 2](https://www.cs.drexel.edu/~btp36/GoodConstraints2)

Examples of boards which have thermometers that have not been filled from the bulb, and therefore have invalid thermometer configurations:

![Thermometers Image 3](https://www.cs.drexel.edu/~btp36/BadConstraints1)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![Thermometers Image 4](https://www.cs.drexel.edu/~btp36/BadConstraints2)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![Thermometers Image 5](https://www.cs.drexel.edu/~btp36/BadConstraints3)

                    


***

### Performance Metric: 
The performance metric for this domain and the reward function for the domain are one in the same - the percentage of constraints satisfied.  There are 3 types of constraints:
1.	Row Constraints - Numbers stating how many tiles in a row must be marked as filled
2.	Column Constraints - Numbers stating how many tiles in a column must be marked as filled
3.	Thermometer Constraints - Thermometers must be filled from the bulb upwards, if filled at all.
Therefore, a 5x5 board will have 5 row constraints, 5 column constraints, and between 5 and  12 thermometer constraints, depending on the board.  The reward function simply determines how many of these constraints have been met and divides that by the total number of constraints, returning the value as a percentage (so a 5x5 board with 10 thermometers on it , where 5 constraints are currently satisfied, would be [5] / [5+5+10] --> [5]/[20] --> 25%  )


***

### Features/Actions:
The Simple Thermometers domain has 14 features (assuming 5x5 boards), representing the current fill of the tiles in that row/column, the thermometers in that row/column,  the number of tiles that should be filled in that row/column, and how many tiles are currently filled, empty, and unknown in that row/column.  The Complex Thermometers domain has 245 features that encode information about the board (as in the Simple Thermometers domain) and what logical rules apply to the board (more information on this in the next section).

The Simple Thermometers domain has 12 actions: Fill a tile in the row/column, mark a tile as empty in the row/column, move to the next row/column, or clear the current row/column and move to the first column/row (respectively).  The Complex Thermometers domain has 75 actions:  Fill a tile, mark a tile as empty, or mark a tile as unknown.


***

 ### Rules for Solving Boards:
This domain originally started as a pet project to write an AI capable of solving Thermometers Puzzles.  It turns out, any board with only one solution can be solved using six simple rules.  This section details those six rules, as well as two more that become necessary when training a learner, and one more to account for the fact that only a single row or column can be seen at a time in the Simple Thermometers domain.

1.	Rest Filled Rule
*	Applies When: The number of unknown tiles in a row or column is equal to the amount of tiles that still need filled in that row or column
*	Action Taken: Mark the rest of the tiles currently unknown as filled.

2.	Rest Empty Rule
*	Applies When: The number of filled tiles in a row or column is equal to the amount of tiles that need filled in that row or column and there is still at least one blank in the row or column.
*	Action Taken: Mark the rest of the tiles currently unknown as empty.

3.	Rest of Thermometer Empty Rule:
*	Applies When: There is an empty tile in a thermometer, with at least one unknown tile after it (after meaning towards the cap not towards the bulb).
*	Action Taken: Mark all unknown tiles after the identified empty tile as empty.

4.	Start of Thermometer Filled Rule:
*	Applies When: There is a filled tile in a thermometer, with at least one unknown tile before it (towards the bulb).
*	Action Taken: Mark all unknown tiles before the identified filled tile as filled.

5.	Thermometer Too Big Rule
*	Applies When: There  is a thermometer which has more tiles left unknown in it than there are tiles that still need filled in the row/column.  In this case, we know at least one tile in the thermometer must be empty, and since it must be filled from the bulb we know the tile closest to the cap must be empty.
*	Action Taken: Mark unknown tiles as empty, starting from the cap, until the rule no longer applies.

6.	Thermometer Partially Filled Rule
*	Applies When: Given a thermometer, the number of tiles that still need filled in its row/column is greater than the number of unknown tiles outside the thermometer in that row/column, and that thermometer has at least one unknown tile in it.  The idea here is that there aren't enough unknown tiles outside the thermometer to meet the row/column constraint, so some tiles in the thermometer must be filled in.  Since thermometers must be filled from the bulb up, we know the unknown tiles closest  to the bulb must be filled in.
*	Action Taken: Mark unknown tiles as filled, starting from the bulb, until the rule no longer applies.

7.	(Complex Thermometers only!) Incorrect Tile Rule
*	Applies When: A tile that is marked as filled or empty has been marked incorrectly -- the solution's fill for that tile does not match its current fill.
*	Action Taken: Change the conflicting tile back to unknown
*	Special Note:  This rule is needed in order to correct any mistakes the learner makes.  Although this means the demonstrator can technically see the solution in the context of this rule, it only uses the solution specifically to apply this rule, and the learner is not given any features corresponding to this rule or that would let it peek at the solution.

8.	(Simple Thermometers only!) Inconsistent Constraint Rule
*	Applies When: A row or column has violated a constraint of the board -- the number of filled tiles in a row/column is higher than the required number of filled tiles in that row/column, or a thermometer's fill is invalid because it is not filled from the bulb up.
*	Action Taken: Set the entire row/column back to unknown and move to the first column/row (respectively).
*	Special Note: This rule is used to correct any mistakes the learner may have made, by detecting any violated constraints and clearing the row/column if one is found.

9.	(Simple Thermometers Only!) Lack of Applicable Rules Rule
*	Applies When: No other rule applies to the current Row/Column
*	Action Taken: Move to the next row/column.  If we are on the last row, move to the first column and if we are on the last column, move to the first row.
*	Special Note: Since this domain only sees part of the board at a time, this rule allows the AI demonstrator to change which part of the board it can see. Without it, only one row/column of the board would ever be seen, making the board unsolvable.


***

### Installation Details:
The repository containing all of the code for the domain is available at https://github.com/Skularach/ThermometersDomain.  Note that the included boards are in a zip folder under "ThermometersDomain/Puzzles/" and will need unzipped and placed in " ThermometersDomain/Puzzles/5x5/" in order to be used.  One library is also required:

WEKA 3.8.0 (other versions may work but are untested), available at https://www.cs.waikato.ac.nz/ml/weka/downloading.html

Grab the jar from this location, and include it in the compilation (in Eclipse, by adding the jar to the build path).
