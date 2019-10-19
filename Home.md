#### World
* size: (x, y, z)
    * represents max world size
* nodes: Node[]
    * nodes not covered by fog of war
    * from the players perspective
* players: Player[]
    * minimal player info to build out the world

#### Node
* type: plain, ore, wood, etc?
* location: (x, y, z)
* improvement: Improvement
    * improvement.player determines owner/influence
    * can be empty
* unit: Unit
    * can be empty

#### Improvement
* type: base, mine, barracks, outpost, etc?
* player: Player
    * owner/influence of this improvement

#### Unit
* type: Hilda on Wyvern
    * She is all you need
    * https://i.kym-cdn.com/photos/images/newsfeed/001/536/669/b27.png

#### Player
* No idea...