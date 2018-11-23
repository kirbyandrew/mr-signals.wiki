This page describes how to model the behavior of complete signals using the objects provided by mr-signals.

# Basic 3-state ABS signals

In a simple 3-state ABS signals, each signal protects the block in front of it and the next signal at the end of the protected block.
The signals typically show the following aspects:
Red : Stop - protected block is occupied
, Yellow and Green

[Signal 1]------->(Block 1)------->[Signal 2]------->(Block 2)------->[....]

A table representing the aspect of each signal based on the occupancy status of the protected block and the aspect of the protected head looks like this

| Block occupied | Protected signal aspect | Resultant Signal aspect |
|:---:           |:---:                    |:---:                    |
|      Yes       |         n/a             |            R            |
|      No        |          R              |            Y            |
|      No        |          Y              |            G            |
|      No        |          G              |            G            |

A more complex example

| Block occupied | Protected signal aspect | Resultant Signal aspect |
|:---:           |:---:                    |:---:                    |
|      Yes       |         n/a             |          R<br>R         |
|      No        |        R<br>R           |          Y<br>**R**     |
|      No        |        Y<br>R           |          G<br>**R**     |
|      No        |        G<br>R           |          G<br>**R**     |
|      No        |        R<br>Y           |          Y<br>G         |
|      No        |        R<br>G           |          Y<br>G         |

