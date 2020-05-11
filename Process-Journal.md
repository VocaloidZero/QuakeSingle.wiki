# 4/16/2020 - Project Manifesto

***

* [Project Manifesto](https://github.com/VocaloidZero/QuakeSingle/wiki/Project-Manifesto) has been added to detail the overview of the design. 

Lava seems to be speaking to me right now, so I'd like to work with it in some kind of mini hellscape. I want the players to be wary and cautious of where they step while also behind on high alert for any enemies nearby. 

# 4/17/2020- Top Down Map Concept

***
[2D Top Down Map](https://github.com/VocaloidZero/QuakeSingle/wiki/2D-Top-Down-Map) added!
![First attempt](https://i.imgur.com/kwhNEs2.jpg)

I'm thinking that when the player starts out, the room will be fairly normal looking up until the lone button is pressed to unleash the lava and make it so only where they are standing is safe. After witnessing how Martin was able to make things appear/disappear in his Quake map, I thought this mechanic was manageable. From there forward, players will have to be mindful of their steps/jumps as they progress up the broken path. I want to introduce paths (straight forward, ramps, irregular stone path) as well as an enemy separately before making some combos. Interactions with buttons as previously established will remain throughout. 

The biggest thing to work on is the final room with the water tower surrounded by lava and enemies at different height levels. The player will have to activate a button to get the tower running up, run up and off a bridge to dive in, and then have to dodge/kill enemies on the shelves as they escape up. Ideally, once the player reaches the top of the water tower, the level will end. 

# 4/30/2020- Grayboxing and GitHub Issue

***
![Greybox](https://i.imgur.com/1UEY8gE.png)
My grayboxing is nearly finished for the most part; the only thing I have left to do is the final room. I've made and scrapped it about 2 times already and can't seem to come to a setup that I'm happy with so I need to explore that more. As for the rest of the map, I'm playing with the idea of the isolation principal and taking things one step at a time since I imagine this level could be a beginner stage of sorts.

With the majority of my map grayboxed, I went ahead and pushed a commit. The "refreshing repository" has been haunting me all day. I went and tried to do some research of a fix, but didn't quite understand what to do and there were only a few posts with my same problem. Something to do with the logs. I've reached out to someone on Github for a response and waiting for that.

# 4/28/2020- Grayboxing Video

***
[Grayboxing Overview](https://youtu.be/hW7Re1ty32c) video added!

A brief look at the work so far and my ideas going into the level. 

# 5/5/2020- Ups and Downs.

***
My GitHub issue has been resolved, so that's one major thing I don't have to worry about. I was really concerned I'd lose any progress if I were to continue working.

But now I've run into new problems concerning my original idea. When I was having problems raising my lava for the starting room, I went to Martin seeing as how his last level design revolved around raising and lowering floors. As it turns out: liquids turn to solids with the func door trigger. This means my lava at the intro and the water ride at the end are no longer viable. That and I can't have a button trigger two things at once, meaning I can't open a door and raise lava in the same button as far as I know.

Not all is bad... I'm thinking maybe the starting room will establish what used to be/is normal. Opening the door will insinuate the player has activated something that deviates from that norm due to the contrast of the two areas. For the water spout, I can just have it as a platform. To me, that keeps more in line with the the previously established lab and helps connect the two environments. I would've liked the water so there was a contrast of elements and a fun way of finishing a level, but this can work, too. 

Maybe this will turn into a mini hell simulator.  

# 5/6/2020- Functional Entities Video

***
[Functionalities](https://youtu.be/aO2YKzmuduk) video added!

Briefly go over what has changed over the course of the making as I struggle with the trackpad. As I was explaining, I noticed a few errors and have made the necessary adjustments. 

# 5/11/2020- Final Walkthrough Video

***
[Walkthrough](https://youtu.be/oOAFQhM9ISg) video added!

The final product! I also explain any more thought processes behind texturing or changes I made since last video/playtesting.

# 5/11/2020
![Finished layout map](https://i.imgur.com/ODz01Xg.jpg)
Updated the top down view of the map.