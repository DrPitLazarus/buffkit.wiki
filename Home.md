Welcome to the BuffKit wiki!

Features of BuffKit will be documented here.

When BuffKit is installed, you'll see a message in chat and a BuffKit button in the bottom-right near options.  
![image](https://github.com/user-attachments/assets/9ece9831-75b5-4544-a7b9-cb498734b4dc)

Click the BuffKit button to access its settings to enable/disable/customize features. Click categories to expand/collapse settings. Currently, there is no in-game description of what setting does besides its name. BuffKit settings cannot be modified inside a running match.  
<img height="550" alt="image" src="https://github.com/user-attachments/assets/05bcdf2e-1091-411c-8cfd-31bfb03ef698" />


# Features

## General
- Key Binds
  - `[F5]` ToggleMinimap: As spectator, display a minimap in the bottom-right corner. ([SCS 364](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS364))
  - `[F6]` ToggleMatchUI: In a match, hide UI elements. ([SCS 400](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS400))
- Chat Commands
  - `/buffkit github`: Opens the BuffKit GitHub page in your browser. ([SCS 595](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS595))
  - `/buffkit update`: Opens the latest BuffKit download page in your browser. ([SCS 556](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS556))


## Loadout Viewer
Allows you to see ship and player loadouts all at once. Click/hover over gun/player loadouts to see tooltips. You can customize what tools you see per class, special abilities (PvE), faction, and the profile button.  
![image](https://github.com/user-attachments/assets/3be1f3b0-4524-492c-9647-ac6d94defc69)

<details><summary>Settings</summary>

![image](https://github.com/user-attachments/assets/bd1a469d-456c-4b48-b4a3-eae484f37cac)  
![image](https://github.com/user-attachments/assets/71884b5b-12f9-4afc-b115-3f39e79f792c)  
![image](https://github.com/user-attachments/assets/d883614c-6805-46c5-86d9-3eee183ba5cd)  
</details>

## LoadoutDragAndDrop ([SCS 598](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS598))
- Allows you to quickly reorder your loadout by dragging and dropping on the class loadout screen. Original code by trgk.  
  ![LoadoutDragAndDrop](https://github.com/user-attachments/assets/1df47ea4-0db4-40b7-a27a-dbeffc931113)  
  [Video Demo](https://github.com/user-attachments/assets/f068564e-7f8c-44ac-9f36-2f82ff2d3d6f)

## Loadout Manager
Allows you to automatically accept loadout recommendations (class and loadout). Displays a notification when a loadout is auto accepted.  
You can set your preferred tool order and spotting tool when accepting recommendations. Auto accept isn't required for the sort function to work.  
![image](https://github.com/user-attachments/assets/38b6e154-8c52-4944-9beb-93026a354d64)

- **CopyShipLoadout** ([SCS 550](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS550)): 
  - Adds a "Copy Loadout" button to the footer of the UIShipCustomizationScreen. Works for your own ship and previewing other player's ships. (Yes, you can use this to mirror ships.)
  - When clicked, you are prompted to select which ship preset you want to save to. Choices will show preset names if set. If copied ship model is the same as your active ship, "(active)" is added to your active preset.
  - Press OK and your active ship is now the ship you copied. Displays a brief notification if enabled. "Ship loadout copied to {shipModelName} in preset {presetNumber}."
  - Settings enabled by default.
  - `loadout manager > copy ship loadout`
  - `loadout manager > copy ship loadout notification`
[Screenshot](https://github.com/user-attachments/assets/8cfc423c-7bec-4308-ab05-1ed960ce9402)
[Video Demo](https://github.com/user-attachments/assets/7a07b7dd-f705-4b41-8b29-29772eab57c0)

<details><summary>Settings</summary>

![image](https://github.com/user-attachments/assets/b233b5ce-8b88-46e3-a919-306bb5b1aad0)  
![image](https://github.com/user-attachments/assets/2143542b-1fa1-419b-a367-86de7a96fe5d)  
![image](https://github.com/user-attachments/assets/43059043-e253-4b80-8db6-dea51a36eb73)  
![image](https://github.com/user-attachments/assets/bb9e88c1-46ce-4734-b18d-050278dd715f)
</details>

## Info Panels
Replaces tooltips/stat panels with detailed ones.  
![image](https://github.com/user-attachments/assets/e45c6180-640a-470e-8bda-05a4f35d7fa6)  

<details><summary>Settings</summary>

![image](https://github.com/user-attachments/assets/f8f58eb0-0145-486f-8fa8-33b55161f25c)

</details>

## Item Selection
Replaces item selection panels with custom ones. Mainly changes it from pages to scrollable.  
If `item selection panel` is enabled and `gun selection panel` is disabled, the gun selection will use the item selection panel. The only difference seems to be the scrollbar and different gun sort order.
![image](https://github.com/user-attachments/assets/e390582e-e9b9-43f8-9eb5-9168b1a40b22)

<details><summary>Settings</summary>

![image](https://github.com/user-attachments/assets/48047c79-fa34-49c0-9ebe-caa180b607ca)

</details>

## Misc
Misc settings and fixes.

- **SkipIntroAndLauncher** ([SCS 486](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS486)): 
  - Automatically clicks the play button on the launcher and skips the intro movie.
  - `misc > skip launcher and intro`. Setting enabled by default.
- **ForceSeasonalDecor** ([SCS 486](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS486)): 
  - Ability to force on seasonal decor. Settings disabled by default.
  - `misc > force seasonal fireworks`
  - `misc > force seasonal spooky ai`
  - `misc > force seasonal christmas trees`
- **AchievementScreenState** ([SCS 489](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS489)): 
  - Remembers the last state the screen was on and restores it the next time the screen is entered. 
  - Except when "Go to Achievement" button is clicked. (Profile > Rewards)
  - Remembers state for each tab (PvP, Co-op, Neutral) and restores it when switching between tabs.
  - `misc > achievement screen state`. Setting enabled by default.
- **GunAnimationFix** ([SCS 556](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS556)):
  - Fix guns not playing per-shot fire animation when continuous fire (auto-fire) is enabled. Enjoy animations on: 
    - L Flak
    - L Carronade
    - Mortar
    - Banshee
    - H Flak Mk. I
    - Nemesis
    - PvE: Tempest Mk. I, Gas Mortar
  - Originally, continuous fire was meant to be used on guns that had continuous fire animations. For a long time, continuous fire was enabled on guns that didn't have those animations as a QoL feature to reduce clicking and as a result, per-shot animations didn't play. 
  - This fix adds a fallback to play non-continuous fire animations and ensures gun animations and muzzle flash effects play correctly. In theory, all guns should work with continuous fire.  See code for the nerdy details. :D
  - Setting `misc > gun animation fix` enabled by default.

<details><summary>Settings</summary>

![image](https://github.com/user-attachments/assets/d0aeaeaa-7a16-4ce5-8d54-7badbb73e259)

</details>

## LobbyTimeUI ([SCS 598](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS598))
- Displays personal elapsed lobby time to the right of ship loadout button. If you leave lobby and rejoin, it will be reset.
- Add setting `lobby time ui/lobby time ui display` enabled by default.
![LobbyTimeUI](https://github.com/user-attachments/assets/d272470e-4dad-4f7c-94f4-fc0ec7227e9c)

## MatchTimeUI ([SCS 598](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS598))
- Displays elapsed match time under the compass, centered. Displays to the left of MatchModTimer if active. Moves UICrewOrdersDisplay down if active.
- Add setting `match time ui/match time ui display` enabled by default.
- MatchModTimer is now TextMeshProUGUI component. Font color remains yellow.
![MatchTimeUI](https://github.com/user-attachments/assets/1465c892-93fb-4e52-b6cf-efa3034aeb9f)

## Mod Match Timer Fix (Removed in [SCS 598](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS598))
- **ModMatchTimerFix** ([SCS 489](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS489)): 
  - Fixes the placement of the timer so it does not overlap the captain's order UI.
  - Moves the timer down if the captain's order UI is active. If inactive, the timer is in its original position.
  - Updates the appearance to match the PvE timer UI. Settings are available to revert these changes individually.
  - Settings enabled by default.
  - `mod match timer fix > hide minute leading zero`
  - `mod match timer fix > change font color to white` from yellow.
  - `mod match timer fix > use serif font` from `Roboto Regular` to `PenumbraHalfSerifStd Reg`.  
![](https://github.com/trgk/buffkit/assets/17520601/50e5291d-efd1-4b9f-bf52-01dea4638628)

<details><summary>Settings</summary>

![image](https://github.com/user-attachments/assets/8286bcc0-3aab-4842-b074-886015a2ce9a)

</details>

## Ref Tools
Tools for referees.  
- **ForceStartModButton** ([SCS 521](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS521)):
  - Adds a Force Start button to the match lobby footer. There is a confirm prompt. Enabled by default.
  - `ref tools > force start mod button`  
  ![image](https://github.com/user-attachments/assets/39d9e5d3-8056-4476-b55e-f68bcbdac4c1)
- **FirstKillAnnouncement** ([SCS 364](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS364)):
  - Announces `REF: FIRST KILL {TEAMNAME}` in match chat. Setting disabled by default.
  - `ref tools > announce first kill`
- **AutoStartTimer** ([SCS 364](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS364)):
  - Automatically start the in-match mod timer for 20 minutes. Setting disabled by default.
  - `ref tools > auto start timer`
- **MapPicker** ([SCS 358](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS358)):
  - Sorts map options alphabetically. No setting available.
  - In the lobby mod change map screen, filter options to DM/VIP maps. Setting enabled by default.
  - `ref tools > only show DM maps`
- **ChaosRandomizer**:
  - Displays a panel on the right in the lobby. Setting disabled by default.
  - Button to randomize pilots and gunners. 
  - Button to announce randomized players in match chat.
  - `ref tools > chaos randomizer`
- **AnnounceChanges** ([SCS 359](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS359)):
  - In the lobby and when timer is running, announce ship and gun changes in match chat. Setting enabled by default.
  - `ref tools > announce changes`

<details><summary>Settings</summary>

![image](https://github.com/user-attachments/assets/8d6ea338-47e4-4f59-9b07-31ac8f7f5a67)

</details>

## Repair Cluster
- **RepairCluster** ([SCS 501](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS501)): 
  - Repair indicators are in a fixed position above the ship health bar UI. Setting disabled by default.
  - Only available in PvE.
  - Disables original offscreen logic and indicators. Original indicators on components remain.
  - Indicators in the RepairCluster are a basic re-implementation of the originals and are not 1:1.
  - Icons do not blink at all, flash between fire status, or have background/shadow icon.
  - Health bar does not gradually change color based on health or have a background bar.
  - Health bar turns orange at <= 50% and return white above that. If destroyed, icon is red and health bar is hidden. Health bar is hidden if full.
  - A small fire or bigFire icon appears on top of the main icon in the top-right corner when the part is on... you know.  
  - `repair cluster > repair cluster`  
![RepairCluster](https://github.com/trgk/buffkit/assets/17520601/6bcd300e-e58c-42c5-b600-36c6964daa63)
- **RepairCluster** ([SCS 549](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS549)): 
  - New status indicators and progress bars have been added.
  - `repair cluster > show status failsafe`. Display a green plus icon on indicator.
  - `repair cluster > show status fireproof`. Display a blue waterdrop icon on indicator.
  - `repair cluster > show bar repair progress`. Display rebuild or repair cooldown in thin white progress bar.
  - `repair cluster > show bar active buff`. Display active buff in thin yellow (dynabuff) or blue (armor kit) progress bar.
  - All settings enabled by default. Main `repair cluster > repair cluster` setting remains disabled by default.
  - Still only available in PvE. Now available in practice modes.  
 ![Screenshot](https://github.com/user-attachments/assets/a7d0d482-db74-450c-9776-b974dec78557)  
[Video Demo](https://github.com/user-attachments/assets/db545c23-b8f6-4a4f-912c-0f0202a9ef75)

<details><summary>Settings</summary>

![image](https://github.com/user-attachments/assets/d7bf15f8-d5a3-40cf-a710-a541c73d7d52)

</details>

## ShipHealthUI ([SCS 595](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS595))
- Displays ship core health as number and/or percent under ship health bar. Requested by Tindwunnel.
- Available in non-PvP matches.
- Add setting `ship health ui/ship health ui display: [Disabled (default), Number and Percent, Number, Percent]`.
![ShipHealthUI](https://github.com/user-attachments/assets/26e26422-38c1-4491-a64a-b2a84633fb1a)

## Ship Loadout Notes
- **ShipLoadoutNotes** ([SCS 489](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS489)): 
  - Adds a text box on the ship customization screen where you can set a note per ship loadout. Setting enabled by default. 
  - Announce to Crew feature: Captains can send their note to crew chat.
  - You can use `<slot1><slot2><slot3>` tags to insert player names from those slots. If no player in the slot, the tag stays.
  - A blank line between notes will send in a separate chat message. 
    - A chat message is limited to about 490 characters. 
    - If you exceed that, your message will be cut off. To prevent this, add a blank line.
  - Notes are limited to 1,000 characters (almost a whole expanded chat window). 
  - Announcing has a 15 second cooldown and sends a maximum of 4 chat messages.
  - The Announce to Crew button will appear under the text box when these are true: 
    - Player is the captain, Note is not empty, and Not on cooldown.
  - The save button will appear if there are changes made.
  - `ship loadout notes > ship loadout notes`  
  ![Screenshot](https://github.com/trgk/buffkit/assets/17520601/aa492484-58b6-45ec-8ce4-b18a6c786074)

<details><summary>Settings</summary>

![image](https://github.com/user-attachments/assets/39700938-36c4-4248-9c1b-2cd7d1318a98)

</details>

## Skirmish Alerts
- **SkirmishAlerts** ([SCS 491.1](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS491.1)): 
  - Displays objective progress alerts in modes that currently do not use them. Settings enabled by default.
  - Currently supports Deathmatch.
    - Last kill is not (but sometimes?) reported by the server. Logs final score on match end.  
  - `skirmish alerts > skirmish alerts`
  - `skirmish alerts > log alerts in chat`
  - `skirmish alerts > alerts have sound`
  - `skirmish alerts > spectator only`  
![SkirmishAlertsDeathmatch](https://github.com/trgk/buffkit/assets/17520601/6766bc91-583e-4b73-aadb-c05cc849ece1)

<details><summary>Settings</summary>

![image](https://github.com/user-attachments/assets/5e9919f6-202e-4980-8e39-1773e0c9dd14)

</details>

## Speedometer
- **Speedometer** ([SCS 491.1](https://github.com/DrPitLazarus/buffkit/releases/tag/SCS491.1)): 
  - Finally see how fast your ship is in numbers! Disabled by default.
  - Captain only. Not for PvP. Available in Practice, Pirate Deathmatch, Jester's Parade, and PvE modes. Not supported for spectators. Overlay displayed above hotbar.
  - Meters: 
    - Speed: Horizontal m/s, Vertical m/s, Rotation degrees/s
    - Position: X east/west, Y altitude, Z north/south (X0, Z0 is map center).
  - Settings available per meter. First column will be centered if only 3 or less meters are shown.
  - `speedometer > speedometer`  
![image](https://github.com/user-attachments/assets/9ddbca1a-2c98-44bb-a908-ead2fbad2d09)

<details><summary>Settings</summary>

![image](https://github.com/user-attachments/assets/2b5a22b8-bccc-4326-95c6-ee97a9d8832d)

</details>