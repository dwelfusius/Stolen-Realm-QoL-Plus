# QoL Plus - Changelog

Quality-of-life mod for Stolen Realm: safer selling, clearer tooltips, fairer upgrade prices. Almost every feature can be turned on or off separately.

Versions 0.3.11 through 0.3.18 are local test builds.

## 0.3.18 - 2026-12-16

**Added**

- Right-click gear in the stash and choose Equip to put it on the selected character. The previous item stays in their inventory.

**Changed**

- In Combat Stats, positive resistances, damage bonuses and return damage are green. Negative values are red and zero stays neutral.
- Split now uses the same window as Send and Sell. Pick 25%, 50% or 75% for the new stack, or use the slider.

## 0.3.17 - 2026-12-16

**Fixed**

- In Examine, hovering over a Special entry now uses the matching active effect. Control Resistance could previously show 0% even when its icon showed a higher value.

## 0.3.16 - 2026-12-16

**Fixed**

- Long messages in chat and the battle log now wrap to fit the window when you resize it or change the text size.

## 0.3.15 - 2026-12-16

**Fixed**
- The party picker could show an empty Build label above your stats. It now shows the skill tree name even when a translation is missing.

## 0.3.14 - 2026-12-16

**Added**
- Hover over a character portrait to see their build in Combat Stats.

**Changed**
- The party picker and map tooltips now show Build in place of Main Class. The skill tree with the most points spent comes first. A second tree appears once you spend at least 5 points in it.

## 0.3.13 - 2026-12-16

**Fixed**
- You can now drag chat and the battle log as far right as Reset places them. The bottom-right corner stays in place when you resize the window.

## 0.3.12 - 2026-12-16

**Changed**
- Chat and battle log controls now sit along the top edge. Drag that edge to move the window or the top-left corner to resize it.
- Locking the window hides and disables the controls. A minimum width keeps the buttons usable.

## 0.3.11 - 2026-12-15

**Added**
- Enable Resizable chat & battle log in Options > Mods to move and resize either window. Use A- and A+ to change text size from 60% to 180% in 10% steps. Reset restores the defaults.
- The game remembers window positions, sizes and text size between sessions.

**Fixed**
- Chat and the battle log now hide during events so you can read and select choices at the Bonfire and other encounters.

## 0.3.10 - 2026-12-14

**Fixed**
- Hovering over a buff or debuff beside a portrait now gives the condition tooltip priority. Move back onto the portrait to see Combat Stats again.

## 0.3.9 - 2026-12-14

**Added**
- **Worn filter in Sell.** The list starts on Not worn. Cycle through All and Worn only to compare gear. Equipped items are protected from sale, and Sell All is hidden in Worn only.

**Changed**
- Shopkeepers' professions now use larger, bold gold lettering on a darker background.

## 0.3.8 - 2026-12-14

**Changed**
- The extended Combat Stats tooltip now uses the same width as the regular one. Resistances have their own heading, with blank lines between sections.
- **Upgrade.** The Worn filter moved to the sorting bar. Click it to cycle through All, Worn only and Not worn.
- **Buyback.** Merchants who buy and sell now have a separate Buyback tab on the far right.

## 0.3.7 - 2026-12-14

**Added**
- **Equipped only.** In Upgrade, turn on this filter to see only items your party is wearing or wielding.
- **Buyback.** In Buy, turn on this filter to see only items you sold to the current merchant. Both filters work with search and item categories.

## 0.3.6 - 2026-12-14

**Added**
- **Damage and return on hover.** Hover over a party member's portrait to see damage bonuses and return damage by type. Each line shows the flat bonus first, then the percentage. Zero values and empty sections stay hidden. You can turn this off in Options > Mods.

## 0.3.5 - 2026-12-14

**Changed**
- Shopkeepers' professions now appear in lighter orange with a thin dark brown outline.

## 0.3.4 - 2026-12-14

**Added**
- **Start zoom.** In Options > Mods, choose Default or a starting camera distance from 0% (closest) to 100% (farthest) in 25% steps. You can still zoom in and out while playing.
- **High contrast move border.** A yellow line with a dark outline marks how far you can move in battle, even on ice. You can turn it off in Options > Mods.

## 0.3.3 - 2026-12-14

**Fixed**
- Hovering over an item in the stash now compares it with the selected character's equipped item of the same type. Both simple and detailed comparisons work in the stash.

## 0.3.2 - 2026-12-14

**Changed**
- Darkened the background behind shopkeepers' names and made it darker still behind their professions.

## 0.3.1 - 2026-12-14

**Added**
- **Walk speed.** Choose Default, 150% or 200% in Options > Mods. This affects movement outside battle with both mouse and controller.
- Shopkeepers' names and professions now have a translucent black background in town.

