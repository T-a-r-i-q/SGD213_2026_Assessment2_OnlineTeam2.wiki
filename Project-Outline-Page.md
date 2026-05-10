# Project Outline Page
An important aspect of any project is a clear outline of what will need to be done and what the end product will look like. This includes defining the scope of the project, the game direction, the style of the gameplay, characters, and all other key components.

## Project Scope
The current scope for Project BrickBreaker is to create a 2D Platformer with an in-built tile-based level builder, which also includes in-game obstacles, enemies, powerups, and checkpoints. This will be important to keep us on track when it comes to development, as well as keeping the main objectives clear, and to avoid scope creep or the introduction of new ideas that aren't necessary.

## Game Direction
### Level builder
The core component of the game is the tile-based level builder that will allow users to design custom levels using a preset selection of in-game components. These will include terrain blocks, enemies, breakable blocks, checkpoints, powerups, and obstacles. Each component will have base sprites that can be changed later on. There will also be a demonstration level included to show off the game components.

### Damage and Enemies
When it comes to enemies, they will have a simple movement system where they can be set to move left and right between 2 points set in the level editor. They will be able to be killed if the player jumps on top of them, and if they hit the player from any other angle, they will kill the player, which will send them back to their previous checkpoint.

### Powerups
When it comes to power-ups, they will come from destroying the breakable blocks and from killing enemies. There will be four main effects that a player could receive: an Extra Life, Low Gravity, Increased Speed, and Double Jump. For powerups that drop from breakable blocks, these will be able to be preset in the level editor, while any powerups that drop from enemies will be randomised.

### Player
The player will be able to move left and right and will have the ability to jump. The camera will follow the player horizontally through the level; however will not change vertically. The player will be able to destroy the breakable blocks and kill enemies as listed above, which will give them power-ups that affect their characteristics and how they move.





## Client Communications

### Email 1

Job Listing Response - Sunbreak Interactive

To whom it may concern,
Good morning, my name is Tariq Al-Said and on behalf of Sunbreak Interactive we would like to tender an offer in response to your job listing titled Game 1 (The Mario-like side-scrolling platformer). Although we are new developer team, we firmly believe that we have the technical expertise to complete this task well, on budget and within the required timeframe with a technical specification requirement date of 23:59, 10/05/2026.Below is our interpretation of the job requirements and they will be used to form the basis for success criteria for project completion, which are to be agreed upon in a later email.

We have understood that you would like us to primarily focus on the programming aspect of the game with an emphasis on versatile presets (enemies, environmental pieces, alterable pickups and a player controller) you can drag and drop to build stages efficiently.Additionally, you have specified that your primary focus will be on art direction and as such, we would like to confirm that you are happy with us to implement whatever placeholder appearances for the game we would like?

The following are project functionality requirements:

Gameplay type: Side-scrolling platformerPlayer 

character functionality:• Walk• Run• Jump• Be damaged

Items requiring additional discussion to ensure clarity and alignment:

Player damage implies that enemies and/or the environment can cause harm to the player. We are more than happy to cater to both cases. However, are their particular ways in which you envision this occurring?

Possible enemy damage types: On contact, only through attack, projectiles or a combination of the above.

Possible environmental damage: Fall damage (impact), fall damage (fall off screen) spike traps, damage over time hazards (fire / poison) or a combination of the above.

Is there a preferred way you want this information displayed to the player?

Possible health implementation: Health bar, consumable decrease (think sonic with coins), darkening or bloody UI display etc.

How would you like enemies to behave?

Possible options: Linear movement, player tracking, on environmental collision direction change.

Would you like additional lives implemented along with checkpoints to handle respawn?(Yes / No, alternative request)

Are there any additional abilities you would like to implement perhaps through powerups as you have not yet specified what you would like them to be able to do?

Possible additional player functionality:• Double jump• Attack (melee)• Attack (ranged)• Glide• Dive (fall faster)• Climb

How would you like powerups to appear?

Possible powerup implementation: Drop down (falling from above), discoverable (hidden in destroyable objects), enemy drops (on death) or a combination of the above.

Would you like the game design level-based like Mario?(Yes / No, alternative request)

If so, how would you like the level hub to work?

Possible level hub options: Strict progression, backtracking, limited replays.

Please note: Your responses to the above questions will be incorporated into success criteria which will determine successful project completion. In addition, later changes to project requirements may require reductions in the scope of work to ensure completion within the required timeframe, as such it is essential that the scope of works is defined early and requests for changes are communicated promptly. We look forward to your collaboration and are grateful to be able to work with you in achieving a successful project outcome.

Kind regards,
Tariq Al-Said Sunbreak Interactive
--






### Response 1

Job Listing Response - Sunbreak Interactive
Hi Sunbreak Interactive,

Glad to have you onboard for this project.

You're correct that I would like to focus on filling in the environment with as little difficulty as possible. I understand how to open code but would rather not touch it.

Anything I can do to drag-and-drop would be ideal.

For damage I see it in a similar way to the old Mario games. One hit and it's game over. I would like some kind of "Damage" box I can move or add to enemies. The death state should restart the level instantly. Any UI to indicate death has happened would be a great addition if you could do it.

Since it's a one hit type of game no health bar is needed.

Patrolling enemies going back and forth in a straight line would be ideal. If patrol points could be moved inside the scene, I would prefer that.

If you have the time, I would like to see the addition of lives that once depleted restart the entire level. This would also require checkpoints that the player teleports to once a life is lost to a damage box.

