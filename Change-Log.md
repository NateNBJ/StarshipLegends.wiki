2.2.0 (UNRELEASED)

* Improved reputation growth to give players more control while also making legendary ships more uncommon/special
	* Added a new loyalty effect that speeds up reputation growth by 25, 50, 100, and 200 percent for Confident, Loyal, Fiercly Loyal, and Inspired, respectively
	* Added a new bar encounter where various types of "chroniclers" may ask to travel with one of your ships for a several months and document the various adventures it is involved in
	* By default, chroniclers increase reputation growth rate by 100% for combat ships and 500% for civilian ships
	* Added settings to adjust the bonuses above: fameBonusFromChroniclersForCombatShips and fameBonusFromChroniclersForCivilianShips
	* Further stratified xp requirements for each tier, with Famous requiring twice as much and Legendary requiring four times as much
* Integrated with LunaLib to add a settings menu
	* If LunaLib is used then the old settings file will be overridden, otherwise it will work as before
	* You can get LunaLib at https://fractalsoftworks.com/forum/index.php?topic=25658.0
* Added three new traits that affect loyalty loss chance, the best of which can only be earned by ships with rugged construction
* Added ships lost by the player to the pool of possible derelicts for famous derelict salvage missions
* Added integration features for the creation of new traits by other mods
* Fixed several settings not working (showShipXp, showShipXpInDevMode, rumoredTraitsShown, rumoredTraitsShownInDevMode)
* Fixed an error that could occur when the sector is configured to generate with no NPC markets
* Fixed an error that caused the battle report not to display for battles in which a ship with a mutinous crew was recovered
* Fixed ships without captains earning much more xp from battles than intended
* Fixed mothballed ships earning reputation from peacefully earned xp
* Fixed malfunctions caused by traits occurring too often, especially for small ships with few engines and weapon mounts
* Fixed a few typos and other minor issues (many of which involved mix-ups between crewed and AI ships)
* Improved and expanded prose for a few interactions
* Changed: Effect magnitudes are now displayed when considering trait alternatives
* Changed: Rival salvage fleets will now be much more aggressive while preparing to recover famous derelicts, even if pirates are not hostile toward the player
* Changed: AI cores are no longer affected by integration status (loyalty) unless fully integrated
* Changed: Renamed some traits in order to avoid confusion


2.1.2

* Fixed an error that could occur when choosing traits for ships with undefined defensive systems
* Fixed a few typos and grammatical errors
* Fixed a few cases where crew-related phrasing could be used for automated ships
* Fixed the possibility of gawking spacers to join automated ships
* Improved transparency for the cost of agreeing to some bar events, especially where loyalty may be lost


2.1.1

* Fixed integration status (loyalty) progression not working correctly for AI cores
* Fixed an error that would occasionally occur during some bar events
* Fixed an error that occurred after a certain battle from the Sunrider mod
* Fixed displaying the player character as the captain of neurally linked ships when the player character is assigned to a non-linked ship
* Fixed the possibility of hullmods being chosen as s-mods that aren't allowed to be s-mods
* Fixed the possibility of generating D-hull ships with no d-mods
* Changed: Famous flagships are now more likely to have more s-mods and traits
* Changed: added verbiage to make it clear that famous flagship rumors are intended to narrow down the location of bounty targets


2.1.0

* Improved various aspects of how the loyalty system works with automated ships and neural links:
	* Replaced inappropriate phrasing related to loyalty and automated ships. For AI cores, loyalty is now referred to as "integration status"
	* Fixed "loyalty" to AI cores being forgotten when cores were removed
	* Neurally linked ships are counted as being controlled by the player for purposes of loyalty
