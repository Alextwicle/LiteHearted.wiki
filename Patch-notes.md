# Modrinth version patch notes:

## 1.0.0(B) 'Rebirth Of The World'
Modrinths first full release... for real this time

-why version 'B' section-

The version is 'B' because the OG 1.0.0 version had to be redone entirely, due to a few mild differences in modrinths EULA and curseforges, a really weird compatibility problem between map stitch and image2map, one of the mods not properly disclosing they swapped to vibecoded content at the time and thus getting removed and finally the seperate issue with the (now non-existent) stellarity 6.0.0/6.0.1 versions (see their discord for more info, long story short someone contributed AI code while claiming it was man-made code)

-Actual patch notes-

This version is mostly compatible with worlds from the abandoned curseforge version, and you can migrate them with minimal issues, however a few mild things will be lost (items from Illager invasion, enchantment tables placed down in the world, bedrockify cauldrons and enchanting infusers)

The modrinth version of LiteHearted has a lot of the stuff we originally planned to include, but couldn't on curseforge, it is basically the most complete the pack has ever been

New easter egg: LiteHearted now has an easter egg that makes the world the size of a large legacy console edition world (/trigger lh_legacy_size) if your a server owner and do not want your players to be able to activate it, use /function litehearted:legacy_size_lock and they wont be able to

-devnote- Sorry for the absurd delay on the migration... tho on a positive note 26.3 support is coming next update so there is that to look forward to

Final note: our curseforge version will be delisted once this is approved, there is no way to reasonably remove stellarity 6.0.0/6.0.1 from it and it is the stellarity develpment team wishes for those versions to not be on modrinth or on curseforge any longer (due to containing vibe'code' from a 'contributor') once delisted you will no longer be able to install the curseforge version but if you have it it will remain installed, thank you for your understanding on this

# Historical patch notes, implemented into the wiki for your viewing pleasure

## 1.3.5
Fixed a UI issue with tough as nails, also added enhanced visuals

## 1.3.4
<img width="895" height="570" alt="image" src="https://github.com/user-attachments/assets/8c6a6fb8-b28c-4f20-9b3a-04e3d00a99af" />
(Sorry its an image)

## 1.3.3
A optimization patch that was recommended by someone who knows more about optimization than me, the pack can now easily run max settings at around 4-5 GB of RAM and worldgen speed is insane

## 1.3.2 + 1.3.1
Both of these where mostly bugfixes and cleanup... sadly their exact patch notes have been lost to the sands of time

