## Welcome to the Ex2_directed_weighted_graph wiki!

# Pokemon Game 
This is a world of Pokemon and agents, where there are simple Pokemon and rare Pokemon.
Agents want to catch as many Pokemon as possible and of course they prefer the rare ones among them.
Each agent earns points by capturing a Pokemon, if he captured a higher value Pokemon then his points also cost more.
When the agents start the game they are slow but when they start catching Pokemon and their points go up it excites them and they become faster.

# The problem of the game-
1. The Pokemon world is big and there are many ways agents can go, so agents have to choose the shortest way to catch Pokemon.
2. The game has a limited time and the agents want to reach the Pokemon and catch as many of them as possible, without missing a beat.
3. After agents capture a Pokemon, another Pokemon is added to the world at a random location, so after each Pokemon capture the agents have to find the location of the new Pokemon and reach them.

# solution-
**The course of the Pokemon game is divided into stages-**
The first three stages and the last stage are performed in the main class of the game: Ex2.

# How to play? 
**Running the game through "Ex2" class.**

- **Enter your ID number and choose a level for the game.**  
![](https://scontent.ftlv1-1.fna.fbcdn.net/v/t1.0-9/131751473_4190491007634575_3390976447921390446_n.jpg?_nc_cat=100&ccb=2&_nc_sid=730e14&_nc_ohc=ocRjyPTjnXgAX-opBJV&_nc_ht=scontent.ftlv1-1.fna&oh=570e641da89cd4f85253d77193fd69f3&oe=6004B292)
 
- **Start playing:**
![](https://scontent.ftlv1-1.fna.fbcdn.net/v/t1.0-9/131924659_4190532480963761_7792190410330152338_o.jpg?_nc_cat=107&ccb=2&_nc_sid=730e14&_nc_ohc=DtQ7dx9nZpwAX9OaGs8&_nc_ht=scontent.ftlv1-1.fna&oh=a9e6fcf41030493c5d7a1009d85de562&oe=6005C8A1)

# Game solution
## _In stage a:_
We positioned the agents for the first time by the function –.agentsFirstPlaceByValue
First sort the Pokemon according to their value (since there are rare Pokemon whose value is higher and there are those with a lower value)
The position of the agents on the graph was done after sorting the Pokemon, so that after sorting each agent will be assigned to the high value Pokemon.
At this point we used comparator and sort to sort the list of Pokemon that is on the graph.

## _In stage b_:
We have created a way to move the agents in the graph from point to point by the moveAgent function in such a way that they reach each Pokemon that is on the graph with as few moves as possible, but in an efficient way that each agent catches as many Pokemon as possible and its value increases.
In the above function we used the CL_Agentn class through which we get the type of agents. 
And also the CL_Pokemon class, through which we got details about the Pokemon: type, position in the graph, value and more.
And we had to find the best and fastest way for them to get to Pokemon with the lowest distance.
* First, we created a priority queue where we sort the agents by their speeds, to optimize the game score.
* We created a getEdgeClose function where we check for each agent which Pokemon is closest to it and we did this using the DWGraph_Algo class where we used the Dijkstra algorithm to find the shortestpathDist-
which checks what the shortest path is and returns the weight of the rib (dest) and finds the shortest path for each agent. Which is closest to it.
 And there it is sent. 
The location is defined by its side has src, dest)) and dest is the vertex to which it should reach.
* Next, we used the init function which loads the graph, gets the list of agents and by the function we created places them, and the Pokemon positions by the Arena class and places them in the graph.
* We then used the shortestpath function (which is based on the Dykestra algorithm) to save the shortest trajectory and by the chooseNextEdge method to send the agent to his next rib each time as part of the trajectory to the rib the Pokemon is on,
 it calculates for each agent the vertex it needs to reach.
* And so we created the movement of agents and the perception of the Pokemon by them.

## _In stage c_ :
We used the function of calculating the time calcTimeToNextEvent which comes before the move and its purpose is to calculate the delay time between one move and the other move and it works as follows:
She calculates how much time is left for each agent until the next event, that the next event can be either get to the top of his dest or get to the earlier Pokemon of the two.
 Then take the minimum out of all the agents.
 This is the delay time until the next move.
It's better not to miss Pokemon and also so that we do not have to wait for the vertex (and to get to the number itself).
If it's to get to Pokemon - the distance between the agent and Pokemon that is on the same side of it the distance between them the parts of the speed, and we also did double a million - to bring it to a scale that would be possible to work with integers.
And if it's between the agent and the end of the rib - then we took the distance between his postion and the postion of the vertex (dest)
We went through an agent agent and attached the closest Pokemon to him, which no agent has yet caught.

## _In stage d_ :
At this point we created the game entry, the graph display, and the background music, by 4 departments.
The main one among them is the Game_Panel which works in parallel by thred, in this department we implemented methods such as:
*  Game_Panel- We created the graph moment view by image, drawGraph- which shows the graph, 
the vertices on it and the ribs.
 And also: - drawAgants shows the agents by image.
>  drawPokemons- which displays the Pokemon received through the CL_Pokemon class by type, 
and displays each Pokemon by image, according to their value.
 They are divided into three types according to their development, the lowest, medium, charmeleon and most rare Pokemon charmander is a charizard.
>  drawScore- We have created a function which displays the score of each agent above his image.
>  In paint we called all these functions together with the Game_Frame class and created the graph display.
*  In the Game_Frame class we created the display window, the time left for the game, and the stage the game is at.
* Login_gui department We created the entrance to the game,
 by entering a 9-digit ID card and by entering the game stage where you want to play.
* In the music department - we created the music for the game. The music is played in 2 songs, the first when you try to enter the game and the second changes when you manage to enter the game and start playing.

- **Graph view**
![](https://scontent.ftlv1-1.fna.fbcdn.net/v/t1.0-9/131969681_4191772887506387_1955755622629268456_o.jpg?_nc_cat=101&ccb=2&_nc_sid=730e14&_nc_ohc=3KhtnolbOIoAX9Mh00F&_nc_ht=scontent.ftlv1-1.fna&oh=a23f2fb935d2f50f21ad4a905fcd3a5f&oe=6005829F)

## _In stage e_
We created the run function in the Ex2 class that runs the game, 
in which we called all the functions that create the course of the game:
 load the graph, place the Pokemon, the agents, move the agents and allow them to run on the graph and catch Pokemon,
 the music working in parallel by thread.
The other classes of the stage D display work in parallel as the game runs.



|        LEVEL       |    MOVE     |     GRADES |                                                                                                                               
| ------------------ | ----------------       |
|  0                 |  178     |            140     |       
|  1                 |  426 |           521    |                   
|  2                 |  205|           255    |                   
|  3                 |  485 |           867     |                   
|  4                 | 205|            289    |                   
|  5                 |  439 |            598     |                   
|  6                 | 161 |          79    |                   
|  7                 | 401 |           349    |                   
| 8                  |  176 |         125    |                   
|  9                 |  403 |           415    |  
|  10                |  176 |           159    |                  
|  11                | 585 |            1745     |       
|  12                |  160 |          66    |                   
|  13                |  405 |          310    |                   
|  14                |  193 |           110     |                   
|  15                |  379|           287    |                   
|  16                | 190 |           163    |                   
|  17                |  503 |           718     |                   
|  18                | 157 |           40     |                   
| 19                 |  408 |           279     |                   
|  20                |  199 |           145     |                   
|  21                |  410 |           315    |
| 22                 |  209 |           236    |                   
|  23                 |  533 |           752     |                   

                   
                        