* Fixed a certain bar event from making it possible to have officers in excess of officer capacity
* Fixed special defense systems (like the vanguard's damper field) being counted as phase cloaks, resulting in irrelevant phase traits (which will be replaced automatically)
* Added SetRepTheme console command, granting more control over the type of traits ships get
	* Note: It's pretty easy to create your own, new themes in "\Starship Legends\sun_sl\data\rep_themes"
* Changed how loyalty loss works to be more forgiving to ships that are relatively weak, or intended to be recovered frequently:
	* Ships lose up to two loyalty levels when disabled (as before)
	* Loyalty loss is reduced based on crew loss reduction from all sources (e.g. Reiniforced Bukheads, Damage Control, Containment Procedures)
	* Loyalty loss is reduced based on the ship's estimated strength compared to the strongest ship in the enemy fleet
	* Added new settings to support these features
* Changed: D-mods are now factored in to the strength estimation of player ships
* Changed: Reduced the effects of ship system related traits by 1/3
* Changed: Destroyed ships that aren't recovered are now shown on battle reports


2.0.1

* Fixed an error that could occur when ships without ship systems earn new traits
* Fixed an incompatibility issue with versions of Ruthless Sector prior to 1.3.0
* Reduced default frequency of famous flagship story events somewhat ("famousFlagshipIntel" setting from 1.5 to 1.0)


2.0.0 (NOT SAVE COMPATIBLE WITH PREVIOUS VERSIONS)

* Major Changes:
	* Overhauled the underlying structure of the mod due to extensive changes, meaning this version is not save compatible with previous versions
	* Completely removed the combat rating system (My apologies to those of you who liked it, but it was too much of a mess...)
	* The traits ships earn are now predetermined based on their unique ID
	* With default settings, ships will have between 1 and 4 negative traits by the time they are legendary
	* New events allow traits to be adjusted (and sometimes turned from bad to good by sacrificing loyalty)
	* Ship reputations may no longer be reset by extended mothballing (now they would just earn the same traits again anyway)
	* Ships now accrue XP (hidden by default) toward new traits and loyalty instead of being based on chance
	* Loyalty is no longer reduced due to hull damage, instead, two tiers of loyalty is lost whenever a ship is disabled
	* Traits now come in pairs, and are unlocked in such a way that the best pairs are unlocked last
	* The next pair of traits that haven't been unlocked yet can be seen in the reputation hullmod tooltip ("Rumored traits")
	* When loyalty is "Insubordinate" or below, the maximum CR of the ship will be reduced. Removing the captain is a valid remedy to this problem
	* Loyalty may now go as low as "Mutinous," and, temporarily, as high as "Inspired"
	* Many settings have been added to and removed from the options file
	* Settings are now re-loaded each time a save is loaded
* Added "Inspirations": A new maximum loyalty level that procs randomly and expires after 30-120 days, depending on how much xp the ship has earned since the end of the previous inspiration
* Added reputation themes: Sometimes, the traits ships earn will not be completely random, but instead based on hand-tailored probability tables
* Added 7 new bar event variations allowing you to:
	* Convert one of your ship's traits to a randomly selected trait of the same sign/goodness
	* Sacrifice loyalty to make a negative trait positive (only if loyalty is at least "Fiercely Loyal")
	* Sacrifice loyalty to remove one dmod (only if loyalty is at least "Loyal")
	* Sell one of your famous or legendary ships at a premium, even if it's not currently in your fleet (must be in storage at a market, not an abandoned location)
	* Hire overeager crew who will somewhat improve loyalty for one of your ships
	* Hire on new officers, along with their loyal crew and noteworthy ship
	* Read a short summary of the service record of one of your ships after it reaches legendary status (once per ship), granting 1 story point
* Added a random intel event that allows you to convert one of your ship's traits to a randomly selected trait of the same sign/goodness
* Added 2 new traits that are only available to ships that can mount sufficient missile/energy weapons:
	* Large/Small Ammo Hoppers - Adjusts ammo capacity
	* Rapid/Sluggish Ammo Forge - Adjusts ammo regen rate



1.5.6

* Updated compatibility to Starsector version 0.95.1a
* Fixed a version checking issue that prevented loading with Starsector 0.95.1


1.5.5

* Fixed the chance for loyalty changes not being calculated correctly:
	* The "improveLoyaltyChanceMult" and "worsenLoyaltyChanceMult" settings are no longer ignored
	* High loyalty now makes further loyalty improvements less likely, and loyalty reductions more likely
	* Low loyalty now makes further loyalty reductions less likely, and loyalty improvements more likely
* Fixed: Damage taken by the new variants of the excelsior are no longer taken into consideration by rating calculations
* Fixed enemy fleet traits not having any effect if no player ship has ever earned a trait
* Fixed reputations not propagating to ship modules properly


1.5.4

* Fixed defending a station through the "consider your military options" dialogue resulting in a broken battle where you attack the station instead


1.5.3

* Fixed not checking sMods (hullmods made permanent with story points) when considering trait compatibility
* Changed: Made a few trait/hullmod combinations incompatible (for example, shield traits are now incompatible with Shield Shunt)
* Changed: Ship strength estimates are now based on deployment points rather than recovery cost
* Changed: Loyalty can no longer be reduced unless a ship takes sufficient hull damage in battle. Less damage is required at higher loyalty levels
* Added "considerNormalHullmodsForTraitCompatibility" setting (false by default)
* Added a new, complicated, optional method of estimating ship strength (disabled by default)
	* Base strength estimate is based on adjusted fleet points (FP) rather than deployment recovery cost
	* sMods, dMods, and captain skills may be taken into consideration when estimating the strength of ships
	* Player level may be taken into consideration when estimating the strength of player ships
	* Eight new settings have been added to support this, along with a precise description of how strength is estimated in the settings file


1.5.2

* Fixed famous derelicts and flagships sometimes not being recoverable after being destroyed in battle
* Fixed reputation hullmods temporarily being removed from ships with no ordnance points assigned on game load
* Fixed a few immersion issues:
	* The names of factions that do not appear in the intel tab are replaced with "undesignated opposing force"
	* Prevented a certain special fleet with a certain special ship from having traits
	* Prevented a certain special faction from having traits (may change once more is known)
* Changed: Civilian ships no longer get traits ("traitChanceMultForReservedCivilianShips" changed from 2 to 0)
* Changed: Reduced the effect of enemy fleet traits ("fleetTraitEffectMult" reduced from 3 to 2)
* Changed: Doubled effect of traits that affect CR recovery rate (Industrious/Lazy Crew)
* Changed several settings related to levels to compensate for lower level caps in 0.95
	* Increased "traitChanceBonusPerPlayerLevel" from 0.05 to 0.15
	* Increased "traitChanceMultPerPlayerCaptainLevel" from 0.005 to 0.02
	* Increased "traitChanceMultPerNonPlayerCaptainLevel" from 0.01 to 0.04
* Changed: Flattened the number of traits enemy fleets could get
	* Commanders will now grant 2 traits to their fleet at level one, plus one trait for every two additional levels
	* (Previously it was one trait per level)


1.5.1

* Fixed damage dealt to stations not being counted toward ratings


1.5.0

* Updated compatibility to Starsector version 0.95a
* Fixed various rare or minor issues thanks to engine improvements from 0.95a
* Fixed max integrity not being counted correctly for some ships with modules, resulting in their damage taken frequently being erroneously reported as 100%
* Changed: Distinct visuals and updated icons for reputation hullmods
* Changed: Reduced how frequently remnant fleets have the "deadly" trait by half
* Changed: Rating changes between +1% and -1% can no longer result in traits being lost or new negative traits being gained
* Changed default settings to be more difficult (due to ruthless sector not being available):
	* More difficult to maintain good traits (baseRating reduced from 0.65 to 0.5)
	* Ratings are reduced more by damage taken (damageTakenMult increased from 0.65 to 0.85)
	* Chance for officers to improve loyalty reduced by 50% 
	* Famous derelicts may be guarded by Remnant fleets
* Integration: Mods that add hull-regenerating ships can now add entries to the merged file at data/config/starship_legends/hull_regen_ships.csv


1.4.3

* Fixed the possibility for routed enemies to appear more than once on battle reports if the battle involved more than one engagement
* Fixed the possibility for effects to be reduced by more than 100% with custom configurations. The minimum is now -95%
* Fixed: when faction configurations define irrelevant or inappropriate traits for their fleets those traits will now be ignored
* Fixed a problem with how famous derelicts were chosen that made weaker ships more likely than they should be
* Fixed the possibility for unboardable ships to be chosen as famous flagships in rare circumstances
* Improved handling of a few issues that could be introduced by other mods
* Changed reputations for redacted and derelict drones to allow their fleets to have much more diverse trait sets
* Changed: Irrelevant DMOD traits are now only reduced/removed after battle when the ship was deployed, for the sake of consistency
* Changed: Increased effect multiplier of "shield upkeep" traits from 2 to 4


1.4.2

* Fixed trait chance calculation compensating for xpGainMult when XP was earned peacefully, even though xpGainMult only applies to XP earned from combat
* Fixed the List console command not working while starship legends was disabled
* Fixed some ships without turrets sometimes earning traits that require turrets to be relevant
* Fixed surviving crew sometimes being found on famous derelicts that do not require crew (such as some sylphon ships)
* Fixed battle report "enemies destroyed" list showing d-mod markers for d-mods added after recovery
* Fixed fleet reputations not being generated for some special encounters added by HMI
* Fixed a problem that would occasionally cause enemy fleets to have inappropriate traits
* Improved error handling for faulty integration data and fleet generation
* Console command RemoveTraits now supports the tag "irrelevant" in order to remove only traits that are not relevant
* Rating reductions due to hull damage have been reduced for Templar ships to compensate for their use of hull regeneration
* Changes to trait balance:
	* Reduced effect multiplier of "peak performance time" traits from 3 to 2
	* Reduced effect multiplier of "point defense weapon range" traits from 3 to 2
	* Reduced effect multiplier of "damage to missiles & fighters" traits from 4 to 3
	* Reduced effect multiplier of "missile rate of fire" traits from 5 to 4
	* Reduced effect multiplier of "effects from lasting damage" traits from 5 to 4
	* Reduced chance of spontaneous malfunctions from the Cursed trait by half (for real this time)
	* Increased effect multiplier of "cargo capacity" traits from 2 to 3
	* Increased effect multiplier of "fuel capacity" traits from 2 to 3


1.4.1

* Fixed RemoveTraits console command not updating reputation hullmods, which could lead to a (harmless) error message in the hullmod description
* Fixed traits not being removed from reputations when they should in some cases
* Fixed trait changes still being possible in some cases for ships that are only deployed for autoresolve pursuit
* Fixed the possibility for irrelevant traits to be chosen to become more prominent
* Fixed an issue that could prevent irrelevant traits from becoming less prominent for deployed ships in some cases
* Changed: Reduced chance of spontaneous malfunctions from the Cursed trait by half

1.4.0

* Added 10 new traits:
	* Rugged/Fractured - Adjusts hull integrity based on the number of dmods
	* Rapid/Sluggish Ammo Feeders - Adjusts rate of fire of ballistic weapons
	* Efficient/Inefficient Flux Adapters - Adjusts flux usage of energy weapons
	* Vigilant/Oblivious PD Gunners - Adjusts range of point defense weapons
	* Skilled/Inept PD Gunners - Adjusts damage dealt to fighters and missiles
* Added the ability to pay story tellers for information about any other fleet that's trying to recover a famous derelict
* Added the possibility for remnant fleets to use famous derelicts as bait (especially old, powerful derelicts)
	* Added setting "famousDerelictMayBeGuardedByRemnantFleet" for toggling this feature
	* By default, this setting is only enabled if Ruthless Sector is also enabled
* Added RemoveTraits console command
* Fixed reputations not being handled correctly for stock variants of multi-module ships, which could result in a crash in rare cases at the beginning of a new game
* Fixed the possibility for ships to earn loyalty related traits even if the loyalty system was disabled
* Fixed recovered ships not always counting as sustaining 100% damage in some cases (such as after recovering an Excelsior)
* Fixed the possibility for famous derelicts to end up in constellations with only one system, which aren't named on the map
* Fixed a few typos in procedurally generated text
* Fixed the possibility for mismatches between reported trait changes and actual changes in rare cases
* Fixed a the top header of battle reports being clipped if no trait or reputation changes were included in the report
* Fixed fleet fuel and cargo capacity traits not being applied immediately after loading saves in some cases
* Fixed ships deployed only for autoresolve pursuits getting trait and rating adjustments
* Changed: Enemy NPC fleets now have about half the traits, but the effects of their traits are much greater
* Changed the formula for determining the chance for each ship to earn a new trait after battle
	* The base chance for new traits is now much lower, but it is increased for...
		* Ships that deal and/or sustain a lot of hull damage
		* Ships with high-level captains
		* Ships that are generally more powerful (based on FP)
	* The settings related to trait chances have been completely reworked to support these changes
* Changed reputation hullmod icons
* Changed: Traits related to d-mods (lasting damage) are now gradually removed if the ship has no d-mods
* Changed: Ships with only hardpoint slots can no longer get traits related to weapon rotation speed
* Changed: Battle reports now have the "Reports" tag instead of the "Fleet log" tag


1.3.14

* Removed the possibility for ships with modules to be chosen as famous flagships or derelicts, as this could lead to crashes (this won't be necessary with the next version of Starsector)
* Fixed loyalties being reset in many circumstances.
* Fixed a problem that increased the number of storytellers that tell "fanciful fabrications"
* Added Escape as a hotkey for all "leave" options related to storyteller events


1.3.13

* Fixed new storyteller bar events temporarily not being created in some cases
* Fixed some player ships having the effects of the enemy fleet's reputation during battle in some cases


1.3.12

* Fixed reputation resets never occurring if the required time to clear the ship's reputation exceeded 30 days
* Fixed loyalty to the player character being reset for a ship if the reputation hullmod tooltip was viewed without any captain being assigned
* Fixed storyteller events breaking if the game was saved and reloaded between first seeing the event and accepting it
* Fixed an error that could occur when updating from very old versions of starship legends
* Fixed a few typos
* Added new integration functionality meant to make it easy for mod authors to allow retrofitted ships to retain their reputations:
	* starship_legends.Reputation.transferReputation(FleetMemberAPI from, FleetMemberAPI to)


1.3.11

* Fixed reputation data being erased the first time a new game was saved, causing all kinds of trouble, including reputation hullmods displaying error messages
* Fixed loyalty changes occurring for ships with no traits (and therefore no reputation hullmods)
* Added "PrintStarshipLegendsData" console command, which prints starship legends data


1.3.10

* Fixed stat changes from NPC fleet trait not being reflected in the stats cards of enemy ships (both before and during battle)
* Fixed NPC fleets having different traits during different play sessions
* Fixed famous flagship intel "show on map" showing the exact location of the fleet instead of just the system
* Fixed the possibility for multiple storyteller events to choose the same target fleet
* Fixed another error that could sometimes close the bar dialog when viewed
* Fixed the ability to save-scum storyteller events (the same event will now be generated every time after reloading)
* Fixed storytellers telling "fanciful fabrications" (which means an invalid mission was generated) far too often in some cases
* Changes for the Excelsior and Royco (script-heavy ships from Ship and Weapon Pack):
	* Hull damage no longer counts against rating at all, unless the ship is disabled
	* Flux related traits can no longer be received


1.3.9

* Changed: By default, combat rating reductions will now be multiplied by the percentage of lost hull integrity
	* This means no reductions will occur for ships that take no damage
	* To balance this change, baseRating has been reduced from 75% to 65% (default) and 40% to 30% (with ruthless sector)
	* Added "multiplyRatingLossesByPercentageOfLostHull" setting to allow this change to be disabled
* Fixed famous derelicts always having names based on the independent faction
* Fixed civilian ships getting rating adjustments when deployed in combat
* Fixed a rare bug that sometimes caused money do be deducted when accepting storyteller events that shouldn't cost money to accept
* Fixed AI flavor text being used for mothballed ships that would otherwise require crew
* Fixed a rare error that would close the dialog screen when "visiting a dockside bar"
* Fixed sometimes using up far more memory (RAM) than necessary (fixed previously in 1.3.5, but that fix was reverted due to complications)
* Changed: Reduced default frequency of storytellers in bars by 50%


1.3.8

* Fixed storytellers never appearing at markets owned by the player's faction
* Fixed fleets from enhanced bounty missions (Vayra's Sector) not showing up as famous flagship targets
* Fixed timed derelict recovery mission map icons not having a guage for the remaining time
* Fixed factions with integration data in faction files overriding data for the same faction in factionConfigs files
* Fixed ships with no/few missile slots getting missile related traits while ships with many missile slots couldn't
* Fixed ships with no weapon slots being able to get weapon related traits
* Added a check to remove irreleveant traits (as above) whenever a game is loaded with a new version of the mod
* Added a short description of the target fleet's last known activity to famous flagship intel
* Changed missile related trait effect descriptions to make them more clear:
	* missile reload rate  ->  missile rate of fire
	* missile agility  ->  missile maneuvering


1.3.7

* Fixed an error that prevented some derelict bar events from being accepted


1.3.6

* Fixed everything broken by 1.3.5 (which was basically everything) - Apologies to those of you who downloaded it


1.3.5

* Fixed a serious issue caused by famous derelict bar events spawning derelicts even if the quest was not accepted
	* These derelicts were bugged, and would freeze the game when interacted with
	* Loading a game with this version of starship legends or higher will remove them from the sector
* Fixed famous flagship bar event sometimes choosing target fleets that are scheduled to despawn soon
* Fixed remnant fleets sometimes being chosen for famous flagship events in systems with remnants and at least one market
* Fixed sometimes using up far more memory (RAM) than necessary
* Changed: All famous derelict/flagship intel is now automatically marked important when accepted
* Changed: Significantly reduced the chance for famous derelicts to be in good condition


1.3.4

* Fixed flagship bar events generating different reputations for the same ship at different markets
* Fixed reloading clearing the reputation hullmod from famous AI flagships
* Fixed fleet reputations changing on reload


1.3.3

* Fixed an error that sometimes prevented fleet traits from being displayed or applied if "traitsPerTier" was set very high (above 8 or so)
* Fixed new setting "showNewTraitNotifications" not being applied
* Fixed non-lore friendly references to "years" in text instead of "cycles"
* Fixed a few grammar mistakes in the bar event descriptions


1.3.2

* Fixed an error that would cause famous flagship bar events to sometimes fail
* Fixed traits that modify missile rate of fire not being applied correctly, sometimes resulting in rediculous rapid-fire torpedoes
* Added a setting to disable notifications about traits earned from peaceful xp: "showNewTraitNotifications"


1.3.1

* Fixed an error that would occur when "Consider your military options" was chosen for a market that has no defenses
* Fixed a mod conflict that would prevent Nexerelin from showing the option to launch invasions on markets
* Fixed ships getting negative traits via peaceful xp when the "ignoreAllMaluses" option is set to true
* Fixed the likelihood of civilian ships to earn traits from peaceful xp being far too high (reduced by 80%)


1.3.0

* New Features:
	* Enemy fleets now have traits of their own, based on the fleet's faction and level of its commander
	* Added a bar event that provides information about famous ships that you can acquire through post-battle salvage or derelict recovery
	* Civilian ships now earn traits based on experience earned outside of combat, but no longer gain traits after battle (by default)

* Combat Rating Calculation Improvements:
	* When a ship earns a rating higher than 100% after a battle, the excess rating is now shared equally between all deployed ships
	* Generally improved how the combat rating system decides whether a new trait should be good or bad
	* Fixed an issue that could sometimes result in ships not earning new traits when they should
* Added a slew of new settings to adjust how the new features work
* Added two new trait types that adjust the effectiveness of missiles
* Added a new icon for battle reports
* Added a setting for disabling (and potentially uninstalling) starship legends: "removeAllDataAndFeatures"
* Removed "UninstallStarshipLegends" console command in favor of the above setting
* Fixed a harmless error message that would pop up on save when no variants were defined for a ship type
* Fixed reputation hullmod listing loyalty levels for officers that are no longer in the fleet
* Changed default days required per trait to reset a ship's reputation from 30 to 10
* Changed: Traits now have more of an effect, especially at lower tiers
* Changed: increased default baseRating from 0.5 to 0.75 to compensate for enemy fleets having mostly good traits


1.2.2

* Added a new contributing factor to rating calculation that is meant to benifit support ships
	* Ratings are now increased based on hull damage dealt by all allied ships during any engagement in which the ship was deployed
	* "supportMult" setting added to the options file
* Added a console command for uninstalling Starship Legends (uninstallStarshipLegends). See FAQs for how to use it properly
* Added more flavor text for AI reputation hullmods (thanks to Avanitia for all the help with this!)
* Fixed a mostly harmless error that could occur during battle when a trait triggered a malfunction for disabled ships
* Fixed trait effects not propegating to the sub-sections of multi-section ships
* Fixed: Reputation hullmods are now removed from autofit goal variants prior to game saves
* Changed: Ships will no longer recieve any type of negative reputation adjustment after a battle in which their rating improved, and vice versa
* Changed: Dealing hull damage to civilian ships now improves rating, making rating improvement via pursuit more viable


1.2.1

* FIXED:
* Default RUTHLESS_STARSHIP_LEGENDS_OPTIONS.ini settings will no longer cause civilian ships to recieve nothing but bad traits
* Battle reports will no longer display loyalty changes for ships that do not yet have a reputation

* ADDED:
* New setting "bonusChanceForCivilianShips" to easily change the likelihood for civilian ships to get good traits

* CHANGES:
* The default rating formula has been adjusted, reducing the effects of both taking and dealing hull damage by half
* The rating of Noir ships (from the Artefact mod) is now less affected by hull damage due to their reliance on hull regeneration
* Settings are now loaded using getMergedJSONForMod, making it possible to override them with other mods (including personal tweaks mods)


1.2.0

* Added 12 new traits:
	* Battle Scarred / Scrap Heap - Adjusted effects from lasting damage (d-mods). Only earned after ship recovery
	* Skilled/Inept Survey Team - Further reduces supplies required for surveys. Only for ships with built-in surveying equipment
	* Blockade Runner - Increases speed boost at zero flux. Only for ships with built-in shielded cargo holds
	* Cool/Hot-running Drive Stabilizer - Adjusts sensor profile by quite a bit. Only for ships with built-in drive field stabilizers (like the Ox)
	* Comm Support - CP recovery while deployed. Only for civilian-grade ships
	* Nav Support - Speed bonus for all ships while deployed. Only for civilian-grade ships
	* ECM Support - ECM rating bonus while deployed. Only for civilian-grade ships
	* Cursed - Spontaneous malfunction chance. Only earned after ship recovery
	* Phase-mad Crew - Malfunction chance while phased. Only earned after ship recovery by ships with built-in phase fields
* Added console commands: AddTrait, SetLoyalty, AdjustTraits, ClearRep, ListTraitEffects, SetRating, SetTraitEffectMult, and List traits
* Added supplimentary details to battle reports, including lists of enemy ships destroyed and routed
* Added a section to reputation hullmod tooltips that shows the officers with the most loyalty (only when no officer is assigned)
* Added a new setting for easily changing the potency of trait effects: "globalEffectMult"
* Added an alternative settings file to be used only when ruthless sector is active: RUTHLESS_STARSHIP_LEGENDS_OPTIONS.ini
* Added an error pop-up when used with old versions of Starsector
* Added a file for adjusting the percent of damage taken that is counted for rating calculation: "\sun_sl\data\hull_regen_ships.csv"
	* This is primarily for ships that regenerate hull damage, and currently only applies to the Excelsior and Royco (from ship and weapon pack), with a 50% reduction
	* Please let me know of any other ships that regenerate hull and should be adjusted
* Fixed battle reports not being sorted by date and time
* Fixed rating colum of battle reports being too narrow at very low resolutions
* Fixed starship legends calculating battle difficulty when ruthless sector reports a battle difficulty of 0% due to reload penalties
* Changed logic for trait prominance changes to prevent insignificant swapping of trait positions
* Changed battle report notification for trait prominance changes to mention both traits that swapped places
* Changed default rating calculation to exclude battle difficulty
* Changed: ships deployed only to mop up fleeing enemies are again counted as deployed for the battle
* Changed ship strength calculation to be overriden by ruthless sector if it is also active
* Changed traits that affect crew losses to also apply to losses taken by fighters
* Changed XP required to guarantee new traits. It has been lowered for all tiers:
	* Notable		  160k -> 80k
	* Well Known	  640k -> 400k
	* Famous		 2560k -> 2000k
	* Legendary	10240k -> 10000k


1.1.13

* Ships that are deployed only to mop up fleeing enemies will no longer count as deployed for the battle
* Fixed a few minor formatting issues for battle reports
* Added new settings, both of which default to 0.75 (75%)
	* chanceToIgnoreLogisticsTraitsOnCombatShips
	* chanceToIgnoreCombatTraitsOnCivilianShips


1.1.12

* Fixed "Skilled Salvage Team" being the only trait that could possibly be earned (it's a long story...)
* Improved accuracy of ship-strength estimation for non-player [REDACTED] ships, including those added by mods
* Civilian ships are now estimated to have 0 strength, and therefore no longer affect battle difficulty rating


1.1.11

* Fixed combat rating adjustments not being saved if the ship had no trait or loyalty changes
* Fixed an issue that made it possible for a ship with max rating to get negative trait changes
* Fixed ships with built-in phase field hullmods being able to earn non-applicable traits related to sensor profile
* Loyalty levels now require certain ratings to improve, from 0.1 at insubordinate to 0.9 at loyal
* The CR decay adjustment from loyalty now ranges from -30% to 30% instead of -50% to 100%
* The strength estimation of stations is now based on fleet points rather than deployment cost
* Battle reports...
	* Now include destroyed and disabled ships that were not recovered
	* Will no longer disappear as long as they are marked as important (pinned)
	* Now show ratings for the battle instead of a persistent rating when useRatingFromLastBattleAsBasisForBonusChance is true
	* Now list ships in the order they were in before battle instead of after


1.1.10

* Fixed a problem with battle difficulty calculation
* Fixed battle report showing a rating of 0% for combat ships that weren't deployed


1.1.9

* Fixes the lack of backwards compatibility introduced in the last patch


1.1.8

* Fixed miscellaneous bugs related to damage calculations (eventually I'll get it right)
* Fixed additional credit being awarded for landing the killing blow to a station
* Fixed battle difficulty calculation failing to account for D-Mods, along with a few other issues
* Fixed inital rating for newly notable ships not being applied
* Damage dealt to non-functional station sections (like armor sections) no longer counts as hull damage
* Added new option: "showCombatRatings"
* Fixed debug information appearing in reputation hullmod tooltips


1.1.7

* A ship's balance of good/bad traits is now determined by it's combat rating, with only a small amount of RNG (see FAQs for how the new system works)
* Fixed hull damage not being recorded after a full retreat (by the player)
* Fixed an issue that would occasionally cause battle difficulty to be 0%
* Fixed credit for damage dealt to sub-sections of stations and multi-section ships not being distributed properly
* Fixed multi-section ships not getting credit for damage dealt by their sub-sections
* Sustained hull damage is now capped at 100%, which should help ships with regenerating hull until I can make a more perminant fix
* Doubled the xp required to earn new traits at every tier


1.1.6

* Fixed failure to credit carriers with the damage dealt by their fighters (again)


1.1.5

* Fixed friendly fire to player ships being counted as dealt damage
* Fixed Field Repairs 1 and 2 affecting the calculation of sustained damage
* Fixed damage against some enemy ships not being recorded (hopefully)
* The battle report now lists loyalty levels (in gray) even when there was no change in loyalty
* Reduced effect multipliers for all trait tiers:
	* Notable		 4 -> 3
	* Well-known	 6 -> 4
	* Famous		 8 -> 5
	* Legendary	10 -> 6
* Trait effect multiplier for Fiercly Loyal reduced from 3 to 2
* Trait effect multiplier for Openly Insubordinate increased from -3 to -2
* Adjusted loyalty change values to have a higher tendency toward indifference
* Adjusted CR decay rate effects from loyalty:
	* Openly Insubordinate	 75 -> 100
	* Insubordinate		 50 -> 50
	* Doubtful		 25 -> 25
	* Indifferent		  0 -> 0
	* Confident		-25 -> -20
	* Loyal			-50 -> -35
	* Fiercely Loyal		-75 -> -50


1.1.4

* Fixed an error caused by harrying a fleet without engaging (and possibly other, similar, situations)


1.1.3

* Fixed occasional failure to record damage dealt after battle
* Fixed failure to credit carriers with the damage dealt by their fighters
* Fixed an error that would sometimes occur when a ship's reputation was cleared
* Added setting - traitPositionChangeChanceMultiplier


1.1.2

* Fixed failure to properly handle some unconventional battles (automated defenses, stations, scripted events, etc.)
* Added a description of what a trait does in the notes section of battle reports when a new trait is gained


1.1.1

* Fixed issue preventing loss of loyalty in most cases


1.1.0

* ADDITIONS
	* Instead of notifications, a battle report is now created that details all reputation changes from the battle
	* A ship's traits can now change positions or even be removed based on how well they perform in combat
	* Reputations can now be completely reset by mothballing a ship for 30 consecutive days per trait
	* Added 2 new levels of loyalty and reworked the loyalty fluctuation system
	* New trait type: Dutiful/Obstinate Crew - affects chance of improving loyalty
	* Added support for ships with no crew requirement, including renamed crew traits (e.g. "Cooperative AI Persona" instead of "Dutiful Crew")

* FIXES
	* Fixed trait limit not being applied (by default there should never be more than 2 traits per tier). Existing ships with more than 2 traits per tier should be fixed automatically
	* Ship restoration no longer removes reputation hullmods (fixed by Starsector version 0.9.1a)
	* Fixed removal of pre-existing duplicate trait types not working
	* Fixed trait effects not applying to ships in storage
	* Fixed mothballed ships being able to earn traits
	* Fixed issue that occasionally allowed reputation changes to persist after reloading
	* Corrected spelling of "Volitile Flux Core" to "Volatile Flux Core"

* REPUTATION GROWTH CHANGES
	* Reworked calculation for chance of getting positive vs negative traits (see FAQs for the exact formula)
	* Ships that take less than 5% total hull damage in battle will not get a bad defense trait for that battle
	* Ships that deal more deployment-cost worth of damage than their own cost-to-deploy will not get a bad offensive trait for that battle
	* Civilian ships are now far less likely to gain new traits beyond "Notable" tier

* TRAIT BASE EFFECT BALANCE
	* Agile/Clunky increased from 1 to 3 (maneuverability)
	* Durable/Fragile increased from 1 to 2 (hull integrity)
	* Fast/Slow Turret Gyros increased from 3 to 4 (weapon turn rate)
	* Robust/Glitchy increased from 2 to 3 (EMP resistance)
	* Durable/Fragile Mounts increased from 3 to 4 (weapon durability)
	* Durable/Fragile Engines increased from 3 to 4 (engine durability)
	* Skilled/Incompetent Engineers increased from 2 to 3 (repair rate)
	* Removed Meager Fuel Tanks and Meager Cargo Hold traits, which should automatically be removed from existing games on load
	* Changed Ample Fuel Tanks and Ample Cargo Holds to a flat bonus based on hull size


1.0.3

* Fixed an error caused by crew loyalty changes without new traits. The error was introduced in the last patch


1.0.2

* Duplicate trait types should no longer be possible, and existing duplicates should be removed upon loading a game
* Average time between reputation changes is now reduced based on the number of pending changes
* Restoring a ship will still remove reputation hullmods, unfortunately, but they are now restored as soon as you leave the market
* Effect on crew casualties from 'Safe' and 'Death Trap' traits has been reduced by 40%


1.0.1

* Fixed a crash caused by an incompatibility with Ship/Weapon Pack
* Fixed an error that caused the error reporting system to fail