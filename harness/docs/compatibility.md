# Compatibility with other mods

## Principle
Per asset (and per whole `.cfg` file), the last-mounted pak wins outright. Nothing merges. Every override is a
conflict with every other mod shipping that asset, and whichever loses loses *all* its edits to it. So:
- Put logic in NewContent (`runtime-host.md`); override only data the mod cannot work without.
- cfg: patch files only (`config-files.md`), never whole files.
- When an override is unavoidable, rename the override pak `zzz_<Mod>_20_P` so it beats the usual `_P` / `_10_P`
  mods, and document the edit so other authors can merge it.
- Never hard-import another mod's assets from the main mod (it then fails to load without that mod). Optional
  integrations go in a separate optional plugin/pak.

## Checking a conflict
- `tools/pak/scan_mods.py <AssetName> ...` lists every installed container that mentions it and its mount order.
  It reliably finds containers that **ship** the asset, but under-reports mere **references**: cooked packages
  import other packages by path hash, so a plain-text hit is missing (Player Gestures' `Config` imports
  `IMC_Exploration`, seen with `zen_names.py --imports`, yet the scan shows 0). Read zero hits as "nobody overrides
  it", not "nobody uses it".
- Extract a container (`UnrealPak <x>.utoc -Extract <scratch>`) and read `zen_names.py` (names) / `--imports`.
- Shared assets seen in the wild: `AnimBP_Player` (ZoneWatch/ZST, WRP-type animation mods, S-Watch),
  `BP_Stalker2Character` (Slop yCam before beta 8, ImmersiveDialogue ≤ 2.1), `IMC_Exploration` (Immersive HUD, ZST),
  `DA_InputElementsModels` (Controls menu entries: IHUD, ZST), `AnimBP_PlayerWeaponLayer` / `AnimBP_Player_Knife` /
  weapon AnimCollections (Slop yCam before beta 8), `W_GameHUD` (IHUD), `CoreVariables.cfg` (FOV mods like No Dialogue Zoom).

## Known mods
- **ZST / ZoneWatch** (dannicroax, Nexus 2721): `BP_ZoneWatchSubsystem` → `BP_ZoneWatch` polls keys from
  `QueryKeysMappedToAction`; overrides `AnimBP_Player`, `IMC_Exploration`, `DA_InputElementsModels`; ships a combined
  `AnimBP_Player` as `_30_P` and once gated another mod's block on a per-cook anchor asset
  (`/Game/__ModKitWwiseCookAnchor_<Mod>_<timestamp>__`), which only exists in one build. Lesson: offer a
  **permanent marker asset** with an interface revision in its name (`tools/editor/create_marker.py`) and freeze the
  shared block; never tell others to detect cook anchors.
- **Immersive HUD** (Nexus 1895): NewContent under `/ImmersiveModePlus/` (own IAs, `IMC_ImmersiveHUD`, world
  subsystem `BP_ModWorldImp` → `BP_ModActorImp` with `EnableInput` and EnhancedInputAction events); overrides
  `IMC_Exploration`, `DA_InputElementsModels`, `W_GameHUD`, stat panel assets; **hard-imports MCM**.
- **Slop yCam** (Nexus 2746): old builds shipped an override pak (`BP_Stalker2Character`, weapon anim assets) plus a
  UE4SS part. **beta 8.x (seen 8.10.5, 2026-10-16) ships no assets at all**: `Binaries/Win64/Slop_yCam.asi` (ASI
  loader `dsound.dll`) + `Slop yCam/Slop_yCam_Standalone.dll` running its own Lua (`Slop yCam/Scripts/runtime.lua`,
  settings `Scripts/profile.ini`, log `Slop_yCam_Standalone.log`). At runtime it adds a `SpringArmComponent` on mesh
  socket `jnt_camera` and moves the pawn's `CameraComponent` onto it; it refuses to bind (all effects off) if the
  camera's parent is not the pawn mesh, so never re-parent or rotate the camera. Free Look (default hold
  `ThumbMouseButton`) calls `SetIgnoreLookInput(true)` and turns its spring arm (yaw ±75, pitch ±40), torso follows;
  it refuses to start if `IsLookInputIgnored()` is already true and cancels on `bShowMouseCursor`, aim, pause, Esc /
  Tab. While `PC.IsUsingPDA()` it suspends everything (camera handed back, Free Look released, no blend). Polls
  `IsInStaticDialog` / `IsInCinematic` only for tracking add-ons. Details: ImmersivePDA
  `zonekit/research/2026-10-16-slop-ycam-research.md`.
- **UltraPlus / UltraPlusExtensions** (UE4SS Lua): hooks sequence players, toggles DLSSG in cutscenes; suspect in
  soft hangs during sequences (sleep).
