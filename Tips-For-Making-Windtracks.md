# TIPS FOR MAKING WINDTRACKS

## General setup

Open WindTrackCreator (WTC) on one half of your display. Open an MPC-HC/BE player on the other half. You will be reviewing codes entered in real time using WTC and frame advancing/rewinding/skipping using MPC. Although WTC provides fan speed selections, a better alternative is using your keyboard numbers 0,5,1,4, and 7. Muscle memory will kick-in for adding commands quickly and easily.

Get comfortable. You are going to be at-the-ready constantly with your tools as the movie progresses. Those tools are a matter of preference and you will be using the right arrow key the most. When creating a WindTrack for the first time, I use a keyboard and mouse. The keyboard for numbers and directional keys - the mouse to focus WTC or MPC depending which I need to interact with. With MPC in focus, entering a numbered fan speed via the keyboard enters the command to WTC without focusing it. MPC and WTC interact in unison but once MPC has been manually taken out of focus, you will need to manually put it back in focus to proceed.

Typically, I watch a title I've never viewed before normally so as not to spoil it for myself. If I determine it Windtrack worthy, I get busy with WTC. Then I watch it again to proof it. I always find something to change - A wind event occurred during one of those 4 second skips I wasn't aware of or a command(s) just doesn't flow with the movie, or I made a mistake, etc. I edit as I re-watch which requires pausing, seeking, etc. Sometimes I restart HTFanControl and the movie to playback what I changed but not often. There are times I edit with the audio off. Marvell stuff for example. There's usually so much going on at fast pace. It keeps me focused without allowing the audio to influence wrong decisions.

When I proof a title, I'm at my main seating position with my cordless mouse and remote control. The mouse to edit WTC commands and the remote for MPC movie navigation. My remote mimics most keyboard commands. Because I am now proofing and not creating, interaction will be minimal so I am watching normally in fullscreen for any changes I want to make. When I notice an edit, I press pause and framestep backward to the exact frame where the edit begins. Next, I have this keyboard key mapped to my remote "\". This windows the full screen movie to half my display. The other half already has WTC open waiting for an edit. I do the edit and return to fullscreen by pressing "\" again. You can also double click the MPC field. Then play and the proof resumes.

WTC will display a red code if a blow timing conflicts with another. For example, creating a command too soon after the previous command be it a new blow or a fan speed change. A red error will fail to do anything but continue what it was doing in the previous command. WTC will display a yellow code for a conflict that is not as blatant as a red code but will still attempt to honor it - you will not notice it though. Time spacing between blows are relative to your fan calibration settings. WTC provides Spinup and Spindown Offset settings in its GUI to match your calibration. Changes affect red and yellow conflicts.

## MPC Player Setup

During playback, right click the MPC player Frame Time in the lower right hand corner and select 'Show milliseconds'. This allows you to analyze frames mathematically very accurately if desired. I find about 1000ms is required for a blow to be noticeable and/or a speed change. Regardless, timeframe codes will enter to the nearest 1000th of a millisecond although typically frames are only 100ths apart depending on the movie frame rate.

In MPC set 'Jump distance medium' to 4000. This will seek video 4 seconds while searching for blows. Any more, you might miss a blow opportunity. Any less, seeking will become cumbersome and time consuming. You will get a feel for the 4 second skips during scenes for any potential blows you might have missed during that 4 second jump. Some scenes are a lot of dialog and/or lull in the action with no potential wind blows. You can quickly advance past these. Should a subtle wind blow be missed during those advances, you'll notice when you proof. Some scenes have a multitude of potential fan commands so you don't want to skip those. Play them in real-time so nothing is missed. You'll also get a better 'feel' for the scene allowing you to digest the best course of action for wind commands.

Using keyboard direction arrows is the best way to navigate MPC. Like the number keys, muscle memory will kick-in as you use them to navigate the title.

In MPC/Keys, map 'Jump Forward Med' to your keyboard Right Arrow by double clicking that value and pressing your keyboard Right Arrow key, then save. Same with 'Jump Backward Med' using the Left Arrow key. Now you can advance or rewind 4 seconds per press.

Map 'Framestep' to your Up Arrow key and 'Framestep back' to your Down Arrow key. Now you can advance or rewind one frame at a time seeking the exact frame you desire. Pressing either during playback pauses the video. Holding down either key displays the frames in real-time for faster seeking.

You may find mapping 'Fullscreen' to your backslash keyboard key useful described above.

You may want to enable the 'Global Media Keys' setting at the bottom of the Keys menu depending if you use one remote to harmoniously control all devices using the same command from the same remote.

Enable 'Process priority above normal' and 'Show Seek Time' in MPC settings. Also, 'Fast seek (on keyframe)'.

## Do's and Don'ts

Now that you are setup and have some understanding of settings and usage it's time to create a Windtrack. Here's a few tips I'm still learning to apply. Of course they are debatable and part of each individuals interpretation. These are my preferences but not rules although I consider some a standard.

