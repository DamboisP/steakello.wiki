Steakello est basé sur le célèbre jeu "Othello". Le but du jeu est d'être en possession d'un maximum de case du plateau de jeu en capturant les jetons de l'adversaire. Un joueur possède une case lorsque le jeton posé sur la case est de la couleur du joueur. Chaque joueur a un type de pièce (noir et blanc dans l'exemple). Le jeu commence avec un plateau séparé en 8 sur 8 cases et chaque joueur possède déjà 2 cases. 

![Début jeu](https://github.com/DamboisP/steakello/blob/master/wiki_image_1.png)

Pour caputurer un jeton ou une ligne de jetons, il suffit de le/les englober entre 2 de ses jetons en plaçant un de ses jetons. Donc les 2 jetons doivent être placés de part et d'autre du jeton ou de la ligne de jetons de l'adversaire. Ceux-ci Les jetons englober seront donc capturés. Par exemple, si un joueur place le jeton marqué d'un "*", il capturerait le jeton noir au centre. 

![exemple 1](https://github.com/DamboisP/steakello/blob/master/wiki_image_2.png)

Un joueur peut capturer autant de jetons que possible et dans n'importe quelle direction, même en diagonal. Par exemple, si un joueur plaçait le jeton marqué, il capturerait le jeton en dessous et ceux dans la diagonale en bas à droite. 

![exemple 2](https://github.com/DamboisP/steakello/blob/master/wiki_image_3.png)

Pendant la partie, chaque joueur place UN jeton à son tour. Chaque joueur doit capturer au moins un jetons adversaire par tour. Si cela n'est pas possible, son tour est passé automatiquement. Le jeu se termine lorsque chaque case du plateau de jeu en pleine. Le gagnant est le joueur en possession du plus de case à la fin du jeu. 

Dans notre version, les jetons sont représentés par des steaks soit crus, soit cuits. 

![steaks](https://github.com/DamboisP/steakello/blob/master/Steaks%20(2).png)