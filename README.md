# Xenoblade Chronicles 3: Archsage's Gauntlet Manual APWorld
This is a Manual APWorld that can be used with the Archsage's Gauntlet in Xenoblade Chronicles 3 to participate in an Archipelago multi-world.

## Game Save Requirements:
- You must have access to the Archsage's Gauntlet, which requires the following:
  - Reach Ribbi Flats.
  - Own the DLC.
  - Unlock the Archsage's Gauntlet by completing "Challenge Battles!" and "More Challenge Battles!".
- For Beginner, there are no other requirements, but note that the level cap is 30.
- For Intermediate, you must have reached Chapter 6. The level cap is 50.
- For Pro, you must have completed the story. The level cap is 70.

## Instructions/Rules:
- This is a Manual APWorld, so no rules can be enforced, but these are the intended rules to follow.
- Select one or more Gauntlets to include (Beginner, Intermediate, and Pro), and a maximum stage number to reach as your goal. Difficulty (Easy, Normal, and Hard) is your choice and you can swap between them at any time. Note that if your max Gauntlet is Beginner, your stage goal will be clamped to 30, and if it is Intermediate, it will be clamped to 50.
- Decide whether you want to require all heroes to be recruitable prior to claiming Victory.
- You start with one unlocked party member (Noah, Mio, Eunie, Taion, Lanz, Sena) and one of their classes. When starting a run, you must only use unlocked party members and classes. The rest are in the pool of random items to receive/collect.
- Heroes can only be recruited in the Gauntlet if you have received/collected the item unlocking them.
- Only stages 1 through 10 (for each included Gauntlet) are unlocked at first. You must receive/collect at least one unlock key for a set of 10 stages to attempt those stages.
  - The easiest Gauntlet in your included set requires one key per set of 10.
  - The next Gauntlet requires two, and the third (if all three are included) requires all three keys.
- If you have a Chosen Hero Unlock (3 in the pool), when recruiting a hero, you can treat that as the unlock item for that hero.
- If you have a Chosen Class Unlock (1 in the pool), you can use a locked class of your choice when building your character.
- Do not use Infinity Blade or Unlimited Sword until you receive/collect the Lucky Seven License.
- Do not use Chain Attacks until you receive/collect the Chain Attack License.
- Do not purchase Nopwatch Refills until you receive/collect the Nopwatch Refill License. Selecting Archsage's Whimsy choices that refill your Nopwatch are allowed even without the license.
- One-star emblems are always considered in logic (if included in YAML). Two-star emblems are in logic about 1/3 of the way through your included stages. Three-star emblems are in logic about 2/3 through. Unlike stage unlock keys, you are allowed to go out of logic and purchase these early. Each emblem has a Scout button to allow hinting prior to purchasing. This is intended to match typical shop behavior in non-Manual AP Worlds where you can see before you buy.
- If you have Traps enabled, you may occasionally receive/collect a Skip Next Shop trap. When you do, buy nothing from the next shop you encounter at the end of a stage.

## YAML Options:
- Death Link: If you Game Over in the Gauntlet, send a Death Link. When you receive a Death Link, press Minus and quit the current attempt.
- DLC: Set based on whether you want Ino and Masha to be included as locations (recruitments) and items (hero and class unlocks).
- Future Redeemed: Set based on whether you want Shulk and Rex to be included as locations (recruitments) and items (hero unlocks; class unlocks are included as filler items as no party member can inherit these classes).
- Post Game: Set based on whether you want Nia and Melia to be included as locations (recruitments) and items (hero and class unlocks).
- Switch 2: Set based on whether you want Shimmer to be included as a location (recruitment) and item (hero and class unlock).
- Emblems: Set based on whether emblem purchases between stages are to be included as locations.
- Unlockable Emblems: Set based on whether the above emblem locations should include the emblems that must be purchased between runs using Blue Noponstone.
- Archsage's Whimsy: Set based on whether you want Archsage's Whimsy choices to be included as locations. These only occur in Intermediate and Pro Gauntlets.
- Gauntlets Included: Choose any combination of the three available Gauntlets.
- Highest Stage Required: Choose a value between 30 and 140, inclusive. Beginner (30), Intermediate (50), and Pro (140) are included as standard values.
- All Heroes Required: Set based on whether you want your Victory condition to require the ability to recruit every hero in the pool. You do not need to actually recruit them but should if you are not yet in Go Mode.
- Nopwatch Refill Stage: Set based on how far you think you can get in the gauntlet without purchasing refills. Treat stages after that number as being glitched logic, where you can beat them but are not expected to for logic purposes.

## Credits:
- Github Actions (for Fuzzing and Testing): https://github.com/Eijebong
- Poptracker Template Pack: https://github.com/Cyb3RGER/template_pack