# Worgas NPC: flysoup's Wild Mage NPC for oBG2, BGT, BG2EE, and EET

Thanks to Claude for the technical updates!

Worgas is an intentionally insane eyeball-focused CN Wild Mage.

The author has seemingly abandoned the project.  Hosted on GitHub for posterity.  (Throughout the years, Spellhold Studios has periodically gone down.)

SHS Download (Old Version, not EE/EET Compatible): https://www.google.com/url?q=http://www.shsforums.net/indexp.php?app%3Dcore%26module%3Dattach%26section%3Dattach%26attach_rel_module%3Dpost%26attach_id%3D18341&sa=D&source=docs&ust=1702074894406460&usg=AOvVaw0goMjTjaLkKtL47cpxoXIT

SHS Forum: http://www.shsforums.net/topic/25599-worgas-the-npc-and-his-prettie-eyeball/

# Worgas NPC change log

## v1.6.8 (2026-12-29, maintenance update)
- Fix (original BG2 and BGT, not the Enhanced Editions): the Remastered spell icons are redrawn with solid pixels. The old games cannot draw soft edges; they filled them in, so thin shapes and gaps ran together into blobs.
- Readme and worgas.ini: Sword Coast Stratagems normally goes in after this mod. The texts now say how component 20 still gets its Icewind Dale spells, and the load order in worgas.ini fits.
- On the Enhanced Editions the icons stay as they were.
- Tested: installed on the original game (BG2 with Throne of Bhaal) and on BG2:EE without errors and uninstalled again; the installed icon files checked one by one, on the original game all solid, on BG2:EE unchanged.

## v1.6.7 (2026-12-28, bug fix)
- Fix (BG2:EE and EET, the Ust Natha scene where Worgas fights the drow, WGC07): the scene stopped after its first lines and the game stayed in cutscene mode, because the scene runs as Player1 and a line gave Player1 an order of its own, which emptied the scene's remaining 54 actions. Player1 now casts that spell itself. Played hidden on BG2:EE, started by hand, before and after: before, the game never left cutscene mode (150 s); after, the scene ran to its end and the game went on.

