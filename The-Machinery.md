### The Machinery

----------

  

* [Software Structure](#Software-Structure)

* [Game Mechanics](#Game-Mechanics)

* [Character Mechanics](#Character-Mechanics)

* [Character Mechanics Detail](#Character-Mechanics-Detail)

* [Child Capabilities](#Child-Capabilities)

* [Golem Capabilities](#Golem-Capabilities)

* [Rune System](#Rune-System)

* [Golem Moves Examples](#Golem-Moves-Examples)

* [Editor Tools](#Editor-Tools)


***
### Software Structure
* FMOD Controller
* Game Manager
* Scene Manager
* UI Manager
* Input System
* Utility systems
* Level Controller
* Level loader
* Player Controllers
* Checkpoint system
* Rail system
* Save/Load system
* Enemy Controllers
* Enemy spawn system
* Animation Controller
* Camera Controller
* Cutscene management
* 2D navigation support

### Game Mechanics

#### Tutorial system 
* UI element mechanics, animation, scripted events
* Interfaces and controller support
  * UI changes prompts depending on the input type detected

#### Checkpoint system 
* Saves and load the state of the game
* Reloads player to current checkpoint position 
* Keeps track of current checkpoint
* Update new checkpoints
* Graphic control, animation, scripted events
* Interface

#### UI Mechanics 
* HUD
* Menus
* Icons
* Graphic control
* State machine, animation, scripted events

#### Scene Management
* Scene saving and passing variables
* Pause game controller
* Animation, scripted events
* Input management
* Selectability
* Checkpoint system interface
    
#### Accessibility Options
* Colourblind profile settings
* Captions / storytelling (visual aids for pax?)
* Remapping controls options
* Wireless controller support
* Support page for issues and tech problems [ticketed: see COD: Cold War Trello]

#### Enemy Mechanics
* Spawn when too far from golem
* Despawn when scared away or leave
* Attack behaviour
* Behaviour state machine (GOAP?)
* Navmesh and visible points defined
* Stats and input
* Interfaces

#### Rail System
* Move the characters along a rail, locking Z-axis movement
* Swap between different Z-planes for different levels of interactivity
* Allow for child and golem only rails

#### Aux Game Mechanics

#### Fail States / Health
* If the Child falls a great distance or is struck by enemies too many times the screen will fade to black, and the gamestate that was saved the last time they walked past will be restored.
#### Story Scenes
* The game is story-focused and driven, and as such, many scripted events will happen throughout the game and it’s levels that will showcase the growing story between the Child and Golem.

#### FMod and Game Audio
* FMod will be used to handle the game’s soundscape, using dynamic background music that shifts based on the game state, as well as Unity’s built-in sound trigger/sound listeners to handle SFX.


#### VFX Mechanics
* Effects management systems (particle controllers, 3d and 2d asset management and animation support)
* Visual noise controllers and modifiers (wind effects, sun and atmospherics; sun beams, fog etc.)
* UI stuff
* Animation controllers

#### Soundscape Mechanics
* FMOD support
* Sound triggers
* Sound effects management
* Noise
* Atmospherics
* Interface support

#### Environment Mechanics
* Path controllers
* Colliders
* Level management
* Scene Dependent Component triggers (eg. cutscene triggers)

#### Puzzle Mechanics
* Platforming mechanics
* Collecting
* Moving platforms
* Pressure pad mechanics
* Buttons and levers
* Misc platforming mechanics
* Gathering small & large target objects

#### Character Mechanics
* Inventory
* Stats
* Controller support
* Movement
* Swap between Child and Golem
* Interfaces with other entities
* Interactions with objects
* Animation control
* Scripted events
* Child  Mechanics: 
* Climbing System
* Golem: 
* Gem / rune moveset (Check Details section)
* Interactable Objects


#### Golem gem/runes and movesets: 
#### Gems/Runes
* Equipping a run gives the golem access to a new move;
* Runes contain poses or actions.
* Poses create a static formation that can traversed by the child
* Actions are one-off motions that can be used to get an effect (eg. slam the ground)
* Swapping runes out with each other changes the capabilities of the Golem.
* Press a button to activate its corresponding move.
* Double tap to mirror the pose or action.

## Character Mechanics Detail

The game will have the player control two characters, referred to as ‘The Golem’ and ‘The Child’, and have to use them both to complete puzzles and clear levels as the story progresses.  

## Child Capabilities

#### Climbing
The child can grab and climb ledges and climbable surfaces, and shimmy across ledges to reach sections of level that the Golem cannot follow, or along thin platforms aligned along the back of the stage. On camera-facing walls with vines, the Child will be able to freely scale around as the player wishes, and can be used to more freely allow the Child to traverse the ruins in particular areas where perhaps, at that part of the level, the Golem is indisposed.

#### Interacting with Objects
During gameplay there will be some objects that the child can interact with, for example, a book that the child can read giving the player an insight into the lore of the game world.


| Button | Action |
| ------ | ------ |
| Left Stick / WASD |  Movement.  The child will be moved through use of the left stick / WASD keys, depending on the controller in use. |
| South Button / Spacebar | Jump.  The child will jump at a set height, and be somewhat controllable in the air.
Jumping at a ledge will have the child hang from it. Pressing this input again while hanging will have the Child climb up the ledge. |
| R1 / Shift Key | Switch.  Holding this button will allow the player to instead control the Golem, having the Child switch automatically to an automated-following system. |
| L1 / Q Key | Wait.  Command the non-controlled party to wait in place until this is pressed again. While ‘Wait’ is on, even when you switch, your originally-controlled character will still wait. Must be toggled off intentionally. |
| Left Stick Down / CTRL Key | Crouch. The Child crouches to get down into small spaces. Toggles. |
| West Button / Left Click | Attack.  The child will swing a small attack that will probably only stun / daze / distract / etc most enemies. |
| North Button / E Key | Interact.  The child will pick something up / pull a lever / press a button / etc. Whilst holding something, this button will cause the child to drop it. |

## Golem Capabilities

| Button | Action |
| ------ | ------ |
| Left Stick / WASD | Movement. The Golem will be moved in the same way, whilst controlled, when the L1 / Shift key are held. |
| Left Stick Down / CTRL Key | Crouch. The Golem can also crouch. This lowers the position of it’s arms to make it easier for the Child to jump onto it / change the exact positioning of it’s arms to being lower to the ground for positioning purposes. |
| Face Buttons / Arrow Keys | Activate Current Runes Outlined in the Runes section. |

To summarize; The Golem has a set of runes it can hold at once (up to 4), each of which offer the Golem a different command. These commands can be input via the corresponding face buttons for each rune. The Runes, and their uses, will be what creates much of the puzzle gameplay.


### Rune System
#### The ‘Gem/Rune’ System
The Golem can use up to 4 different runes, visible on the UI in wheel format;


* Each face button / directional arrow key corresponds to a rune on the wheel. Each rune is represented on the wheel by an image that depicts (in rough art done by the ancient society) what the action might be.  Activating a Rune will have the Golem take a pose, as described on the Rune- The Child can then use the Golem as a platform, scaling up it’s arms alongside the terrain to navigate to even the most extreme of reaches. Examples of this will be pictured further below.

* The player will need to look at the puzzles and level ahead, consider what moves they will need while avoiding obstacles and enemies. Levels will likely be able to be completed without needing to adhere to a strict combination of moves, but this does allow us to design levels to reward particularly creative or ingenious use of the Golem. Some sections might be easier to complete if an exact combination is used, for example.
‘Step’ 

#### ‘Step’
* The Golem can pull a  pose to become akin to a staircase for the player to jump up onto their head, using them as a platform to reach high places. In this example, the Golem’s hand is taken as a platform, and then the pose is double-tapped, allowing the safe descent of the Child. 

#### ‘Rise’
* The Golem extends its arms towards the sky, hands extended to the sides. Once the Child is on it’s head, the raised hands can be used as high-reaching platforms.
  
#### ‘T Pose’ 
* The Golem forms a bridge to close long gaps.

#### ‘Smash’ 
* A move that causes the Golem to smash it’s fists down to one side or another. Defeats encroaching enemies and destroys rickety / cracked / unstable environment objects.

#### ‘Lift/Drop‘
* When activated, the Lift/Drop Rune causes the Golem to grab the nearest grabbable object it can detect, or if none is found (and if they’re close enough), the Child can be lifted instead.

#### ‘Leap’
* The Golem performs a mighty leap upwards and in a target direction.

#### ‘Throw’ 
* While lifting an object or the Child, the Golem can toss them at great distances and heights in a targeted direction. This will be needed in some levels to get the Child to the proper position to open the way for their much larger companion.

#### Triggers, and Actions. 
* The activation of a Trigger (pulling a lever, activating a crystal) that Trigger’s corresponding Action will occur (the rising of a lift, the extension of a bridge, opening of a door.)

#### Buttons / Levers (Trigger)
* The Child stands on the button to activate it’s Action.



## Golem Moves Examples

### Step Pose (Blue Rune)

![](https://lh3.googleusercontent.com/l7U2is941pRm4_0-5Td18EusufonIArypZ2lznOdljAvmlSvNxYPVOhyXpIwh4Srrh548Imeokd4eLCU2O_CzKww5SsOOHG9IoMAzgFvkINZojEK1EZ0fakyXCABhtaC_TEE_BUw)

 
The Golem can pull a ‘Step’ pose to become akin to a staircase for the player to jump up onto their head, using them as a platform to reach high places.


![](https://lh6.googleusercontent.com/3xa9_OW1lWjJVVkO1DLaXaFGnqKfDzJshIXGkdGseGUGmCPAYy97bJxs09EYx4jttgdpOKg-Cnodz-5yp2Ip7dO46MjoKgDqzmi9Jb7BT7IK4fqxBQiJWZNOev5wn_qHsSVTWLOS)

  

In this example, the Golem’s hand is taken as a platform, and then the pose is double-tapped…

  

![](https://lh4.googleusercontent.com/vItYX18tJpsaOrqp8yw4MQSrkV5AAj28cf0-hk81daLa5WbssaDMsgusHVv6RveGeqsPZ9XbzQ9_nAmB7PzOX3gN3QIqbaDZxvEijZeW1GYetSUkq-4cyEI0iTlhExxtTJb5pBhi)

  

And then the Golem can be made to crouch, for a safe descent, as one option…

  

![](https://lh4.googleusercontent.com/8oYBY67lROOSVNBsgZHi-q3saOzBU405ZPMPEEf18DC5n7NxA8ISGgLeqjqh01-cJHl9InFmfYITKolqBvwV79f3om6bHmVLEBzS81jZvo4oULCHvswBn5EgFUPq_SRf6SkLdisQ)

  

Where the player can drop down to the ledge, and descend the next drop (or something.)

  

Or…

  

![](https://lh5.googleusercontent.com/YQFvapJHCdFVcWKs6PXjUGd9vAbrIfR34MsFLlC7nkBavxfZeY90DL0Jh6zuN_s6LkpW53tF4y1vSkEX4vNIWkA2nUNtaFI4By59FdrXFVDrZ3DV6dXuvv-286IJGkaVjriPGzJi)

  

Another, third use in a similar fashion to this might be…

![](https://lh6.googleusercontent.com/bl9XZs_uYVWorPiR4gG54QcjNAX2l3gzTRlucbdse9NZSaqVq_Os5WPmuRg4rSZBplNbYVkzw4dVJi6vWL2bOKeH8R4w26v-WM1OF4NlYtmao1fJTmweDc2TRJIq9f7VmaUEVdcc)

![](https://lh5.googleusercontent.com/RmUklg4WlXViC36D4-MoEqbXx58atxYXgY_wMsEK2fwpK7FgM3EI9dtN1G8gncIAz3ndlb4e_JD0x6FL0KfEETlW5iNMvt7Q8JbCiaRRNyy9ubVYpCFCsHs5drkhNCgUvDMl1-qb)

### Rise Pose (Blue Rune)

![](https://lh6.googleusercontent.com/8ACyp99Lw9jKOkbL5e5a2bpCTKKLdjEAT2JI4sSEZNPLsm7rXbtRHf5Y4EGNiF-bvhxJMWPxU-AVrWZLdOUxxalyPksY9ORvnwdAQUdWw7uXAXQMG1yiXT34JJqJ5bEmPrJtDHa5)

  

The Golem extends it’s arms towards the sky, hands extended to the sides. Once the Child is on it’s head, the raised hands can be used as high-reaching platforms.

  

![](https://lh5.googleusercontent.com/YN_CvA1xFEq_66Zu6InpcQxNqoTTdCrMHO03TwwuQT3KlYuWx_5SSk6NP2ydddnlZrMeBSr1Qww5G4DjScpsbxZYCg_kd_hywWhW9dYB7BB6bL5trLP5YFycYsr9qDy8j6lEvaFZ)

![](https://lh3.googleusercontent.com/IxkiuK1xdVv4IGcFvZl2UXTpJA85TA-ilRLrC2jubb5AsTNksH4MrFdSxQ5PjtHUh9_k-2rlnRwVIV0D48b79BhhlIe9IiV1mB1hI_u8GxbQMickQeWdKIaf66azCGs8nPqP9inH)

![](https://lh6.googleusercontent.com/91qVT5RQt9sn20wTmtSMJw63NonaJvi5dp855yi6jNuSuE67YafNwhfWPMVdVs5puCU807kN8Xwm_X0fzpTLUG82cvxWPLvLrqc74JJXAMrOwHR4cx4tT2XcBjBQNKxkv8ub0GdW)

The Rise Pose can perhaps also be used to hold open gates / doors / etc-- Or, bridges / rickety footing, etc, pictured here.

  

![](https://lh5.googleusercontent.com/owOcM9-LXQbGQtnGbuUf1MkRGLzZ_ryLz-9mDa3SN6WCLkDVpjjaOcyiLftSu99WsbuJOP_WV1ucXoJMp4uOS0JSwiTWM1aBizD7df6dNkGkwSr_s4D-YcnFGq3HT3mQOXe9s2KO)

![](https://lh3.googleusercontent.com/0mhLVV26J4qo3P1UzxjAQcgOe0BmH2Xf7e28LhAuslz-xycg7yOTspXUKtWQNg2rInOHQgAZUlPY8qCJ9AC_WZieLepNlWIyUHu0X36XIjux63ik_I42fvWMHIx1yxeFxjvDLXYi)

  

### ![](https://lh4.googleusercontent.com/jEX0B9f807A8SU2kCPmeAwAneZziA9hGOuUFWPANSlzP1Q9PKaoJEjYvO3Q5Cmxw_tpDzc7D4gtRVtdVgWPy5ZFVUOZPEy7bicYNRdFfBfmzK9ZdKMtEogLtMnZiOiSybEUctsEF)

(Golem is Crouching, walks under low roof platform / vertical blockage, uses Rise Pose…)

### ![](https://lh3.googleusercontent.com/1nKvuRb8-NMS0uFXCz_u1gbMbkQTHmqDtftuoDVyJ1BMdeE-u261Phg76BNnWGhUu-PLx8li1hApmy6swj_2MBagD3SUzwmsc6mQex5Ksd2JNhHnJYpypAGcQ9RRxOZ9IkQJ17KM)

(Uncrouch the Golem, raise the roof, proceed.)

### T Pose (Blue Rune)

  

![](https://lh6.googleusercontent.com/8zzt52tThbe2YVp3GobhGB3x25ayE1NMrNhyws8iXAkvIPkisVNv9rxkqg9_49OBniodBn9Q3fdYEDuB6jSNqMQPVTu-mDU-NOL5VlCpvcW4j8muM3o_nY6kh14tgVoWPfJcC9Up)

The T-Pose could potentially be used as a long-distance gap closer.

  

![](https://lh3.googleusercontent.com/Jx--NTb5jQSWFuBcNsPnS7Cb3lbDRI4mvM9wJhgV1QxOG9yU_1yjiph5Kadxu0_FFJCO1CYcnq88_HSpVI6YCk4fRWmZWz_rtjE8sSqbc9PJIbZcqUWv7Y0Oqw5xp4qdHIXb51ze)

![](https://lh4.googleusercontent.com/SE46anaboFLfzKi1wpWPvW_RgrN8CZcNp11ETZULZpYunIvLpP4UvyDzZozFiTKxOdGpPanQ-SaAz6kjW9N4C3993Gx6FS6Mu_ShMrxLXXj_IgVzRmtjG-rdRKv5KT69yyy2qFWI)

  
  

### Smash (Red Rune)

![](https://lh4.googleusercontent.com/54zFHMnZ48F_c-aVPmuyWuNp3z4OyQfx49yYuXv4RAVdC-XNG7wl99w4d_kpYddwTjyn-cC79Zx3omX_UixvBoqYEQPSnS4fn6FHKDSRALQKX7ZTaCzwJWF1KCbaLe8fN2lbe04a)

  

![](https://lh6.googleusercontent.com/2Xeb3pVyYjmq4CJfHoHwb75l9BHBrUGyA9LHsklaiPHfp63CT4NyWkXJkb0bvrAkIc1OMkfvTqlC4LdavbSJajk4GbInvIZ45jantst05LSll16dFUUJN-CPBf7mijRbtEUHXTRN)

  

The Golem brings both fists down to one side or the other in a smashing motion that also puts the Golem in a crouching state. Unlike the previous BLUE RUNES, this Rune is RED, meaning it is a SINGLE ACTION. As in, pressing the button will have the Golem Smash the ground-- But it will not be a held, toggleable pose, like the other (blue) runes.

  

Alternatively, the Smash rune could be used to smash open new routes / smash obstacles…

![](https://lh4.googleusercontent.com/LLjYuYsG14lL8o-iFwZVYdfRtNqrzd94C3LeT1nvFTbr8Hs10q3rMQHFMFnyNHWR87Ys5TYeRWtXOWu33DPfnA5z7foWaVUu5lgVoESnI2Q754gF2Ho7NwEUqQyL_8zuyzyt9PnT)

  

![](https://lh3.googleusercontent.com/lzfPOgW9veHWA69OYZKSqrxPOids7KaGjuRoqiMzSmBagXAFVwY3Xxuru6tIHXb4yLkLJTQvEQ9CtUFDcnEsEZP_dDSr93Y3qS8B8xYadQvqrfRGlYoqQCDYZwEyZ255e_JYjRd9)

...That could reveal passageways for the Child to crawl through, or hidden buttons / switches to press / pull?

### Lift / Drop (Red Rune)

(Before we go any further, please look to this mechanic concept)

![](https://lh6.googleusercontent.com/I1-XUFHOLbLVYKyZ7fBrriG4h3vf4l5siG6fGordATHyONUogD05KbBt_OYIykpjd2CjukeRoGs5ODo5cWvZ-pMNJEkhxLF-mQlcLCsYzLfyYIvXHK4kpPpMljIoOM0fpfKzu244)

![](https://lh5.googleusercontent.com/3DhZAkOSdLuz3XlelyiQa7V909haaW5fKxLwXRL9OHQsBEoYa_XUXpBm_wvpLZZlgmudiIU3FrkliqS2XqjpOmouR75S6MDXfzoqQsImiajGJup0XG8HTAOgVjRFJCaOAopOai6o)

To complete this puzzle and cross the gap, the box must have it’s soul beam aligned with the crystal across the way. The Soul Box is too large for the Child to pick up in this case.

  

![](https://lh4.googleusercontent.com/fMuLzr0L5khlTv4hb5Di2oS_xBKRmATT_J3449_0fW8BwQlNKwXWh-IU3EUBkmpsSJ6y8Lf3Q1756dnzA_r5nRyoowkJz5RhfBgz2mrUtMFXlLGYCjHEV7Vf0Hdfj1PTQJiyWoR7)

The Golem goes to the Soul Box and uses the Pick Up Rune action. It aligns in the direction the Golem is facing automatically as it picks it up.

![](https://lh4.googleusercontent.com/BZ3tnjQXeFGItjovAZhkQugFDDaAOO0uEp6fThvch-1G78FPI_hlq3O1DWi31W5qGp6PYgpu2_lIO775TOnMul2RlFRnEpNfVECjYvWlbx5NNxMahrpGsL9rm3FkIzi0ge99OZpf)

![](https://lh6.googleusercontent.com/0DT0lA0f-KxW7QDfZLMrZWBfpb6PVdXHQfz6xrP17zhwfNBnx5LYLfCngZASFlvpijsLK-zHCDgRT1xflLWkGS1NhfmwSNORFMHX6DAtFVXViGs4usheVzMejO5R0k43IPOIvoDj)

The Golem can walk around whilst holding objects, and can walk across the bridge behind the Child while the beam keeps the Bridge set up for it’s safe passage. Perhaps it can even put the Soul Box down on the top of the cliff to keep it sitting in a position where it’s connecting with the Crystal so the bridge never goes away?

### Eye Laser Rune (Blue Rune)

A toggleable rune that has the Golem shoot an eye laser in it’s facing direction.

  

The Laser can probably work as an offensive attack of some kind, but will predominantly be used to power Soul Crystals to open doors / activate machinery, etc.

  

![](https://lh6.googleusercontent.com/0_X5-okua-uhFyuGC_O74vcN9cq4ksgwVD_c4CUqbkrFxenZTb21danFU1a6XqsHg5GD5ZUfRk8cEF9RwpGlpUiKBUq6VeFy_qNCJV2QjkSzkSlSIyWTZ6YYT53YFgBTFTG03SXd)

### Leap Rune (Red Rune)

When pressed, the Golem takes a leap in a certain direction. This Leap can be made with the Child on it’s shoulders.

  

The Leap allows the Golem to reach high places of it’s own accord, and may be needed in some cases to catch the Golem back up to the Child once they’ve made progress enough through a level that puts them at a vastly different height level to the Golem.

  

![](https://lh4.googleusercontent.com/t8MQTPxvZhWk3doDT-Ct9eMkdMuiHijJVSREsviS0Iyug0DQGB1JTV6bV0k9CXnzFr2nTJbsnuZH7LO0R6-S-T3_G61EbAL575zXGSfL3dKboWTOzAt2C30YRQxxy4LRk33WKgtJ)

### Throw Rune (Yellow Rune)

The Golem throws whatever it has picked up with the Lift/Drop Rune. This includes the Child if applicable. Can be used to get the Child across large gaps, transport heavy objects up large heights or over larger distances.

  

![](https://lh5.googleusercontent.com/wxJQWKq4VXKOThQ8FUat0T93ibgYGnn4ukMOaSoaqUEqYuh9BwNGEIKBJgtZ3NfUwsqggsRIyKgVGZZOH1Fk1k5NKHS9cQ3W1p7UkChC69BI411NHEA53K8mA61x1W_sSy84KZkt)

### Soul Shield Rune (Blue)

The Golem presents a shield / bubble / barrier of some kind that reflects the beams of Soul Boxes. Used in the process of powering Soul Crystals to complete levels.

### ![](https://lh3.googleusercontent.com/s69WgwUcsOsg3HyVXNp-gSHMkE3ttDv8Fz9051nNYwXcFMYqKM9ySuAxMk-hhv-aLFd-IfBfxi2_w5uJ6nIDbJOS6HNcFTya3OhN7-anDwUpSaKL53QmNcytPKjAPZ9y6nKztwdV)

## Other Possible Puzzle Mechanic Tools

Mechanics in this section have been boiled down to two types; Triggers, and Actions.

  

Put simply, upon the activation of a Trigger (pulling a lever, activating a crystal) that Trigger’s corresponding Action will occur (the rising of a lift, the extension of a bridge, opening of a door.)

### Buttons / Levers (Trigger)

![](https://lh5.googleusercontent.com/UNsPA_MIKt6icVxys7g4fWgSi-gRzt-c7QEoW52PXal5_oQiqguzcZIbq2ABWW-rPSateduaMHtqFnd2N6X1Cgy3JoYQHFba35k_XfsglC6mxLmVF_z9mFfqZAFF8PNkWDO0eC-b)

![](https://lh3.googleusercontent.com/xnDUsLv0OfDQGVj6RXoDvyTHDsYsrr2FYi1yZX9jAxg1cEHNXCaanUytfXV_uYsX9XOqrTgj-LUwdshAiAQ3DnmOryFshVPdelHEWNnvY9F9agViTg5rOTZCFDalYlS9Yh_kcWqG)

The Child stands on the button to activate it’s Action.

  

And for Levers…

![](https://lh3.googleusercontent.com/fvluJqy_xmrVwptVQlITuUeVKBPbg-crIO6OTitJ7mA2l8LrfLDnwmbWOxCXTV0CT0LRAAiLZcsXv-q8yZVzuAQjIGovVqCHcc3o8qhiOKGpweE8dkHygqCbBhfZteG5sFzsaOiq)

The Child stands by the Lever and presses Interact…

![](https://lh6.googleusercontent.com/J-WDqA34aqwFuN9JTohwt2YcxYGn4ntRJEQ6whR6qsaZddRn2PMTgLtuIphwmFg2Ktr4xdd37PbBazCNL9yZ66C84JegzcXFaxiCeJTMZ3is62rZoxMkxYkQkWyH6WG6c68tbvSt)

...To activate the Action.

### Soul Box / Crystals (Trigger)

![](https://lh6.googleusercontent.com/I1-XUFHOLbLVYKyZ7fBrriG4h3vf4l5siG6fGordATHyONUogD05KbBt_OYIykpjd2CjukeRoGs5ODo5cWvZ-pMNJEkhxLF-mQlcLCsYzLfyYIvXHK4kpPpMljIoOM0fpfKzu244)

In this conception of the Soul Box, they are contraptions that need to be lifted and placed by the Golem. However, the Child can push them / slide them around if they really put their weight into it.

### Lifts (Action)

![](https://lh3.googleusercontent.com/tVF68nj9qBQ7387hyhkbHxQPgqSd5lbKunLbnzGIWhJRzt6T0vkOSlvfFmPLibOZUyI89ThOOQCWX3Y-_zJQcF3LakUmg-Pl8coKIXEhCszHKib4T5yJEeTRxtiu9WqAZRRDcXYP)

Self Explanatory.

  

This might have to be the main way (other than opening doors) we get the Golem through levels alongside the Child! (This and the Leap Rune.)

### Bridges (Action)

![](https://lh3.googleusercontent.com/i8jOgw-hojyRcSr9R75guywz2Oct7X3scmX_31uJ2cd47qewqUm1_tEyz8m6_bJRbu3nNOVxJJPUmxGxKp9XaJbENaC87nApwLMfgludY_EzWYscAaRM839rQ4rNufkcf_l02veo)

![](https://lh6.googleusercontent.com/_ft3f4ppwUAkUJ0Dc_HAcv8BFpGRQqPSx-yJVR-k7P-Bb0ZXRlo-fC-srTsLzWsbWStBSsifcbqopmLjZ0NWT-tloXxh4wyK89tYyteiCCiibIX6wR6RgYuPiXWMMcWB9Ae9hS7k)

### Gates / Doors (Action)

![](https://lh4.googleusercontent.com/m2jkk0AZ2sQcYm4jdjCsOgmM4cJDtPmY8lnVFPPoj9mMotkxdccq7OAjNWD5GMQ5Dcu0whQ79C5O6bcFPDrUOMFb9IjhDG90zgp5WxkLgIH5egQ1pipjsOojNWYvc7u-4gJCvPvu)

![](https://lh6.googleusercontent.com/BKE80h4t__i1slPmmIRTRjX6vjCzfG_lysB91VuBh5JK-CaM2xr74nt1D5Ri9nevV0dKEyeyXUzzaCddBBEqnoNa4Hs0aoO2ot6oMDjvIS_-hnLIAuxJGwysE-I4MMlXj3hXEW0x)

### End of Level Gates

### ![](https://lh5.googleusercontent.com/iU_cKoL3yopCSvG2sYTIj3rYduq70lwkrstzdFJIAhBhS7r07_xccOZmAMlYySPpzTJhmM5ASg_xQhG0nHW7cydGO956CHVUaKLjTYOVL5fcTgyxZMF894IvypdSl-A5t5xE4R14)

### Ledges / Shimmying

![](https://lh6.googleusercontent.com/NdIfZojCcjZSaBekFP3fhYyrhUctsehSY-tAxhJljrJfDdqJdv6TiNXJz7c3zbCr2UPvTwcuxvaQS4Ob0Frx1-HIHLSdbdzk-3frrg5iZ2QvG7FnLAyT96eYYbxgHyHoc82I-8K5)

  

The Child must be able to grab onto / shimmy around on ledges for tight-space platforming and working their way around to platforms that are in places the Golem cannot reach.

  

It is assumed, then, that at these places, the Child opens some sort of path for the Golem to follow them somehow (opening doors, lowering bridges, etc.)

### Vines / Climbing Walls

On walls with vines, the Child will be able to freely scale around as the player wishes, and can be used to more freely allow the Child to traverse the ruins in particular areas where perhaps, at that part of the level, the Golem is indisposed.

### ![](https://lh4.googleusercontent.com/kMecf0vM_KjP_1EloSUbLm3FxGM20Dn4zA7W_Pxhe3ySGjDFeYAzVQH5lBS8P2hGYmz3e2dKCRdrD7goTYOQ--tjubVd2MMaFE6czgATrsemLluhNVQk401DP_2mSYD_qlfhs2sD)

# Example Puzzle Rooms

## Basic Platforming Concepts

A simple level involving the basic Golem poses. (The Runes the player starts with? Finds the first few runes as part of the level?)

  

Possible sections might include:

![](https://lh4.googleusercontent.com/mJ3KcS6rz2DRaG9vb9VbDbl6BXBd3Qae0dCoYYiQ4vzKKcZU_t6kHueltGXrdrJxDGLHLWdyzvaabOVV6zAt-vV67EjwSIwf16PPPSVxTtnqQUXhriOOSUc8kaYIpN-H_gt4ABtt)

  

Focus on teaching the player simple mechanics first-- Moving, jumping.

![](https://lh4.googleusercontent.com/4VFVLKMsGSUSKxby6L79ny1e7j80_M5CfQGcuweik-w5KWaUvUOW_6kzK87EliWSQTsSdFyUBZj9jbgTidq_Z1xphtl_3Mg8aRKLKNrMnOw1KT2YkitxPmMWji60z9huLxTeKyxf)

  

Provide a basic tutorial tooltip of some kind that introduces the player to moving the Golem. Golem holds the button down to let the Child proceed. Have the game start the following character in ‘Wait’ mode. Tell the player here how to turn ‘Wait’ mode off, so the Golem will follow the Child from that point on.

  

![](https://lh6.googleusercontent.com/r9avxuGEV4V742TXerJj81GDkqcR_8efFNJOK5C4DfjBHhCQm6w6Clx1Yb9xDHmZf41ZbJLhC8tjGrL2esP2D1T6Psk1z4pP1zRgVJVNCDdxhfLCHKk3vZoWdyj3bIPvdHXRlHyB)

Introduce the idea of standing on the golem at first by having the Golem carry the Child through some sort of hazard they cannot cross on their own.

  

![](https://lh3.googleusercontent.com/bR_Kp1cHhjmLnOilH2vdDogkmcaxzcETqoShXPOB1x9P6el_ZQ1OvjQNUGDkWcHRSlFRjmzQf8OurQLcsOZJtao_z1_asaept7ImlFrGX31xThYZVRAMxyeVyRC8oWsMUr7FINc-)

  

Riding the Golem, in this case, involves literally standing on it’s head or shoulders as you move it about. The Child will be carried.

![](https://lh5.googleusercontent.com/LRjBEwJ8PfF4ggMyjxX-rK3MXohmn4ddherfdSb1OmLMnld3LmOzPnkEbCC1du7BP6pMsqH6bKstNFxEqlic8WPFJhG8vbTxWv06rhxY134sfoTnLVuSeQtczLzv3PmXFRAUztSI)

Allows the player to get used to controlling the two at the same time-- The Golem walking too far forward as the Child is on the platform may, for example, make them fall into the Poison. Need to teach the player to turn on Wait mode when they want it somehow.

![](https://lh3.googleusercontent.com/8-x-l9N2WqRySc84wRp21f_ztmxAC8PyN4ayA-6mLsI41DtmzC3zJRkMfHoP7fUyibmr7wmMtiF6E1F2hr1vKadOSWgVtnoqnvipwA6ZrbjAXyJ2nSL8u0jptcm0V9XdqjfJw2vX)

Introduce interacting with levers, platforming the Golem with simple posing.

![](https://lh3.googleusercontent.com/CZRiGBLBldtQHzPOLcc-KYZ7lyyO2ETfq_jyREqmUcXRcGAccpRaclPR4LSW9M64rpnO65MVqVtwvBVue4Bt9MdMMs9llNjP2lCifHg4pQ3cEGopIR1LnCyceK0QlkFoSg_obTxt)

Play with slightly more complicated Child-only platforming like the Shimmy. More focus on going ahead and bringing the Golem with you.

  

![](https://lh5.googleusercontent.com/LGYJ6q0Ssdvyc--hdXzGP_yJe_yUbnt1lHxy8bOcNSoKnVF00VasRmzi686WHkEc6liyrdk_FcoyzFLwL62EVFSosIhZaUUiQedpiXDwH2n8UOnVoI7oszJm-OEMlJtMUq6yRCaA)

<Note: Rune at the top right is the Smash Rune>

![](https://lh5.googleusercontent.com/h0hToldGLXD_auRZys-S1DtReHCILLzUCEtTH6XifmyUtJ5ncNPUcleSRHmTARoTtqI_I7bCYMccSlVHubvzwfpPbsJxoosM9EfI8i22MwybM8NINAzhdoDgm2Dm1j3ZNF1ce9z9)

![](https://lh6.googleusercontent.com/N1AdubZbdGKHyxulIt8zX1MCFCtEUFez8z43cvUHgKrtGUgBEy3u9Y3uOJYZfSJNefS_4jnYsfYy-FJfkLW4p8abqLKiWby5PVz1WDo70Jfucssv0AdtxTFlK5lr2qIxFEs21f5g)

![](https://lh5.googleusercontent.com/aU5CtyC9rODjf1aQWAW0zqhHBUmxHByNUxunQdcji_duc6OwVsNpNUz-mrG50R_7dBwzLZ4OLgTdXSRMBPePnJb09ZvuC5lwY9xO7xj5QCpn68zEH1kVUgWpjhVUopEXVCwQhKYG)

![](https://lh5.googleusercontent.com/45wV74wMuiCEVIhG6jnjZm0FgueNz-kn9FgLwGZQAIIIQjI3mAmfSiYwsjm04-MMP0sbIMUQABWLOahBbchQSZXKP6sb2DO7_pKMfj-_Mfgf5gcP3Ckx3GhykgGGy1e1tqRsSZL_)

![](https://lh4.googleusercontent.com/rDztSPXzOMwTqsdZelznmbBXnjsIM8oyw3iYiEerMosjznmq7PoXw2zFSQy2OZWpQoo5TJCjMkV_PN8ssj1N86YjVNp9b_uVtzakxdwOKHUMUW1y8MtejR_ecrycjSKmkMkQuq3b)

![](https://lh5.googleusercontent.com/hnYNcI6nddyNpWj10h-IfJVFWVXNyPOjTlvj1FFhoIOyW7GnPUFLyhd6ohyr1QuFpsAwi3I76y5Sy7tk_6Zd2xFbw35FVNlPxLW3ed4P0e25OEPARICWiJ0RdGYCyuOHFi9QKHiz)

  

![](https://lh5.googleusercontent.com/Jx1a0CmwI1ljSPyXT0sxg65HmDCVdeYhYFNYIQYNY5-_h8L1EOpXV5kjsEOPCQhzBskT2-AaDu0T5GPt7eCEzP3zj4sheVGObcQFYo556e1AKBxrAJaM3vWFS_PVPdeKx1m0Z65Q)

## Doing Our Part

A section of a level involving both the Child and the Golem putting pieces of a puzzle (cogs?) together.

![](https://lh6.googleusercontent.com/PNkBsj9tCLekAt0v-HBCgkFKPcPFisPJId5jpF2E8UUXzHtss7kdiGiux1k-1YwGYBRyX6ZVdXGkCGos1L5AEirypuGuziZwZstPA810QfDdUFSGiueqclXS8d8BiWUylkBP4CFo)

![](https://lh5.googleusercontent.com/IFldaqFmgq1fSaGPklHrMqUKXEo9XaAWVajdgcLoUsEzTq7k_levJQmqpBpSY5maxnrmJrXiBOXBfGOevs_33lQyMOwQidhzCjmDfOKP7AAhH9iQl2y3Ij66ML2oahKEQFkCQ6Ut)

![](https://lh4.googleusercontent.com/5OK35Kxr8FI-JYn-73VEHLBjM6dS3FRFPxYOMFkN_u4-ptVSCxk5duBVHUQgHDbDI8xpQfh22TFEsIN8cFty90ar5_Yv6TcFXlRr0DZewzu3BbexkKSdwsxfk44WaJUOXBAFHg1L)

![](https://lh4.googleusercontent.com/yERBgyNfLDs-dc4m-8b87skR7B8lFACfO_JmYgAoJt1J-43c5HwF0k3Xgv44cnJ7VfHN3MHl1LIr_2ZEvz_Dr1sn-qVwJnzSxabl_1VVRJLLsvUJg5cWrdNCzY4yS2gkh20nds0N)

![](https://lh3.googleusercontent.com/qwg58iOmT4JZttq5q3y6rZ2nXyqMK-8KVuL-4NcjP1F-IYvgWWK5GDQZt2LUFs3VWKm4J_gTCSySyuc7wnAMtzxdVJQ0985GyTGJDIqlKjZR9VCo_RJixEZhVOpQBmxJQLlikASR)

![](https://lh5.googleusercontent.com/PMCjQScNbHUMw6kNo7-G-iOWERCGR5jiF8DT190ZXw6XXRDHReYHMOaP9uYRg3xQrHIeSDnuGDcav6gD_JjRaF5KNHF58xFSH-D-IQClI_-jhnYXL_tBb6cpMr0hd_erJF7BHSgz)

The Large Cogs (and other objects the Golem can pick up) can be slid around by the Child (mostly to be dropped down from the higher vertical vantage points the Child will tend to get above the Golem’s head.)

  

Dropping the Large Cog down will allow the Golem to carry it to the correct position. The level might continue on to the right, or perhaps the Small Cog was back to the Left of the gate-- But either way, the player must bring them both to the end of the level somehow.

![](https://lh6.googleusercontent.com/vCKoTuKaHOnbYHpVI_1eKWFOyPz8ggWtq31VNx6pzELA2ZllPh0D1ChWNFixzo2ekE-GqW20p7Tg27uvbl9t2gibd_2mPFVcHLmDTwbSolT4j_OyQ0qZpHo3HPDWTV71RKSOpzWZ)

![](https://lh3.googleusercontent.com/uZgXVGIhPwYWNOOGXi6mXeEcBFz64aTsHod01Z6MeyeB6B2ZZgIfVNlD0iIp-OWQBGgah5oilMToAL-pMwXxMw1zN1lnXt9amOKGzQHeHGPpw6ZI3lRdxidFLrKIxUPjF7CT-owq)

![](https://lh4.googleusercontent.com/P5-oiGICfQFyBAW3z_Ut8eRIm-AKgD42I2dI6yT99Wvc_4ngvcVrENq8uOWWXy32yEPBhq9BzJ3tjtzZReZOQn_7aheb4sqGFBEcgCupZgp-nstQgJNxdbyNU1A6OBGioQZ74-RK)

![](https://lh6.googleusercontent.com/IlP9D0l7YaqaZ9OcYFZNFU0qgMxZPlYxFEpNG7Wp3FQlz7hl_zdZ8RMtQN97uWXdzMouNyoiSMYzGncYUUXCDQyexHOuBCqSTBj3naizIHOajfNFr_o_c62xIOBuUfPvDP4dTOlR)

Returning both cogs completes the level.

## Golem Holding Up a Lift / Door

A puzzle involving a lift needing to be left half-way to reach a ledge, using the Golem as the anchor to hold it up.

![](https://lh5.googleusercontent.com/XQD7z4ictEYOwHdW2w1Xg5hFmHAt8izu_obn5s3byJznFLtIXXJD5Il-7vZGvmyZ_QtwAkhgmb-2supvyystWP8wqDIhZQqyt4E3qlR4Rpu6WsC52W7BOtOFxrdmIgqtJ-TJJXGU)

![](https://lh3.googleusercontent.com/GEJvC3rw4nK-FXKThqR--8xomqFmzju7Ig_HYRcf4-UAb1lvY3wyssTl2raSczflVZPVV2xEhxDMmVa0tiI3WqReBgJjfxLvmnGn9bXjzjuI4VFsZoaiagRyGR6ynLx_jjD1XQLF)

![](https://lh6.googleusercontent.com/7F76dJQNpnzQrw9LsGhNa49ZyjdSddIv3QXxeAE3Y8UuoWh_Lai-pujVHIMztR4kI2pIP4CRT3g1AT3ZN1h0gFIdQPZpKfHi71bg1S7C6VUStNZy9Wu6QJRwvRqsQdBDoWEY8-Bm)

![](https://lh3.googleusercontent.com/Q1xRNFLDw31BgZe4UE7OrABNuK3CT66e-bpMJqlrRp1WZOjPUK8lZtr058gsJvTlQJAh-_lovSw6YLcrUUkn_NV7bgyxPHnHDuUKQiOpLHl4TQYBKTkhNk-Qx70FBzf2SxhRpSQH)

  

We would need little images on the walls or something-- Some other sort of non-text based hint that the player can do this. A runic little image of a Golem-figure holding up a block, just engraved on the wall above the alcove where the button is?

## A Box / Boulder Holding a Door Open

A section of a level involving another method of holding a door open, even if in such a way that only the Child can head back and forth through it.

![](https://lh6.googleusercontent.com/KtUCiSHLyf8YlsVgbvuyaWrTWLe76_1WeMunikUmUUKFLc9uhRA4L5JsPw2AoZsgDU90LwgQCm4OOrgUCje5gI7iHIIfaP88jjFXC5wQAUTFugaXaAJ5V0oQCvfARqG2oOoyRmPA)

![](https://lh3.googleusercontent.com/W_Cou9xGLQG5XUdAchA19afh2hoyIawzKLCVQM9MU1o8Uc4ymY9M-864-JDsHwx3qTM8gwhU6pNGn9JIIXs7fgx3YbmOL8XO6AGrUw3W3zOdYrUYDUkjsxxQRP5E_uiU0zkfVfoc)

![](https://lh5.googleusercontent.com/FGDjaHN8-oeZwGt3FSOP5cPJBwgySDOBqJRLMXMeZTpHgZp25oRdFH_--QN6SdX7EEr5lBhKu0XXMo8chGXeQ1gTdtA9oZ-1F_fklY2fkf7JKbvYUnvPhWHy4noMSDy0_74WwYz8)

![](https://lh5.googleusercontent.com/u_idauty0YPAjjQ-CCNhLpyFt72BIYMgi2XF-pbTjBOcCSubPFbvH__toUKu1jNgEuwpL0-xtR1YMbUM-3QexzRs7iroCp_6owWa8r0L60-tymNjHxiG5Ar3QPqWgAZeYhtt635k)

![](https://lh3.googleusercontent.com/hXzPSXCHg6ftu5TqhnKBZ6h0wOsb78JZ_uzK5K6vvxAlmGJafizq9wDMeCMUtXsu8JZGOIEZi2Q-uGmBvzFo5eKdjeHL5pddRhVRRsqeAT5saBoglqxk145h8RN0eWicIfNFZGC0)

## Soul Beams A

A basic Soul Beams puzzle involving placing the box in the right spot. Might involve the Child placing mirrors.

![](https://lh3.googleusercontent.com/kU7Flsrxz2EHdKz6fDkXtEuYlwE6sDHmA1SNfDNc4lyQzw9Lm0ZkW0BRYGyNlqJUW0FXg_Tid8St9neJfQgN90ESsH_eSaxfg4K_R3iOeMKHWeSb25Tr-NkJCnq8G0bX55WUaLiL)

![](https://lh6.googleusercontent.com/9ux98k_OVuJEw_ef66CU_5BXCdj9a3E-NNse8ZgIOOrmQbDujmnAgFUgqUJIoH_5MY7SBK_HgSWjyjbogyzVuqbwm7BbeP-A1yqBL9bkKziGEIKVbazZFiLDf8T2xJKwtPpD4jYg)

![](https://lh3.googleusercontent.com/LkNC1XgXGe6J4snZgEl3O10NC6ryAz2XzdkG9vpZ1wK_an3iTgVbjPy4kJRSCbVqXOZNSmglXFGfHlDz1Aj-dNxZ1YyqAvoUWudSucr8xZ4CQDsk_2jE1d37V0VGLsh4q8DZhj7F)

  

Do soul beams hurt the Child, maybe…?

  

Insert a type of Terminal that resets the position of Soul Boxes and Mirrors, for puzzles like this (if a mirror lands in the deathfog, for example, that would be game breaking)

  

## Soul Beams B

A more complex set up for a Soul Beam puzzle involving the Golem itself providing it’s mirror functionality to help set up the beam properly.

  

![](https://lh6.googleusercontent.com/hwNofnJ9qb2q93g0O9r9u4VceUecm_5fElVOCiLhSHjDFOY7S6EQWctFyAoGTS-hVm3ZOT9qLuZshHek_BfbgGkoaJhQqOBERGUT9iNMAXWaVTRod2VUSU9Vpd6dgUqEWQzsbBRQ)

![](https://lh5.googleusercontent.com/dOBUjG7dqBPFJPswUEzCFWtWZwmciAcnJ5xrljQi-_196K9x1SQVdRg7_2iE6tH-pl5joz6-hXdl2SljejraXPjMFmRhW-Rxf0SYb1U8yrMdqwVJkbtDMFeKB7ch42QRlHvpjQBu)

![](https://lh3.googleusercontent.com/-aypQ4ZsRHERsO6Pd_BZDN-rBMILGako63hefji1Bmnh5aVYgDFASEO5_drWtA_zQInyOXDdnx1TtL7p1jmFen6GwPwWRvmEWSxGko9NYiZR739rvqOayg84sTxY90MWaH42DsRL)

![](https://lh3.googleusercontent.com/WYYkK1qAzaZO2eX__B-VMnH4T1GsH4QRR7NIe8oMySa4xvOInyhB5JIldUyJu5g-U1YDJgTCrXwjYd-JoWprqdzfcWK0oev_42n5YpX1rN_Qu9rABi3Ecs1Ee7RIBUdzR3h3K_Cq)

(Push Mirror down into position, turn on Shield again)

The Child in this instance cannot cross the beam, so they can’t use the vines to proceed. They would instead have to go here…

![](https://lh6.googleusercontent.com/Nq1oW2NbOai0-BeEPpTQEywiIBgshvDzldJOZWanmVKZWsaofIwgUD4YejiBQ8mZWiiTpx5TSS4nhkJf9IuM1r5jvzkwAGYOJpKflylO_yGqZTgNYgSA4VLNXk6Nrny97-auc72S)

Before activating the shield.

![](https://lh6.googleusercontent.com/DtzEDu32RKJTH9ZG3E8L5mEhqdwP2s9RdaKKX2p_PFxXZSaJllfLFxsOZNgJa98Taa1O5tf11tRmX2q2c5bs_fj7TKg2Dy3Y9DWtvi63N_yUlY7pWTXIzHdwfy77lQqBNFQ0OFp-)

The bridge extends, the gate lifts, the Child can proceed.

## Editor Tools
### Rail System
The rail system tool, in a scene without a preexisting rail object, initially displays only an add rail button in the window. Once the button is pressed a rail object will be instantiated with 4 nodes and the rail will be selected.<br />
The window will now display information retaining to the newly spawned rail, including the name, which is changeable from the window, the colour of the rail and nodes, the option to delete the rail, a button that selects the rail and a sliders to change the path size. The path size slide changes the radius of the circles that are drawn along the path. This is useful to simulate the size of the object moving along the rail to make sure the object fits through all objects in the scene.<br />
The section with the node data contains a button to add a new node to the rail, that is instantiated at the position of the last node in the rail, a button for each node, that once pressed selects the corresponding node, a button to delete the node and a slider to change the visual size of the node.<br />
The tool refreshes it's rail data whenever a new scene is loaded into the editor or the editor recompiles after external changes to make sure all rail data displayed is up to date. when the tool is initially opened, it searches the current scene for existing rails and displays their information, if there is any.<br />
when the rail is drawn in the scene view, it contains 2 line, a solid line and a path of circles. The solid line shows the connecting nodes, making it easy to see which nodes connect to each other and the direction the rail moves. The path of circles are drawn on top of the ground that the rail is above, showing the exact path the objects traversing them will take.