## 1.3.0 (Akasha)
Akasha is the massive info and technology update
~~-----------------------------------------------------------------------------------------------~~
New features: 
- Combined progression of polyfactory and power into one
- Tin armor: provides all-type spell/skill damage boost and the protection of copper
- Steel armor: Provides Irons protecton plus 2 AT
- Skill tree overhaul
- C2ME
- Damage now has numbers and colors based on its source
- Travelers titles re-added... I love when people use GNU (:
- Cheeseburger
- Jasione
~~-----------------------------------------------------------------------------------------------~~
Bugfixes:
- Certain books did not display their effects
- RAM usage was abnormally high
- Certain colors of damage showed their colors name in text
~~-----------------------------------------------------------------------------------------------~~
Reworks:
- Elevators are now a single elevator block, not a multiblock... and they are from curiosities
- Instead of solidified 'chaos' the eyes of ender are now referred to as solidified 'memoria' in the end poem by ???
- Someaddons mods have all been removed from the post-credits, following their mods no longer being used in the modpack since the abandoned curseforge version, they have been replaced in the credits with the mods that replace them
- Polyfactory cables are now called 'Data cables'
- Fastnoise replaces noisium
- Cheese and wart blocks are now cut on a cutting board, not in your crafting grid (in-dev)
~~-----------------------------------------------------------------------------------------------~~
Removals:
- All item duplicates between power and polyfactory
- Immersive optimization
- Async logger
- Dynamic FPS
~~-----------------------------------------------------------------------------------------------~~
Devnote: The guidebook is being mildly pushed back, this is simply because it would be far smarter to finish content then do the guide, the wiki is being done anyways

## 1.3.0(B)
The beta version of 1.3.0 'Akasha'

## 1.2.4
A simple update that migrated LiteHearted to modrinth... and added some stuff that was on modrinth that I wanted to (but couldnt add) add to the initial curseforge version

# Historical abandoned and (soon to be) de-listed curseforge version patchnotes

## LiteHearted 1.2.3
This is simply a compliance update, while I do NOT WANT to remove no chat reports, I sadly have no other choice due to mojangs barbaric behaviors regarding player privacy in their actions against the player safetey mod

 

That said, a workaround solution has already been implemented in our prior update in preperation for this, while less user friendly it achieves the identical effect (keeping players safe) as NCR did, while not being in the same situation as NCR and it never will be because none of the points against NCR carry weight against this workaround (thats what a workaround is)

 

Additionally, while I was initially against it because 'backpacks have a sort button so its a tierskip' nemos inventory sorting has been added to the modpack, this isnt as a appology for the NCR situation, it is simply a seperate situation

As a final devnote... the pack is not dying I wont let some barbarians calling themselves mojang kill it with something stupid like this

## LiteHearted 1.2.2
This update simply has the neccassary player safety backend perperation for if the worst case happens regarding mojang going after no chat reports, the player safety mod

It also updates anything that in in need of one

No chat reports is still in the pack, this is simply preperations for player safety and privacy if no chat reports is indeed taken down by mojang

## LiteHearted 1.2.1
This is a mild optimization patch, simply released early to fix some random stuttering and a bug

    Re-added fast async world save
    Added smooth chunk save
    Fixed a config messup that caused fastasyncworldsave and alternative save location (from serilums customization bundle) to fight over where a backup should go causing worlds to get stuck saving (specifically on the backup step) if both where enabled
    The invoker now actually spawns in raids like it always should have
    Removed mixintracereborn: this is a tool for pack devs, it gives zero benefits to a typical user
    Removed fishing rod fix: not needed (incompatible) with punchy

## 'Bloodlust' 1.2.0(B)
This weeks weekly update leans more into combat mechanics and enchanting
---------------------------------------------------------------------------------------------------------------------
New Features:
- Added new curses: Voracity, Dull, Double Edged, Lazyness, Stubby, Loose Bowstring, Spell Deficiency, and Tattered
- Added backup magic protection
- Thousand year old dwarven wine
- Flavored fury
- Fastquit Mod
- Cherished worlds
- Notch apple recipe
- Minor optimization
- Takes a pillage
---------------------------------------------------------------------------------------------------------------------
Bugfixes:
- Certain 'aspect' type enchantments that *should* have been incompatible where not
- Iron/diamond kite shield have identical stats
- Gold/'aether' kite shields are terrible
- 500th cup lists wrong wood
- Skill naming issue
- Multiple loot tweaks extensions where missing
---------------------------------------------------------------------------------------------------------------------
Reworks:
- The duplicate withering enchantment has been replaced with 'Bloody strike' and instead inflicts bleeding
- The second better version of soulbound has been renamed
- Haemorrhaxe instead has native 'Bloody strike' enchantment
- Freezing foil instead inflicts slowness and mining fatigue
- Pure nail now has the ability to pogo
- Turtle armor has been renamed to 'tide armor'
- Toughness has been nerfed
- Double hit is now treasure
- Enchanting infusers re-tiered
- Duplicate gravity enchant renamed to 'up-jolt'
- Stellaritys and withers wraths music now plays instead of boss musics music
---------------------------------------------------------------------------------------------------------------------
Removals:
- Boss music mod
- More mouse tweaks
- Fast async world save
---------------------------------------------------------------------------------------------------------------------
Devnote: Woo, your no longer immortal


Devnote(2): You may notice the 'B' in this release with no 'A' existing, this is because the first version pushed to curse had a multitude of bugs (4 hotfixes worth) but luckily, it (and those hotfixes too) was still under review so I was able to simply archive it so that all of those issues dont affect anyones worlds (:

## LiteHearted 1.1.1
-Hotfix-

Fixed: stone sometimes drops un-cobbled when mined with enchantments that are not silk touch

Fixed: Upon leaving a hardcore world after dying, the game gets stuck on 'saving'

## LiteHearted 1.1.0 'All cobbled together'
This weeks weekly update is focused mainly on cobblestone from stoneworks and some midgame progression changes
---------------------------------------------------------------------------------------------------------------------
New Features:
- Added LiteHearted main menu text
- All Macaws paths path blocks provide a speed buff now
- The ancient wooden sword can now be obtained with 64 rubys, 1 enderite template, and one wooden sword on a altar of the accursed
- New worlds will default to not showing stellarity awakened chat messages, and will use ender dragon screen shake
---------------------------------------------------------------------------------------------------------------------
Bugfixes:
- Fixed two-handed weapon blocking and parrying
- Parry indicator now shows
- Added manual punchy compatibility with a handful of hammers
- Fixed a bug where if the player was in the nether or end the RPC would not display their biome
---------------------------------------------------------------------------------------------------------------------
Reworks:
- Stoneworks cobblestone all now acts like real cobblestone, if you mine for example, andesite it will drop cobbled andesite or andesite with silk touch, it can also be used as a replacement for cobblestone in recipes and can smelt back into its initial stone block
- Upgrades from armor/shield upgrades now have totally different recipes and stats
- Wither armor is no longer a bone armor upgrade, and is simply just crafted from withered bones
---------------------------------------------------------------------------------------------------------------------
Removals:
- Un-needed config files from removed mods
---------------------------------------------------------------------------------------------------------------------
Devnote:
The list of blockrunner blocks is endless

## 1.0.13
Hotfix features
- Fixed a critical bug that could cause the players worlds to not be visible in the single player menu
- Fixed a critical bug that could cause the sound engine to break at certain y values and in certain locations
- Removed cherished worlds: reason singleplayer worlds where not showing up

Early 'weekly update' features (because of hotfix)
- Fixed an issue where connectivity was accidentally re-added to the pack (now removed)
- Kept controller support in the pack (was proven by one individual that controller LiteHearted, while hard is actually possible)
- Updated a few mods
- Heavy code optimization (many duplicate functions dissabled)
- Removed the 25% damage boost on all incoming damage, for it made early-game far too difficult and was based on a complaint on endgame gear making you too strong, thus nerfs on those specific items should instead be rolled out in the future
- Fixed a bug that caused the discord link to not appear on first join on 1.0.12
- Fixed the pesky favorites error (for real this time, popped back up in 1.0.12)

Devnote: if your on curse seeing this and confused what I mean about 'weekly update' LiteHearted is swapping to a weekly update schedule to lower 'update spam' on its users

## 1.0.12
Hotfix: fixed certain healing staffs having the incorrect healing value

## 1.0.11
A Simple optimization and QOL update


- removed controllify (theres no need for controller support when no controller in existance has enough keybinds for litehearted)

- Removed connectivity (redundant with packetfixer)

- Add discord rpc

- Fixed a bug with 'favorites' in JEI

- There Is now a (Once per player) discord link for litehearted sent in the chat of every world

- As always, updated any updateable mods

## 1.0.10 hotfix
Fixed an issue where all postgame class specific armor was unobtainable

Smithing template: 1x enderite template + 1x infernal feather

Forgotten crystals: 1x gem of the crystals color, 1x enderite template, 1x emerald

Normal crystals: 1x gem of the crystals color, 1x enderite template, 1x diamond

All done at altar of the accursed

## 1.0.9
Misc bugfixes and some consistency fixes

Implemented a workaround to players sometimes spawning in the sky, players will now instantly respawn (after the first death) and if air is detected beneath them they will gain damage immunity lasting until one second after they land on any non-air block, the first death in a world will still show the 'You died!' screen, so hardcore players will still get the iconic 'Game over!' screen

Fixed vanilla wither skeletons dropping bones instead of withered bones, this is *technically* not intended eternal nether behavior... however its intended in LiteHearted because it makes logical sense for all wither skeleton variants to drop withered bones

Fixed incendiums withered skeletons (wither skeletons spawned outside of fortresses) dropping bones instead of withered bones

Graves and shops are no longer able to be picked up with carryon, graves caused a crash, shops should not have been movable in the first place

Wither armor now uses withered bones instead of nether bricks to craft

Disabled handing your items over to players, as it was instead creating ghost items and not actually handing over items

Hear yourself and voice chat integration are now enabled in sound physics by default

Updated any mods that could be updated

Mildly buffed netherite wizard armor (all types): now has 0.5 armor toughness per piece as opposed to 0 armor toughness per piece, this is mostly for consistency with all other netherite gear having armor toughness

The debug screen once again defaults to the normal vanilla debug preset opposed to the one with only block tags it was defaulting to on accident

## 1.0.8
(hopefully) last patch for today

Fixed shaders not making tin ore and gem veins glow

## 1.0.7
Fixed a very overpowered exploit that let the player effectively double their accessory slots using certain cosmetic accessories 

Fixed demi-uniques only allowing netherite to repair, as opposed to netherite or their base material

Heavy armor now uses steel to craft instead of iron, identical recipe layout however

## 1.0.6
Very small consistancy fix

It was brought to my attention that energized gold is after diamond not at the same time as it, thus the following changes have been made

Ruby fire staffs now use diamonds and tin instead of energized gold and copper

Valkrie magister staff had been buffed (7 spell dmg bonus -> 7.5)

## 1.0.5
- Fixed a second issue with the global datapacks in which litehearted data was the incorrect older version after it was properly getting applied again

## 1.0.4
Fixed an issue where the required data/resource packs where not being shipped with updates after 1.0, thus preventing litehearted datapack and any of the other intended datapacks from loading as well as making incendium not have textures

## 1.0.3
Mods updated:

Energized power

Other updates:

Fresh animations

Fresh animations extansions

## 1.0.2
An incredibly small mini-update

    Re-added ambiant sounds (birch issue now fixed)
    Removed disconnect packet fix (this mod is redundant with packetfixer and debugify)
    Updated polytone
    Updated player animations (mod)

Devnote: beyond any bugfixes/hotfixes, this will be the last update before 1.1 in which 26.3 support will drop

## 1.0.1
What's new

Fixed the bug that made scythes and sickles weapon skills no longer exist

Removed the broken code that gave picks hoes and shovels a skill

## 1.0 'Horizon decaying before a storm'
- Added parrying with certain weapons and shields
- Hoes, scythes and sickles now harvest crops in a AoE based on tier
- Shulker gear rendering fix
- Added dedicated item for javaacount
- Added dedicated item for lucaspoggy
- Patched a multitude of bugs (too many to list)
- Skillets now posses the 'smash' weapon skill/spell
- Tridents now have the 'impale' weapon skill/spell
- Pickaxes can be thrown with a CD (broken)
- Shovels posses 'smash' weapon skill/spell (broken)
- Hoes possess 'whirlwind' weapon skill/spell (broken)
- ALL trees now get treecapitated instead of only 1% of them
- Trinkets at tier one are now craftable
- Treecapitation now has a animation
- Added demi-uniques
- Rare daggers obtained as loot now count as knifes
- Fixes the class selection screen
- Nerfed all starter gear
- Various items can now be trinket equipped
- And much more

Devnote: this update was actually a ton of fun to make, hope you all enjoy it :)
Also holy crap thanks a ton for nearly 650 downloads throughout the beta while we were basically invisible

# Beta patchnotes section below

## 1.0 (EARLY ACCESS)

    Added missing shulker weapons
    Fixed a bug that made spell engines transparent trinket GUI textures never load by making them always load (Colorful containers will be forced active in the next update so you cant get the odd transparency thing that currently happens when not using CC... additionally this is luckily in corrospondance with the spell engine EULA due to the line 'You can change the software or use pieces of it in new free programs' (Thank you spell engine, without this a fix would be impossible)) 
    Fixed MANY other bugs including...
    Birch forest breaks the sound barrier and cause absurd lag
    The end fountain spawns a dragon egg on worldgen and after dragon slaying
    And many more

Devnote:
This is the early access of 1.0, with everything BESIDES the dedicated items

## 0.9.9.9
-Crops lacking a season now have one
-All forms of bundle can go in the quiver slot and function as a quiver/rune pouch
-All forms of shulker box can go in the quiver or belt slot and function as a quiver/rune pouch
-All duplicate gear (such claymore being a duplicate of greatsword, sickle being a duplicate of sickle) has been made un-craftable and converted into a rare alt version found in chests
-Nether salad now uses warped roots and crimson roots to craft instead of warped/crimson fungi
-Warped/crimson roots can be compressed into warped/nether wart blocks and decompressed as well
-Some weapons got more enchant freedom to fit their new positions
-Any compass can be equipped in the trinket slot to hide the cords text and keep it on you
-Clocks can be equipped in the trinket slot to hide the time text and keep it on you
-Calendars can be equipped in the trinket slot as well
-Key rings can go in your belt slot now
-Set up starter kits for each and every class
-Set up a 'Innate' kit for players not wanting extra starter gear
-Updated anything that could be updated
-Chiseled blocks now count towards a speed boost
-Copper tiles gives a speed boost now
-Mud and muddy mangrove roots now mildly decrease speed
-The first person model auto-swap is more precise

Devnote:
Decided to delay shulker gear to 1.0 so poggy could have more time to finish spriting

## 0.9.9.8.10
-Removed trash slot (allowed deletion of very important items like dragonblade with no good way to dissable them due to being datapack CIT's and not 'real' items)
- Added back first person model
- Fixed an issue where the hand could display food even if none was held under certain conditions for about 2-3 seconds
- The fpm (first person model) shows if you would see it, but doesnt if you would normally not... carry on items only display when you would normally see the fpm in order to obstruct the view far less often (Punchy config changes)

## 0.9.9.8.9(d)
Fixed a oversight that made enchanting infusers cost a ludicrous amount of XP to use

## 0.9.9.8.9(c)
Fixed a bug that caused advancements screen to crash when on a server (better advancements -> paginated advancements)
Fixed a miss-spelling that made sentry trim do nothing

## 0.9.9.8.9(b)
fixed an issue with some armor/weapons that made it obstruct view in normal first person mode
added punchy (this is actually what fixes the above issue because it overrides better combats method with its better one)
added cool rain

Devnote:
While I had planned shulker for the 'next' update last update, I thought this was a valid reason to push a early extra update, the view obstruction was really annoying after all

## 0.9.8.9
- removed rechiseled (bloat, uses dynamic resource gen which is very taxing on framerates and contains many duplicate items and just unnecassary blocks such as wooden bricks which dont even make sense for the modpack)
- removed corelib (dependency of rechislesed only)
+ Added ALI (advanced loot info, aka the JEI addon that lets you see what drops what)
All bricks now make you fast, running bonds and tiles too now (if i missed any do let me know and ill add them in a update)

Devnotes:
The next update will take a while and contain shulker stuff for all classes, and duplicate weapon dissabling (ex: duplicate sickles and spears will be off) this means there will be no updates for a bit as everythings presently working

With 1.0 nearing, being about 2 updates away, focus will soon shift to prep for the upgrade to 26.3 and thus new content post-1.0 will not be added until 1.1 when 26.3 support drops (many months from now)

## 0.9.9.8.8
-Fixed a bug that made waystones purple and black at the bottom
-Fixed a absurdly rare bug that could cause rain to be replaced with dopplegangers of the players inventory falling from the sky after alt-tabbing to a window with a different resolution and tabbing back into the game the moment a rainstorm starts
-Removed sneaky curses (odd interaction with some enchants)
-Re-added trim item fix (The first two bugs where due to modernfix dynamic resources so it works again)

## 0.9.9.8.7
-Removed a few unneeded library mods (nothing was actually depending on them anymore)
-Added woodcutting recipes for all of the packs modded woodtypes
-Added a skill to the cutlass (swift strikes) and platinum infused hatchet (cleave)
-Lanterns can now be put in the belt slot once again (re-added lantern trinket slot by patbox) as it provides an early game light source and thus isnt really duplicate of lantern upgrade for the backpack
-Added enchantment insights (more customizeable than enchant descriptions and looks overall cleaner and more polished)
-Added enchanting infuser (easier to customize your gear)
-Added a recipe for the unlimited wind bottle
-Suspicious red sand and suspicious dirt are craftable now (consistancy with diversity!)
-You can no longer put your items into suspicious blocks (caused some issues)
-As always, more bricks are now in the slightly fast blocks tag
-Small optimizations via config setting changes
-Dissabled debugifys lightning dropkill patch (carpet contains the same patch already and duplicate behavior causes lag)

## 0.9.9.8.6
-Optimization and bugfix patch-
Heavily optimized the modpack again (without shaders I was able to get 222+ fps at 2880x1800p on my very outdated laptop 4050 GPU and a stable 60 at 1080p with shaders)
Added cherished worlds (world favoriting mod)
Added max HP fix
Replaced more culling with cull leaves
Removed trim item fix (not worth sacrificing dynamic resources)
Added threadtweak
Added RSLS
Removed smooth chunk save (duplicate behavior in c2me)
Added structure essentials
Removed immersive MC and vivecraft (compat will remain for people who want to play in VR, but having them installed can cause some slowdown for people who arnt in VR)

Structures are now much more spaced out, as they where far too common with DNT and structory

As always, added more bricks to the slightly quick blocks tag

## 0.9.9.8.5
-Various bugfix patch-

removed first person model: various incompatibilities, including carryon and vivecraft (which was always planned to have support)
removed more chat history: very large impact on load time
removed more axolotl variants: various texture issues when using fresh animations started happening after this was added, removing it seems to have fixed them
removed stoneholm: spit out errors quite frequently during world generation, causing lagspikes
removed tiny skeletons: issues with some armor models being equipped by smaller skeletons + they recently stopped spawning entirely

Added: snow under trees (apparently is not in base-terralith)
Added: EMF compat mods
Added: Vivecraft
Added: immersive MC (only active in VR)
Added: fresh animations (player)

Added more bricks to the slightly quick blocks tag
Removed the ability to use any hammer to make powers plates (non-power hammers where getting consumed not used)
Debugify now defaults to patching any bug it has a patch for

Devnote: even though I didnt want to edit the modlist after saying it was the final list, I decided it was a better course of action to simply remove the stuff that was having large unsolveable/too difficult to reasonably fix issues with the pack

## 0.9.9.8.4(b)
ra-added clumps after being informed on how it is technically better than vanilla logic and more aggressive with clumping, thus not a download farm
Weapons that where lacking a 'spell' have one now
Morningstar: smash
Katana: swift strikes
Scythe: whirlwind
Rapier: flurry
Halberd: cleave
All axes are now actually classified as axes and chop wood like axes should (please do comment any I may have missed)
All hammers can now be used to make plates just like powers hammers can (again, if you find me to have missed any please comment which)
Added end remastered and end remastered extra to make worlds last longer
Reverted the really mean eye of ender recipe change (end remastered does it better)
Added new blocks to the speed tag (will do 16~ every patch until they are all there)
Added lootr

Changed from 'a' update (the reason this says 'b' with no 'a' version in existance on curse):
(Old): moved resource packs into the globalpacks data folder to be globally loaded (apparently against curse TOS to relocate resource packs that exist on curseforge for some reason)

(New): marked reqiured resources as required manually in the globalpacks config, they still live inside resourcepacks, sadly this does now include the possibility of them no longer force loading if they are ever updated, thus I suggest you dont update them yourselves and wait for a modpack update to avoid breaking things, on a positive note, this means that the update can actually be pushed when curse gets to it as its no longer breaking that rule nor any others in the official guide,

Mildly raised the difficulty (1.0->1.25 player dmg received multiplier as with a mildly higher powercap it was necassary)
Did not re-add dynamic fps as it causes worse performance in this modpack, have been informed its not a downloadfarm however due to it also patching an obscure minecraft bug
Removed the warped ender pearl recipe as its no longer necassary
Re-enabled craftable end portals
Craftable end portals use a dragon head instead of a dragon egg now
Craftable end portals no longer provides extra dragon eggs
Craftable end portals no longer allows the destruction of frames
Added scythes to the soul spell power tag for later
Relocated the datapacks to required data folder

Devnotes:
you may have noticed this is the first version without exactly 300 items, the old '300 rule' is getting replaced with new rule: '300 mods max (leaving 2 for any potential 'better sift' mods)', as resource/shaderpacks dont really affect being lite due to resource packs having 0/near 0 performance impact and shaders being toggleable

This update contains the final modlist outside of a 'better sift' mod in the sift update, meaning the modlist will no longer change outside of if a mod is abandoned in the future, in which case it will be removed in the next upgrade, any updates from now will be solely compat features and upgrades to new minecraft versions

## 0.9.9.8.3
Various modlist swaps/changes to contain better alternatives to some mods

Removed various depricated 'download farm' performance mods that no longer actually do anything due to either being built in to most PC's or vanilla minecraft itself

started compatibility tags for crossmod compat between blockrunner and stoneworks/rechiseled 

Stellaritys music has been added, also, it, sparkles, and sparkles alpha island are now considered 'required' resourcepacks and will load on top of any you specify alongside not being able to be dissabled

## 0.9.9.8.2
updated...

particle core

collective

swinging lanterns (woohoo they did auroras support for me)

## 0.9.9.8.1
removed completionists index (doesnt work with certain items like stellaritys weapons)
added gazebos from the rpg series as not having it was a oversight
updated particle rain

## 0.9.9.8
removed fast lang reload (caused some translation issues)
added back c2me now that the true reason of chunks tanking fps has been proven to be something else + was fixed

## 0.9.9.7.5
fixed a issue that made the player go inside themselves
removed vr compat
re-added sit (will be removed when cushions are added)
travellers toolbelt is back, backpacks lost in the end, also toolbelt is better than backpacks (works with all items)

## 0.9.9.7.2
fixed the config issue with and re-added bad optimization
added immersive optimization
heavily tweaked configs to effectively neutralize entity and worldgen fps and tps lag (40fps (unstable) on shaders to 60 fps (stable))
removed continuity (duplicate of fusion)

## 0.9.9.7.3
Removed bad optim as it again caused issues

added vr support

added a ram reccomendation for smoothest gameplay

## 0.9.9.7.2
fixed a few configs
removed deeper darker datapack (will cause issues with sift down the line)

## 0.9.9.7.1
updated updateable mods

## 0.9.9.7
re-added no chat reports
miscelanious polishing
misc preperations for 1.0's release

## 0.9.9.6
removed no chat reports (duplicate functionality in modern fix)
removed trimmable tools to avoid confusion with trim effects
removed travellers toolbelt (duplicate functionality with backpacks, no point in nerfing backpacks after further consideration)
removed plantable grass seeds
updated any updateable mods
fixed a bug that caused spells and weapon skills to not be visable in first person (vanilla) mode
added smooth chunk save
added async world save
added async particles
added bad optimizations
optimized multiple configs to increase tps and fps (especially when loading chunks and in entity dense areas)
fixed an issue between servercore and friends and foes that caused the config to do nothing

## 0.9.9.5b
Mini-update
Fixed a bug that caused the world to launch at a much lower fps then slowly recover (now should be intended behavior of launching at proper fps)

Added shoulder surfing

Updated friends and foes to the new patch they released today

Removed the 'remove reloading screen' mod as it was causing issues such as lagspikes when using shaders and isnt exactly essential to gameplay

## 0.9.9.5
Hotfix 2
Updated farmers delight refab, as many bugs where fixed
Removed fastquit, as a compat issue made it prevent the user from launching worlds under specific circumstances
Added modded GUI compat for cc (colorful containers)

-devnote
Sorry for the back to back hotfixes, seems 0.9.9.3 broke a bit of things, thats on me for not better testing it beforehand

## 0.9.9.4
Hotfix
Hopefully fixed a crash related to illagers
Vanilla stones now generate anywhere in the overworld (diorite, granite, andesite)

## 0.9.9.3
Modlist edits:
+ Added carpet
- Removed slot cycling reason: duplicate but free behavior to backpacks/tool belts (backpack tool swapping will be removed at a later date, but know its happening so be sure to remove important tools from them)

Trim rebalances:
Eye: revealing -> regeneration
Wraith: regeneration -> unyielding
Ward: Lesser absorbtion -> guarding
Silence: absorbtion -> resistance
Sentry: guarding -> lesser absorbtion
Myth: resistance -> absorbtion

Carpet default config (for all worlds):
silverFishDropGravel true
carpets true
xpNoCooldown true
piglinsSpawningInBastions true
fastRedstoneDust true
renewableBlackstone true
rotatorBlock true
renewableSponges true
chainStone true
xpFromExplosions true
desertShrubs true
antiCheatDisabled true
missingTools true
cleanLogs true
lightningKillsDropsFix true
movableBlockEntities true
scriptsOptimization true
thickFungusGrowth random
huskSpawningInTemples true
renewableCoral expanded
shulkerSpawningInEndCities true
creativeNoClip true
renewableDeepslate true
movableAmethyst false
persistentParrots true
mergeTNT true
optimizedTNT true
placementRotationFix true
moreBlueSkulls true
lagFreeSpawning true

Improved performance a little (specifically TPS)

## 0.9.9.2
Super quick hotfix
Fixed graves config, soulsbounds no longer bricked
Apparently, I never actually removed graves in the last patch (sorry for the confusion on that one)
Graves no longer give a 'Greater recovery compass' (grave compass) as the recovery compass already exists and its too OP because its a free version of that

## 0.9.9.1
Removed gravestones as they broke soulbound
Updated ecologics
Added glide away, tooltip scroll, advancement plaques and brewery

## 0.9.9
Initial public beta

-All patch notes before this where from the private beta, and have been lost to time-