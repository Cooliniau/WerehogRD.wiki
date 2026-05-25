# Mod 1: Foreign Input System
## Members Involved - ini of Cooliniau, KingGalactix, BaconYum, NextinFRFX, Archxeee, KirbyKrew661 / Neco.Arc, StarlightDX, Hunkeymonkey69, Sowen2

Foreign Input System achieves the next step in Sonic Unleashed's combat system by introducing "foreign" or new transitional inputs to combos—allowing players to switch between moves on the fly!

[![Watch the video](https://img.youtube.com/vi/6TtobVV18hQ/maxresdefault.jpg)](https://youtu.be/6TtobVV18hQ)

[![Watch the video](https://img.youtube.com/vi/VcdpZPje3OU/maxresdefault.jpg)](https://youtu.be/VcdpZPje3OU)

[![Watch the video](https://img.youtube.com/vi/2K9qUvF5T-c/maxresdefault.jpg)](https://youtu.be/2K9qUvF5T-c)

[![Watch the video](https://img.youtube.com/vi/QFMGfQANvIw/maxresdefault.jpg)](https://youtu.be/QFMGfQANvIw)

[![Watch the video](https://img.youtube.com/vi/WDx-yhtwyew/maxresdefault.jpg)](https://youtu.be/WDx-yhtwyew)

------------

## FIS Terminology
 - "FI" = Foreign Input—transition inputs that do not exist in the combo sequences of vanilla Sonic Unleashed.
 - "UI" = Unique Input—inputs that contain the unique attacks/animations of a combo, separate from the starting inputs.
   - Example: "( )" are the starting inputs, "[ ]" are the unique inputs...
   - Rolling Kick = (X)-[YY], Egg Scrambler = (XX)-[YYY], Unleashed Wild Combo = (XXYY)-[XXYY]
 - "FIC" = Foreign Input Combo—combo strings that contain transitional (foreign) inputs
 - "FEC" = Foreign Exception Combo—combos that are either customized with a mish-mash of different attack inputs/animations from existing combos, or extend beyond conventional input amounts; they are usually more free-form compared to FICs.
   - Usually for the sake of visually completing an incomplete FIC, or for creating new combo strings.

------------

## v1.0 - Input List & Documentation

<details>
<summary>Foreign Input Theory - Scenario 1 Transition Combos</summary>

<u>Created by: ini of Cooliniau (@Cooliniau)</u>

<u>Suggested Edits by: King Galactix (@KingGalactix)</u>

### Transition Combo Pairs - Section 1: 3-Input Combos

**Set 1 - *Inverse* Pairs**

- X-YY  =  Rolling Kick Combo
- Y-XX  =  Double Kick Combo
- YY-A/XX-A  =  Sho-hog/claw-ken

- <u>Foreign Input Combos</u>
  - X-Y-(X)  =  Rolling Kick to Double Kick Finisher
  - Y-X-(Y)  =  Double Kick to Rolling Kick Finisher
  - X-Y-(A)  =  Rolling Kick to Sho-hog-ken
  - Y-X-(A)  =  Double Kick to Sho-claw-ken


### Transition Combo Pairs - Section 2: 5-Input Combos

- Note 1: "| |" is used for combos that appear in BOTH inverse and reverse pairs.
- Note 2: " * " is for combos that are overridden by existing combos; they won't be included.
  - Note 2.5: These combos are now possible, but change depending on the Combat Level...

**Set 1 - Reverse Pairs**

- XX-YYY  =  Egg Scrambler
- YYY-XX  =  Double Axle Combo
- XXX-YY = Wereclap
- YY-XXX = Donkey Kick Combo
- <u>Foreign Input Combos</u>
  - Egg Scrambler to Double Axle
  
    - |XX-Y(XX)|
    - |XX-Y(X)Y|
    - |*XX-YY(X)|

  - Wereclap to Donkey Kick Finisher
    - |XXX-Y(X)|

  - Double Axle to Egg Scrambler Finisher
    - YYY-X(Y)

**Set 2 - *Inverse* Pairs**

- XX-YYY  =  Egg Scrambler
- YY-XXX  =  Donkey Kick Combo
- XXX-YY  =  Wereclap
- YYY-XX  =  Double Axle Combo
- <u>Foreign Input Combos</u>
  - Egg Scrambler to Donkey Kick
    - |XX-Y(XX)|
    - |XX-Y(X)Y|
    - |*XX-YY(X)|
      - FIC can be done normally until after unlocking UWC—which then "Press X" will be "Quick Press-and-Release X"
  
  - Donkey Kick to Egg Scrambler
    - YY-X(YY)
    - YY-X(Y)X
    - *YY-XX(Y)
      - FIC can be done normally until after unlocking UWC—which then "Press Y" will be "Quick Press-and-Release Y".
  - Wereclap to Double Axle
    - |XXX-Y(X)|
  - Double Axle to Wereclap Finisher
    - ~YYY-X(Y)
      - ("~" means the combo is currently not possible due to the 1st UI of Double Axle sending Sonic into the air, rendering the Wereclap finisher inoperable)


### Transition Combo Pairs - Section 3: 8-Input Combos

**Set 1 - Reverse/*Inverse* Pairs**

- XXXX-YYYY  =  Earthshaker
- YYYY-XXXX  =  Werewheel Rush

- <u>Foreign Input Combos</u>
  
  - Earthshaker to Werewheel Rush
    
    - XXXX-Y(X)YY
    - XXXX-YY(X)Y
    - XXXX-YYY(X)
    - XXXX-Y(X)Y(X)
    - XXXX-Y(XX)Y
    - XXXX-YY(XX)
    - XXXX-Y(XXX)
  
  - Werewheel Rush to Earthshaker
    
    - YYYY-X(Y)XX
    - YYYY-XX(Y)X
    - YYYY-XXX(Y)
    - YYYY-X(Y)X(Y)
    - YYYY-X(YY)X
    - YYYY-XX(YY)
    - YYYY-X(YYY)

**Set 2 - Reverse/*Inverse* Pairs**

- XX-YY-XX-YY  =  Unleashed Wild Combo
- YY-XX-YY-XX  =  Unleashed Knuckle Sandwich

- <u>Foreign Input Combos</u>
  - Unleashed Wild Combo to Unleashed Knuckle Sandwich
    - XX-YY-X(Y)-(XX)
    - ~XX-YY-X(Y)-Y(X)
    - XX-YY-X(Y)-(X)Y
    - XX-YY-X(Y)-YY
    - XX-YY-XX-(X)Y
    - ~XX-YY-XX-Y(X)
    - XX-YY-XX-(XX)
      - ("~" means combos are currently not possible due to the 3rd UI of UWC sending Sonic into the air, rendering the UKS finisher inoperable)
        - This is now "possible", as the last "X" input is wired as the Double Axle Combo's Divekick
  - Unleashed Knuckle Sandwich to Unleashed Wild Combo
    - YY-XX-Y(X)-(YY)
    - YY-XX-Y(X)-X(Y)
    - YY-XX-Y(X)-(Y)X
    - YY-XX-Y(X)-XX
    - YY-XX-YY-(Y)X
    - YY-XX-YY-X(Y)
    - YY-XX-YY-(YY)


### Transition Combo Pairs - Section 4: Aerial Attacks

- Note 1: "| |" is used for combos that appear in BOTH inverse and reverse pairs.
- Note 2: " * " is for combos that are overridden by existing combos; they won't be included.

**Set 1 - *Inverse* Pair**

- XXX-A  =  Typhoon Combo
- YYY-A  =  Shooting Star Combo

- <u>Foreign Input Combos</u>
  
  - *XX(Y)-A  =  Typhoon to Shooting Star
  
  - *YY(X)-A  =  Shooting Star to Typhoon

**Set 2 - *Inverse* Pair**

- XX-YY-A  =  Hurricane Combo
- YY-XX-A  =  Crescent Moon Strike

- <u>Foreign Input Combos</u>
  
  - XX-Y(X)-A  =  Crescent Moon Strike to Hurricane
  
  - YY-X(Y)-A  =  Hurricane to Crescent Moon Strike


### Transition Combo Pairs - Section 5: Free-Form FI Combos

- Note 1: This section is to essentially allow for combos that go beyond their respective input limits to make certain combos have transitions when they normally wouldn't—otherwise known as "foreign exceptions" in the document.
- Note 2: This section will also house more launcher FI combos, as well as rules for which attack type gets which launcher type.

**Set 1 - Straight Attack Launcher Type: Sho-hog-ken**

- <u>Foreign Input Combos</u>
  
  - Double Kick to Sho-hog-ken
    
    - Y-X-(A) 
  
  - Donkey Kick to Sho-hog-ken
    
    - YY-XX(A)
  
  - Double Axle to Sho-hog-ken
    - YYY-X(A)
  
  - Werewheel Rush to Sho-hog-ken
    - YYYY-X(A)
    - YYYY-XX(A) 
    - YYYY-XXX(A)
  
  - Knuckle Sandwich and Unleashed Knuckle Sandwich to Sho-hog-ken
    - YY-XX-Y(A)
    - YY-XX-YY-(A)
    - YY-XX-YY-X(A)

**Set 2 - Hook Attack Launcher Type: Wild Whirl Were-hammer**

- <u>Foreign Input Combos</u>
  
  - Rolling Kick to Wild Whirl Were-hammer
    
    - X-Y-(A)
  
  - Egg Scrambler to Wild Whirl Were-hammer
    
    - XX-YY(A) 
  
  - Wereclap to Wild Whirl Were-hammer
    
    - XXX-Y(A) 
  
  - Earthshaker to Wild Whirl Were-hammer
    
    - XXXX-Y(A)
    - XXXX-YY(A)
    - XXXX-YYY(A)
  
  - Ultimate & Unleashed Wild Combo to Wild Whirl Were-hammer
    
    - XX-YY-X(A)
    - XX-YY-XX-(A)
    - XX-YY-XX-Y(A)

**Set 3 - Foreign Exception Combos (FECs)**

- <u>Foreign Exceptions</u>
  - *Extended* Wereclap to Double Axle
    - XXX-Y(XX)
  - Aerial Claw Slash & Spin (ACSS) to Flying Double Punch Crush (FDPC)
    - XX-A-(Y)
      - "Y" input uses the finisher of FDPC.
  - Flying Double Punch Crush (FDPC) to Aerial Claw Slash & Spin (ACSS)
    - YY-A-(X)
      - "X" input uses the finisher of ACSS.

  - Feasible Typhoon to Shooting Star
    - XXX-(Y)-A
      - "Y" input uses the 1st UI of Shooting Star Combo.

  - Feasible Shooting Star to Typhoon
    - YYY-(X)-A
      - "X" input uses the 1st UI of Typhoon Combo.

  - ACSS to Typhoon to Hurricane - ("Orbital Disk", as of ver2.0)
    - XX-A-(X)-(YY)-(A or X)
      - 3rd "X" input is the 1st UI of Typhoon Combo.
      - Last two "Y" inputs are the first two UIs of Hurricane Combo.
      - Last "A" input is for the Hurricane Combo Finisher.
        - Alternatively, last "X" input is for the Typhoon Combo Finisher.

  - FDPC to Shooting Star (SS) to Crescent Moon Strike (CMS) - ("Full Moon", as of ver2.0)
    - YY-A-(Y)-(XX)-(A or Y)
      - 3rd "Y" input is the 1st UI of SS Combo.
      - Last two "X" inputs are the first two UIs of CMS.
      - Last "A" input is for the forwards punch finisher of CMS.
        - Alternatively, last "Y" input is for the SS Combo Finisher.

  - <u>*Potential* Foreign Inputs for FECs "ACSS-FDPC", "FDPC-ACSS", "ACSS-TC-HC" (Orbital Disk), and "FDPC-SS-CMS" (Full Moon)</u>
    - ACSS-FDPC into FDPC-SS-CMS (Full Moon)
      - XX-A-(Y-XX-A or Y)
    - FDPC-ACSS into ACSS-TC-HC (Orbital Disk)
      - YY-A-(X-YY-A or X)
    - Swapping between ACSS-TC-HC (Orbital Disk) and FDPC-SS-CMS (Full Moon)
      - XX-A-X-Y(X)-A or (Y)
      - XX-A-X-Y(X)-A or X
    - Swapping between FDPC-SS-CMS (Full Moon) and ACSS-TC-HC (Orbital Disk)
      - YY-A-Y-X(Y)-A or (X)
      - YY-A-Y-X(Y)-A or Y
</details>

------------

## v2.0 - Implementation of Combo Extensions & New Aerial Moves

<details>
<summary>The newest update of Foreign Input System consists of...</summary>

### Wild Extenders:
#### Straight/Hook Attacks
 - Double Kick > Double Axle (YXX-XX)
 - Rolling Kick > Wereclap (XYY-YY)
 - [v2.1] Feral Wild Whirl > Egg Scrambler (XXX-XX-B-YY)
   - _[v2.0] Feral Wild Whirl > Were-Tornado_
 - [v2.1] Feral Were-hammer > Donkey Kick (YYY-YY-B-XX)
   - _[v2.0] Feral Were-hammer > Missile Punch_
 - [v2.1] Werewheel Rush > Missile Punch (YYYY-XXX-B)
 - [v2.1] Earthshaker > Were-Tornado (XXXX-YYY-B)

#### Special Attacks
 - Wereclaw Charge > Werewheel Rush (Dash + Y > Mash Y)
 - Triple Wild Claw > Earthshaker (Dash + X > Mash X)

#### Aerial Attacks
 - (Aerial) YYA-Y-XX-A/Y
 - (Aerial) XXA-X-YY-A/X
 - (Aerial) XXXX-XA
 - (Aerial) YYYY-YA

### Shield Mechanics
#### Werewhip into...
 *("| |" is a "Hold & Release" Input—press for the 1st action, release for the 2nd!)
 - Feral Finishers (LB + LS Back + X > X or Y)
 - Werewheel Rush Finisher (LB + LS Back + X > B)
 - Sho-hog/claw-ken (LB + LS Back + X > A)
#### Tricky Tornado Uppercut into...
 - 2nd Hurricane UI [(LB + LS Back + Y) > |X|]
 - 1st SSC UI [(LB + LS Back + Y) > |Y|]

### The Double Axle Combo Divekick
 - Most aerial combos starting with X or Y can end in X or Y—the last input being the divekick
  - XXA and YYA don't have a direct divekick transition, but have a workaround via Typhoon and Shooting Star
 -  Can also be performed as a Finisher FI for UKS-to-UWC

### New Aerial Options!
 - **All** launchers can transition into Aerial version of Spinning Needle and Were-Rush by quick-hold-&-release of A or B respectively.
   - The timing can be tricky, so make sure to at LEAST hold the button during the launcher animation itself and then release during the end of it !!
</details>

------------

## v3.0 - Implementation of Beta Attacks & the Air Levels

<details>
<summary>Elevate your mind and your combo play with ver3.0 of FIS!
With the additions of Beta Attacks and the Air Levels—let's see where you can go.</summary>

### What to Explore...
#### 1. The Beta Attacks

  Experience some retro attacks from Sonic Unleashed's beta, thanks to Archxe and BaconYum!
  Self Launcher, Gatling Guns, and an Aerail Werewhip! Here are some combos with retro moves:

  *("| |" is a "Hold & Release" Input—press for the 1st action, release for the 2nd!)
  - YY-XX-Y-B: Knuckle Slam Combo
  - YY-XX-|Y|: Claw Toss
    - YY-XX-|Y|-A: Double Decker Combo
    - YY-XX-|Y|-X: Vertical Gatling Gun
    - YY-XX-|Y|-B: Slanted Gatling Gun
    - YY-XX-|Y|-X/B-Y-(YY or XX): Fallen Barrage
    - <u>(NEW) Aerial YY-B: Flying Double Punch Crush (Knockback)</u>
    - <u>(NEW) Were-Tornado + A: Storm Lift</u>
    - <u>(NEW) XX-|X|: Typhoon Combo (Extended)</u>
    - <u>(NEW) Hold/Press X + B: Egg Mixer</u>
    - <u>(NEW) Hold/Press Y + B: Meteor Kick</u>
    - <u>(NEW) YYY-XX-XX: Joint Strike Gambit</u>
    - <u>(NEW) XXX-YY-YY: Cunning Curveball</u>

  - YY-XXX-B: Stallion Stampede
  - XX-YYY-B: Omelette Flip

  - Aerial YYXX-X: Moonrise
  - Aerial XXYY-Y: Tsunami

  Furthermore, the Skills menu now has indicators for moves with quick press-and-release inputs, such as Longitude and Latitude Slash (they are slow press indicators—keep an eye on the input animation!)

#### 2. The Air Levels:
  Utilizing the bottom two aerial moves or pressing Y/X on the dive kicks allows you to soar to a higher level... literally!
  The Self Launcher allows YOU to execute higher-level aerial moves and maybe add traversing and platforming in the stages...

#### 3. Combo Sets: 
  ...Hm? Tired of having to unlock a bunch of moves over and over again?
  Thanks to the Combo Set system (by yours truly), you can unlock multiple combos in one go! 
  No more worrying about spending 180+ levels when you can unlock them all before you get to Cool Edge Night.

#### 4. Miscellaneous Improvements:

  Existing and upcoming features for this next major update!
  - A return to SU Refined's movement adjustments, with tighter controls, higher jumps, and faster dashes!
  - The main mod is separated into X360 and PS3 versions for save compatibility.
  - EXP absorption distance has been increased! Make the most of your EXP collection!
  - Thanks to Starlight, the mod has received DLC Support for ver3.0 XBOX 360 version, Combo Transitions Only, and Harder Enemies Addon). [Refer to this tutorial link for DLC mod installation.](https://gamebanana.com/tuts/17786)
  - Also thanks to Starlight, a new Combo Practice Arena for you to peacefully improve your combo play!
  - Backward Compatibility for version 1.0 and 2.0. You can finally access refined, past versions of FIS for your enhanced enjoyment!
  - Divekicks are now triggered by quickly holding and releasing the A Button, commonly found in Finishers.
  - Larger hitbox for the Punch Barrage of Unleashed Knuckle Sandwich (YY-XX-YY-(X)X)
  - Fixed up the hit collision for Flying Double Punch Crush (Aerial YYA)
  - Donkey Kick Combo and Egg Scrambler's transitions are now optimized to less accidentally trigger the alternates. This is balance things out for UKS (Unleashed Knuckle Sandwich) and UWC (Unleashed Wild Combo)
  - All aerial combo FICs and FECs are now accessible through the Jump and Swing Ball combo routes.
  - Alternate combo (Aerial) YY-B unlocks after Crescent Moon Strike. It acts like (Aerial) YYA but allows you to do Knockback like before.
  - New combo route for Were-Tornado, leading to Self Launcher.
</details>

------------

## v3.0 Phase 2 - Integration of Custom Attacks & Global Grab Functionality

<details>
<summary>Release your limits with the 2nd Phase of FIS ver3.0.
You now have access to Custom Attacks & a Global Grab—rock your potential once again!</summary>

### What's new...
Experience the new world of custom attacks for Sonic Unleashed's 17th anniversary! Witness Foreign Input System in the most polished state since Version 1.0!

#### 1. Custom Attacks:
Fully custom combos have entered the fray of Werehog combos, letting players bare witness to a new age of SU combat systems (We're aware of a recent UR mod which does that)! (Text in * means not in skills menu, text in || means hold/release)

- Y-XX-B: Breaker Strike (also with YYY-XX-B# and XXX-YY-B#)
- YY-XX-Y-B-BB: Rotary Strike*
- YY-XX-Y-B-XX: Anterior Strike*
- YY-XX-YY-X-B: Falling Shotgun
- YY-XX-YY-XX-BB-A: Dragoon's Doom

- XX-YY-XX-B: Swift Cyclone
- XX-YY-XX-B-A: Aerial Sweep
- XX-YY-XX-BB: Swift Hailstorm
- XX-YY-XX-Y-B: Wild Hailstorm
 - XX-YY-XX-Y-B-Y: Storm's End#
 - XX-YY-XX-Y-B-A: Meteorite Crash
- XX-YY-XX-YY-B: Phoenix Ascent (Also with XXXX-YYYY-B* and YYYY-XXXX-B*)

- YYY-|B|: Screwdrive Kick
- XXX-|B|: Were-Shot 
- Divekick has new paths:
  - Divekick-Y = Self Launcher 
  - Divekick-X = Screwdrive Kick
  - Divekick-A = Diving Bodypress
  - Divekick-B = Were-Shot

#### 2. Aerial Combo Grabs:
Thanks to observations of the Preview Build of Sonic Unleashed, you can grab onto ledges, bars, columns, etc. after doing jump aerial combos! The diversity of Werehog platforming and combat has only increased!

#### 3. Harder Enemies Addon Revamp
Harder Enemies Addon has been rebuilt from the ground up to create balanced but difficult enemy challenges (NOTE: NOT COMPATIBLE WITH BALANCED SCORE ADDON OR COMBAT TRAINING ARENA):
- Hard Mode adjusts enemies based on their attack ratios, guard/dodge rates, attack detection, reactions to attack types, and other behavioral changes.
- Expert Mode (Normal) has Hard Mode changes + add health, strength, EXP, and attack number adjustments! It also includes new Boss improvements and challenges.
  - Dark Gaia Phoenix now has progressively faster Homing Feathers and longer Shotgun Feathers
  - Dark Moray shoots more ice spikes
  - Dark Guardian has more health and attack damge but longer downtime. (Sadly, I couldn't modify his health thresholds)
  - Egg Dragoon has expanded attack damage, range, mobility, etc. (I couldn't modify the Egg Fighters, though)

#### 4. Balanced Score Addon
This new mode seperately allows for balanced hit counter and critical attack scores, allowing for more varied gameplay and incentives to use combos and QTEs together. (NOTE: NOT COMPATIBLE WITH HARD ENEMIES ADDON OR COMBAT PRACTICE ARENA)
- Enhanced (Normal) offers just the changes of Hit Counter/CA Score
- Enhanced (Hard/Expert) offers those Hit Counter/CA Score changes + their difficulty increases + higher rank requirements for certain stages.

#### 5. Miscellaneous Changes, Combo Improvements, and Bug Fixes
- Claw Toss has been remapped to to YY-XX-Y-B instead of YY-XX-Y-|Y|, while Knuckle Slam Combo has been set to YY-XX-YY-B
- Dive Kick has improved targetting, to a nearly accurate degree
- Flying Needle and Aerial Rush have been remapped Aerial Y-A/X-A and Y-B/X-B for significantly more consistent execution.
- Flying Needle Attack now also has multi-hit!
- 'Movement' option now has better walking progression for tighter platforming, higher and farther jump height/distance, increased grabbing range, and maintains existing improvements.
- Combat Training Arena has fixes to navmesh and water tags, hopefully improving enemy pathing and the small bug with no water splashing.
- Fixed inconsistencies with inputs for Joint Strike Gambit (YYY-XX-XX)
- Fixed inconsistencies with inputs for Aerial Sweep (XX-YY-XX-B-A)
- Crescent Moon Strike (YY-XX-A) and Hurricane Combo (XX-YY-A) now have their alternative finishers set to B, while removing some unnecessary ones.
- Redid the Launcher FEC for UWC to use V-Wild Whirl
- Fix the unlock levels for Aerial Sweep for FIS MAIN
- Removed the Health changes in DLC for Expert Mode (HEA and BScore)
- Fixed score issues in Expert Mode, Balanced Score
- Improved the behaviour and reaction of Medium Enemies, no longer attack when doing the basic attacks. They will attack certain finishers, so you can't spam the same moves the whole time.
- Other misc. changes and fixes.
- Fixed CTO issues for V3 Phase 1 and 2, where the early form of Were-Hammer was broken (no fourth input)
- Removed the armed slam-down's forward movement for Fallen Barrage, allowing for a consistent punch barrage.
- Fixed the multi-hitbox of Flying Needle Attack
- Other miscellaneous fixes that I forgot to mention.
</details>

------------

## v3.6 - Integration of Quick-Starts, True Held Inputs, and the Axle Shot Network

<details>
<summary>Unleash the bullet with the 2nd Anniversary Update of FIS, with ver3.6!
Quick-Starts & True Held Inputs refine your flow, and the Axle Shot Network is now LIVE. Give it your best shot!</summary>

### What's new...
Werehog R&D introduces the 2nd Anniversary update of Foreign Input System... Version 3.6!
This update brings in Quick-Starts & Held Inputs for better combat flow, alongside the Axle Shot Network to evolve the offensive & evasive capability of Werehog combat!

#### 1. Quick Starts
Quick Starts are Werehog R&D's solution to minimizing end-lag for combo finishers! Once you fully execute a retail combo (through conventional means or through FICs and Wild Extenders), pressing Y or X will cycle you back to the first punch or claw attack of Were-Hammer and Wild Whirl respectively. Now players can enjoy a better combat flow when committing to longer combos and moving to newer combos on the fly!

#### 2. Held Inputs
True Held Inputs now replace the original "Release Inputs", allowing for better timing of such combos (i.e. Longitude Slash) without the misinputs caused by Release Inputs.

#### 3. **<u>The Axle Shot Network</u>, by ini of Cooliniau**

<img src="https://file.garden/af76ptn7Ry9lYjcB/ASN-GIFs/ASN-Logo_Night.png"></img>

The Axle Shot Network (ASN) is an *offensive & evasive mobility subsystem* made within <u>***Foreign Input System***</u>—which focused on expanding the combo capabilities of the Werehog. These two elements are showcased with the **Ricochet System** & **Axle Traversal System** respectively: the former leading to pinball-esque attacks, and the latter leading to a different means of on-field & in-combat traversal.

##### Ways to access ASN...

**"[ ]" means hold; usually during the on-going attack animation, however the timing can vary!*

**(Base & Unleash) While in combos:**

- Double Axle Combo: YYY-X-[A]
  
  - PlayStation: Tri-Tri-Tri >> Sqr >> [Crs]
- Tricky Tornado Uppercut: (LB + LS Back + Y) -> [A]; can press "A / Cross" again to initiate another Axle Homing Shot.
  
  - PlayStation: (R1 + LS Back + Tri) -> [Crs]
- Unleashed Wild Combo: XX-YY-XX-Y-[A]; can press "A / Cross" again to initiate another Axle Homing Shot.
  
  - PlayStation: Sqr-Sqr >> Tri-Tri >> Sqr-Sqr >> Tri >> [Crs]
    
  - If you press X* at XX-YY-XX-Y-(X*) and miss the early on-hit Multi-Kick, you may be able to go into ASN late.
    
    - PlayStation: Sqr* at Sqr-Sqr >> Tri-Tri >> Sqr-Sqr >> Tri >> (Sqr*)
- During *any* Self-Launcher, press "A / Cross" or "B / Circle" to do either an Axle Homing Shot or Axle Dive.
  
  - Air Level 2 (Self-Launch after a prior Launcher) can only do Axle Dive with both "A" and "B".

<u>***Disclaimer:***</u>
All of the footage presented here are produced from *earlier builds* of ASN—as such, any inconsistencies between this and the GameBanana release ***should be expected***. Treat what you see here as examples of what to at least look out for when learning ASN. - ini

---

##### Ricochet System
[![Watch](https://file.garden/af76ptn7Ry9lYjcB/ASN-GIFs/WEBP/ASN_RicochetSys.webp)](https://file.garden/af76ptn7Ry9lYjcB/ASN-GIFs/WEBP/ASN_RicochetSys.webp)

Performing the Axle Homing Shot will send you straight into the Ricochet System.
Inputs for each Axle Ricochet bounce are as follows:

####### ***Ricochet Lv. 1*** - If you bounce *once*, on-hit:

(*UI = Unique Input)

<img src="https://file.garden/af76ptn7Ry9lYjcB/ASN-GIFs/WEBP/ASN_RicochetSys-Lv1.webp" width="427" height="240" autoplay loop></img>

- Y / Triangle = 1st UI Flying Double Punch
  
- X / Square = 1st UI Aerial Claw Slash
  
  - These first two can lead into the Air Levels, like how FIS handles them.
- A / Cross = **Altered Typhoon Finisher**
  
  - Pressing A again initiates an <u>Axle Dive Lv. 1</u>, and another A press transitions into the Typhoon Finisher; sequence is ***loopable on-hit***.
    
  - Should the Axle Dive land on an enemy/object, you will re-activate the 1st R-Bounce, which you can simply let loose to see if you can get a HIGHER level mid-combat...
    
- B / Circle = Aerial Rush
  

####### ***Ricochet Lv. 2*** - If you bounce *twice*, on-hit:

[Camera will **zoom out**.]

(*UI = Unique Input)

<img src="https://file.garden/af76ptn7Ry9lYjcB/ASN-GIFs/WEBP/ASN_RicochetSys-Lv2.webp" width="427" height="240" autoplay loop></img>

- Y / Triangle = 1st UI Shooting Star
  
- X / Square = 1st UI Typhoon
  
- A / Cross = <u><strong>Altered Aerial Dive-Kick</strong></u>
  
  - This Dive-Kick has 2 parts to it: *early & late*. <u>Early</u> on-hit leads into an Altered Multi-Kick, and <u>Late</u> on-hit leads to an Uncurled Axle Bound.
    
  - Early / Late differences:
    
    - Y / Triangle = 1st UI Rising Sweep (early) / Crescent Moon Strike Finisher (late)
      
    - X / Square = 1st UI Crossing Windmill (early) / Hurricance Combo Finisher (late)
      
    - A / Cross = Altered Typhoon Finisher
      
    - B / Circle = Ricochet Kick
      
  - All of these offer ways to get back to the 1st Ricochet, but this time from your *current position*.
    
- B / Circle = Aerial Rush
  

####### ***Ricochet Lv. 3*** - If you bounce *thrice*, on-hit:

[Camera will **zoom out further** & game will **slow down** temporarily.]

(*UI = Unique Input)

<img src="https://file.garden/af76ptn7Ry9lYjcB/ASN-GIFs/WEBP/ASN_RicochetSys-Lv3.webp" width="427" height="240" autoplay loop></img>

- Y / Triangle = Axle Dive Lv. 2
  
- X / Square = 1st UI Typhoon
  
- A / Cross = <u><strong><em>Axle Homing Shot (Forward)</em></strong></u>
  
  - This grants a taste of the Unleashed Axle Shot Network by allowing you to initiate <u>3 Axle Homing Shots</u> & <u>3 forward Ricochet Bounces</u>—the **3rd of each** being *loopable* should you always be able to land a hit.
    
  - That said, if any of your Axle Homing Shots *miss*, you will pause via Multi-Kick...
    
    - The 1st two Multi-Kicks allow you to continue your AHS chain, but pressing A during the 3rd will activate the *Ricochet Kick*. Should it connect, you'll re-start the Ricochet System.
      
    - Homing Chain options:
      
      - X / Square = Altered Aerial Dive-Kick

      - B / Circle = Flying Double-Punch Crush Finisher
        - Can be useful for stopping the action early...or if you just want to look cool, lol.

    - Multi-Kick options prior to / on the 3rd:
      
      - Y / Triangle = Axle Dive Lv. 2
        - On-hit, you will initiate 2nd Level Ricochet Bounce and its options.
        - On-miss, you will initiate the Uncurled Axle Bound and its options.

      - X / Square = 1st UI Typhoon

      - A / Cross = Continue Axle Homing Shot (prior to 3rd M-K) / Ricochet Kick (on the 3rd M-K)

      - B / Circle = Aerial Rush

- B / Circle = Aerial Rush
  

##### Axle Traversal System

<img src="https://file.garden/af76ptn7Ry9lYjcB/ASN-GIFs/WEBP/ASN_TraversalSys1.webp" width="640" height="360" autoplay loop></img>

If the Axle Homing Shot ever misses its foe(s), or if you see a slide on the ground...
You can expect to go into the Axle Traversal System (ATS).

**Ways to access ATS...**

- ANY time you see a specific type of <u>slide w/ an effect</u>, that is the Axle Slide.
  
  - To initiate the Axle Jump, try pressing "B / Circle" on:
    
    - 2nd UI Rolling Kick
      
    - 2nd UI Double Kick
      
    - Missing an on-hit Were-Shot and rebounding from the ground
      
  - You can also press "A / Cross" on:
    
    - Any of the last 3 inputs of Wild Whirl / Were-Hammer (after Axle Slide)
      
    - Rolling Kick Finisher
      
    - Double Kick Finisher
      
    - Either of the first 2 inputs of Egg Scrambler / Donkey Kick (after Axle Slide)
      
    - Double Axle Combo (on-miss)
      
    - Were-Claw Charge
      
      - Time a Hold "A / Cross" press at the beginning to immediately activate.
    - Triple Wild Claw
      
      - Time a Hold "A / Cross" press at the beginning to immediately activate.
    - During the Rolling action of Stallion Stampede / Meteor Kick / Dragoon's Doom
      
- The Axle Slide can also initiate after a *dormant* Axle Ricochet bounce (as in you do nothing during that).
  
- To perform <u><em>Axle Traversal</em></u>, repeatedly press the "A / Cross" button after an Axle Jump—this should lead to a sequence of Axle Kick >> Axle Slide >> Axle Jump >> repeat.
  
  - There may be instances during combat / exploration where the Werehog would go into free-fall during the Dive-Kick via sliding off an enemy's model or oddly-sized object collision...
    
    - Unfortunately, that is one of many weird quirks with Sonic Unleashed I wish we could do without LOL.
    
    <img src="https://file.garden/af76ptn7Ry9lYjcB/ASN-GIFs/WEBP/ASN_TraversalSys2.webp" width="427" height="240" autoplay loop></img>

- The Axle Slide in of itself also has a few options for the X / Square, Y / Triangle, and B / Cross inputs:
  
  - Y / Triangle = 1st UI Rolling Kick
    
  - X / Square= 1st UI Double Kick
    
  - B / Cross= Spinning Were-Clap (moveable)
    
    - If you also wish to do this move during regular combos...
      
      - Hold "Y / Triangle" around the start of 3rd UI Wild Whirl
        
      - Hold "Y / Triangle" during the Rolling Kick Finisher
        
      - Hold "Y / Triangle" around the ending to 1st UI Double Axle
        

**While in the Axle Traversal System [ATS], here's how you can go into the Ricochet System from there:**
(The following must be done during an *Axle Slash*, which is "X / Square, Y / Triangle, or B / Circle" after doing an Axle Jump)

<img width="427" height="240" alt="ASN_TraversalSys-Combos3" src="https://github.com/user-attachments/assets/416a774b-aadf-4f05-b0d3-3ad42bf476d8" />

- Pressing "A / Cross" during the Axle Slash leads to an Axle Homing Shot.
  
  - Pressing "A / Cross" (Axle Homing Shot / AHS) or "B / Circle" (Ricochet Kick / RK) after the 2nd unique input (UI) of Crossing Windmill will get you into Axle Ricochet, if connected.
    
    - Crossing Windmill (*w/ Axle Slash):
      
      - AHS: X*-X-X-A / Sqr >> Sqr >> Sqr >> Crs
        
      - RK: X*-X-X-B / Sqr >> Sqr >> Sqr >> Circ

      <img src="https://file.garden/af76ptn7Ry9lYjcB/ASN-GIFs/WEBP/ASN_TraversalSys-Combos1.webp" width="320" height="180"></img>
        
  - Pressing "A / Cross" (Axle Dive) or "B / Circle" (Ricochet Kick) after the 2nd UI of Rising Sweep will get you into Axle Ricochet, if connected.
    
    - Rising Sweep (*w/ Axle Slash):
      
      - AHS: Y*-Y-Y-A / Tri >> Tri >> Tri >> Crs

          - Holding "A" during the later part of the 2nd UI leads to Axle Dive Lv. 2

      - RK: Y*-Y-Y-B / Tri >> Tri >> Tri >> Circ

      <img src="https://file.garden/af76ptn7Ry9lYjcB/ASN-GIFs/WEBP/ASN_TraversalSys-Combos2.webp" width="320" height="180"></img>

  - Pressing "B / Circle" after the Axle Slash will activate the Ricochet Kick—if it connects, you will be in Axle Ricochet.
    

##### Lesser Unleash State & Greater Unleash State

<img width="640" height="360" alt="ASN_LesserGreaterUnleash-2" src="https://github.com/user-attachments/assets/387f957e-fe89-4258-b6e0-b6223dc66f85" />

Now, when going into Unleash Mode, there are two states to concern yourself with: Lesser & Greater Unleash.

Simply put:

- <u>*Lesser Unleash*</u> is slower, yet has access to Axle Traversal combos that CAN send you into Greater Unleash.

  <img width="427" height="240" alt="ASN_LesserGreaterUnleash-1" src="https://github.com/user-attachments/assets/5968ba7b-c3ad-4ebd-b773-f1e961a0d25a" />
  
  - Axle Homing Shot Mode, after **on-hit Ricochet:**
    
    - Y / Triangle = Unleashed Axle Dive Lv. 1
      
    - A / Cross = Lesser Axle Shot (Forwards)
      
    - B / Circle = State Switch Kick
      
      - If connected with an enemy, the game will slow down & your Axle Shot options will upgrade in speed (x2).
        
      - Multi-Kick acts as a chance to refresh Greater Unleash w/ the SSK.
        
    - X / Square = Crossing Windmill
      
      - Continuously mashing X / Square will lead to a slightly longer Multi-Kick Pause...
        
        - During this Pause, *ALL buttons* lead back to a regular Axle Homing Shot.
          
        - If you manage to land this Multi-Kick on an enemy, it leads to the same on-hit outcome as SSK.
          
  - Axle Homing Shot Mode, after an ***Axle Rebound* from the ground:**
    
    - Y / Triangle = Rising Sweep
      
      - Continuously mashing Y will lead to a slightly longer Multi-Kick Pause...
        - During this Pause, *ALL buttons* lead back to a regular Axle Homing Shot.
        - If you manage to land this Multi-Kick on an enemy, it leads to the same on-hit outcome as SSK.

    - X / Square = Crossing Windmill
      
      - Continuously mashing X will lead to a slightly longer Multi-Kick Pause...
        - During this Pause, only the "A" and "B" buttons are available—both lead back to a regular Axle Homing Shot.
        - If you manage to land this Multi-Kick on an enemy, it leads to the same on-hit outcome as SSK.

    - A / Cross = Lesser Axle Shot (Forwards)
      
    - B / Circle = State Switch Kick
      
      - Is less steep in verticality & slower than Greater Unleash Kick.
      - If connected with an enemy, the game will slow down temporarily (not always constant if you're fast enough) & your Axle Shot options will upgrade in 2x speed.
      - Multi-Kick acts as a chance to refresh Greater Unleash w/ the SSK.
      - Acts as <u>Slide-less</u> "Axle Traversal" on-landing.

- <u>***Greater Unleash***</u> is *VERY* fast, very easy to lose & has no access to Axle Traversal attacks.

  <img width="427" height="240" alt="ASN_LesserGreaterUnleash-3" src="https://github.com/user-attachments/assets/cc1928f7-7f00-4da9-8800-52558718e200" />

  - Axle Homing Shot Mode, after <u>**on-hit State Switch Kick**</u>:
    
    - Y / Triangle = Unleashed Axle Dive Lv. 2
      
      - Has a camera & game speed indicator on-hit.
      - Hitting Y activates the 2nd UI of Rising Sweep, saving an extra input.

    - X / Square = Greater Unleash Kick
      
      - Is steeper in verticality & faster than the State Switch Kick.
      - If connected with an enemy, you will maintain Greater Unleash w/ no slo-mo (has camera zoom out for indication).
      - Multi-Kick acts as a chance to refresh Greater Unleash w/ the SSK.

    - A / Cross = Greater Axle Shot (Forwards)
      
    - B / Circle = Greater Axle Shot (Backwards)
      
  - In Greater Unleash, the Kick switching to the X / Square button is pretty much prevent spamming the B / Cross button for the same move—since both G-Unleash Kick & G-Axle Shot lead to a backwards outcome, it's better to let you experience the speeds of the Greater Unleash State sooner w/ a Sped Up Axle Homing Shot.
    
  - If you manage to maintain Greater Unleash when the Unleash Meter runs out, you'll be in a state similar to the activatable Team Blast in <u>*Sonic Heroes*</u>—in other words, so long as you can keep it up, you can keep doing Greater Unleash Mode actions as base Werehog. - ini
    

##### One last thing...

Make sure to be mindful of your **surroundings** while in this form of play—your skills in improvisation WILL be put to the test !!

Other than that—<u>***have a blast "logging into" the Axle Shot Network***</u>. - ini

<img src="https://file.garden/af76ptn7Ry9lYjcB/ASN-GIFs/WEBP/ASN_RicochetSys-Lv2-2.webp" width="640" height="360"></img>

---

<img width="640" height="360" alt="ASN_LesserGreaterUnleash-4" src="https://github.com/user-attachments/assets/5d43084c-814a-494f-b435-a178d41cae3b" />

---

<img src="https://file.garden/af76ptn7Ry9lYjcB/ASN-GIFs/WEBP/ASN_RicochetSys-Lv2-3.webp" width="640" height="360"></img>

</details>