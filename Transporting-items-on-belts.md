# Belts are complicated:
<a href="https://imgur.com/c7Z9k7C"><img src="https://i.imgur.com/c7Z9k7C.png" title="source: imgur.com" /></a>

### Underground?
<a href="https://imgur.com/9YU5SZU"><img src="https://i.imgur.com/9YU5SZU.png" title="source: imgur.com" /></a>

### Which one?
<a href="https://imgur.com/gMg4IPS"><img src="https://i.imgur.com/gMg4IPS.png" title="source: imgur.com" /></a>

### Share lanes?
<a href="https://imgur.com/aVzbSkL"><img src="https://i.imgur.com/aVzbSkL.png" title="source: imgur.com" /></a>

### At which points?
<a href="https://imgur.com/6Tr67rB"><img src="https://i.imgur.com/6Tr67rB.png" title="source: imgur.com" /></a>

### How to choose which variant to use?
<a href="https://imgur.com/K21wBop"><img src="https://i.imgur.com/K21wBop.png" title="source: imgur.com" /></a>

# A simple approach
## Throughput in items per second (ips)
<= 7.5 ips : 1 Yellow Lane  
<= 15 ips : 2 Yellow Lanes / 1 Yellow Belt / 1 Red Lane  
<= 22.5 ips : 1 Red Belt / 1 Blue Lane / 3 Yellow Lanes  
<= 30 ips : 1 Red Belt / 2 Yellow Belts  
<= 45 ips : 1 Blue Belt / 3 Yellow Belts  
Plus multiples in case we need more than 45 ips (some different varieties cut to preserve length). This will determine the minimal belt used. While we need to consider both, different Beltcapacities (modding compatibility, shouldn't be too complex to implement) and, more importantly, the current Stage of the game (technology / tools available), at some point later, for the simple approach, we will ALWAYS use the lowest number (priority 1) and lowest tier (priority 2) of belts possible.
## Pricing for each item
Next we need to come up with a way to describe "cheapness" of belts. We will be using a price per distance model, as that can be used by our pathfinding algorithm later, to compute the cheapest / fastest / shortest path.
[simulation running, please stand by...]
