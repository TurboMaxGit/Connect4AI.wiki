Welcome to the GitHub for Connect4AI.
I just uploaded a first beta release. The ten bots are in a continuous full competition. I only implemented rules-based agents at this moment. The rules are:
- random bot: just moves randomly
- random avoider: if opponent can make Connect4, the bot will prevent this
- random grabber: if bot can make Connect4, it will
- grabbavoider: combination of above. This is the equivalent of playing all possible games two layers deep and select the best action to take.
All bots default to a random move if none better is found.

Until now I haven't been able to make a third rule. Any advice appreciated.
 
