# Entropy: Cheats, Debug Tools & Quest Reference

Notes on the built-in developer cheats, the debug Quickstart screen, and the quest data of **Entropy** (Lovely Hellplace). Compiled from an IL disassembly of `Assembly-CSharp.dll`, the game's `quests.txt` data, and `Player.log` output.

> **Spoiler warning:** the quest section describes story events, including the main quest's ending.
> For single-player testing and personal use only.

## Entropy-DevTools
- More powerful and stable
- https://github.com/asd9176506911298/Entropy-DevTools

## Table of Contents

- [Prerequisite](#prerequisite)
- [Enabling Cheats](#enabling-cheats)
- [Hotkeys](#hotkeys)
- [Cheat Menu](#cheat-menu)
- [What Each Flag Actually Does](#what-each-flag-actually-does)
- [Extra Debug Features Unlocked by `cheatsOn`](#extra-debug-features-unlocked-by-cheatson)
- [Free Camera](#free-camera)
- [Quickstart Screen](#quickstart-screen)
- [Quickstart Troubleshooting](#quickstart-troubleshooting)
- [Quest Reference](#quest-reference)
- [Limitations](#limitations)

## Prerequisite

All cheats require `GameManager.debugBuild == true` (the Inspector field `TOGGLE FOR DEBUG BUILD`, default `true`). If a build ships with it disabled, none of the hotkeys or menus respond. In that case you need to change `debugBuild`, for example by patching the DLL with dnSpy or editing the serialized data.

## Enabling Cheats

| Action | Effect |
|---|---|
| Press `` ` `` (backquote) | Opens the cheat menu. No password needed. The game pauses while it is open. |
| Type `LHP42` (case-insensitive) | Toggles `cheatsOn`. Shows "Cheats On :>" / "Cheats Off :<". Type it again to turn it off. |

One wrong character resets the password progress.

## Hotkeys

These work only while `cheatsOn` is true.

| Key | Function | Notes |
|---|---|---|
| `1` | Free camera | Toggles FreeCam. Can't Move Need Use BepinEx Version|
| `3` | Battle suspend | Only during the battle **input phase**. Saves, then quits to the title screen. Loading the save resumes the battle. |
| `4` | Fast movement | Toggles "Go real fast!!!". |
| `5` | Warp menu | Only in the Field state. |
| `6` | Cheat spells | Toggles Cheat Spells. |
| `7` | +100,000 money | Per press. |
| `8` | +15,000 EXP | To every party member. |
| `9` | Invincibility | Toggles. |
| `0` (hold) | Fast forward | Active only while held. |

Key `2` is unused.

## Cheat Menu

Open it with `` ` ``.

**Toggles**

| Toggle | Meaning |
|---|---|
| magic | Master switch (`cheatsOn`), same as entering the password. |
| spells | Cheat spells. |
| invincibility | Invincibility. |
| speed | Fast movement. |
| autosave | When ON, autosaves are **blocked** (`blockSave`). |

**Buttons**

| Button | Effect |
|---|---|
| warp | Opens the warp menu. |
| input | Shows input device diagnostics. |
| money | +100,000 money. |
| exp | +15,000 EXP for the whole party. |
| freeCam | Forces `cheatsOn = true`, asks for confirmation, then enters free camera. Press `1` to exit. |
| bigHead | Doubles the scale of every object named `Head`. No undo; changing scenes resets it. |

## What Each Flag Actually Does

Found by scanning every read/write of the cheat flags in the DLL.

| Flag | Actual effect | Location |
|---|---|---|
| Invincibility | Damage effects on non-enemy (party) characters are replaced with a zero-damage hit. Healing is unaffected. | `Effect.Apply` |
| Fast movement | Base movement speed x5. | `PlayerMovement.BaseSpeed` |
| Fast forward | Time scale x10. | `TimeManager.SetFastForward` |
| Cheat spells | Abilities with the `CheatSpells` appear condition become available. | `Ability.EvaluateAppearance` |
| Block autosave | `Autosave()` skips saving. | `GameManager.Autosave` |

## Extra Debug Features Unlocked by `cheatsOn`

1. **Status menu debug panel** (`StatusMenu.Refresh`): shows `Character.DebugInfo` (name, quirks, avatar index, background index, gender, personality, background type, unique key).
2. **Hide UI in battle** (`BattleCameraControl.Tick`): the `cheatToggleUI` input action toggles the UI layer. The key binding lives in Unity's input asset, not in the DLL.
3. **Save Slots menu debug area** (`SaveSlotsMenu.Update`): shows the debug panel, a **Debug Mode** toggle, and **Quickstart** buttons on empty save slots.
4. **Resolution list** (`Configuration.AvailableResolutions`): reads `cheatsOn`. The cheat branch was not traced, so the exact behavior is unconfirmed.

## Free Camera

`FreeCameraController` uses an input action map named `FreeCam`:

`MoveXZ`, `MoveY`, `RotXY`, `RotZ`, `Snap`, `Reset`, `ToggleVAxis`, `ChangeSpeed`, `ChangeInertia`, `SoftPause`, `HardPause`

The actual key bindings are stored in the Unity `InputActionAsset`, not in the DLL.

## Quickstart Screen

With `cheatsOn` enabled, empty save slots show a **Quickstart** button. It opens a setup screen that builds a save instantly and warps you to a chosen location.

| Field | Meaning |
|---|---|
| Mercenaries | Number of random mercenaries added (default 5). |
| Party Level | Level the protagonist is auto-leveled to (default 4). |
| Unique Characters | Up to 3 named characters to recruit. |
| All Key Items | Adds all key items. |
| Bunch of items | Adds a large batch of items. |
| Location | Warp destination, shown as `scene/key` (for example `Debug/fromWorldMap`). |
| Quests | Up to 6 rows. Each has a quest dropdown and a **stage number**. |

Money is always set to 999,999. Pressing the start button (labelled "Entropy the game") runs `QuickStartManager.Go()`, which processes quests **before** loading the scene.

## Quickstart Troubleshooting

**Symptom:** the game works when no quests are selected, but with quests the button does nothing and `Player.log` shows red errors.

If any step of `Go()` throws, the scene change never runs. Two causes show up in the log:

| Exception | Cause | Fix |
|---|---|---|
| `FormatException` at `QuickStartManager.Go` (`Int32.Parse`) | A quest is selected but its **stage field is empty**. | Enter a number in the stage field. |
| `NullReferenceException` at `GameManager.SetTaskStage` | The stage number **does not exist** for that quest (for example `1`). | Use a valid stage ID from the [Quest Reference](#quest-reference). |

Notes:

- **No stage is numbered 1.** Every quest uses IDs such as 5, 10, 20 and so on.
- **A new quest can only start at a stage marked "Start" below.** Other stages are silently skipped: no error, but the quest is not added.
- A stage can only move forward. Setting a stage lower than or equal to the current one does nothing.
- Rows with no quest selected are ignored.

Log location (Windows): `C:\Users\<user>\AppData\LocalLow\Lovely Hellplace\Entropy\Player.log`

**Permanent fix** (dnSpy): in `GameManager.SetTaskStage`, after `TaskStage stage3 = task.GetStage(stage);` add:

```csharp
if (stage3 == null) return false;
```

Also change the `int.Parse` calls in `QuickStartManager.Go()` to `int.TryParse`.

## Quest Reference

Legend:

- **Start**: the stage can be used to start the quest from scratch (Quickstart-compatible).
- **End**: the stage completes the quest.
- **Rewards** list items, coins and removed items from the stage data.

### Overview

| Quest ID | Title | Valid start stages |
|---|---|---|
| `burningVillage` | The Show Must Go On | 10, 20, 30, 40, 50, 55, 60, 70 |
| `semaphore` | Raising The Alarm | 10 |
| `gloamBrigands` | Gloaming Brigands | 10, 20 |
| `mainQuest` | The Phylum of the Brine | 5, 10, 15, 18, 20, 22, 25, 30, 40, 50, 60 |
| `transceiver` | The Great Transceiver | 10, 20 |
| `calamBegin` | Calamitous Beginnings | 5, 10, 30, 40 |
| `greatTerrible` | The Great and Terrible | 10, 15, 20, 25, 30, 40 |

### `burningVillage`: The Show Must Go On

| Stage | Start | End | Summary |
|---|---|---|---|
| 10 | Yes | | Escape the burning village of Draenog. |
| 20 | Yes | | A villainous figure attacked you, but you woke unscathed. |
| 30 | Yes | | Ask for directions at the Blind Bat Inn via the World Map. |
| 40 | Yes | | The only way to Cuvas may be through Cnothag's Forest. |
| 50 | Yes | | An old man says to use Soul Moss against the otherworld spirits. |
| 55 | Yes | | You met Cnothag, who will not let you pass without a fight. |
| 60 | Yes | | You bypassed the forest; head to the Peacekeeper at the Klatch Hall. |
| 70 | Yes | Yes | You reported back and were promoted to pageant-master. |

### `semaphore`: Raising The Alarm

| Stage | Start | End | Summary | Rewards |
|---|---|---|---|---|
| 10 | Yes | | A knight told you to raise the alarm at the Blind Bat Inn semaphore tower. | |
| 20 | | | The old semaphore man told you to operate the machinery up the ladder. | |
| 30 | | | You used the tower with a wrong message; report to the Peacekeeper. | |
| 40 | | | You used the tower correctly; report to the Peacekeeper. | |
| 50 | | Yes | You failed to send a message to Cuvas. | |
| 60 | | Yes | A garbled message was sent. | 30 coins |
| 70 | | Yes | You operated the tower skillfully and were rewarded. | `w1_Pistol` x1 |

### `gloamBrigands`: Gloaming Brigands

| Stage | Start | End | Summary | Rewards |
|---|---|---|---|---|
| 10 | Yes | | You killed a brigand leader and found an old pipe early. | |
| 20 | Yes | | An old soldier at the Blind Bat Inn asked you to kill a brigand leader and bring back his pipe. | |
| 30 | | | You recovered the pipe; return to the old soldier. | |
| 40 | | Yes | You returned the pipe. | `acc1_WanderersPipe`, 20 coins; removes `Brit_BrokenPipe` |

### `mainQuest`: The Phylum of the Brine

| Stage | Start | End | Summary | Rewards |
|---|---|---|---|---|
| 5 | Yes | | The Peacekeeper of Cuvas sends you to Astrea for a special skob. | |
| 10 | Yes | | Astrea gave you the skob; seek the Warbringer at the Last Redoubt. | `k_PassportSkob` |
| 15 | Yes | | You reached the shaper fortress; the gate is closed. | `k_Torch` |
| 18 | Yes | | You met someone claiming to be the emperor Vartano. | |
| 20 | Yes | | He transformed into a creature that blocks your path. | |
| 22 | Yes | | You defeated the creature; find a way to open the gate. | |
| 25 | Yes | | You opened the gate; continue to Hafren. | |
| 30 | Yes | | You reached Hafren; try to catch a ferry. | |
| 40 | Yes | | You met the leader of the Last Redoubt; return to Cuvas. | |
| 50 | Yes | | You were tasked with entering Hell; you can now pilot a boat. | |
| 60 | Yes | | You made your way into Hell; confront the final enemy. | |
| 70 | | Yes | Game completed. | |

### `transceiver`: The Great Transceiver

| Stage | Start | End | Summary | Rewards |
|---|---|---|---|---|
| 10 | Yes | | Ask the Peacekeeper about the Great Transceiver's fate. | |
| 20 | Yes | | The Peacekeeper tasks you with gathering intel. | |
| 25 | | | A technomycologist suggests speaking to survivors. | |
| 30 | | | A survivor lives off Cuvas' town square. | |
| 40 | | | The survivor points you to an ancient tower far away. | |
| 50 | | | You opened the ancient door. | |
| 55 | | | You failed to beat a soul gardener's fey wolf guardian. | |
| 60 | | | You received a mycorrhizal strain; speak to the Peacekeeper. | `k_transceiverStrain` |
| 70 | | | Speak to the technomycologist in the klatch hall tower. | |
| 75 | | | You received an altered strain; make your final decision. | `k_transceiverStrainAlt` |
| 80 | | | Restored the Transceiver with the first strain; report back. | removes both strain items |
| 90 | | Yes | Ending: restored with the original strain. | `acc_TragusBrooch` x1 |
| 100 | | | Destroyed the Transceiver with gunpowder; report back. | removes both strain items |
| 110 | | Yes | Ending: destroyed. | `acc_TragusBrooch` x1 |
| 120 | | | Restored with the altered strain; report back. | removes both strain items |
| 130 | | Yes | Ending: compromise. | `acc_TragusBrooch` x1 |

### `calamBegin`: Calamitous Beginnings

| Stage | Start | End | Summary | Rewards |
|---|---|---|---|---|
| 5 | Yes | | You heard someone yelling about the "Calamity Twins". | |
| 10 | Yes | | A twin in the Cuvas bath house asked you to help bypass the quarantine. | |
| 15 | | | She mentioned a local brigand gang might help. | |
| 20 | | | You obtained a Forged Passage Skob from the Nihil Gang. | |
| 30 | Yes | Yes | You gave her the skob and were rewarded. | 30 coins; removes `k_BootlegPassageSkob` |
| 40 | Yes | Yes | You failed to help her. | removes `k_BootlegPassageSkob` |

### `greatTerrible`: The Great and Terrible

| Stage | Start | End | Summary | Rewards |
|---|---|---|---|---|
| 10 | Yes | | You found a letter addressed to "Nihil" in the Gloaming Gits camp. | |
| 15 | Yes | | You found the Nihil Gang camp and bypassed the guard peacefully. | |
| 20 | Yes | | You bypassed the guard by fighting him. | |
| 25 | Yes | | You gave them the letter. | 25 coins; removes `k_CourageousLetter` |
| 30 | Yes | Yes | You left their skob distillery intact. | `p1_PistolArm` x1; removes `k_CourageousLetter` |
| 40 | Yes | Yes | You shut down their operation by force. | `uw1_NihilPistol` x1; removes `k_CourageousLetter` |

## Limitations

- Warp locations (`CheatWarpMenu`) and the `CheatSpells` ability list are stored in Unity data assets, not in the DLL. They need a tool such as AssetStudio or UABE to extract.
- Free-camera key bindings are also in the Unity input asset.
- Quest tables were transcribed by hand from `quests.txt`; if a stage behaves differently in game, check the raw data.
- Jumping to a late stage does not set the story flags of earlier stages, so some quest or dialogue states may be inconsistent.
