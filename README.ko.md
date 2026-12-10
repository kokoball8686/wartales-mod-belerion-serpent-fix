# 벨레리온 바다뱀 버그픽스

[English](README.md) · **한국어**

Pirates of Belerion 시나리오의 막힌 결말(바다뱀 미스폰)을 고친다. (출발점: 넥서스 #204)

> ## ⚠️ 신버전(Wartales v1.0.49836)에서는 이 패치가 더 이상 필요하지 않습니다
>
> 이 모드는 **구버전 v1.0.48274 기준**으로 작성되었습니다.
> **신버전 v1.0.49836**(Pirates of Belerion DLC 업데이트)에서 시로게임즈가 이 버그를 **근본 수정**했습니다:
> - `B1FinalFightGuard1Leader.onInit` 게이트 로직 재작성 — `isEnabled()` 제거 + `vars.reached` 추적 + `B1FinalFightSnakeLeader.isHidden()` 체크
> - `B1FinalFightSnakeLeader.onInit`에 `roamingTeleportToPosition("B1SnakeFightSnake")` 추가 → "뱀이 맵 밖으로 텔레포트" 버그도 수정
>
> → 바다뱀 미스폰 버그가 **바닐라에서 해결**되었습니다. 또한 이 모드는 `expectedSha256`(구버전 prefab 해시) 가드가 있어 **신버전에서는 설치가 자동 중단**됩니다.
> **따라서 신버전에서는 이 모드를 설치할 필요가 없습니다.**

## 설치 / 다운로드

1. 이 저장소의 **Releases** 에서 최신 `belerion-serpent-fix.zip` 을 내려받는다.
2. **WTMM**(Wartales Mod Manager)을 실행하고, WTMM 폴더의 `mods` 에 zip 을 넣는다(창에 드래그 앤 드롭도 가능).
3. 목록에서 이 모드를 체크하고 **Deploy** 를 누른다.
4. 되돌리려면 WTMM에서 이 모드를 Off 하거나 삭제(Uninstall)한다.

> 환경: **WTMM 런처** · **Wartales v1.0.48274** · 모드 패키지 `belerion-serpent-fix.zip` (v4.0.1, id `legbreaker.belerion-serpent-fix`)

---

> 대상 게임: **Wartales** (Shiro Games), v1.0.48274
> 수정 대상: `res.pak` > `content/regions/Belerion_1/POI/RegionBelerion1.prefab` (HBSON 이진)
> 부여 DLC: **Pirates of Belerion**
> 출발점(참고): 넥서스 모드 **#204 "Belerion Sea Serpent Fix v1.0"** — `reference\mods\BelerionSerpentFix 1.0 204 …\`
> 산출물(모드): belerion-serpent-fix.zip (WTMM 모드 패키지, **v4.0.1**, `legbreaker.belerion-serpent-fix`)
> 부수 산출물(WTMM 런처): in-pak 바이너리 델타 op **`entryBinaryDelta`** 신설 (WTMM 진화)
> 관련 작업일지: 작업일지.md §13-71(67차) · §13-72/73(68차) · §13-74(69차) · §13-75(70차) · §13-76(71차 — v4.0.x) · §13-77(72차 — 바다뱀픽스 마무리)
> 작성: 2026-12-03 (67차 — #204 참고로 출발 + WTMM 런처 op 신설) / 갱신: 2026-12-03 (69차 v3.0.0) / 2026-12-04 (70차 v3.1.0) / 2026-12-04 (71차 v4.0.0 방법 전환 + v4.0.1 인게임 예외 수정) / **갱신: 2026-12-04 (72차 v4.0.1 인게임 검증 완료 + 넥서스 #204 대비 정리)**

이 문서는 **모드 하나(`belerion-serpent-fix.zip`)의 설명서**이자,
이 모드를 위해 **WTMM 런처에 새로 추가한 op(`entryBinaryDelta`)** 의 기록이다.

핵심 한 줄 (현재 = **v4.0.1**):
> 바닐라에서 바다뱀(`B1FinalFightSnakeLeader`)은 **'결전 준비' 경비선 노드(`B1FinalFightGuard1Leader`)의 `onInit` 게이트**
> `if(globals.b1SettingSnakeFight && isEnabled())` 를 통과해야 등장한다. 그런데 `onInit` 은 **리전 로드 시 1회**만 실행되고
> `globals.b1SettingSnakeFight` 는 훨씬 뒤(도크야드에서 임무 수락)에야 true 가 된다 → **게이트가 영영 닫혀** 바다뱀 체인이 시작조차 못 한다 = 바닐라 버그.
> v3.x 는 이 게이트 자체를 열려 했지만 실패했다(§3). **v4.0.0 은 발상을 바꿔**, 게이트를 여는 대신
> **'배 습격 연출'(체인①, `B1SnakeTrigger.onTrigger`)이 실행되는 시점에 바다뱀을 직접 `show()`** 한다(그 시점엔 `globals.b1HaliosEnd` 가 이미 true).
> **v4.0.1 은 v4.0.0 이 인게임에서 내던 '전투 직후 예외'를 고쳤다**(§2-4): `World.onSwitched` 가 전투 종료/모드 전환 때마다 모든 엘리먼트에 `onInit` 을 **재발화**하는데,
> 그때 `onInit` 의 `get(...)` 이 이미 `remove()` 된 바다뱀을 찾다가 `Element B1FinalFightSnakeLeader cannot be found in []` 예외를 냈다 → **`getOpt()+null 검사**로 교체.

---

## 0. 요약 (TL;DR) — 현재 **v4.0.1**

| 항목 | 내용 |
|---|---|
| 고치는 문제 | Pirates of Belerion 시나리오의 **막힌 결말**('고대인의 무기' / "Weapon of the Ancients") |
| 증상(바닐라) | Per-Bast에서 **디히야 닌순의 마지막 임무 수락 후** Ferath로 가면, **배 침몰 연출 + 헥터 대화까지는 나오는데**, 그 뒤 **바다뱀이 스폰되지 않아** 결전을 못 치르고 시나리오를 끝낼 수 없음 |
| 원인 | 바다뱀은 경비선 노드(`B1FinalFightGuard1Leader`)의 `onInit` 게이트 `if(globals.b1SettingSnakeFight && isEnabled())` 를 통과해야 등장. 그런데 `onInit` 은 리전 로드 시 1회뿐이고 `b1SettingSnakeFight` 는 그보다 훨씬 뒤에 true → **게이트 영구 폐쇄** |
| 수정(v4.0.0) | 게이트 대신 **연출 시점 직접 스폰**. `B1SnakeTrigger` 스크립트에서 배 습격 연출(`onTrigger`) 직후 `get(Element.B1FinalFightSnakeLeader).show()` + 이미 배가 침몰한 세이브(`vars.twice`)면 `onInit` 에서 즉시 `show()` |
| 수정(v4.0.1) | 전투 직후 `onInit` **재발화** 시 이미 `remove()` 된 바다뱀을 `get()` 하던 것을 **`getOpt()+null`** 로 교체 → `cannot be found in []` 예외 제거 |
| 실변경량 | `B1SnakeTrigger` 스크립트 텍스트 **629 B → 807 B** (N = V **+178 B**) |
| 대상 엔트리 | `content/regions/Belerion_1/POI/RegionBelerion1.prefab` — 바닐라 301,827 B → 수정 **302,005 B** |
| 방식 | in-pak 바이너리 델타 **`entryBinaryDelta`** (`JACKOBBD1` 엔진 + `expectedSha256`/`resultingSha256` 가드) |
| 모드 | `belerion-serpent-fix.zip` (**v4.0.1**, `legbreaker.belerion-serpent-fix`) |
| 검증(정적) | 정확한 HBSON 리더로 V/N **전파싱 성공** + 주입 코드(onInit=getOpt, onTrigger=직접 show) 확인 |
| 검증(샌드박스) | Deploy V→N(`dbfbc5fa…`→`ddd9dea4…`) · Restore N→V 복귀 — **통과** |
| 검증(인게임) | v4.0.0: 케이스1·2 **바다뱀 스폰 성공** · 전투 직후 2회 예외(a1/a2) → **v4.0.1 수정 후 인게임 검증 완료(정상)** |
| 롤백 | WTMM에서 모드 토글/삭제 → vanilla 복원 |
| 넥서스 #204 대비 | #204는 리전 로드 스냅샷이라 뱀이 **조기 등장**; 본 모드는 **연출 직후 등장**(조기 등장 없음) + 오버레이 없는 **in-pak 델타·버전 가드** (§10) |

---

## 1. 증상

- 시나리오 **Pirates of Belerion**의 종반, Per-Bast 조선소에서 **디히야 닌순의 마지막 임무**를 수락한다.
- 원래는 그 뒤 Ferath 섬에서 **경비선이 출항하고 → 대화가 이어지고 → 바다뱀이 나타나 결전**을 치러야 한다.
- 실제로는 **배 침몰 연출 + 헥터 대화 장면까지는 정상 재생**되지만,
  **그 직후 스폰돼야 할 바다뱀이 나타나지 않아** 결전을 치를 수 없고 **시나리오를 완료할 수 없다**(막힌 엔딩).

**사용자 인게임 관찰(바닐라 기준)** — 이 버그가 성립하는 세이브는 두 시점이다.
1. **닌순과 대화해 "바다뱀을 잡는" 퀘스트를 받은 직후**
2. **경비대 배가 바다뱀에 의해 침몰되고 헥터와 대화까지 본 이후**

---

## 2. 원인과 해법

### 2-1. 결전은 두 개의 별개 체인으로 이뤄진다

| 체인 | 스크립트 | 상태 |
|---|---|---|
| ① 배 습격 + 헥터 대화 | `B1SnakeTrigger.onTrigger` (`globals.b1HaliosEnd` 게이트) | **바닐라 정상** |
| ② 결전 준비 + 바다뱀 등장 | `B1FinalFightGuard1Leader.onInit` (`globals.b1SettingSnakeFight` 게이트) | **끊김** |

- **① 정상** — 트리거의 `onTrigger` 가 `playFX("SeaSnakeWorldAttack", true)`(배 피격 연출) + `get(Element.B1HaliosShipLeader).show()/displayView()/talk()`(헥터 대화)를 실행. 트리거 시점엔 `b1HaliosEnd` 가 이미 true 라 정상 동작.
- **② 끊김** — 경비선 노드의 `onInit` 게이트가 통과하지 못해 출항→대화→Clone(바다뱀)→`SnakeLeader.show()` 체인이 시작 자체를 못 한다. **바다뱀은 ② 체인에서만 스폰**된다.

### 2-2. ② 체인이 시작조차 못 하는 이유 (v3.x 가 게이트를 못 연 이유)

```haxe
// B1FinalFightGuard1Leader.onInit
function onInit(){
	if(globals.b1SettingSnakeFight && isEnabled()){   // ← 로드 시점엔 false
		show();
		roamingGotoPosition("B1SnakeFight","reached");
		roamingSetSpeed(7);
		enable(false);
	}
}
```
- `onInit` 은 **리전 로드 시 1회**만 발화한다. 그 시점의 `globals.b1SettingSnakeFight` 는 **false**(도크야드에서 임무를 수락해야 true) → **게이트가 영영 닫힌 채** 다시 열릴 기회가 없다.
- 따라서 "노드를 활성화(disabled 해제)하거나 enable(true) 를 넣는" 우회(v2.x/v3.x)로는 게이트를 열 수 없다(§3).

### 2-3. v4.0.0 의 해법 — 게이트를 열지 않고, 연출 시점에 바다뱀을 직접 스폰

게이트가 열릴 수 없다면 **게이트를 거치지 않는 경로**로 바다뱀을 등장시킨다.
그 경로가 **체인①(`B1SnakeTrigger.onTrigger`)** 이다 — 이 스크립트는 **트리거 시점**에 실행되므로 같은 시점의 `globals.b1HaliosEnd` 를 정상적으로 읽는다.

- **(a) `onTrigger`**: 배 파괴 연출 + 헥터 대화 **직후** `get(Element.B1FinalFightSnakeLeader).show();` 를 추가.
- **(b) `onInit`**: 이미 배가 침몰한 세이브(`vars.twice == true`)로 **로드**하면 즉시 바다뱀을 `show()` → '버그 난 세이브'에서도 진행 가능.
- 경비선 출항→클론 대화 시퀀스는 **복구하지 않는다**(바다뱀만 직접 스폰 = 안정 우선). 결전/보상/엔딩/업적은 **게임 원본 로직** 그대로.

### 2-4. v4.0.1 이 고친 것 — `onInit` 은 1회가 아니라 매 모드 전환마다 재발화된다

v4.0.0 인게임 테스트에서 케이스1·2 모두 **바다뱀 스폰은 성공**했으나, **바다뱀과 전투한 직후** 두 번의 예외가 발생했다.

```
Element B1FinalFightSnakeLeader cannot be found in []

Called from st.GameState.getReachableElement (GameState.hx:1200)
Called from script.WorldApi.get              (WorldApi.hx:199)
...
Called from ent.p.Element.scriptEvent         (Element.hx:1156)
Called from world.World.onSwitched            (World.hx:297)   ← ★ 여기서 onInit 재발화
Called from st.Group.onBattleEnds             (Group.hx:1771)  ← a1: 전투 종료(디브리핑 창)
Called from Game.switchToMode (Game.hx:1592) ← a2: 모드 전환(leaveMode)
```

- **바이트코드로 확정(71차):** `World.onSwitched`(World.hx:297)가 모든 `ent.p.$Element` 에 발화하는 이벤트는
  **`ScriptEvent.OnInit`** 다(전역 상수를 담는 모듈 초기화 함수에서 `global 8752 → ScriptEvent.OnInit` 매핑을 실측).
  즉 **`onInit` 은 '리전 로드 시 1회'가 아니라, 전투 종료(`Group.onBattleEnds`)·모드 전환(`Game.leaveMode→switchToMode`) 때마다 재발화**된다.
- 그 시점엔 바다뱀이 자신의 `onEndFight` 에서 **이미 `remove()`** 된 뒤라, v4.0.0 의
  `get(Element.B1FinalFightSnakeLeader)` 가 `st.GameState.getReachableElement(씬 목록=[])` 에서 **예외**를 던졌다.
- **수정**: `onInit` 에서는 **예외를 던지지 않는 조회 API `getOpt()` + null 검사**(바닐라 관용구)로 교체:
  ```haxe
  if( globals.b1HaliosEnd && vars.twice ) {
      var sn = getOpt(Element.B1FinalFightSnakeLeader);
      if( sn != null ) { sn.show(); }
  }
  ```
  - 바다뱀이 이미 제거됐으면 `getOpt` 가 `null` → `show()` 없이 통과(예외 없음).
  - 아직 존재하면(버그 세이브 로드 시) 정상적으로 `show()`.
  - `onTrigger` 쪽 `get(...).show()` 는 트리거 시점 1회뿐(onInit 처럼 재발화되지 않음)이라 그대로 둔다.

---

## 3. 버전 이력 — 왜 다섯 번 갈아엎었나

| 버전 | 방식 | 변경 | 결과 |
|---|---|---|---|
| **v1.0.0** | #204 참고로 출발 | `B1FinalFightSnakeLeader` 에 `onInit()` 3줄 추가 → `show()` | **인게임 통과.** 단 뱀이 배 침몰 전에도 미리 보임(순서 어긋남) |
| **v2.0.0** | 방식2a | 경비선 `onInit` 맨 앞에 `enable(true);` 1줄 | **인게임 무효.** `@disabled` 노드는 `onInit` 자체가 실행 안 됨 |
| **v3.0.0** | 방식1(원안) | 경비선 노드의 `disabled` 프로퍼티 **토큰 제거**(13 B 삭제) | **크래시.** HBSON 문자열 테이블이 밀려 로딩 실패 |
| **v3.1.0** | 방식1(수정판) | `disabled` **값**만 `true`→`false`(1 B) | 정적/샌드박스 통과, **인게임 무효**(§2-2: 게이트가 로드 시점 false) |
| **v4.0.0** | 방식 전환 | 게이트 대신 `B1SnakeTrigger` 에서 **연출 직후 바다뱀 직접 show** (onTrigger + onInit) | **인게임: 케이스1·2 스폰 성공.** 단 **전투 직후 예외 2건**(§2-4) |
| **v4.0.1** | v4.0.0 수정 | `onInit` 의 `get()` → **`getOpt()+null`** | 정적/샌드박스 통과, **인게임 검증 완료(정상)** |

### 3-1. v3.0.0 이 크래시한 이유 (HBSON 문자열 테이블)

- v3.0.0 은 `disabled` **필드 자체를 삭제**했다. 바이트만 보면 정합해 보였으나,
  HBSON은 **파일 전역·순서 누적형 문자열 테이블**을 쓴다. `"disabled"` 키는 intern 문자열이라 테이블에 1칸 push 되는데,
  필드를 삭제하면 테이블이 1칸 짧아져 이후 모든 `backref` 인덱스가 밀리고 `readString → assert` 로 터진다(z1.txt).
- → **intern 문자열을 '삭제'하는 편집은 이 포맷에서 원천 불가.** 값 뒤집기(v3.1.0)나 **inline non-intern 문자열의 길이 변경(v4.0.x)** 만 안전하다.

### 3-2. v3.1.0 이 인게임 무효였던 이유 (확정)

`disabled` 값만 뒤집으면 노드는 활성으로 스폰된다. 그러나 `onInit` 게이트는 **`globals.b1SettingSnakeFight`(로드 시점 false)** 도 함께 요구하므로 여전히 닫혀 있다.
→ "노드 상태만 고치는" 접근의 한계. **게이트를 우회하는 v4.0.0 방식으로 전환**하게 된 결정적 근거.

> **v2.0.0 실패로 확정:** `@disabled` 노드는 `onInit` 을 실행하지 않는다.

---

## 4. 수정 내용 (v4.0.1) — 주입 스크립트

대상: `B1SnakeTrigger` 스크립트(@274266). 문자열이 **inline non-interned(`0x80000000`)** 이라 **길이 변경이 안전**하다(전역 문자열 테이블 불변).

**바닐라(OLD, 629 B):**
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

**v4.0.1(NEW, 807 B) — 변경 지점 2곳만:**
```haxe
function onInit() {
	if( globals.b1HaliosEnd && !vars.twice ) {
		showFX("SeaSnakeWorldAttack", true, 0);
	}
	// ★(b) v4.0.0: 이미 배가 침몰한 세이브면 로드 시 바다뱀 등장
	//         v4.0.1: onInit 은 전투/모드전환마다 재발화 → getOpt 로 예외 방지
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
		get(Element.B1FinalFightSnakeLeader).show();   // ★(a) v4.0.0: 연출 직후 바다뱀 직접 등장
	}
	if(globals.b1HaliosRecruit && !vars.once && !globals.b1HaliosRocksDestroyed){
		vars.once = true;
		notify(Notify.B1SnakeTrigger);
	}
}
```

- 실변경: 텍스트 **+178 B**(629→807). 나머지 로직(결전·보상·엔딩·업적)은 **게임 원본** 그대로.

---

## 5. 방식 — 통짜 `replaceEntry` 대신 in-pak 바이너리 델타

- 대상 `.prefab`은 **HBSON 이진**이라 `cdbPatch`/`xmlMerge` 로 못 연다 → 종전엔 `replaceEntry`(엔트리 통째 교체)뿐이었고, **버전 가드가 없어** 게임 업데이트 시 그냥 덮어쓰는 위험이 있었다.
- 델타 엔진(`JACKOBBD1`)이 이미 target-agnostic 이므로 **op 추가**로 해결 → in-pak 바이너리 델타 **`entryBinaryDelta`** 신설.

| 항목 | `replaceEntry`(대안) | `entryBinaryDelta`(신설) |
|---|---|---|
| 패키지 크기 | 300 KB(통짜) | **수백 B**(편집 구간만, `.jbd`) |
| 버전 가드 | **없음** | **`expectedSha256`** + **`resultingSha256`** |
| 업데이트 시 | 그냥 덮어씀 | 엔트리가 바뀌면 **설치 중단** |

- 관련 소스: LauncherPatches.V030.cs · LauncherCore.V030.Core.cs · BinaryDelta.V030.cs · PACKAGE_FORMAT.md.

---

## 6. 패키지 구성 (v4.0.1)

`belerion-serpent-fix.zip` = `manifest.json` + `patches/RegionBelerion1.jbd`(935 B) + `README.txt`.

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

- 델타(`.jbd`, `JACKOBBD1`) = `COPY(0,274262)` + `ADD(811)` + `COPY(274895,26932)` — **3 세그먼트 / 935 B**
  (WTMM 런처 적용 관점의 편집 1건: `@274262` 633 B → 811 B).
- `expectedSha256`(V) = 바닐라 엔트리 해시 → **게임 버전 가드**.
- `resultingSha256`(N) = 적용 결과 해시 → **결과 검증** (`N = V + 178 B`).

---

## 7. 검증

### 7-1. 편집 정합 (빌더 내부)
- 정확한 HBSON 리더로 **V/N 전파싱** 성공(end = 파일 크기와 완전일치).
- 주입 확인: `onInit` 은 `getOpt(Element.B1FinalFightSnakeLeader)` + null 검사, `onTrigger` 는 직접 `get(...).show()`.

### 7-2. 샌드박스 (`work\_serpent_3\sim` = 게임 res.pak 사본)
- **Deploy**: 대상 엔트리 `dbfbc5fa…`(V) → `ddd9dea4…`(N). — **통과**.
- **Restore Vanilla**: N → `dbfbc5fa…`(V) 복귀. — **통과**.
- 델타 모델 재현: `JACKOBBD1` 재빌드 == N → **일치**.

### 7-3. 인게임 (사용자)
- **v3.1.0** — 무효(바다뱀 미등장) 확인.
- **v4.0.0** — 케이스1(자연 진행)·케이스2(버그 세이브) 모두 **바다뱀 스폰 성공**. 단 **전투 직후 예외 2건**(a1.txt·a2.txt) → §2-4 로 원인 규명·수정.
- **v4.0.1** — **인게임 검증 완료(정상).** 확인 결과:
  1. 케이스1·2 모두 **바다뱀 스폰** + 전투 가능(회귀 없음)
  2. 전투 후 **디브리핑(a1) / 모드 전환(a2)** 에서 **예외창 없음**
  3. 시나리오 **정상 완료 + 업적** 획득

---

## 8. 안전성 / 롤백

1. **최소 침습.** `B1SnakeTrigger` 스크립트 문자열 1곳만 수정(길이 변경 안전). 다른 엘리먼트/지역/전투 로직 불변.
2. **버전 가드.** `expectedSha256` 이 바닐라와 일치할 때만 적용. 게임 업데이트로 엔트리가 바뀌면 **설치 중단**(아무 파일도 안 덮어씀).
3. **결과 검증.** `resultingSha256` 으로 적용 결과 대조.
4. **백업/롤백.** WTMM 런처가 원본을 `originals/pak/…` 에 백업 → 모드 **토글/삭제** 시 vanilla 복원.
5. **오버레이 없음.** `res1.pak` 을 두지 않고 res.pak 내부를 직접 패치.
6. **폴백.** v4.0.1 이 실패하면 **v1.0.0(#204 방식, 인게임 통과 확인)** 로 되돌리면 최소한 시나리오는 완주 가능(`구버전\1.0.0\`).

---

## 9. 배운 것 / 함정

- **`onInit` 은 "리전 로드 시 1회"가 아니다.** `World.onSwitched`(World.hx:297)가 **전투 종료(`Group.onBattleEnds`)·모드 전환(`Game.leaveMode→switchToMode`) 때마다** 모든 엘리먼트에 `ScriptEvent.OnInit` 를 **재발화**한다. → onInit 훅은 **부작용 없이(idempotent)** 작성해야 한다.
- **onInit 에서 엘리먼트 조회는 `get()` 이 아니라 `getOpt()`+null 검사로.** 이미 `remove()` 된 엘리먼트를 `get()` 하면 `getReachableElement` 가 `cannot be found in []` 예외를 던진다. (바닐라도 `if(globals.b1PiratesDihyaEnd){ var x = getOpt(...); if(x!=null){...} }` 관용구를 쓴다.)
- **게이트(`isEnabled()`·글로벌플래그)에 의존하는 onInit 은 로드 시점 상태와 한 몸이다.** 초기 상태/플래그가 어긋나면 게이트가 영영 닫힌다 → **게이트를 여는 대신 실행 시점이 맞는 다른 훅으로 우회**하는 발상이 필요했다.
- **HBSON 문자열 테이블은 파일 전역·순서 누적형.** intern 문자열 **삭제**는 이후 backref 를 밀어 크래시한다 → 값 뒤집기(동일 길이) 또는 **inline non-intern 문자열의 길이 변경**만 안전.
- **"정합해 보이는" 편집 ≠ "유효한" 편집.** 편집 후 **실제 리더로 전파싱**하는 검증이 필수.
- **가드 없는 op(`replaceEntry`)는 조용히 덮어쓴다** → `expectedSha256`/`resultingSha256` 확보가 핵심.

---

## 10. 넥서스 #204 대비 — 왜 별도 모드인가

이 모드의 출발점은 넥서스 **#204 "Belerion Sea Serpent Fix v1.0"** 다(부록 B). 본 모드는 같은 증상을 다루되, **연출 순서를 지키고 오버레이 없이 안전하게 배포**되도록 재구성했다. **차후 넥서스 업로드**를 대비해 차이를 명확히 남긴다.

### 10-1. #204의 실체 (사실)

- #204가 바꾼 것은 뱀 노드(`B1FinalFightSnakeLeader`)에 `onInit` **3줄**을 추가한 게 전부다.

  ```haxe
  function onInit(){
      if(globals.b1SettingSnakeFight && !isSettingFinished()){ show(); }
  }
  ```

- 배포 형태는 **`res1.pak` 통짜 오버레이**(대상 prefab 301,920 B 전체 덮어쓰기)이며, README도 **시나리오 종료 후 `res1.pak` 삭제**를 권고한다.
- 즉 **"뱀이 안 나와서 결말이 막히는" 증상을 고치는 순수 기능은 #204도 성립**한다. (우리 **v1.0.0(#204에서 출발한 초기 버전)** 이 인게임 통과.)

### 10-2. 비교 표

| 항목 | 넥서스 #204 | 본 모드 v4.0.1 |
|---|---|---|
| 고치는 증상 | 뱀 미등장 → 결말 막힘 | **동일** |
| 수정 지점 | 뱀 노드 `onInit` 3줄 | `B1SnakeTrigger` 의 `onTrigger`+`onInit` |
| 케이스1 (자연 진행) | 동작. 단 **뱀 조기 등장**(배 침몰 前) | 연출 직후 등장 → **조기 등장 없음** |
| 케이스2 (버그 세이브) | 동작 | 동작 |
| 패키지 | `res1.pak` 통짜 오버레이 **300 KB** | in-pak 델타 **935 B** |
| 오버레이 파일 | 남음(수동 삭제 권고) | **없음** |
| 버전 가드 | **없음**(게임 업데이트 시 그냥 덮어씀) | `expectedSha256`/`resultingSha256` |
| 타 모드 충돌 | res.pak 통째 교체 계열과 충돌 | 없음(엔트리 내부만 편집) |
| 복원 | `res1.pak` 수동 삭제 | WTMM 토글/롤백(원본 자동 백업) |
| 실변경량 | 301,920 B 통짜 | **178 B**(스크립트 1곳) |

### 10-3. 정리 (정직하게) — 게임 체감 차이는 하나, 나머지는 배포 가치

**(1) 게임 안에서 눈에 보이는 차이 = 딱 하나.**

- **조기 등장 없음.** #204는 리전 로드 시점(`b1SettingSnakeFight` 가 이미 true)에 뱀을 띄워 **배 침몰 연출 전**에 보인다. 본 모드는 배 습격 연출(`onTrigger`) **직후**에 띄운다.

**(2) 모드로서의 가치(눈에 안 보이지만 실질적).**

- **오버레이 없음** → 다른 res.pak 교체형 모드와 충돌 X, "끝나면 수동 삭제" 숙제 X.
- **버전 가드** → 게임이 업데이트돼 엔트리가 바뀌면 덮어쓰는 대신 **설치 중단**.
- **최소 침습** → 178 B만 손댐(결전/보상/엔딩/업적은 게임 원본 그대로).
- **WTMM 통합** → 토글/롤백/백업 자동.

**(3) 구조적 견고함(부수).**

- #204는 **"리전 로드 시점 스냅샷"** 에 의존 → 플래그가 켜지는 타이밍이 바뀌면 깨질 수 있다. 본 모드는 **실행 시점 훅**이라 무관.
- 이 과정에서 **`onInit` 은 1회가 아니라 전투 종료/모드 전환마다 재발화**한다(`World.onSwitched`)는 엔진 사실을 규명했다(§2-4).

### 10-4. 한 줄 요약

> **게임 플레이 차이는 '연출 타이밍' 하나.** 나머지 우위는 전부 "안전하게 배포·관리되는 모드"라는 공학적 가치다. (#204와 동일한 목적을, 오버레이 없이 · 조기 등장 없이 · 버전 가드와 함께 달성.)

---

## 부록 A. 관련 파일 / 도구

| 파일 | 설명 |
|---|---|
| `WTMM\mods\belerion-serpent-fix.zip` | **모드 패키지** (v4.0.1, `entryBinaryDelta`, 935 B 델타) |
| `work\_serpent_3_build.py` | **v4.0.1 빌더**(주입 + 델타 생성 + HBSON 전파싱 VERIFY-0/1/3/4) |
| `work\_serpent_deploy.py` | 배포기(`work\_serpent_3\…zip` → `WTMM\mods\…zip`, 기존 백업 후 교체) |
| `work\_serpent_flow_out.txt` | RegionBelerion1 스크립트 전수 덤프(체인 분석) |
| `work\_serpent_se4_out.txt` | 모듈 초기화 실측 — `global 8752 → ScriptEvent.OnInit`(재발화 확정) |
| `work\_serpent_dis_out.txt` | `World.onSwitched`/`Element.scriptEvent`/`Group.onBattleEnds`/`switchToMode` 디스어셈블 |
| `tools\hlb.py` | HashLink 바이트코드 리더/디스어셈블러(원인 규명 도구) |
| `reference\a1.txt` · a2.txt | v4.0.0 인게임 예외 스택(§2-4) |
| `reference\z1.txt` | v3.0.0 크래시 스택(`readString assert`) |
| `work\_e2e\game` | 샌드박스 게임 경로(res.pak 사본) |

## 부록 B. 넥서스 #204 참고 정보

- 제목: **Belerion Sea Serpent Fix v1.0** / 방식: `res1.pak` 오버레이.
- README 요지: 임무 수락 후 Ferath로 가면 바다뱀이 스스로 등장. 업적/보상은 원본 로직. **시나리오 종료 후 `res1.pak` 삭제 권고.**
- `res1.pak` sha256(v1.0): `8435ab64ed9088fbc287df19f74863e7c30672d0316886359063cfe77e837087`
- **재구성 방침**: 그대로 복붙 금지 → ① 현재 버전에서 재현 확인, ② 과잉수정(통짜 교체) 걷어내고 **최소 델타 + 버전 가드**로 재구성.

---

*작성: 2026-12-03 (67차 — 넥서스 #204 참고로 출발 + WTMM `entryBinaryDelta` op 신설. 실변경은 소수 바이트뿐임을 정밀 diff 로 확인 → 통짜 `replaceEntry` 대신 in-pak 델타로 재구성.)*
*갱신: 2026-12-03 (69차 — **v3.0.0 방식1**. `disabled` 프로퍼티 제거 → 샌드박스 통과, 인게임 적용. 세이브 로딩 크래시 발생.)*
*갱신: 2026-12-04 (70차 — **v3.1.0 방식1 수정판**. 크래시 원인 = intern 문자열 삭제로 전역 문자열 테이블이 밀림 → `disabled` 값을 `04`→`05` 1바이트 뒤집기. 인게임 **무효** 확인.)*
*갱신: 2026-12-04 (71차 — **v4.0.0 방식 전환 + v4.0.1 인게임 예외 수정**. 게이트(`b1SettingSnakeFight`)가 로드 시점 false 라 v3.x 로는 못 여는 것을 확정 → `B1SnakeTrigger` 의 연출 시점(onTrigger)에 바다뱀을 직접 스폰. 인게임에서 케이스1·2 스폰 성공. 전투 직후 `World.onSwitched` 가 onInit 재발화 → 이미 remove() 된 바다뱀을 `get()` 하다 예외(a1/a2) → `getOpt()+null` 로 교체(v4.0.1).)*
*갱신: 2026-12-04 (72차 — **바다뱀픽스 마무리**. v4.0.1 인게임 **최종 검증 완료(정상: 케이스1·2 스폰 + 전투 후 예외 없음 + 시나리오 완료/업적)** → 최종본 확정. §0·§3·§7 의 "재검증 대기" 표기를 "검증 완료"로 갱신하고, **§10 "넥서스 #204 대비"** 신설 — 게임 체감 차이는 '연출 타이밍' 하나이고 나머지 우위는 오버레이 없음·버전 가드·최소 침습·WTMM 통합이라는 배포 가치임을 명시.)*
