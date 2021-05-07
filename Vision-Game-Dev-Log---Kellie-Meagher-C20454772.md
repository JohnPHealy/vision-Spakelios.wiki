I began working with new tiles, built for elevation to give a better sense of depth. I wanted to use this project as a learning opportunity about a new perspective, which in this case is 2D isometric. 

Which resulted in needing 2 tile maps. One as the floor and one as an elevated surface, for walls and crates though I didn't use too much of this primarily because of collision detection issues, Which remained an issue throughout the entire project despite my best efforts. Any detection seemed to be somewhat unstable and varied between different attempts.

![test with new sprites](https://media.discordapp.net/attachments/828690028641124383/831965154815770684/unknown.png)
![test with new sprites](https://media.discordapp.net/attachments/828690028641124383/831966784504201226/unknown.png)

From here I decided to focus on small scenes I could use as showcases of different new skills or scripting. The initial area was to show movement and perspective, as well as being able to pick up collectables. Scene 2 focused on some amount of enemy interaction and more collectables now with responsive UI, consistent through scenes. 

![collectable custom sprite](https://media.discordapp.net/attachments/828690028641124383/832639933528145930/Untitled-1.png)


The final one would be a small area focused on leading the companion to a waypoint and triggering a change to the “healed” sprite. Completing the game. This was also where I focused on triggering animations through scripts, in this case by using OnTriggerCollider2D and comparing tags. 

Eventually leading to additional UI elements such as dialogue boxes. Which proved to be more challenging than expected, with many issues such as text box animations not appearing when triggered, box size changing inexplicably between builds and not being present in unity. Ultimately it worked quite well creating a more definite beginning and end.

![text box](https://media.discordapp.net/attachments/828690028641124383/835970662085951558/actual_pain.gif)

I also added a Start Menu and control screen in response to feedback as the controls were not very clear in playtesting. As well as this I added an end screen to give it a more definitive ending as well as allow for multiple playthroughs without resetting for convenience, as well as an option to close the application from the main menu. All of which is accompanied by custom made music as basic as it may be. 

![start](https://media.discordapp.net/attachments/828690028641124383/834539995624505364/unknown.png)
![end](https://media.discordapp.net/attachments/828690028641124383/834774067831635978/unknown.png)

In further response to feedback I implemented a shooting system as well as a penalty for running into the enemies resetting the scene. Initially I also had a health bar on the enemies but it proved rather complicated and somewhat buggy and I opted to remove it.  Further more the webgl build used for itch seem to have a few issues that did not exist it the pc build version, or even within the unity player itself.

Overall I'm quite proud of it as basic as its level design is, over the year I've come to terms with the fact I'm better suited to filling a level and the nature of its content rather than the layout. Which makes project such as this one quite a challenge when done alone, however I decided that I'd make the most of it and to at least flesh it out more then my previous projects in terms of scripts, interactables and general interactivity. Though perhaps too ambitious in some of my attempts. 

REFERENCES:
https://assetstore.unity.com/packages/3d/environments/2d-pixelart-isometric-blocks-115039 // for tile mapping 
https://opengameart.org/content/magic-blue-fire // for shooting
https://www.youtube.com/channel/UCO8iVbK5YAT_Gmd41WwzJ2w // distorted pixels // code
https://www.youtube.com/channel/UCYbK_tjZ2OrIZFBvU6CCMiA // brackeys // code
https://www.dafont.com/6809-chargen.font // font