- **UObjectCacheMod** (UE4SS Lua): caches objects, rebuilds on transitions; probes must load before it.
- **Better Vaulting, grEdit**: examples of cfg `_patch_` style mods.
- **Player Gestures** (Nexus 1674, https://www.nexusmods.com/stalker2heartofchornobyl/mods/1674, v2.2.1): overrides
  no vanilla asset (override container = its `WorldSubsystemData`, an `ActorPatchesData`, a cook anchor). NewContent
  `/Player_Gestures/` + `S2Dev_Library`; its `Config` actor plays gestures in `PreActionFullbodySlot`, weapon
  stances (lowered / raised / cover) in `WeaponSlot`, and "sit anywhere" with its own copy of the bonfire montage
  (`PG_MG_fp_ca_gd_bonfire`, with the `InteractAction` notify). Hooks the pawn's hand events (`On Return Left Hand On
  Main Item`, `On Hide Main Item`, `On Equip Main / Support / Two Hand Item`, `On Handle Aim Input`); hard-imports
  MCM; reads `IMC_Exploration`, `IMC_Inventory`, `IMC_Menu`, PDA contexts (Looting research 2026-10-09).
- **Looting / animation speed mods** (Looting research 2026-10-09; none installed on the dev box): Faster Looting
  (2406) and Lootable Zone (1495) shift-hover loot in the window; Loot Take All Close (2671, UE4SS); Ultimate
  Customization Tool (2733) auto-loots bodies and loose items with no interaction; Mutant Looting SpeedUp (1916),
  Fast Mutant loot (1727), Sota Classic Mutant Loot (1923, bpatches `CoreVariables` `MutantLootAnimCollection` /
  `UseMutantLootWithoutWidget`); **No Wasted Movement** (2718) edits 1,407 vanilla montages (interactables, chests,
  backpack, body pickup); Quick Container and Inventory (2007) moves backpack / container notifies; Faster backpack
  (84). Players favour fast / skippable animations: keep added animations short and non-blocking, reuse vanilla
  montages by reference instead of overriding them.

- **OXA** (Nexus 939): bpatches `WeaponReloadTimePerAttachment` and more for many weapons, adds ~27 weapons with their
  own arrays, `ReloadTime_Minus*` effects on magazines, and **overrides 38 vanilla `AnimCollection_fp_*`** (the
  player's per-weapon animation collections). Never override those; per-weapon cfg presets would fight OXA and miss
  its weapons. Its weapon conversion (3.0.9, `WBP_Upgrade` read with `zen_kismet.py`, 2026-12-13): one weapon SID per
  part combination; the widget builds console lines and runs them with `ExecuteConsoleCommand`:
  `XStartQuestNodeBySID OXARemove_<weapon>` (a quest node that removes the old item) then
  `XCreateItemInInventoryByID <new weapon> 0 1 1` (also for released part items `OXAPart_*`). The new item is a fresh
  one: installed attaches and upgrades do not carry over on their own.
- **modular 7.62x39 assault rifle / KPYK** (Nexus 1907, 2.0.8, pak only): its working weapon light is a Blueprint, not
  the native `WeaponFlashlight` attach (which shows only a message; `game-facts.md` § Weapon attachments). The item
  `Zenitco_Flash` is a **laser** (`Slot = Lasersight`, vanilla laser VFX) with a Surefire X400 mesh. Two
  `ModWorldSubsystem` Blueprints (`/KPYK/GameLite/bp_akmlight_test`, `bp_RK62_test`, registered by the autogenerated
  `WorldSubsystemData`) run a timer from `OnWorldBeginPlay`: `GetPlayerCharacter` → `GetComponentsByClass(StaticMesh
  component)` → match the mesh's display name (string compare) → `SpawnActor BP_L_01FlashlightSimu_ak` (an actor with
  one SpotLight using vanilla IES `/Game/light/textures/IES/T_17_50_65`) and `AttachToComponent` at `LaserSocket`;
  destroy it when the mesh is gone. No input names in the graph, so the light is on whenever the item is installed.
  Overrides cfgs as whole files under `GameData/` (`AttachPrototypes/*.cfg`, `WeaponGeneralSetupPrototypes_KPYK.cfg`...).
- **PP Live Upgrade System** (PulledP0rk, Steam Workshop 3840556483, beta, pak only, read from its page 2026-12-13):
  a live 3D weapon on the technician / PDA upgrade screen in place of the 2D sprite. **Overrides `W_LayeredImage`,
  `W_AmmoPanel` and `W_EquipmentSlotNew`.** Per the author, a studio box about 300 m above the player is captured to
  the panel (SceneCapture-style; users report heavy GPU load). It can't reach the item instance, so it rebuilds the gun
  from parts: stock weapons directly, modded weapons only after being held once (cache file `PPLUS_ViewCache` outside
  the saves). Copies of the same SID share one view. The author is building an EFT-style workbench on top of
  "PPWF" (their parts framework).
  Read from the cooked paks (workshop copy, 2026-12-14): no way to open the upgrade screen elsewhere (it only restyles
  the screen, the inventory equipment slot and the ammo HUD). `W_PPLUS_SlotAgent` names the gun from the icon texture
  the slot shows (`TexSid`: texture → SID), `BP_PPLUS_UpgradeStudio` rebuilds it from a per-SID snapshot (`Snap`,
  socket / transform strings, `ApplyLoadout`) kept in a SaveGame (`PPLUS_ViewCache`), taken while the gun is held. So it
  is per SID, not per item, like any BP mod (`game-facts.md` § Player). A mod that moves attach meshes on the held gun
  may show up in its view if the snapshot is taken after the move (untested).
- **How far published mods go with UE4SS** (read from their files, 2026-12-15). Useful when deciding kit-only vs
  UE4SS:
  - **PDA3D**: kit only, no UE4SS. A `ModWorldSubsystem` host (`runtime-host.md`), `BP_PDA3D_Panel`, render targets
    for the map and a water/rain glass sim, its own arm montages and an IMC; overrides no game asset. Rendering and
    animation APIs are all open to Blueprint, so it is a lot of work but no locked door.
  - **TacticalDropReload**: no pak; ~2,100 lines of UE4SS Lua (key bind, montage play rate, `AnimNotify` hook,
    physics magazine actors) plus an 11 KB UE4SS C++ mod importing only `GetModuleHandle` / `VirtualProtect` (a small
    byte patch of the exe). Names the held gun only by SID (`CppMediator.GetPlayerItemInHandsData().MainHandItemPrototypeID`).
  - **Zone Runner ATV**: ~4,200 lines of UE4SS Lua driving a BP pak loaded by `BPModLoaderMod` from
    `Content/Paks/LogicMods`, plus a Lua-loaded XAudio2 dll for its sounds. No item internals.
  - **Magazines Rechambered**: the one that reaches per-item state. A 2.7 MB UE4SS C++ layer pattern-scans native
    inventory functions (strings: `AttachItemToWeapon`, `CanAttach`, `ItemAlloc`, `CreateItemInContainer`,
    `ItemProtoBySid`, trade moves, inventory UI), keeps rounds per magazine in the save ("the game's own per-mod save
    data table", key `MagazinesRechambered.Store.v1`) and raises `MaxStackCount` at runtime; 600 KB of Lua for HUD
    and animation; config paks named to load last; checks the game / OXA build at start. Per-item behaviour (e.g. a
    socket per weapon instance) needs this level: native reverse engineering, redone per game build.
- **grEdit Ballistics**: recoil/dispersion bpatches in the weapon file; **Better Stamina** patches Player
  `StaminaPerAction.Sprint`; **PIR** patches Player vitals and sleep-mechanic effects. All patch-file mods: only the
  same field collides.

## MCM (Mod Configuration Menu 2.0, Nexus 2225, by KynesPeace)
Community settings menu (Zone Kit NewContent under `/ModConfigurationMenu/`, opened in game from its own key).
Read from the installed containers with `zen_names.py` (2026-09-30):
- `BPI_MCM_API`: `AddUniqueModID`, `RegisterModSetting`, `RegisterDefaultModSetting`, `GetModSetting`,
  `SetModSetting`, `TriggerButtonAction` (params ModID, SettingID, Category, Type, AuthorName, SettingHoverText,
  Bool/Float/Int/String/Vector/Rotator/Transform values, Keybind, ComboBoxOptions, ButtonText,
  FloatControllerStepValue, header textures).
- `BPI_MCM_SettingsProvider`: `RegisterMCMSettings`, `RegisterMCMDefaultSettings`, `ApplyMCMSettings`,
  `OnMCMButtonPressed`.
- `Enums/E_MCM_SettingType` (cooked display names, verified 2026-10-10): 0 Bool, 1 Int, 2 Float, 3 String,
  4 Transform, 5 Vector, 6 Rotator, 7 ComboBox, 8 Keybind, 9 Button. `GetModSetting`'s int output is `IntegerValue`.
  The provider events' parameter is named `BPI MCM API` (with spaces).
- Discovery: `MWS_MCM` spawns `BP_MCM_Manager` only in `WorldMap_WP`; ~5 s after a load (and on saves) it calls
  `GetAllActorsWithInterface(BPI_MCM_SettingsProvider)` and on each: `RegisterMCMSettings(manager)`,
  `RegisterMCMDefaultSettings`, `ApplyMCMSettings`. Every click in the menu calls `SetModSetting` and then
  `ApplyMCMSettings` on EVERY provider (no Apply button). So a provider is any spawned actor implementing the
  interface. `RegisterModSetting` only adds a (ModID, SettingID) not stored yet (the saved value wins);
  `GetModSetting` on an unknown setting returns defaults (bool = false): guard Apply with a "registered" flag, or
  another mod's click switches your default-on bool off. Values persist in the save game (`ST_MCM_Save.AllSettings`).
- Installed providers seen (2026-10-10): ZST's `BP_ZoneWatch` and PointOfNoReturn HUD MaskOverlay's
  `BP_TempMCM_MaskOverlay` (`.uplugin` dependency `{"Name": "ModConfigurationMenu", "Enabled": true, "Optional": true}`),
  Player Gestures and Sleeping Bag Mod `Config` actors (dependency not optional). All ship it inside the main plugin,
  so a NewContent Blueprint referencing another plugin's assets cooks and loads when the `.uplugin` lists that plugin.
- Kit setup: the kit has no MCM assets. The author's Notion guide links the modder package `MCMModder2_0.7z`
  (Google Drive): an uncooked `ModConfigurationMenu` stub plugin (interfaces + enum) and `MCM_ModExample1`. Copy both
  into `<kit>\Stalker2\Mods\` with the editor closed; never select or cook the stub (never bundle MCM). Copy the
  "(Message)" API nodes from the example (search often picks the wrong ones); feed `ComboBoxOptions` an array with
  one empty string.
- Dropdowns (ImmersiveLooting 2026-10-14, types verified in the saved provider Blueprint): Type 7 (`NewEnumerator7`), `ComboBoxOptions` = the labels,
  `ComboBoxSelectedOption` = the index (register: the current value; default: the default index); read back with
  `GetModSetting`'s `ComboBoxSelectedOption`. **Paste-text trap:** a pin default written right after `PinName` survives
  for string pins but an enum pin's (`Type`) is reset on paste: write `DefaultValue=` where the editor does (after the
  `PinType...` fields, before `AutogeneratedDefaultValue`), and never regex-match `DefaultValue=` inside
  `AutogeneratedDefaultValue=`. A setting once registered with the wrong type keeps it from the save: rename its id.
- **Retiring settings** (read with `zen_kismet.py` from the installed MCM, 2026-10-14): MCM stores every setting ever
  registered in the game save (`MWS_MCM` save data -> `BP_MCM_Manager.AllSettings`), `RegisterModSetting` only appends,
  and the API has no remove. The menu (`WBP_MCM_ModContainer`) lists ALL saved settings of a mod id, but only for mod
  ids added this session (`ActiveModIDs` via `AddUniqueModID`). So to drop dead settings, register under a new mod id
  (the old id's entries stay in the save, unlisted); the id is the menu title, so a trailing space keeps the look
  (ImmersiveLooting 1.3.1: "Immersive Looting " ). Saved values of the kept settings reset to their defaults once.

Design: settings as variables with defaults on the mod's runtime actor; a small provider actor (implements the
interface, spawned by the mod's subsystem) registers them and writes them into the runtime actor on Apply. With the
dependency `Optional`, test once with MCM disabled before release (untested; fallback = a separate `<Mod>MCM` plugin as
an optional download).

### Sleeping Bag Mod (Nexus 1642)
Its `Config` actor (`/Sleeping_Bag/Config`, instance `Config_C_<n>`) polls the bag-use RTPC
`/Sleeping_Bag/RTPC/SBM_RTPC_Use` (GameObject value on the player) on tick, resets it, then checks location (shelters
by default, or within 8 m of the campfires in its own data table) and opens its hours window via the custom event
`On Widget Init`. It closes the backpack with `PC.OnBackpackUseEnded`. Its location check reads a second RTPC,
`/Sleeping_Bag/RTPC/SBM_RTPC_Location` (player GameObject value; 0 = nowhere it allows sleep, 1/2/3 = allowed places,
1 = campfire). To start its sleep from a mod at a place it does not list: set Location = 1 and Use = 1 on the player
with `AkGameplayStatics.SetRTPCValue` and let its own tick run its use path (window, then sleep); put Location back
a few seconds later (Campfires v1.0.3). Calling `On Widget Init` by name with `K2_SetTimer` opened its window up to
Campfires v1.0.0 but silently did nothing from v1.0.1 on; the RTPC route works. Its Blueprint variables with spaces
in their names are not found by name from UE4SS (`Is Using Widget` etc.); look for its widget class
`SBM_WSleep_Widget_C` instead. Do not
`AddTickPrerequisiteActor` on its actor: four crashes in a UE4SS-hooked Blueprint call. Read its logic with
`tools/pak/zen_kismet.py`.