## v1.6.6 (2026-12-27, maintenance update)
- Shared library lib/es_catchup.tpa updated to 1.0.2: the catch-up check reads the experience number itself (XP stat), so a dual-class companion behind Player1 also catches up; a second call on the same script no longer adds the blocks again. Worgas and Worgas's Drizzt get the same as before.
- Shared library lib/es_big_party.tpa updated to 1.6.0 (optional table of arrival spots for members 7 and up; Worgas's calls don't use it and copy the same lines as before).
- Checked, nothing to change: the Esc-skip repair (cutskip_repair 3.0.1 finds nothing left), the powers scans (no power that gives itself back; Aerie's Wings is given once), the other shared files (cutskip_guard 1.1, npc_spellbook, npcsb_join 2.1.2, ecw_lib, esm_swiftblade) are the current masters.
- Install-tested on BG2:EE (2026-12-27): all main components with a 32-member party list, no errors or warnings; members 7, 16 and 32 copied in the same files as in 1.6.0; one catch-up block per level threshold in WORGAS.BCS and W_DRIZZ.BCS; uninstalled, game as before. Not played.
- First release packed as .7z.

## v1.6.5 (2026-12-27, maintenance update)
- Fix (Esc skips cutscenes): two rare faults around cutscenes that take the party to another area. The script of the area they leave could run a few more times with the party gone, and the script of the new area could miss its first run, where a mod puts what should happen on arrival. After Esc as well as after a normal end, the old area now stays quiet and the new one gets its first run.
- The Boots of Blinding Strike now work with the Swiftblade proficiency of Skills and Abilities, when that mod is installed first.

## v1.6.4 (2026-12-26, maintenance update)
- Changed (component 20, Worgas's spellbook): on BG2:EE and EET, when Worgas joins the party, after the catch-up experience, he keeps every wizard spell up to the highest spell level he can cast at that moment. Before, the levels were worked out at install from the creature file, so after catching up to a high-level party the spells of the higher levels were missing. Spell levels he reaches later are learned from scrolls as usual.
- Tested: installed on EET (also with OlvynSpells and Explicit Cast Warnings installed afterwards), uninstalled again with the game as before; the spells were checked in the installed files. Worgas himself was not recruited in the game; the same library was seen working there with five other mods.

## v1.6.3 (2026-12-26, bug fix)
- BG2:EE and EET: Esc did nothing in Worgas's nine skippable scenes, because each scene switched skipping off again right after it was switched on. Esc ends them now. Played on BG2:EE with the first scene (WGC01), started by hand; the other eight were not played.
- BG2:EE and EET: after the start-up scene, which changes area, the script of the area you left could run once more with the party gone. Found in another mod, not seen in this one.

## v1.6.2 (2026-12-24, maintenance update)
- New file worgas.ini: tells mod managers the install order the readme describes (after EET, iwdification, stratagems, MESpells).

## v1.6.1 (2026-12-23, maintenance update)
- The original BG2 and BGT have no BeenInParty trigger, so the Fate Spirit's replies about Worgas did not work there. His joining now sets W_WorgasEver on those games and the replies check that.
- Install-tested (WeiDU, 2026-12-23), one choice per option group, without errors: BG2:ToB (9 of 12 components, 3 skipped with a message); BGT (9 of 12 components, 3 skipped with a message); BG2:EE (11 of 12). Uninstalled afterwards. Not play-tested.

## Version v1.6.0 (2026-12-19)
- Catch-up experience (components 0 and 2, BG2:EE and EET): when Worgas, or Worgas's Drizzt, joins with less experience than Player1, his experience is raised to the highest level threshold Player1 has reached, once per stay in the party; you then level him up as usual. Shared library `lib/es_catchup.tpa` (rule of 2026-12-18). Classic games are unchanged.
- Party members 7 and up (SadoEE's big party, up to Player32): the start-up scene (AR0602, AR0070, W_0070 and its ESC-skip files), the Ust Natha scene (WGC07/WG07000, AR2200 on classic games), the Eyestalk talk (WORGASJ) and, with component 2, Drizzt taking his gear back (W_DRIZZJ, W_DRIZZP, AR4000) now also cover members 7 and up. New `lib/wg_big_party.tpa` with the shared `lib/es_big_party.tpa` 1.5.0; in the game's own scripts only this mod's lines are copied.
- Wail of Insanity, Biting Eye and Aerie's Wings are registered with Explicit Cast Warnings for Mod Spells (`lib/ecw_lib.tpa`, ECW_REGISTER at the end of component 0).
- Component 20 uses the current shared `lib/npc_spellbook.tpa` (2026-12-10 or later): it writes Worgas to `npcsb_reg.2da`, so Explicit Cast Warnings for Mod Spells component 20 teaches him the spells of spell mods installed after Worgas. Component 20's name says so.
- Bug fix: the AR0808 block that removes the fighting Drizzt (w_drizz2) once he follows you ran every round for the rest of the game; it now also needs Exists("w_drizz2"), so it stops once he is gone.
- Bug fix: Tolger's block that kills Worgas now sets w_cowledsee to 3 first, so it switches itself off at once instead of firing again while the spells are cast.
- Readmes: the component list now has the portrait components 9060-9063; new sections on catch-up experience and spell mods installed later; 1.6.0 maintenance notes (big party, cast warnings, Evasion and familiars not applicable, no new areas, EEex and IEX, Throne of Bhaal mods, forum check).
- Install-tested on EET and BG2:EE (all components, then uninstalled cleanly); with SadoEE's big party before and after Worgas (same copies in both orders); with Ascension, Throne of Bhaal Revisited and Wheels of Prophecy 8.7.2 before and after Worgas (no errors; Worgas's final line plays in both orders; install Worgas after Revisited so Zarix also follows into the Oasis).
- Version string v1.6.0 in the tp2.

## Version v1.5.0 (2026-12-07)
- New components 9060-9063, one choice: the portrait set for Drizzt, Wulfgar, Bruenor, Regis, Catti-brie and Artemis Entreri. 9060 Portraits Portraits Everywhere (what the main component and component 2 install), 9061 the Drizzt Saga's, 9062 Region of Terror's, 9063 Worgas NPC's own pictures. Region of Terror, the Drizzt Saga, The Darkest Day and Paladins of Faerun offer the same four choices.
- 9063 uses the pictures this mod shipped (worgas/dp_portraits/art_mod, copied from worgas_files): Drizzt's and Artemis's are Worgas's own; Bruenor, Catti-brie, Regis and Wulfgar's classic pictures were already the Drizzt Saga's.
- lib/dp_portraits.tpa updated to the shared library with the style choice; the main component's calls are unchanged.
- Version string v1.5.0 in the tp2.

## Version v1.4.5 (2026-12-06)
- Drizzt, Wulfgar, Bruenor, Regis, Catti-brie and Artemis Entreri now show the portraits from Portraits Portraits Everywhere (PPE, by Smeagolheart and bob_veng, updated portraits by Greener) instead of the Drizzt Saga's; PPE's set is the new standard for every mod with these characters.
- Same file names (w_drizzs, w_drizzl, w_drizzm, w_arts, w_wulfgs, w_bruens, w_regiss, w_cattis, from `worgas/dp_portraits/art`), resized to 54x84 and 169x266 on the EE games, 38x60 and 110x170 on the classic ones; PPE need not be installed.
- Version string v1.4.5 in the tp2.

## Version v1.4.4 (2026-12-06)
- Entreri doubles (component 2): Worgas's Artemis Entreri no longer stays away while Region of Terror's or the Drizzt Saga's Entreri is in the party. Once a real Entreri or Jarlaxle has been in the party he comes anyway, renamed "Entreri's double", with the same global flag as The Darkest Day's and Region of Terror's doubles; a journal note explains it once and the real Entreri (or the main character) remarks on him.
- Before, he only stayed away while the real one was in the party at that moment, so a real Entreri who had left or died still met a second Entreri with no explanation.
- Shared library `worgas/ent_impostor` (W_IMPE.SPL and W_IMPE.BCS, the script goes in a free slot of w_art.cre); text in `tra/english/ent_impostor.tra` and `tra/english_ee/ent_impostor.tra`.
- Version string v1.4.4 in the tp2.

## Version v1.4.3 (2026-12-06)
- Drizzt, Wulfgar, Bruenor, Regis, Catti-brie and Artemis Entreri now show the Drizzt Saga's portraits, like every other mod with these characters (Region of Terror, The Darkest Day, Paladins of Faerun, Classic Adventures). No base game has portraits for them; the Drizzt Saga's come first.
- They are saved under this mod's own portrait names (w_drizzs, w_drizzl, w_drizzm, w_arts, w_wulfgs, w_bruens, w_regiss, w_cattis) from `worgas/dp_portraits/art` (shared `lib/dp_portraits.tpa`): 54x84 and 169x266 on EE games, 38x60 and 110x170 on BG2. No creature files change and the Drizzt Saga need not be installed.
- Version string v1.4.3 in the tp2.

## Version v1.4.2 (2026-12-06)
- Readmes: install order with Region of Terror (2026-11-27 or later) and The Darkest Day does not matter; the old advice to install Worgas after Region of Terror now applies only to older Region of Terror versions. Checked by install tests with The Darkest Day first (Region of Terror then Worgas, and Worgas then Region of Terror).
- Readmes: The Darkest Day's Entreri doubles option does not cover Worgas's Artemis, who appears as an enemy in AR0808.
- Version string v1.4.2 in the tp2.

## Version v1.4.1 (2026-12-06)
- Component 20 (full spellbook) is now marked recommended in its name and in the readmes: the standard Bard and Wizard spellbook option is on by default. Spells Worgas already knows stay known, as before.
- Version string v1.4.1 in the tp2.

## Version v1.4.0 (2026-12-05)
- New components 10-13 (one of them): Worgas's starting experience. 10 = level 9 Wild Mage, 135,000 EXP (default); 11 = level 8, 90,000 EXP; 12 = level 10, 250,000 EXP; 13 = the mod's own 89,000 EXP (level 7). Both of his creature files (worgas.cre, worgas02.cre) get the EXP; they stay at level 7, so the game offers the level-ups when he joins.
- New component 20: Worgas starts knowing every wizard spell of every level he can cast at his starting EXP, from the game's own spells, the Icewind Dale spells of IWDification or Sword Coast Stratagems (looked up by their SPELL.IDS names) and the spells of OlvynSpells (its MEWI1-9.txt lists), each only when installed. Spells he already knows stay; spells hidden in HIDESPL.2DA, non-wizard spells and spells his kit can't learn (SPL exclusion flags against KITLIST.2DA) are left out.
- New shared library `worgas/lib/npc_spellbook.tpa` and its list `worgas/lib/npcsb_spells.txt` (225 vanilla wizard spell files, 44 IWD arcane spell names), used by component 20.
- New component 9023 (needs 9021 or 9022): the three ability icons without the grey background (`worgas/icons/nobg`, made from the spellbook icons by `_tools/nobg_icons.py`; `worgas/lib/wg_nobg.tpa`). With Remastered Spell Icons the HD icons already have no background, so nothing is copied.
- Icons 9021/9022/9023: Aerie's Wings (WGIC3) redrawn as two solid wings; the old five-feather fan turned into a blob at the classic 28-30 px size. Wail of Insanity and Biting Eye are unchanged.
- Readme (README.md and `worgas/worgasreadme.txt`): components 10-13, 20 and 9023, his level in "Worgas at a Glance", a note that his files always gave him 89,000 EXP (level 7).
- Version string v1.4.0 in the tp2.

## Version v1.3.6 (maintenance update, 2026-11-29)
- Readme (README.md and `worgas/worgasreadme.txt`), Events with Worgas: new Gold line (about 294 in all, 244 without component 2, all on enemies' bodies) and a Rewards list (Worgas, Zarix, Moonblade, Eyestalk Summoner, Aerie's Wings, Boo, Drizzt and his gear, the loot of Artemis Entreri, his Assassins, the Cowled Wizards and the drow warriors), taken from the mod's dialogue, scripts and creature files.
- Readme, EXP: the kill EXP now counts Artemis Entreri's four Assassins (4,000 each) and the four drow warriors the mod brings into Ust Natha and below the Graveyard (1,725), so the total is about 51,125 (29,125 without component 2) instead of 33,400 (27,400).
- Readme: the Promenade chase is a fight only if you refuse to hand Worgas over; handing him over removes him and Zarix permanently.
- Version string v1.3.6 in the tp2. Documentation only: no game files or installed strings changed.

## Version v1.3.5 (maintenance update, 2026-11-28)
- Component 9000 (ITEM SOURCE / SPELL SOURCE tags) is offered only when the main component is installed; otherwise the installer skips it with "The main component is required".
- `worgas/es_maint/es_maint.tpa` replaced with the shared 2026-11-28 library (same functions for this mod, plus the new stock and treasure helpers).
- Checked for the 2026-11-28 rules: no new creature models (no bestiary entries), no potions, scrolls or wands sold (no stock or treasure options), no new areas (no teleport changes); the moving purple markers of components 45 and 46 are already installed only when EEex or IEX is installed first.
- Tested: components 0 and 9000 installed and uninstalled on a plain BG2:EE copy (game files identical afterwards); 9000 alone was skipped.

## Version v1.3.4 (maintenance update, 2026-11-27)
- New component 46 (needs component 3, BG2:EE and EET): a purple map marker on Worgas's Drizzt while he waits for you. With EEex or IEX it is put where he stands once he has stopped moving (`scripts/wg_dmark_eeex.baf`, added to `w_drizz.bcs`); without them only at the Copper Coronet (`scripts/wg_dmark_406.baf`, added to `AR0406.bcs`). It goes when he rejoins.
- Component 2: the Region of Terror check also uses Drizzt's `F_DRIZZT` death variable when Continuous End (component 0 or 11) is installed, as it does with Region of Terror's component 25.
- Tested: components 0, 2, 3 and 46 installed and uninstalled on EET with EEex (the EEex marker version was used) and on BG2:EE without EEex (the Copper Coronet version); compiled scripts read back. Not play-tested. Continuous End was not installed for a test (every EET test game here has Region of Terror's component 25, which Continuous End's Region of Terror part does not install with).
- Known issue: if Drizzt dies while he waits, the EEex marker stays on that map (his script no longer runs to remove it).

## Version v1.3.3 (maintenance update, 2026-11-27)
- New component 3 (needs component 2): when you dismiss Worgas's Drizzt you can tell him to wait where he is or, in Shadows of Amn, at the Copper Coronet; talking to him there lets him rejoin (`d/w_drizzwait.d`, `W_DrizztInParty` = 3 while he waits). The old "I can manage from here on" choice still sends him away permanently. His own departures (three days, Throne of Bhaal, reputation below 9, being attacked) are unchanged.
- Component 3: the three blocks of his script that remove him or send him off in Bodhi's lair (AR0808) once its door is open now only run before he has joined, so a Drizzt who waits there is not removed.
- Component 2: the Region of Terror check no longer requires `ES_Gone_<death variable>` to be 0. With Region of Terror's component 25, a Drizzt Saga Drizzt who left in BG1 is replaced by Region of Terror's own Drizzt, so another Drizzt is still there.
- Worgas himself already waited at the Copper Coronet (Shadows of Amn) or in the pocket plane (Throne of Bhaal) when dismissed and could rejoin; checked, no change.
- Tested: components 0, 2 and 3 installed and uninstalled on EET with Region of Terror (0, 25, 27, 30) and the Drizzt Saga (0, 60, 70); the compiled `w_drizzp` dialogue, `w_drizz` script and `AR0808` script were read back. Not play-tested.

## Version v1.3.2 (maintenance update, 2026-11-27)
- Component 2 (Drizzt) works with Region of Terror and the Drizzt Saga. While that mod's Drizzt is alive and can still join you (Region of Terror's `Driz2`, or `F_DRIZZT` with its component 25; the Drizzt Saga's `F_DRIZZT` carried into Shadows of Amn by its EET component 70), Worgas's Drizzt does not replace the game's Drizzt at Bodhi's lair, so there is never a second Drizzt. New `are/w_drizzchk.baf`, added to the top of `AR0808.bcs` and `AR0809.bcs`, sets `w_OtherDrizzt`; the Worgas blocks in `w_0808.baf` and `w_0809.baf` need it to be 0.
- Region of Terror is looked for at install time (main component, 25 and 27), so install Worgas after it. Without Region of Terror's component 27, its Drizzt counts as gone once he is sent away (`DrizztKickedOut`), because he then leaves the game.
- Worgas's Artemis Entreri no longer appears in Bodhi's lair while Region of Terror's (`Enter2`) or the Drizzt Saga's (`F_ARTEMIS`) Artemis is in the party (`w_0808b.baf`).
- Documentation: the readme's "Drizzt" section says how component 2 behaves with other Drizzt mods, in place of the original warning that they "won't work well" together; the crossmod line lists the checks.
- Documentation: Zarix's entry now says that if he dies, he dies permanently (nothing in the mod brings him back).
- Tested: installed and uninstalled on EET with Region of Terror (0, 25, 30) and the Drizzt Saga (0, 60, 70), and on BG2:EE without them; the compiled `AR0808` and `AR0809` scripts were checked. Not play-tested.
- Known issue: Continuous End, which can also carry the Drizzt Saga companions into Shadows of Amn, was not available to check.

## Version v1.3.1 (maintenance update, 2026-11-26)
- Documentation: `README.md` at the package root, a Markdown copy of `worgas/worgasreadme.txt` with real section headings (the .txt readme stays; the installer opens it).
- Documentation: one change log, `worgas/CHANGELOG.md`, one block per version without sub-headings. `Release-notes-2026-11-26.md` (the same text as the v1.3 block) was removed; the older versions were copied in from the readme's version history.
- Readme: a broken apostrophe in "haven't" (Compatibility section) fixed in `worgasreadme.txt`.
- No game files changed.

## Version v1.3 (maintenance update, 2026-11-26)
- **BG2:EE and EET: Worgas's nine scenes can be skipped with ESC** (part of component 0). `are_ee/` holds the area scripts with each scene moved into its own breakable cutscene file (`WGC01`-`WGC08`; the start-up scene `W_0070` is made breakable in place) and a failsafe area script per scene (`are_ee/finish/WGF01`-`WGF09`). When a scene is skipped, a finishing cutscene does the lasting actions it had not done yet: creatures created, items given, Worgas leaving the party or changing shape, the fire elemental summoned. Text, sounds, effects and show spells are dropped. Classic BG2 and BGT keep the original scripts. Made by `_tools/wg_cutskip.py`.
- **Component 45:** purple map markers on Worgas after you have met him (BG2:EE and EET): in Irenicus's dungeon until he first joins, and in the Copper Coronet (SoA) or the Pocket Plane (ToB) while he waits out of the party. With EEex or IEX, the marker follows him wherever he waits instead (`lib/wg_npcmark.tpa`).
- **Components 9020 / 9021 / 9022:** icon style for Worgas's three abilities: Normal Icons (Vanilla Style) keeps the game's icons; Remastered BG Style and Remastered IWD Style use new flat icons (Wail of Insanity red, Biting Eye red/green as a summon, Aerie's Wings white). Original art, `icons/`, `lib/wg_icons.tpa`.
- Summoned creatures: full statistics in the descriptions of Biting Eye (the ability had no description), the Eyestalk Summoner (Exploding Eye), the Zarix Eyeball (the old description was only "Zarix Eyeball."), and, with component 1, at the end of the Boo item's description. Read from the creature, item and script files. Guenhwyvar (Drizzt's figurine) is the game's own creature and was left out.
- English text (classic and EE copies): "alot", "wont" (twice), "Thats", "wonderous" (three times), "Squeek", and missing commas in other characters' lines. Worgas's own broken speech was left as it is.
- Readme: components list, Worgas's character summary, events with locations and EXP (spoilers), and typos ("as he call it", "ten thousands", "Familar", a broken apostrophe).
- Voice check of all 160 voiced lines (faster-whisper): Worgas's "tired" line played the laughter recording (`W_WOR42`, also used for "happy"). It now plays `W_WOR10`, which the mod shipped but never used, and its text matches the recording ("Rest... oh, I need rest.").
- `es_maint/es_maint.tpa`: the source-tag fixes from 2026-11-26 (tags after a line break; components numbered 200 and higher) were already in this build.
- Checked, no change: Spellhold Studios thread (topic 25599, all 5 pages, through the Internet Archive): the stuck start with Check the Bodies was fixed in v1.2; the multiplayer start-up scene is the author's own known issue; the constant wild surges are on purpose. A 2009 report of the side bars vanishing (the game left in cutscene mode) had no follow-up; on BG2:EE and EET every Worgas scene can now be ended with ESC.
- Checked, no change: GitHub (Endarire/Worgas-NPC): no issues, no pull requests, only the `main` branch.
- Checked, no change: `c6guen2.cre` (Guenhwyvar, summoned by Drizzt's figurine) is a creature of the base game, so the figurine works without other mods.

## Version 1.2 (BG2:EE and EET update)
- Installs on BG2:EE and EET as well as classic BG2 and BGT (new WeiDU, GAME_IS checks).
- Text moved to tra files: tra/english (cp1252, classic games) and tra/english_ee (UTF-8, EE games).
- EE item descriptions no longer contain an "Only Usable By" block (the EE engine writes that list).
- EE portraits: Worgas, Zarix and Drizzt get small/medium/large EE sizes; all small portraits are 54x84 on EE.
- Bug fix: Worgas's creature ran his script in four script slots at once, so his blocks fired several times per round. Together with a check that did not test whether he was in the party, this caused the repeated "join me" dialogue reported in the Copper Coronet. He now runs it once, and only while in the party.
- Bug fix: banter, Aerie's wings and item scenes no longer start while Worgas is out of the party.
- Bug fix: the start-up scene with Zarix no longer runs during the game's opening. It waits until Imoen has joined (on BG2:EE and EET, or until the first autosave). This was the "stuck at the start" report with Check the Bodies ("10 years ago in Candlekeep").
- Known issue (from the original author, not tested here): the start-up scene works in single player only.
- Bug fix: many script actions had a missing closing parenthesis.
- Bug fix: two dialogues (Zarix, Boo) had two states with the same label.
- Bug fix: interjections now check on every line that Worgas (or Drizzt) is able to talk.
- Bug fix: a misspelled sound (PPDARD01) and several typos.
- Bug fix: the ToB override-script column in PDIALOG.2DA was empty; kicking Worgas out in ToB now sends him to the Pocket Plane instead of the Copper Coronet.
- New: the Fate Spirit in the Pocket Plane can bring Worgas if he travelled with you in SoA (on EET through EET's own NPC transition system).
- Boo as Familiar now adds the "release Boo" ability to the game's own Boo item instead of replacing the item.
- The shipped backup folder, oggdec.exe and Sounds.bat were removed (the sounds are plain WAV files).
- Worgas's three innate abilities (Wail of Insanity, Biting Eye, Aerie's Wings) are innate powers, not spells a player character can learn, so no spell-learning changes were needed.

## Beta v1.1
- Added BGT compatibility
- Added component "Boo as Familiar"
- Added component "Drizzt"
- Added VERSION flag
- Updated to WeiDU v211

## Beta v1
- First release