No need for additional powerups. I mostly would like to know I can add sprites to the background or characters easily. Although, if you'd like to add any I'd be open to it! (Extra grades)

Please let me know if there's any other questions. I'm looking at this project in the same way as Mario 1,2 or 3.

Thanks!

---

Kind regards,
Arden

### Email 2

Job Listing Response - Sunbreak Interactive
Hello Arden,
My name is Gareth Cheetham, and on behalf of Sunbreak Interactive, I’d like to thank you again for the opportunity to work with you on this project!
Just to make sure we’re on the same page, I’d like to run through our understanding of what this game’s core functionalities are. As an example, the following is a quick rundown of how we understand a typical level to look like:
- The game is a 2D sprite-based side-scroller.
- The player spawns in and can move left, right and can jump within the screen’s boundaries.
- The player must navigate the level’s design, made with plug-and-play prefabs, which currently should just represent impassable terrain and ‘damage’ sources like patrolling enemies or static environmental hazards.
- If a player touches any hazard, they receive some kind of visual feedback and are immediately respawned at the start of the level.
- If the player travels far enough, they can reach a checkpoint where they will respawn at instead.
- A visual indicator will show how many lives the player has remaining.
- The sprites must be easily changed.
Please let us know if this sounds correct, and feel free to change or correct anything we may have misinterpreted from your original brief.
Following this, we have some questions about which specific mechanics you’d like to see in this game, particularly with the heavy inspiration from the first Mario Brother’s trilogy.
1. Would you be looking to deal damage to enemies? Think jumping on Goombas or Koopas in Mario.
2. Are you wanting the camera to scroll with the player like Mario? Or would you be looking to have one static screen with exits that move you to another level like Metroid, or perhaps something in-between like Celeste.
3. As mentioned earlier, our intention is primarily to implement a modular-type architecture for the game to allow for plug-and-play level design. Do you have any objections to this?
4. Do you have an environmental wish list you’d like implemented? Some examples could be custom terrain shapes, moving platforms, spring jumps and destroyable blocks.
5. Lastly, about powerups, we will be looking to implement this system with some rudimentary player enhancements like Player double jump, increased speed, reduced gravity and an additional life.
We look forward to working on this project and thank you for your timely response.
Warm Regards,
Gareth Cheetham
Sunbreak Interactive

### Response 2

Job Listing Response - Sunbreak Interactive
Hi Sunbreak Interactive,

Excellent work! You've detailed everything correctly and to spec. You're correct in everything you've detailed.

To answer your questions:

1. Would you be looking to deal damage to enemies? Think jumping on Goombas or Koopas in Mario.
* This would be great although not necessary (scope pending)

2. Are you wanting the camera to scroll with the player like Mario? Or would you be looking to have one static screen with exits that move you to another level like Metroid, or perhaps something in-between like Celeste.
* I think for the scope of this project sides-crolling, like Mario, is enough. No need for a panning camera that can go up and down.

3. As mentioned earlier, our intention is primarily to implement a modular-type architecture for the game to allow for plug-and-play level design. Do you have any objections to this?
* Sounds great to me!

4. Do you have an environmental wish list you’d like implemented? Some examples could be custom terrain shapes, moving platforms, spring jumps and destroyable blocks.
* I'm looking at mostly a tile based art swap. You can put anything you'd like in there but I would like them to be scaled to the power of two.

5. Lastly, about powerups, we will be looking to implement this system with some rudimentary player enhancements like Player double jump, increased speed, reduced gravity and an additional life.
* Amazing! I'd love to see it. (Any additions like this will be assessed to a higher degree for grades)
---

Kind regards,
Arden

### Email 3

Hello Arden,
My name is Logan Bunk, and I would once again like to thank you for your collaboration on this project. We have created a final summary of the project timeline, and the success criteria.

Project Timeline:

•    Project Brief Received: 16/04/2026

•    First Email Sent:  20/04/2026

•    First Reply Received: 22/04/2026

•    Second Email Sent: 28/04/2026

•    Second Reply Received: 29/04/2026

•    Third Email Sent: 05/05/2026

•    Technical Specification Sent: 10/05/2026

•    Final Handover date: 01/06/2026

Success Criteria:
We have developed a success criteria based on your previous responses and the original brief, if there is anything we missed or shouldn’t be there, please let us know.

•    2D Platformer

•    Horizontal Camera Tracking

•    Player can move left, right, and jump

•    Includes a Tile-Based drag and drop level builder

•    A Demonstration Level

•    Instant Respawn System that sends you to your last checkpoint

•    One hit death system

•    Enemies that patrol between two points

•    Easily swappable sprites

•    (Optional) Enemies can be killed if the player lands on their head

•    (Optional) Four powerups including

-- Extra Life

-- Double Jump

-- Increased Speed

-- Low Gravity


On Behalf of Sunbreak Interactive, we appreciate the opportunity to work on this project and thank you for your quick responses throughout this project. Your clear communication and timely feedback helped ensure that we were able to keep on track and deliver on your expectations. 
If we have missed anything or have misunderstood anything please don’t hesitate to get in touch.

Kind Regards,

Logan Bunk
Sunbreak Interactive

### Response 3

Job Listing Response - Sunbreak Interactive
Hi Sunbreak Interactive,

Thank you for confirming these details. It looks like everything's in order and I'm happy for you to proceed to implementations when ready.

Excellent work!

---

Kind regards,
Arden