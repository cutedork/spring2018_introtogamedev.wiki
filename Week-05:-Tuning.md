### MILESTONE #1 DELIVERABLES (Due by class next Wednesday 3/28) 

Create a new itch.io project (call it Milestone #1 Gameplay Prototype) and make sure it includes the following: 

1. Project name (like an actual title for your game)
2. A 100 word elevator pitch / description of the game 
3. A gameplay video 
4. 2-4 screenshots (or gifs!) of your game 
5. How to play / instructions

Please also include your answers to the following questions (around 100 words per response): 

6. What is the design goal(s) of your game and how was it executed in this gameplay prototype? 
7. What was the most challenging design problem you encountered while making this gameplay prototype? 

Next Wednesday, you will be giving presentations (somewhat more formal check-ins).

Please make sure your Github and project backlog are up to date. 

**Tina**
* Itch.io: https://phantomj.itch.io/milestone-1-gameplay-prototype
* Backlog: https://trello.com/b/hX5VrWMv/coin-madness
* Github repo: https://github.com/JingtianZong/Coin-Madness
* Devlog: https://www.tumblr.com/blog/tinagamedevelopment

**Ren**
* Itch.io: https://kreetin7.itch.io/lexs-project-milestone-1
* Backlog: https://trello.com/b/FUvyymXD/lexs-path-game-backlog
* Github repo: https://github.com/kreetin7/Lex-Path
* Devlog: https://rengamelog.tumblr.com/

**McKay**
* Itch.io: https://mckaygiller.itch.io/kids-learn-by-doing
* Backlog: https://trello.com/b/LkhOWRoV/five-year-old-aesthetic
* Github repo: https://github.com/apollo2ares/learnbydoing
* Devlog: https://mckaygiller.tumblr.com/

Other Responses:

The design goals of my game were to do something a bit different for myself – start with an art style and come up with a game from that, as well as focus on a narrative. I knew I loved platformers and I knew I wanted to make a game with the art style of a little kid, since I love kids and that art style seems feasible for me. I decided to focus on trying to incorporate themes into mechanics, which I did with confusion, through fake platforms, loss, through enemies that restart you, and hope through moving platforms that lift you up.

The most challenging design problem was trying to get the camera to work the way that I wanted it to. I really like the way the camera works in the Megaman games, specifically the way the camera moves into another self contained room and the player pauses. Luckily, Jenny and Chris helped me figure out different problems with it, so thank you guys so much. In the end, I gave the camera box colliders on the edge of the range of the camera. This bug would occur where the camera would bounce between two points if the player hit the edge of the camera while the camera was moving. I fixed this by limiting the player’s movement, and by instantiating new doors.