Imo, the single most important thing to absorb is the CAMERA filming the scene is YOU. YOU are in the movie. YOU are there. YOU are either involved or not involved in some type of wind - NOT WHAT YOU ARE LOOKING AT! So, you have to constantly imagine yourself from the CAMERA vantage point - first person point of view. Isn't this the intention of filmmakers to begin with? Imo, this is a huge part of creating a well done Windtrack.

Although you may be witnessing a tremendous wind blowing event you have to ask yourself a couple simple questions: From where I am placed in the scene (being the camera filming the action) DO I FEEL WIND? If so, how intense and for how long? If I feel wind at all, how long did it take to arrive and leave MY location - not the location I'm looking at? This difference might only be a few frames but our senses are smart and know when timing is off.

Take into consideration: Are YOU really in the wind or did you ZOOM into the wind event without actually leaving your position where there is no wind? Are YOU really in the wind or are you just panning giving the illusion YOU are feeling windy when really you're just moving your head from one side to the other watching something go by that's windy?

Less is more - The element of surprise is more immersive than how often the fan blows. However, my preference is to have the fan blowing when it should obviously be blowing no matter if it's repetitious or long winded (pardon the pun). If I see or hear wind blowing and clues suggest I'm in it, I send a command(s) until I'm not. I can't immerse myself when I'm in a wind event but want to ignore it because I don't like the wind anymore. Any clue that reminds me I'm not feeling wind when I should, takes me out of the immersion. Perhaps it's a side affect from creating Windtracks others don't experience? At any rate, perhaps the directors intent was to put the viewer in an uncomfortable windy environment to elaborate the experience of what is taking place. We experience it one step further by supplying the actual wind they suggest even when uncomfortable because that's what we're supposed to feel.

If I hear wind but don't see it, I don't apply it unless camera movement eventually reveals I (the camera) have been in wind but hiding the fact. Many movies have wind blowing in audio but unfortunately not on set. I don't honor 'audio only' wind without a visual confirmation.

Apply wind on the first frame of a blow. End a blow on the last frame. For example, don't end a blow at the beginning of a scene that isn't windy.

A fan speed change is most noticeable from ECO to High or vice versa. This isn't to say Low to Medium isn't noticeable... just not as dramatic. Sometimes you have a choice... sometimes you don't.

Increasing and/or fading wind speeds by using all the fan speeds available in a sequence have a nice effect provided the sequence allots enough time to notice the taper. At times, fading is more realistic than simply ON and OFF.

Very quick movements captured with a wind command are desirable. A car wizzes by fairly close to you (the camera) and you feel the wind as it goes by briefly. A quickly opened or closed door moves a lot of wind given its size and your position.

Quick WindTrack commands - When you start a blow with ECO and end it with OFF, and the duration is only a second or two, there will be a significant longer delay reaching you than if you started the blow with subsequent higher speeds using Low, Medium or High. Start these quick puffs using HIGH. The same occurs for longer durations but because they are longer they are not as noticeable. We could use a higher offset so these slow ECO commands would reach us sooner but then HIGH would reach us too soon.

Slow motion scenes - I avoid using wind during those scenes because it isn't real-time but wind is.

Outer space - there is no wind in space (including solar wind) any human being is ever going to feel including Star Wars or Star Trek explosions for example. When wind is present in an atmosphere, it's windy even if you have on a space suit, hazmat gear, etc. YOU are the camera, not the person wearing protective gear that can't feel a thing. Don't assume YOU, the camera, has protection from feeling wind unless it's revealed you do. Use your best judgement. This is an open area for interpretation. Generally speaking, there is no wind if there is no atmosphere.

Rainfall, snowfall, ashfall, smoke, fumes, steam, fire, etc. - They are a feeling but not wind unless you determine it's falling, rising, or spewing enough to be windy because of the pressure driving them. A punch, slap, kick, body movement, etc. has wind in front of it. If you (the camera) is close enough to these types of actions, you feel the wind associated with the movement. Too far away... you feel nothing.

Temperatures - Hot nor cold are windy unless wind is blowing them. For example, there is no wind sitting around a calm campfire but there is when you're up close battling a raging forest fire sucking oxygen swirling everything to obtain it.

Underwater - there is no wind when senses of touch are submerged with a water barrier. That said, a building wave creates a lot of wind.

Use common sense. Was the gunshot blast aimed near enough to you (the camera) where you'd feel the blast of wind for a short 1000ms puff... or are you positioned somewhere you wouldn't feel a thing? Sometimes the drama of it all screams to blow... when really it shouldn't. That said, I think the concussion from a blast should count as wind. Concussion creates wind as it travels pushing the atmosphere out of its way until it dissipates.

Good presentations of wind realism add more immersion for our enjoyment. I hope some of these tips I share exert some guidance and inspiration.