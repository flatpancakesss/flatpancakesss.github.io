+++
date = '2026-12-29T13:18:15Z'
draft = false
title = 'End of 2026 Devlog'
thumbnail = 'images/thumbnails/autumn2026devlog.png'
+++

I really like the end of the year, as I feel it's the perfect time for reflection and looking forwards. Actually, when I was younger, I really hated the new year, as I've always been terrified of time passing by. However, in more recent years, I've been able to embrace it as an opportunity to welcome whatever the future may bring.

I ended up skipping an "autumn devlog", which would've been written at the end of November, so that I could write an end-of-year one instead. I mean, think of it this way, if I were to recap the state of development at the end of November, and then do practically the exact same thing again at the end of December, there really wouldn't be a whole lot that had changed! So, I decided to skip the autumn devlog in favour of a larger end-of-year recap.

# Gameplay Updates / Additions

{{< youtube 4wsMJOX1qQU >}}

> As always, this is very early prototype footage, so all assets here are temporary placeholders, or leftovers from Pocket Mirror.

As you can see from the video above, significant progress has been made on building the core gamplay systems! A lot of the general mechanics are in place, and the game is in a somewhat playable state. I'm really happy with the progress, the game is seriously starting to take shape after not even existing at all yet earlier in this same year. There's still more work to be done here with the combat system, such as figuring out how I want to implement crit damage, functional consumable items, status effects, etc, but I hope you can see where the fundamental framework is being built for me to make the rest of the game with.

While not shown in the video, all 5 of the main party members are now functional playable characters too! Each girl has her own unique moveset consisting of Primary, Secondary, Special, and Support. These moves are fully unique on a per-character basis, so each girl's moveset is designed just for them. Additionally, each move has 3 seperate upgrades that each change how the move functions. These upgrades aren't intended to be linear like [ No Upgrades -> Upgrade 1 -> Upgrade 2 -> Upgrade 3 ], its more like an enchantment/modification system where each upgrade is equally valuable but you can only have one selected at a time. If you've ever played a game like Rabbit and Steel and have seen how the gems work in that game, its a similar concept.  

![alt](images/eo2026/moveupgrades.png)

I wont talk about the specific playstyles of each character just yet, I'll do that when their upgrades are finalised so I can also showcase how their upgrades shape their gameplay. I'm still in the process of designing and implementing these variants as there's 80 moves in total (4 moves with 4 variants each per character = 16 move variants per character x 5 characters = 80 move variants), so it'll take me a bit more time to design and debug. 

While a large chunk of recent development time has went towards finalising and fleshing out the combat systems, I've also made a bunch of smaller additions to the overworld, such as roaming behaviour for enemies in the overworld, interactable objects/NPCs, and more.

![alt](images/eo2026/roaming.gif)

## Abyss mode

On that note I've begun work on the Abyss mode. I think I talked about this before, but the idea is to have a sort of sandbox rougelike mode thats seperate from the main story. With the main story being primarily narrative focused with linear progression, I wanted to include a mode with more freedom for enjoying the gameplay systems seperated from the main story.

This is actually what's being played in the video above. Its a smaller experience designed for replayability, where the goal is to reach the end via progressing through proceedurally generated floors of increasing difficulty. At the moment, theres only a sort of "psuedo-random" gameplay loop implemented, in the sense that the chests, start points and end points, and other locales have their own randomised spawn logic but the floor layouts themselves are not randomised as I haven't built logic for proceedural room generation yet. Each time you progress to the next floor, I just shuffle around the placements of the props a little. Somehow none of my friends even noticed that they were playing the same map over and over during playtesting, which IS pretty funny but I'm still going to be adding real generation logic at some point.

I've also been working on an equipment system too. Each character has 3 equipment slots, which can be filled with items that provide a variety of different effects. These items are acquired throughout a run, allowing you to experiment with play combinations and create powerful or silly builds for your units.

Outside of a handful of placeholder items used for testing, the equipment system is still a work in progress. However, it is will become a major part of the gameplay loop in the Abyss mode, where collecting these equipments will be an important part of developing your team, so I'd love to show it off soon alongside those aforementioned character upgrades.

![alt](images/eo2026/dummyitem.png)

For now, equipment is intended to be exclusive to the Abyss. The main story is designed as a linear narrative adventure, so there currently isn't a meaningful system of equipment acquisition as part of its progression. Maybe I could find a way to incorperate the feature into the main story, but I wouldn't count on it right now as I'm intending for it to be a seperate mechanic at the moment.

