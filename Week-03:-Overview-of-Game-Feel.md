[game feel exercise](http://www.foddy.net/mariojumps/)
### JUMP 1: LINEAR 
* Moves up and comes directly back down at the same speed → Linear
* Set height
### JUMP 2: SIMPLE GRAVITY 
* There’s a bit more of a physics component to it 
* Affected by gravity
* looks and feels better but still not proportional 
### JUMP 3: PROPORTIONAL JUMP 
* His height is proportional to the total time you hold the key down for any number of key presses 
* You can’t make him go back up once he’s on his way down (This is what makes it different from a double jump) 
* The idea here is the player has more control, but notice that his style of motion isn't good--it's more like a jetpack
### JUMP 4: ACTUAL JUMP FROM MARIO 
* Also proportional, but you can also press it once 
* Mario actually uses jump 4 in the game
* Uses a period of reverse gravity after an intial burst of speed 
* Not realistic (at all) but proportional and feels good. 
* Not everything should be realistic, things liek this probably need to be arrived at by experimentation (this is super important!!!) 
There’s a period of reverse gravity right after the initial burst of speed 
### JUMP 5: CROUCH AND RELEASE
* Crouch animation 
* You hold down and he crouches down 
* When you release he jumps
* Releasing a key feels different and has different meaning than pressing it. 
### JUMP 6: INPUT DELAY
* latency 
### JUMP 7: RANDOMLY DOESN'T JUMP 
* Inputs need to always do something when you expect it
* As players, we form expectations around inputs 
### JUMP 8: FLOATY 
* Somethings physics needs to be exaggerated to feel good 
* Actions like jumps suspend the player input, and you don't want to do that for a long time 
### JUMP 9: WRONG SOUND  
* Different sound 
* It’s weird that the pitch goes down
* We have cultural expectations about how sound represents actions 
* Rising pitch corresponds to rising motion, not in real life but in games (and in cartoons). 
* Sound is part of game feel 
### JUMP 10: NO ANIMATION 
* Animation doesn’t change 
* It feels different when there's no animation
* It feels more like the ground is kicking him up rather than he's jumping 


## Homework (due Wednesday 2/14):
1. Continue working on core interaction and upload a web build of gameplay prototype to your itch.io account before class next week.
2. Update project backlog.
3. Add GitHub repo.
4. Read [In Praise of Sticky Friction](https://kotaku.com/5558166/in-praise-of-sticky-friction) and use at least 2 keywords from **THE FRICTIONARY** to describe how you want one particular aspect of your game to feel. Add a 100-ish word response below

**Jeremy**
* Backlog: https://trello.com/b/xYV5T8vG/noodle-olympics-intro-game-dev-2018
* Itch.io: https://mejg.itch.io/noodleolympics
* Devlog: https://jeremy-mejg.tumblr.com/
* Github: https://github.com/mejg/Noodle-Olympics

Jerky friction is the only way to make the snakes in Noodle Olympics feel alive. When a player mashes the input keys, the snake should wiggle in a distinctly snake-like way and then spring back into place. 100% of the time, the snake should not actually listen 100% to what you’re telling it to do, even though the physics are deterministic.

Crunch is what you should feel when you bite another snake in Noodle Fight. The injured segment should persist just long enough to resist the unstoppable horse of your powerful snake-jaws before it pops out of existence in a shower of blood. Hopefully this will be fulfilled by giving the weaker segments significantly less health, so that they crunch easier.

**McKay**
* Backlog: https://trello.com/b/LkhOWRoV/five-year-old-aesthetic
* Itch.io: https://mckaygiller.itch.io/kids-learn-by-doing-week-3
* Devlog: https://mckaygiller.tumblr.com/
* Github: https://github.com/apollo2ares/learnbydoing

I think the best friction word to describe my game would be chunky. I purposefully don't want there to be any sort of attack, so sticky friction is probably not the way to go. And, since I'm making a platformer, I want every action and move to be earned - which totally fits under chunky. It's hard to exactly figure out how to accomplish that chunky friction, but I'm hoping one way I can do it is in the actual movements. My game used to be very soupy, and it probably is too soupy still, but I've definitely made some progress towards chunky. Here's hoping I can continue to make that progress!

**Tina**

* Game (itch.io): https://phantomj.itch.io/gameplay-week3
* Backlog: https://trello.com/b/hX5VrWMv/coin-madness
* GitHub repo: https://github.com/JingtianZong/Coin-Madness
* Devlog: https://www.tumblr.com/blog/tinagamedevelopment

Swish when player is chasing the coin. Right now the chasing feels a bit juicy (both the coins and the player moves too fast and fluent). It should feel more sticky - partly by adjusting how the movement control works. The player should probably slow down and take time to predict the route of coins instead of moving restlessly without thinking.

Velcro when a player hit the other player. This should be an instance when a player affects his competitor’s movement for a moment and has the chance to push him into the enemy. Hopefully this will be realized by adjusting how much horse will be added to the competitor and the competitor’s linear/angular drag.

**Ren**

* Game (itch.io): https://kreetin7.itch.io/lexs-path-prototype-3
* backlog: https://trello.com/b/FUvyymXD/lexs-path-game-backlog
* github repo: https://github.com/kreetin7/Lex-Path
* devlog: https://rengamelog.tumblr.com 

Electricity makes the most sense, considering the entire game is about building something and then moving across it. In most of my levels, if you build them right, you get to a point where you can hold down the D button and just fly across the screen to the goal. It's actually entertaining when you do it right (even if you shoot the moon). 

Velcro friction also works, considering a lot of the game is about moving your character across another set of moveable (or moving) objects. There's the moments when the character hits a platform and stops, when you hit a moving platform and you stop but the platform continues on, etc etc.

**Isiah**

* Itch.io: https://zayzizzurp.itch.io/bounce-adventure-week-03-
* Backlog: https://trello.com/b/0Ghy0S0I/bounce-adventure-backlog
* Githup Repo: https://github.com/ZayZizzurp/BounceAdventure

Right now, the biggest friction in my game is probably soupy friction. And while that isn't classified as a "good" swish friction It's what is most present in my game. Right now when you interact with the player, you pull back on the screen, and he launches away. His movement is a bit slippery as if he is sliding down a water slide. This isn't really the feel I want. I envision a pinball-like friction in my game, where the player blasts off wherever you send it.

Another friction that is encountered frequently in my game is crunch. This is found when running into enemies. One hit and instant death. I'm unsure if I want to keep enemies like this. Instead of changing it, I could always add another enemy type in order to add more flavor to my game.

**Logan**

* Itch.io: https://salty68.itch.io/tetris-thing
* Backlog: https://trello.com/b/XVvkeaya/weird-tetris-platformer-thing
* Github Repo: https://github.com/salty58/Tetris-Thing

Chunky is definitely how I would describe the game right now. Right now it's like climbing up a waterfall when placing down tetris platforms to make it to the end point. I'm hoping that obstacles will help enhance that challenge. Right now my best bet is to make the game feel a bit more challenging so it can feel real chunky.

Snappy would be when the tetris piece freezes in place. It's nothing spectacular, and it basically happens immediately. I was hoping to add this mechanic that would make the platform slowly disappear over time, though I'm a little nervous that it would take away the snappy friction.

**Arthur**
* Itch.io: https://applecranberry.itch.io/new-music-game
* Backlog: https://trello.com/b/F3MXAj1h/intro-dev-music-game
* Githup Repo: https://github.com/ArthurCampbell/New-Music-Game

A lot of the frictions in The Frictionary are points of emphasis, or pause, or some kind of disruption to the action. Maybe it’s just the way they’re described. I don’t want there to be a whole lot of disruption in my game, because i don’t want to either overstate each note with emphasis or make each note feel like an effort to play. Having said that, I think there could be a little stick when completing levels -- to add to a sort of “yay!” feeling at the end. I also found the “crispy” friction interesting -- I think if I could make just doodling around with the squares feel softly crispy that might be a good addition to the game: “Delicious . . . and spontaneous, though at the same time . . . meaningful and soothing”

**Zaiyun**
* Itch.io: https://linzaiyun.itch.io/subwaykiller
* Backlog: https://trello.com/b/vk59alf1/subwaykiller
* Githup Repo: https://github.com/linzaiyun/subway-
 Right now the friction in my game is mainly used by the passengers. After player push space bar, they will be kicked away. I think "Clicky" is the word to describe this kind of friction. Because it only happens after you kick. 
Another word for it is probably soupy, the passenger after kicked will kind of glide on the platform. So that is may be the soupiness of the friction

**Ajali** 
* Itch.io: https://she-minty.itch.io/herbert-prototype (it doesn't work on itch.io for some reason... again... but works on Unity...) 
* Backlog: https://trello.com/b/elptOODk/herberts-adventures
* Githup Repo: https://github.com/azh225/herbertprototype

Right now I think my game mostly leans towards the "Snappy" side with maybe a bit of "Chunky"? Currently, I have 'X' set to attack, and the enemy instantly gets destroyed, which I guess is pretty snappy. At the same time the only way for this to happen is for you to charge at the enemy with X held down, so maybe there's some crunch there. For the most part I think I'm kind of okay with this feeling, but I may try to experiment with other ways in which I could handle interactions with the enemies that might feel better.  

