
Address | Description | Worker | Solder | Queen 
-- | -- | -- | -- | --
1 | Iteration (lo hi) |   |   |  
2 | процент сытости  * 10 | + | + | +
3 | health percentage * 10 | + | + | +
4 | Count of food in the cargo | + |   |  
5 | кол-во видимых своих муравьев |   |   |  
6 | кол-во видимых врагов |   |   |  
7 | кол-во видимых клеток с едой | + |   | +
8 | Count of recieved data | + | + | +
9 | Кол-во рабочих муравьев |   |   | +
10 | Кол-во солдат |   |   | +
11 | Interruption Reason (IR) |   |   |  
12, 13, 14 | Последняя команда ID, X, Y. Если ее не изменить, то муравей продолжит исполнять ее |   |   |  
15 | Reserved |   |   |  
16, 17, 18?, 19? | Received data loaded using the LDRD operand |   |   |  
20, 21, 22 | type + health, x, у of nearest enemy loaded using the LDEN operand | +- | + | +
23 | Reserved |   |   |  
24, 25, 26 | type + satiety , x, y, ближайшего союзника. Загруженного через LDA | + | +- | +
27 | Reserved |   |   |  
28, 29 | x, y координата еды. Загруженного через LDFD | + | - | +
30..31 | Reserved |   |   |  
32, 33, 34?, 35? | Data for send others ants |   |   |  
36 | Interruption Flags |   |   |  
37..47 | Reserved |   |   |  
48 … N | Permanent user memory |   |   |  
