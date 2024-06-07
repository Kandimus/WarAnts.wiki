## CFD — Command: Feed

Ant searches the closest food cell and moving there. If the distance between the ant and a food cell to be quality 1 then ant will feed food from this cell. Even if the ant does not arrived to the specified position. If the ant arrived to the specified position then it will find the closest food cell in the readius of 10 cells.

The Queen cannot use this command. The queen must take food only with the help of workers who can feed her.

```asm
cfd p0
cdf <address>
````

The first operators will be the position register or the address of position.

**Flags**

_none_

