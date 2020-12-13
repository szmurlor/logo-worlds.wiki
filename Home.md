Welcome to the Logo Worlds wiki!

This project is intended to serve as a stateful simulator of a very simple two-dimensional world. A user can navigate the world with three simple commands: step forward, rotate left and rotate right. The user can also explore the fields which are directly in front of himself. There are currently three types of tiles: grass, sand and wall. The tank (which is a main character of the game) can enter both grass and sand, but the cost of entering the sand is three times greater than the cost of grass.

The simulator is served as a public API form. A user has an individual token to his personal world which he can explore. It is the responsibility of the user to remember his exploration. The API has no functions to remember the exploration state.

One of the ideas how to use this simulator is to distribute personal worlds to a group of students and ask them to implement a program for automatic exploration. One can announce a contest to develop the most efficient algorithm which will explore the whole world in the smallest amount of steps. The other idea is to find all bonus chests. Etc...

The API currently is served under the address: http://edi.iem.pw.edu.pl:30000

Have fun!

<img alt='Logo Worlds Demo' src='https://github.com/szmurlor/logo-worlds/raw/main/web-client/public/world_demo.png' height='200px' />

