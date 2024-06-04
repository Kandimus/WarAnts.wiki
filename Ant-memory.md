
Address | Description | Worker | Solder | Queen 
-- | -- | -- | -- | --
1 | Iteration (lo hi) |   |   |  
2 | процент сытости  * 10 | + | + | +
3 | health percentage * 10 | + | + | +
4 | Сargo occupancy percentage * 10 | + |   |  
5 | кол-во видимых своих муравьев |   |   |  
6 | кол-во видимых врагов |   |   |  
7 | кол-во видимых клеток с едой | + |   | +
8 | Count of recieved data | + | + | +
9 | Кол-во рабочих муравьев |   |   | +
10 | Кол-во солдат |   |   | +
11 | Interruption Reason (IR) |   |   |  
12, 13, 14, 15 | Last command (ID, X, Y and Value). |   |   |  
16, 17, 18, 19? | Received data loaded using the LDRD operand |   |   |  
20, 21, 22 | type + health, x and у coordinates of the visible enemy loaded using the LDEN operand | +- | + | +
23 | Reserved |   |   |  
24, 25, 26 | type + satiety , x and y coordinates of the visible ally loaded using the LDAL operator | + | +- | +
27 | Reserved |   |   |  
28, 29, 30 | Count, x and y coordinates of the visible food cell loaded using the LDFD operator| + | - | +
31 | Reserved |   |   |  
32, 33, 34?, 35? | Data for send others ants |   |   |  
36 | Interruption Flags |   |   |  
37..47 | Reserved |   |   |  
48 … N | Permanent ant memory |   |   |  