**Fixed**
- **Sending part of a stack.** The amount slider now checks who owns the stack, even when another character is selected. Sending to the stash loads it first if needed.
- If the amount slider fails to open, the transfer is cancelled instead of sending the whole stack.

## 0.3.0 - 2026-12-14

**Added**
- **In-game settings.** A new "Mods" tab in the Options window with all 20 on/off settings. Changes apply right away and are saved. Hover a setting to read what it does.
- **Sell warning level.** Pick the lowest rarity that asks for confirmation, from Common to Mythic, in the same tab.
- **Installer package.** Unzip and run `Install.cmd`. It finds the game through Steam, backs up and verifies your saves, then installs the mod. BepInEx is included and only installed if you don't have it yet.
- **Backup, restore and uninstall scripts.** Uninstalling leaves your saves alone, and keeps BepInEx if other mods use it.

## 0.2.0 - 2026-12-14

**Changed**
- **Upgrade prices now depend on what you gain.** You pay per stat point the upgrade really adds, so +2 on three stats costs three times as much as +2 on one stat. If nothing improves, the upgrade is free. This replaces the per-level price from 0.1.9.

**Added**
- Gold rates in the config file. Defaults:
  - 500 per attribute point, per 1% of a percentage bonus, or per point of flat damage on your hits
  - 250 per point of weapon damage, returned damage or health per turn
  - 150 per point of armor, magic armor, maximum health or maximum mana
  - 500 per level of a special effect, such as "cast Level 6 Fireball"
- `UpgradeCostPerPoint`: turn it off to get the game's original prices back.

## 0.1.9 - 2026-12-13

**Added**
- **Send part of a stack.** "Send to" a character or the stash now asks how many with a slider. It starts at the full stack.
- `UpgradeCostPercent`: make all upgrades cheaper or more expensive.

**Changed**
- Upgrading an item only charges for the levels you gain, and only works if you can afford the full price.
- Losses in the detailed item comparison are now a darker wine red.

## 0.1.8 - 2026-12-13

**Added**
- **Detailed item comparison.** While hovering an item, press Left Ctrl to switch between two views:
  - **Simple:** the game's own short list.
  - **Details:** every stat with its old value, new value and difference, plus the skills and mods you gain or lose.
- Your choice is remembered. The key can be changed with `CompareKey` in the config file.

## 0.1.7 - 2026-12-13

**Fixed**
- The 25% / 50% / 75% buttons in the sell window were light grey. They now match the game's brown buttons and light up on hover.
- The "Keep" label sat too close to the edge of the sell window.

## 0.1.6 - 2026-12-13

**Changed**
- **Shorter skill area texts**, all in one style. For example:
  - Falcon Dash, Charge: "Path: 3 hex wide - Target: circle 1 hex"
  - Slam: "Line: 5 hex long, 3 wide"
  - Cleave: "Arc: 3 hex in front of you"
- Enemy skills with the same shapes use the same texts.

## 0.1.5 - 2026-12-13

**Added**
- **Split in the shop.** Right-click a stack in the Sell tab to split it. The new stack stays with the character who owns the item.
- 25%, 50% and 75% buttons in the sell window.

**Changed**
- Clearer sell window: "Sell" and "Keep" above the ends of the slider, with the gold amount in the middle.
- The skill bar padlock moved to the left of the bar and has separate open and closed icons.
- Shopkeeper names in town are smaller, with the name in bold.
- Character hover windows are a third narrower.
- The Falcon Dash and Charge tooltips now explain exactly which hexes are hit.

## 0.1.4 - 2026-12-13

Includes 0.1.1 to 0.1.3, which were not released separately.

**Added**
- **Skill bar lock.** Click the padlock to stop the Change Skill menu from opening by accident. Casting works as usual.
- **Real skill shapes.** Tooltips describe the area or range of a skill where the game only says "Special".
- **Portrait names.** Character names are always visible, not only on hover.
- **Shopkeeper names.** Names and professions are shown above the shopkeepers in town.

**Fixed**
- Layout of the sell window.

## 0.1.0 - 2026-12-13

First version.

**Selling**
- Choose how many items of a stack to sell with a slider.
- Confirmation before selling a single valuable item, from Rare and up by default.
- Buying back part of a stack you sold costs the right amount. The game could charge 0 gold when the items joined an existing stack.

**Item tooltips**
- Sell value, per piece and for the whole stack.
- How many you own across the party, stash included.
- Crafting recipes that use the item.

**Characters**
- Party screen: hover a character to see their main class and five stats.
- Portraits: hover to see attack and spell power, armor, magic armor and resistances.
- Main class in the small window when you hover a character.
- Click a portrait to move the camera to that character.

**Enemies**
- The examine window lists the enemy's active skills, with their normal tooltips.
- Hover a line under "Special" to read the game's explanation, where it has one.