# Art 

![alt](images/eo2026/cast.png)

Here are the (mostly) finalised character designs for the main cast. I've put all of the rough character design doodles I've made for the game over the months together into one picture. Roselia doesn't have any doodles, so I've just included an actual finished illustration of her instead.

It's really nice to finally see the entire cast of characters together like this. There's still a couple of design quirks I'd like to work out eventually (I'd definitely increase the size of Aria's twintails to more closely match the length of her sister's hair), but I'm really happy with what I've managed to accomplish over a year of teaching myself how to draw and design characters. I've even received a lot of positive feedback about how cute everyone looks, which has made me really happy. I was struggling for months and months trying to get their designs right, so it's really satisfying to finally have a full cast that I'm happy with.

![alt](images/eo2026/boss.png)

And here's something I've only very recently begun working on. This is a prototype design for an enemy character in the game. 

For quite a while, I'd been having issues designing what the major enemies should even be. I've drafted a few common enemies, you know the kind of trash mobs that show up as standard encounters throughout the game, but nothing outside of that so far. I've had the clearest idea for the final boss ever since I actually started development, but if she is the only major encounter then the game would feel like fighting random insignificant enemies for several hours until you eventually reach the finale. That's bad for gameplay, and its bad for the narrative too.

This is going to sound like a random side tangent, but I promise its actually relevant. I watched Avengers Doomsday when it came out, and the way the movie was structured helped me realise what I felt wasn't working about my current draft of the events in the game. The movie is made up of 3 major beats, the incursion during the opening, building the cannons/stopping them from firing, then Thor and Steve vs Doom at the end. I found that the strongest parts of the movie, by far, were the incursion at the beginning, and the fight at the end, with the middle section just not working in the same way for me. Around half of the movie is them trying to shut down these cannons so the world doesnt blow up, and I think it wasn't working for me because of a lack of a "human" element to it. The cannons do not think or feel, they don't have a motive, they're going to blow up because someone pressed a button. When the "enemy" is just a concept/event, rather than a person, I feel like it loses something that the viewer can really get behind. 

This is the exact issue I've been having in my structure. Chapters 4-6 have their planned enemies and major plot beats, but Chapters 1-3 don't have anything but setting up the ending. Something felt wrong about it, I felt like all the "good" stuff was condensed at the end of the game and the first half would feel like doing homework to get to eventually the good part. I didn't want half the game to just be "ok so the girls have to go from point A to point B THEN the fun can happen". It's important to set things up ready for the ending, but the early story shouldn't be ONLY setup, so I'm going to work in some smaller enemy encounters in there too. I realised I'm making a cute girl adventure game... so why not just make the bosses cute girls also?

# Conclusion

2026 has very much been the year of establishing the fundamentals of the project. I've spent the year working on the characters, the game prototype, my drawing skills, etc. Right now, the prototype is in a mostly feature-complete state. I still have some things to add and some changes to make, but for the most part the gameplay prototype is pretty much almost finished. 

![alt](images/eo2026/2024vs2026.png)

As for my drawing, my skills have also improved tremendously as shown above. Over the last 2 years I've been working very very very very very hard at learning to draw and I'm beginning to get somewhere with it now. It is impossible for me to predict what can happen in the future, but given my current rate of progress, I wouldn't be surprised if I was ready to begin making finalised art for the game within another year. 

I think I said it before, but I said I'm not bothering to make any finalised visual assets just yet as there is a lot of programming that still needs to be done and I can simply continue improving my drawing skills in the meantime. Well now a good chunk of the programming groundwork has been done, and the next steps are touches like map design, GUI, VFX, and dialogue scenes. Those things don't require finalised drawings yet of course, but having some placeholder concepts would be seriously handy. I also need to begin planning the visuals of what the physical environments would look like, so some environmental concepts would be great too.

Basically, I made some of the game, and now I need to make more of the game.

Also last time, I said I would've thought of a name for the game by now. I still haven't, sorry ^ ^; I'm pretty bad at naming things, and I want the name to be something I'm really happy with not just any random name I pulled out of my ass. To make a name that's appropriately encompassing of the game in a way I want for it, I think I just need to do a bit more work on the aesthetics and "feel" of the game. That way I can tailor the name to fit the vibes I'm aiming for too, I'll come up with something eventually, I promise :P 

For now, I've taken a small 1-2 week long break from working on the project due to being really busy with work, but with the new year I am going to be back to business as usual!

Thank you for reading and happy new year!