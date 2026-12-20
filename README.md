## CS 230: Operating Platforms – The Gaming Room Software Design

**Artifact:** [CS230_GamingRoom_Software_Design_Document.docx](CS230_GamingRoom_Software_Design_Document.docx)

### The client and their requirements
The client was The Gaming Room, a company with an Android-only game called *Draw It or Lose It*, where teams guess puzzles from stock drawings rendered over timed rounds. They wanted to expand it into a web-based game that runs on multiple platforms. Their software requirements were that a game can have one or more teams, each team can have multiple players, game and team names must be unique, and only one instance of the game service can exist in memory at a time. I designed the system and built a Java prototype that met these requirements.

### What I did particularly well
I think I did best at connecting every part of the document back to the client's requirements. The Evaluation table compares Linux, Mac, Windows, and mobile across server hosting, client support, and development tools, and the Recommendations section uses those findings to recommend Linux running in the cloud. I also explained technical topics, like design patterns and memory management, in plain language that a non-technical client could follow.

### How the design document helped with coding
Working through the UML diagram before coding made the code much easier to write. Because the diagram already showed that Game, Team, and Player all inherit from an Entity base class, I knew exactly how to structure the classes. The requirements also told me which design patterns to use: the singleton pattern so only one GameService exists, and the iterator pattern to check for duplicate names before adding a game, team, or player.

### What I would revise
If I could revise one part, I would improve the Evaluation section by adding real cost estimates and comparisons, such as estimated monthly cloud hosting costs for each platform at different player counts. That would give the client concrete numbers to base their decision on, instead of only describing which platforms cost more or less.

### Interpreting the user's needs
I turned each user need into a specific design decision. The need for unique names became the iterator pattern, the need for a single game instance became the singleton pattern, and the need to reach players on any device became a browser-based client-server design with a REST API. Considering the user's needs is important because software that works technically but doesn't solve the client's actual problem is a failure. Designing around their needs also prevents expensive changes later.

### My approach to software design
I approached the design in stages: gathering requirements, identifying design constraints, modeling the classes with UML, evaluating the platforms, and then making recommendations. In the future, I would use the same process, and I would also create user stories, build small prototypes earlier to test ideas, and choose design patterns only when they fit a real problem instead of using as many as possible.
