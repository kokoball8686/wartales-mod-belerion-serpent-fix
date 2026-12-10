# Belerion Sea Serpent Fix

**English** · [한국어](README.ko.md)

Fixes the blocked Pirates of Belerion finale where the sea serpent never spawns. (Starting point: Nexus mod #204.)

> ## ⚠️ Not needed on the new version (Wartales v1.0.49836)
>
> This mod was written for the **old version v1.0.48274**.
> In **v1.0.49836** (Pirates of Belerion DLC update), Shiro Games **fixed this bug at the root**:
> - Rewrote `B1FinalFightGuard1Leader.onInit`'s gate logic (removed `isEnabled()`, added `vars.reached` tracking + a `B1FinalFightSnakeLeader.isHidden()` check)
> - Added `roamingTeleportToPosition("B1SnakeFightSnake")` to `B1FinalFightSnakeLeader.onInit` → also fixes the "serpent teleports outside the map" bug
>
> → The missing-sea-serpent bug is **fixed in vanilla**. Also, this mod carries an `expectedSha256` guard (old-version prefab hash), so **installation aborts automatically on the new version**.
> **You do not need to install this mod on the new version.**

## Install / Download

1. Download the latest `belerion-serpent-fix.zip` from the **Releases** of this repository.
2. Run **WTMM**(Wartales Mod Manager) and put the zip into WTMM's `mods` folder (you can also drag and drop it onto the window).
3. Check this mod in the list and press **Deploy**.
4. To undo, turn this mod Off in WTMM or delete (Uninstall) it.

> Environment: **WTMM launcher** · **Wartales v1.0.48274** · mod package `belerion-serpent-fix.zip` (v4.0.1, id `legbreaker.belerion-serpent-fix`)

---

> Target game: **Wartales** (Shiro Games), v1.0.48274
> Edit target: `res.pak` > `content/regions/Belerion_1/POI/RegionBelerion1.prefab` (HBSON binary)
> Required DLC: **Pirates of Belerion**
> Starting point (reference): Nexus mod **#204 "Belerion Sea Serpent Fix v1.0"** — `reference\mods\BelerionSerpentFix 1.0 204 …\`
> Output (mod): belerion-serpent-fix.zip (WTMM mod package, **v4.0.1**, `legbreaker.belerion-serpent-fix`)
> Secondary output (WTMM launcher): new in-pak binary delta op **`entryBinaryDelta`** (a WTMM evolution)
> Related work log: 작업일지.md §13-71(round 67) · §13-72/73(round 68) · §13-74(round 69) · §13-75(round 70) · §13-76(round 71 — v4.0.x) · §13-77(round 72 — serpent fix wrap-up)
> Author: 2026-12-03 (round 67 — starting from #204 + new WTMM launcher op) / updated: 2026-12-03 (round 69 v3.0.0) / 2026-12-04 (round 70 v3.1.0) / 2026-12-04 (round 71 v4.0.0 method switch + v4.0.1 in-game exception fix) / **updated: 2026-12-04 (round 72 v4.0.1 in-game verification complete + cleanup versus Nexus #204)**

This document is **the manual for a single mod (`belerion-serpent-fix.zip`)**, and
also a record of the **op newly added to the WTMM launcher (`entryBinaryDelta`)** for this mod.

Key one-liner (current = **v4.0.1**):
> In vanilla, the sea serpent (`B1FinalFightSnakeLeader`) only appears if it passes the **`onInit` gate of the 'final stand preparation' guard-ship node (`B1FinalFightGuard1Leader`)**
> `if(globals.b1SettingSnakeFight && isEnabled())`. But `onInit` fires only **once when the region loads**, and
> `globals.b1SettingSnakeFight` only becomes true much later (when accepting the quest at the dockyard) → **the gate stays closed forever**, so the serpent chain cannot even start = a vanilla bug.
> v3.x tried to open the gate itself but failed (§3). **v4.0.0 changed the approach**: instead of opening the gate,
> it **`show()`s the sea serpent directly at the moment the 'ship raid cutscene' (chain ①, `B1SnakeTrigger.onTrigger`) runs** (at that point `globals.b1HaliosEnd` is already true).
> **v4.0.1 fixed the 'post-combat exception' that v4.0.0 threw in-game** (§2-4): `World.onSwitched` **re-fires** `onInit` on every element on each combat end / mode switch,
> and at that point `onInit`'s `get(...)` looked for the already-`remove()`d sea serpent and threw the exception `Element B1FinalFightSnakeLeader cannot be found in []` → replaced with **`getOpt()` + null check**.

---

## 0. Summary (TL;DR) — current **v4.0.1**

| Item | Content |
|---|---|
| Problem fixed | The **blocked finale** of the Pirates of Belerion scenario ('Weapon of the Ancients' / "고대인의 무기") |
| Symptom (vanilla) | In Per-Bast, **after accepting Dihya Ninsun's final quest**, going to Ferath shows **the ship-sinking cutscene + the dialogue with Hector**, but after that **the sea serpent does not spawn**, so you cannot fight the final battle or finish the scenario |
| Cause | The sea serpent only appears if it passes the `onInit` gate of the guard-ship node (`B1FinalFightGuard1Leader`) `if(globals.b1SettingSnakeFight && isEnabled())`. But `onInit` fires only once when the region loads, and `b1SettingSnakeFight` becomes true much later than that → **gate permanently closed** |
| Fix (v4.0.0) | Instead of the gate, **direct spawn at the cutscene moment**. In the `B1SnakeTrigger` script, right after the ship raid cutscene (`onTrigger`), `get(Element.B1FinalFightSnakeLeader).show()`, and for saves where the ship has already sunk (`vars.twice`), `show()` immediately in `onInit` |
| Fix (v4.0.1) | On `onInit` **re-firing** right after combat, replaced the `get()` of the already-`remove()`d sea serpent with **`getOpt()` + null** → removes the `cannot be found in []` exception |
| Actual change size | `B1SnakeTrigger` script text **629 B → 807 B** (N = V **+178 B**) |
| Target entry | `content/regions/Belerion_1/POI/RegionBelerion1.prefab` — vanilla 301,827 B → patched **302,005 B** |
| Method | in-pak binary delta **`entryBinaryDelta`** (`JACKOBBD1` engine + `expectedSha256`/`resultingSha256` guard) |
| Mod | `belerion-serpent-fix.zip` (**v4.0.1**, `legbreaker.belerion-serpent-fix`) |
| Verification (static) | With an accurate HBSON reader, **full parse of V/N succeeds** + injected code confirmed (onInit=getOpt, onTrigger=direct show) |
| Verification (sandbox) | Deploy V→N (`dbfbc5fa…`→`ddd9dea4…`) · Restore N→V back — **pass** |
| Verification (in-game) | v4.0.0: case 1 · 2 **sea serpent spawn success** · two exceptions right after combat (a1/a2) → **in-game verification complete after the v4.0.1 fix (normal)** |
| Rollback | Toggle/delete the mod in WTMM → restore vanilla |
| Versus Nexus #204 | #204 is a region-load snapshot so the serpent appears **early**; this mod makes it appear **right after the cutscene** (no early appearance) + overlay-free **in-pak delta · version guard** (§10) |

---

## 1. Symptom

- In the closing part of the scenario **Pirates of Belerion**, you accept **Dihya Ninsun's final quest** at the Per-Bast shipyard.
- Originally, after that, on Ferath island the **guard ship should set sail → dialogue should continue → the sea serpent should appear for the final battle**.
- In practice, **the ship-sinking cutscene + the dialogue with Hector play normally**,
  but **the sea serpent that should spawn right after does not appear**, so you cannot fight the final battle and **cannot complete the scenario** (blocked ending).

**User's in-game observation (vanilla basis)** — there are two save points where this bug holds.
1. **Right after talking with Ninsun and receiving the "hunt the sea serpent" quest**
2. **After the guard ship has been sunk by the sea serpent and you have seen the dialogue with Hector**

---

## 2. Cause and solution

### 2-1. The final battle is made of two separate chains

| Chain | Script | State |
|---|---|---|
| ① Ship raid + Hector dialogue | `B1SnakeTrigger.onTrigger` (`globals.b1HaliosEnd` gate) | **vanilla OK** |
| ② Final-stand prep + sea serpent appearance | `B1FinalFightGuard1Leader.onInit` (`globals.b1SettingSnakeFight` gate) | **broken** |

- **① OK** — The trigger's `onTrigger` runs `playFX("SeaSnakeWorldAttack", true)` (ship-hit cutscene) + `get(Element.B1HaliosShipLeader).show()/displayView()/talk()` (Hector dialogue). At trigger time, `b1HaliosEnd` is already true, so it works normally.
- **② broken** — The guard-ship node's `onInit` gate cannot pass, so the chain set-sail→dialogue→Clone(sea serpent)→`SnakeLeader.show()` cannot even start. **The sea serpent only spawns in chain ②.**

### 2-2. Why chain ② cannot even start (why v3.x could not open the gate)

```haxe
// B1FinalFightGuard1Leader.onInit
function onInit(){
	if(globals.b1SettingSnakeFight && isEnabled()){   // ← false at load time
		show();
		roamingGotoPosition("B1SnakeFight","reached");
		roamingSetSpeed(7);
		enable(false);
	}
}
```
- `onInit` fires only **once when the region loads**. At that moment `globals.b1SettingSnakeFight` is **false** (it becomes true only after accepting the quest at the dockyard) → **the gate stays closed forever** with no chance to reopen.
- Therefore, workarounds that "activate the node (clear disabled) or insert enable(true)" (v2.x/v3.x) cannot open the gate (§3).

### 2-3. v4.0.0's solution — don't open the gate; spawn the sea serpent directly at the cutscene moment

If the gate cannot be opened, make the sea serpent appear via **a path that does not go through the gate**.
That path is **chain ① (`B1SnakeTrigger.onTrigger`)** — this script runs at **trigger time**, so it reads `globals.b1HaliosEnd` at that same moment normally.

- **(a) `onTrigger`**: Add `get(Element.B1FinalFightSnakeLeader).show();` **right after** the ship-destruction cutscene + Hector dialogue.
- **(b) `onInit`**: When **loading** a save in which the ship has already sunk (`vars.twice == true`), immediately `show()` the sea serpent → you can also progress from a 'bugged save'.
- The guard-ship departure→clone-dialogue sequence is **not restored** (only spawn the sea serpent directly = stability first). The final battle/rewards/ending/achievements follow the **game's original logic** as-is.

### 2-4. What v4.0.1 fixed — `onInit` is not once; it re-fires on every mode switch

In the v4.0.0 in-game test, **the sea serpent spawned successfully** in both cases 1 and 2, but **two exceptions** occurred **right after fighting the sea serpent**.

```
Element B1FinalFightSnakeLeader cannot be found in []

Called from st.GameState.getReachableElement (GameState.hx:1200)
Called from script.WorldApi.get              (WorldApi.hx:199)
...
Called from ent.p.Element.scriptEvent         (Element.hx:1156)
Called from world.World.onSwitched            (World.hx:297)   ← ★ onInit re-fires here
Called from st.Group.onBattleEnds             (Group.hx:1771)  ← a1: combat end (debrief window)
Called from Game.switchToMode (Game.hx:1592) ← a2: mode switch (leaveMode)
```

- **Confirmed via bytecode (round 71):** The event `World.onSwitched` (World.hx:297) fires on every `ent.p.$Element` is
  **`ScriptEvent.OnInit`** (in the module-init function that holds global constants we measured the mapping `global 8752 → ScriptEvent.OnInit`).
  In other words, **`onInit` is not 'once when the region loads' but re-fires on each combat end (`Group.onBattleEnds`) and mode switch (`Game.leaveMode→switchToMode`)**.
- At that point the sea serpent has **already been `remove()`d** in its own `onEndFight`, so v4.0.0's
  `get(Element.B1FinalFightSnakeLeader)` threw an **exception** in `st.GameState.getReachableElement(scene list=[])`.
- **Fix**: In `onInit`, replace it with the **non-throwing lookup API `getOpt()` + null check** (a vanilla idiom):
  ```haxe
  if( globals.b1HaliosEnd && vars.twice ) {
      var sn = getOpt(Element.B1FinalFightSnakeLeader);
      if( sn != null ) { sn.show(); }
  }
  ```
  - If the sea serpent has already been removed, `getOpt` returns `null` → it passes through without `show()` (no exception).
  - If it still exists (when loading a bugged save), it `show()`s normally.
  - The `onTrigger` side's `get(...).show()` runs only once at trigger time (it does not re-fire like onInit), so it is left as-is.

---

## 3. Version history — why we rewrote it five times

| Version | Approach | Change | Result |
|---|---|---|---|
| **v1.0.0** | Started from #204 | Add 3 lines of `onInit()` to `B1FinalFightSnakeLeader` → `show()` | **In-game pass.** But the serpent is visible even before the ship sinks (sequence out of order) |
| **v2.0.0** | Approach 2a | 1 line `enable(true);` at the head of the guard ship's `onInit` | **In-game ineffective.** A `@disabled` node does not run its `onInit` at all |
| **v3.0.0** | Approach 1 (original) | **Remove the token** of the guard-ship node's `disabled` property (delete 13 B) | **Crash.** The HBSON string table shifts and loading fails |
| **v3.1.0** | Approach 1 (revised) | Flip only the `disabled` **value** `true`→`false` (1 B) | Static/sandbox pass, **in-game ineffective** (§2-2: gate is false at load time) |
| **v4.0.0** | Approach switch | Instead of the gate, **directly show the sea serpent right after the cutscene** in `B1SnakeTrigger` (onTrigger + onInit) | **In-game: case 1 · 2 spawn success.** But **two exceptions right after combat** (§2-4) |
| **v4.0.1** | v4.0.0 fix | `onInit`'s `get()` → **`getOpt()+null`** | Static/sandbox pass, **in-game verification complete (normal)** |

### 3-1. Why v3.0.0 crashed (the HBSON string table)

- v3.0.0 **deleted the `disabled` field itself**. Looking at the bytes only, it seemed consistent, but
  HBSON uses a **file-global, order-accumulating string table**. The `"disabled"` key is an interned string so it pushes one slot onto the table;
  deleting the field shortens the table by one slot, shifting all subsequent `backref` indices and blowing up at `readString → assert` (z1.txt).
- → **An edit that 'deletes' an interned string is fundamentally impossible in this format.** Only flipping a value (v3.1.0) or **changing the length of an inline non-interned string (v4.0.x)** is safe.

### 3-2. Why v3.1.0 was in-game ineffective (confirmed)

Flipping only the `disabled` value spawns the node as active. However, the `onInit` gate also requires **`globals.b1SettingSnakeFight` (false at load time)**, so it is still closed.
→ The limitation of the "fix only the node state" approach. **This is the decisive reason we switched to the v4.0.0 approach that bypasses the gate.**

> **Confirmed by the v2.0.0 failure:** a `@disabled` node does not run its `onInit`.

---

## 4. The fix (v4.0.1) — the injected script

Target: the `B1SnakeTrigger` script (@274266). Its string is **inline non-interned (`0x80000000`)**, so **changing the length is safe** (the global string table is unchanged).

**Vanilla (OLD, 629 B):**
```haxe
function onInit() {
	if( globals.b1HaliosEnd && !vars.twice ) {
		showFX("SeaSnakeWorldAttack", true, 0);
	}

}

function onTrigger(p){
	if(globals.b1HaliosEnd && !vars.twice){
		vars.twice = true;
		setCinematicMode(true);
		stopPlayers();
		playFX("SeaSnakeWorldAttack", true);
		setObjectVisible("SeaSnakeWorldAttack", false);
		get(Element.B1HaliosShipLeader).show();
		get(Element.B1HaliosShipLeader).displayView();
		get(Element.B1HaliosShipLeader).talk();
		setCinematicMode(false);
	}
	if(globals.b1HaliosRecruit && !vars.once && !globals.b1HaliosRocksDestroyed){
		vars.once = true;
		notify(Notify.B1SnakeTrigger);
	}
}
```

**v4.0.1 (NEW, 807 B) — only 2 changed spots:**
```haxe
function onInit() {
	if( globals.b1HaliosEnd && !vars.twice ) {
		showFX("SeaSnakeWorldAttack", true, 0);
	}
	// ★(b) v4.0.0: if the ship has already sunk in the save, spawn the sea serpent on load
	//         v4.0.1: onInit re-fires on every combat/mode switch → use getOpt to prevent the exception
	if( globals.b1HaliosEnd && vars.twice ) {
		var sn = getOpt(Element.B1FinalFightSnakeLeader);
		if( sn != null ) { sn.show(); }
	}
}

function onTrigger(p){
	if(globals.b1HaliosEnd && !vars.twice){
		vars.twice = true;
		setCinematicMode(true);
		stopPlayers();
		playFX("SeaSnakeWorldAttack", true);
		setObjectVisible("SeaSnakeWorldAttack", false);
		get(Element.B1HaliosShipLeader).show();
		get(Element.B1HaliosShipLeader).displayView();
		get(Element.B1HaliosShipLeader).talk();
		setCinematicMode(false);
		get(Element.B1FinalFightSnakeLeader).show();   // ★(a) v4.0.0: directly spawn the sea serpent right after the cutscene
	}
	if(globals.b1HaliosRecruit && !vars.once && !globals.b1HaliosRocksDestroyed){
		vars.once = true;
		notify(Notify.B1SnakeTrigger);
	}
}
```

- Actual change: text **+178 B** (629→807). The rest of the logic (final battle · rewards · ending · achievements) is the **game's original** as-is.

---

## 5. Approach — in-pak binary delta instead of a whole-file `replaceEntry`

- The target `.prefab` is **HBSON binary**, so it cannot be opened with `cdbPatch`/`xmlMerge` → previously only `replaceEntry` (replacing the whole entry) was possible, and **there was no version guard**, so a game update risked simply overwriting it.
- Since the delta engine (`JACKOBBD1`) is already target-agnostic, we solved it by **adding an op** → the new in-pak binary delta **`entryBinaryDelta`**.

| Item | `replaceEntry` (alternative) | `entryBinaryDelta` (new) |
|---|---|---|
| Package size | 300 KB (whole file) | **a few hundred B** (only the edited span, `.jbd`) |
| Version guard | **none** | **`expectedSha256`** + **`resultingSha256`** |
| On update | just overwrites | **aborts installation** if the entry has changed |

- Related sources: LauncherPatches.V030.cs · LauncherCore.V030.Core.cs · BinaryDelta.V030.cs · PACKAGE_FORMAT.md.

---

## 6. Package composition (v4.0.1)

`belerion-serpent-fix.zip` = `manifest.json` + `patches/RegionBelerion1.jbd` (935 B) + `README.txt`.

```json
{
  "format": "JACKOB_WARTALES_MOD_V1",
  "id": "legbreaker.belerion-serpent-fix",
  "name": "벨레리온 바다뱀 버그픽스",
  "version": "4.0.1",
  "author": "legbreaker",
  "game": "Wartales",
  "description": "Pirates of Belerion 시나리오의 막힌 결말('고대인의 무기')을 수정합니다. 경비대 배(헥터)가 바다뱀에게 습격당하는 연출 뒤에 바다뱀이 등장하지 않던 문제를, 그 연출 직후 바다뱀(B1FinalFightSnakeLeader)이 직접 등장하도록 고칩니다. 또한 이미 배가 침몰한 세이브로 로드해도 바다뱀이 즉시 등장합니다. 결전/보상/엔딩/업적은 게임 원본 로직을 그대로 사용합니다.",
  "operations": [
    {
      "type": "entryBinaryDelta",
      "entry": "content/regions/Belerion_1/POI/RegionBelerion1.prefab",
      "source": "patches/RegionBelerion1.jbd",
      "expectedSha256": "dbfbc5fa1283389ac8c4a9ecced96dc1dbc2880e0fa0c94516f3e503d0149e72",
      "resultingSha256": "ddd9dea4d18a46ed96cad794acb40587b928a394b8564f20587aea80543ad2d1"
    }
  ]
}
```

- Delta (`.jbd`, `JACKOBBD1`) = `COPY(0,274262)` + `ADD(811)` + `COPY(274895,26932)` — **3 segments / 935 B**
  (from the WTMM launcher application viewpoint, one edit: `@274262` 633 B → 811 B).
- `expectedSha256` (V) = vanilla entry hash → **game version guard**.
- `resultingSha256` (N) = applied-result hash → **result verification** (`N = V + 178 B`).

---

## 7. Verification

### 7-1. Edit consistency (builder internal)
- With an accurate HBSON reader, **full parse of V/N** succeeds (end = exactly the file size).
- Injection confirmed: `onInit` is `getOpt(Element.B1FinalFightSnakeLeader)` + null check, `onTrigger` is a direct `get(...).show()`.

### 7-2. Sandbox (`work\_serpent_3\sim` = a copy of the game's res.pak)
- **Deploy**: target entry `dbfbc5fa…`(V) → `ddd9dea4…`(N). — **pass**.
- **Restore Vanilla**: back from N → `dbfbc5fa…`(V). — **pass**.
- Delta model reproduction: `JACKOBBD1` rebuild == N → **match**.

### 7-3. In-game (user)
- **v3.1.0** — confirmed ineffective (sea serpent did not appear).
- **v4.0.0** — both case 1 (natural progression) and case 2 (bugged save) had **sea serpent spawn success**. But **two exceptions right after combat** (a1.txt · a2.txt) → root cause identified and fixed per §2-4.
- **v4.0.1** — **in-game verification complete (normal).** Confirmed results:
  1. Both case 1 and 2 have **sea serpent spawn** + fight possible (no regression)
  2. After combat, **no exception window** in the debrief (a1) / mode switch (a2)
  3. Scenario **completes normally + achievement** earned

---

## 8. Safety / rollback

1. **Minimal invasion.** Only one spot of the `B1SnakeTrigger` script text is edited (length change is safe). Other elements/regions/combat logic are unchanged.
2. **Version guard.** Applied only when `expectedSha256` matches vanilla. If the entry changes due to a game update, **installation aborts** (no file is overwritten).
3. **Result verification.** The applied result is checked against `resultingSha256`.
4. **Backup/rollback.** The WTMM launcher backs up the original to `originals/pak/…` → toggling **/deleting** the mod restores vanilla.
5. **No overlay.** It does not drop a `res1.pak`; it patches inside res.pak directly.
6. **Fallback.** If v4.0.1 fails, reverting to **v1.0.0 (the #204 approach, confirmed in-game pass)** at least lets you finish the scenario (`구버전\1.0.0\`).

---

## 9. Lessons learned / pitfalls

- **`onInit` is not "once when the region loads".** `World.onSwitched` (World.hx:297) **re-fires** `ScriptEvent.OnInit` on every element **on each combat end (`Group.onBattleEnds`) and mode switch (`Game.leaveMode→switchToMode`)**. → An onInit hook must be written **without side effects (idempotent)**.
- **In onInit, look up elements with `getOpt()` + null check, not `get()`.** `get()`-ing an already-`remove()`d element makes `getReachableElement` throw the `cannot be found in []` exception. (Vanilla also uses the idiom `if(globals.b1PiratesDihyaEnd){ var x = getOpt(...); if(x!=null){...} }`.)
- **An onInit that depends on a gate (`isEnabled()` · global flag) is bound to the load-time state.** If the initial state/flag is out of sync, the gate closes forever → the idea was needed to **bypass the gate with another hook whose execution time fits, instead of opening the gate**.
- **The HBSON string table is file-global and order-accumulating.** **Deleting** an interned string shifts subsequent backrefs and crashes → only flipping a value (same length) or **changing the length of an inline non-interned string** is safe.
- **A "consistent-looking" edit ≠ a "valid" edit.** Post-edit **full parse with the actual reader** is a required verification.
- **A guard-less op (`replaceEntry`) overwrites silently** → obtaining `expectedSha256`/`resultingSha256` is key.

---

## 10. Versus Nexus #204 — why a separate mod

The starting point of this mod is Nexus **#204 "Belerion Sea Serpent Fix v1.0"** (Appendix B). This mod addresses the same symptom but was restructured so that it **respects the cutscene order and deploys safely with no overlay**. In preparation for a **future Nexus upload**, the differences are left explicit.

### 10-1. What #204 actually is (fact)

- All #204 changed was adding **3 lines** of `onInit` to the serpent node (`B1FinalFightSnakeLeader`).

  ```haxe
  function onInit(){
      if(globals.b1SettingSnakeFight && !isSettingFinished()){ show(); }
  }
  ```

- Its distribution form is a **whole `res1.pak` overlay** (overwriting the entire target prefab 301,920 B), and the README also recommends **deleting `res1.pak` after finishing the scenario**.
- In other words, **the pure function of fixing the "ending is blocked because the serpent doesn't appear" symptom also holds for #204**. (Our **v1.0.0**, which started from the #204 approach, passed in-game.)

### 10-2. Comparison table

| Item | Nexus #204 | This mod v4.0.1 |
|---|---|---|
| Symptom fixed | Serpent doesn't appear → ending blocked | **same** |
| Edit point | Serpent node `onInit` 3 lines | `B1SnakeTrigger`'s `onTrigger`+`onInit` |
| Case 1 (natural progression) | Works. But **serpent appears early** (before the ship sinks) | Appears right after the cutscene → **no early appearance** |
| Case 2 (bugged save) | Works | Works |
| Package | whole `res1.pak` overlay **300 KB** | in-pak delta **935 B** |
| Overlay file | remains (manual deletion recommended) | **none** |
| Version guard | **none** (just overwrites on game update) | `expectedSha256`/`resultingSha256` |
| Conflict with other mods | conflicts with whole res.pak replacement types | none (edits only inside an entry) |
| Restore | manually delete `res1.pak` | WTMM toggle/rollback (original auto-backed up) |
| Actual change size | whole 301,920 B | **178 B** (one spot of script) |

### 10-3. Summary (honestly) — one in-game difference; the rest is deployment value

**(1) The visible difference inside the game = exactly one.**

- **No early appearance.** #204 shows the serpent at region load time (`b1SettingSnakeFight` is already true) **before the ship-sinking cutscene**. This mod shows it **right after** the ship raid cutscene (`onTrigger`).

**(2) Value as a mod (not visible but substantive).**

- **No overlay** → no conflict with other res.pak replacement-type mods, no "manually delete when done" chore.
- **Version guard** → if the game updates and the entry changes, it **aborts installation** instead of overwriting.
- **Minimal invasion** → touches only 178 B (the final battle/rewards/ending/achievements are the game's original as-is).
- **WTMM integration** → toggle/rollback/backup automatic.

**(3) Structural robustness (secondary).**

- #204 depends on a **"region-load-time snapshot"** → it can break if the timing when the flag turns on changes. This mod is an **execution-time hook**, so it is unaffected.
- In the process we identified the engine fact that **`onInit` is not once but re-fires on every combat end / mode switch** (`World.onSwitched`) (§2-4).

### 10-4. One-line summary

> **The game-play difference is one thing: 'cutscene timing'.** All the other advantages are engineering value: "a mod that is deployed and managed safely." (Achieving the same goal as #204, with no overlay · no early appearance · with a version guard.)

---

## Appendix A. Related files / tools

| File | Description |
|---|---|
| `WTMM\mods\belerion-serpent-fix.zip` | **Mod package** (v4.0.1, `entryBinaryDelta`, 935 B delta) |
| `work\_serpent_3_build.py` | **v4.0.1 builder** (injection + delta generation + HBSON full parse VERIFY-0/1/3/4) |
| `work\_serpent_deploy.py` | Deployer (`work\_serpent_3\…zip` → `WTMM\mods\…zip`, replaces after backing up the existing one) |
| `work\_serpent_flow_out.txt` | Full dump of RegionBelerion1 scripts (chain analysis) |
| `work\_serpent_se4_out.txt` | Module-init measurement — `global 8752 → ScriptEvent.OnInit` (re-fire confirmed) |
| `work\_serpent_dis_out.txt` | Disassembly of `World.onSwitched`/`Element.scriptEvent`/`Group.onBattleEnds`/`switchToMode` |
| `tools\hlb.py` | HashLink bytecode reader/disassembler (root-cause investigation tool) |
| `reference\a1.txt` · a2.txt | v4.0.0 in-game exception stack (§2-4) |
| `reference\z1.txt` | v3.0.0 crash stack (`readString assert`) |
| `work\_e2e\game` | Sandbox game path (a copy of res.pak) |

## Appendix B. Nexus #204 reference information

- Title: **Belerion Sea Serpent Fix v1.0** / method: `res1.pak` overlay.
- README gist: After accepting the quest, going to Ferath makes the sea serpent appear on its own. Achievements/rewards follow the original logic. **Recommended to delete `res1.pak` after finishing the scenario.**
- `res1.pak` sha256 (v1.0): `8435ab64ed9088fbc287df19f74863e7c30672d0316886359063cfe77e837087`
- **Rework policy**: do not copy-paste as-is → ① verify reproduction on the current version, ② strip away over-modification (whole-file replacement) and rebuild as a **minimal delta + version guard**.

---

*Author: 2026-12-03 (round 67 — starting from Nexus #204 + adding the WTMM `entryBinaryDelta` op. A precise diff confirmed the actual change is only a few bytes → rebuilt as an in-pak delta instead of a whole `replaceEntry`.)*
*Updated: 2026-12-03 (round 69 — **v3.0.0 approach 1**. Removing the `disabled` property → sandbox pass, applied in-game. Save-loading crash occurred.)*
*Updated: 2026-12-04 (round 70 — **v3.1.0 approach 1 revised**. The crash cause = deleting an interned string shifts the global string table → flip the `disabled` value `04`→`05` by 1 byte. Confirmed in-game **ineffective**.)*
*Updated: 2026-12-04 (round 71 — **v4.0.0 approach switch + v4.0.1 in-game exception fix**. Confirmed that the gate (`b1SettingSnakeFight`) is false at load time so v3.x cannot open it → spawn the sea serpent directly at the cutscene moment (onTrigger) of `B1SnakeTrigger`. In-game, cases 1 · 2 spawned successfully. Right after combat, `World.onSwitched` re-fires onInit → `get()`-ing the already remove()d sea serpent throws an exception (a1/a2) → replaced with `getOpt()+null` (v4.0.1).)*
*Updated: 2026-12-04 (round 72 — **serpent fix wrap-up**. v4.0.1 in-game **final verification complete (normal: cases 1 · 2 spawn + no exceptions after combat + scenario complete/achievement)** → finalized. Updated the "pending re-verification" wording in §0·§3·§7 to "verification complete", and added **§10 "Versus Nexus #204"** — stating that the in-game difference is one thing, 'cutscene timing', and the other advantages are deployment value: no overlay · version guard · minimal invasion · WTMM integration.)*
