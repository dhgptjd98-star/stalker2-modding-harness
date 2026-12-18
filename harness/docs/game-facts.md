# Verified game behaviour

Facts established in game (probe or tester) or from the kit, with the mod that found them. Add to this whenever a
mod learns something about the game itself. Line numbers refer to `<kit>\bp_api_dump2.txt` unless noted.

## Weapon attachments
- Vanilla `SortGroup` directions in the T (attach selector) menu: Up = scope, Left = silencer, Right = magazine,
  Down = underbarrel (`AttachPrototypes.cfg` templates). The T menu installs **one attach per direction**: two items
  sharing a `SortGroup` (e.g. a laser and a flashlight both `Left`) replace each other there, even when their
  `EAttachSlot`s differ. Dragging the item onto the weapon in the inventory installs both (native slots are separate)
  (Extended Weapon Customization, tester-verified).
- No way found to install a *chosen* attach item from a mod (2026-12, editor Python sweep of every reflected class):
  the inventory drag-onto-weapon path is native only (`InventoryNew`, `ItemSlotBaseWidget` expose nothing callable);
  `AttachSelectorView` exposes only `attach_selector_slot_select` / `attach_selector_slot_right` /
  `attach_selector_detach_all` (drive the open T menu's own cursor); `PC.install_requested_attach()` takes no item;
  no console command (`console-commands.md`) or quest node installs an attach. A custom attach menu can therefore
  only steer the vanilla T menu and inherits its one-per-direction rule.
- The native install path for a chosen item exists but is not reflected: retail exe strings
  `ERightClickMenu::AttachToWeapon` / `DetachAttach` / `DetachAllAttaches` (inventory right-click),
  `EActionType::InstallAttach`, `DetachAllAttachByDirection`, `UninstallAttach`. `ActionType.INSTALL_ATTACH` is visible
  to Blueprint only as an enum (`PC.is_action_active`, action notifies); nothing reflected starts it. Calling it
  needs native code (UE4SS C++ / ASI) located by reverse engineering (`reverse-engineering.md`).
- **One attach per `EAttachSlot`, and a permanent one is lost when evicted.** Installing into an occupied slot
  pushes the occupant out; a `bPermanent` occupant is destroyed, not returned. Templates set the slot: lasers
  `Lasersight` (`LaserTemplate`), lights `Flashlight`, grips `Handguard`, scopes and iron sights `Scope`, rails
  `PlankScope` (`RailTemplate`). Vanilla preinstalled hidden rails borrow a slot too (GP37 `G37_BottomRail` sits in
  `Flashlight`). So a mod's permanent rail in `Lasersight` vanished when a laser went on (Extended Weapon
  Customization, tester-verified 2026-12-12).
- **There are exactly eight slots, and a mod cannot add one**: the retail exe (game 2.0.x, 2026-12-13) reflects only
  `None`, `Scope`, `Barrel`, `Magazine`, `Handguard`, `Lasersight`, `Flashlight`, `PlankScope` (plus the `GetCount`
  sentinel), the same set vanilla `AttachPrototypes.cfg` uses. A new weapon gets the same eight, so
  furniture swaps (handguard, grip, stock) as attaches compete with removable attaches for the free ones.
- **Vanilla already swaps weapon furniture by upgrade (M860)**: the M860 base mesh has no pump; the pump is the
  preinstalled hidden permanent attach `M860LongGrip` (`Handguard`). The upgrade `GunM860_Upgrade_Attachment_Mag`
  installs `M860ShortGrip` (same slot, evicts the long one), `GunM860_MagLarge` and the body piece `MagFedM860`
  (`Flashlight` slot, `AdditionalRestoreSlots = Barrel`). So "base mesh without the part + part as a permanent attach
  + upgrade that swaps it" is a vanilla pattern, and the weapon item (condition, other upgrades) is kept.
  `HideOnAttachPrototypeIDInstalled` on an attach hides that attach while one of the listed attaches is installed
  (muzzle brakes under silencers, grips under launchers); it hides attaches only, never part of the weapon mesh
  (kit cfgs, 2026-12-13).
- **`EAttachSlot::None` cannot hold a permanent attach**: it stayed installed until any other attach was
  detached, then was gone for good, also after save/load (tester-verified 2026-12-12).
- **Extra rails that must survive every attach/detach**: put them in a slot no removable attach on that weapon uses
  (`PlankScope` on the GP37), as one permanent attach whose `CompatibleAttachments` entry draws the other rail
  pieces through `AdditionalMeshes`. Two permanent attaches in that slot (e.g. a top rail upgrade and a separate
  front rail upgrade) evict each other; make the top rail upgrade install a combined top + side + bottom attach
  instead, and preinstall the side/bottom one (tester-verified 2026-12-12).
- `PreinstalledAttachmentsItemPrototypeSIDs` apply only when the weapon item is created; weapons already in a save
  keep their old preinstalled attaches (spawn a new one to test).
- `PC.laser_sight_component` (`LaserSightComponent`) exposes nothing to Blueprint. The attach events
  `on_requested_attach_equip_completed_bp` / `_interrupted_bp` and `on_attach_install_default(attach_type)` are
  events of the player class: a mod Blueprint can only receive them by overriding the character; UE4SS Lua
  `RegisterHook` can catch them without one (2026-12-13).
- A weapon that already uses all four directions (AR416: scope, silencer, magazines, grip/GL) has no free direction
  for an extra kind of attach in the T menu.
- **An installed `WeaponFlashlight` attach gives no light**: `FlashlightPrototypes.cfg` `WeaponFlashlightTest` is
  unfinished; installing only shows a message. A working weapon light is a mod actor (Extended Weapon Customization,
  tester-verified 2026-12-10; same idea as Nexus 1907): a `ModWorldSubsystem` keeps one actor with a SpotLight; every
  0.2 s it scans `GetPlayerPawn` → `K2_GetComponentsByClass(StaticMeshComponent)` (the installed attach meshes are
  components there), matches a visible one by `GetDisplayName(StaticMesh)` prefix, `K2_AttachToComponent` at the
  mesh's `SpotlightSocket` (snap) and shows the light; hides it when none matches.
- **SpotLight intensity units**: `Unitless` 25 is about 0.04 cd, effectively dark; vanilla flashlight extra lights
  use 7-18 (`ExtraLightDistanceBasedParameters`). Use `Candelas` (40 cd reads as a strong weapon light). A light that
  starts inside the attach mesh with shadows on is swallowed by the mesh; keep the socket in front of the lens.
- Check attach-mesh sockets against the geometry before trusting them: side variants rotated from a top mesh can keep
  the top variant's socket (measured with `ProceduralMeshLibrary.get_section_from_static_mesh` front-face vertices).
- **Scope cutout and zoom (EWC LPVO, in game 2026-12-14)**: the lens view of a magnified scope needs both the mesh
  socket `OpticCutoutSocket` (dot-sight meshes have only `AimSocket`) and `Scope.AimingCutoutRadius` > 0 (vanilla
  120-200, threshold 0.3). Radius 0 hides the whole gun while aiming (only the reticle shows); no socket shows the gun
  but an opaque lens with no reticle. The screen-edge darkening of magnified scopes came from the
  `Scope.AimingEffects` post-process (`X4AimingBlurPPEffect`, X2/X3/X8 likewise); `[0] = ColimAimingDoFPPEffect` (the
  dot sight's) removes it. `ZoomCoefficients` steps with `IA_ChangeScopeZoom` only play the change sound, the view
  never changes; the aiming zoom is the player effect from `EffectPrototypeSIDs` (`AimingFOVX2..X8Effect`, -43/-51/
  -60/-70 %, dot sights have none), and `XApplyEffectOnPlayer` / `XRemoveEffectFromPlayer` of such an effect from a
  Blueprint changes it live while aiming (variable zoom).
- **Attachment selector (hold T), kit research 2026-12-14, not yet probed in game**: no Blueprint function installs
  a given item on a weapon (`PC.install_requested_attach()` takes no arguments and installs what the native selector
  requested; `PC.on_attach_install_default(AttachType)`). The widget is `W_AttachSelector`
  (`/Game/GameLite/FPS_Game/UIRemaster/View/AttachSelector/`, parent `AttachSelectorView`): native code fills and
  installs, the widget only lays out 16 `W_AttachSelectorSlot_It3` slots (`AttachSelectorSlot`) and sets
  `LeftSlots` / `RightSlots` / `UpSlots` / `DownSlots` in PreConstruct; entry i of a direction goes to widget i of
  that array, wherever it sits on screen. **The `AssetLibrary.cfg` key `AttachSelectorClass` is very likely not read**
  (absent from the exe's strings, unlike `InventoryWidgetClass`; the class path is hardcoded; static, 2026-12-16), so
  a restyle = override of that exact asset (checked-out copy + one TextBlock showed in game and selecting still
  worked, EWC 2026-12-16). The uncooked asset (and its slot and tip widgets) is in the kit's
  `FullEditor-WindowsModEditor.pak`. Keep the widgets `SlotGridPanel`, `AttachSelectorTip`, `DetachSlot` and the four
  arrays: native code binds them without null checks.
  Slots can be moved anywhere by their RenderTransform translation alone (grid cells unchanged; in game, EWC
  2026-12-17). `SlotGridPanel` is a UniformGridPanel: its cell size follows its widest child, so measure it in game
  with your own content (EWC: 120x120 with plain slots, 249 wide while a wide TextBlock sat in the grid). Centre
  `DetachSlot` is at row 3 col 4 with translation (-33,-50): a slot at (row, col) lands at offset x, y from the centre
  with translation ((4-col)*CW - 33 + x, (3-row)*CH - 50 + y). Slots in col 4 never depend on CW, so a wrong CW
  shows only in the other columns. A slot draws ~64 px wide, not 60. The game lists one entry per attachment SID
  (two of the same kind = one slot). The slot look lives in `W_AttachSelectorSlot_It3` (six background Images with
  vanilla textures, no runtime SetBrush) and the name box in `W_AttachSelectorTip` (3-piece background + text):
  both restyle by overriding them (EWC 2026-12-18, in game).
  The slot's own animations re-set its images on every state change: `ResetHighlighted` /
  `ResetUnhighlighted` key `AttachBackgroundHighlighted` RenderOpacity 1 and Visibility 4 / 2, `Select` /
  `SelectDetach` key `SelectionFrame` / `SelectionFrameDetach` Visibility. A runtime (Lua) SetRenderOpacity or
  SetVisibility on those images lasts only until the next hover; `RemoveFromParent()` on them sticks (the animation
  no longer finds them). UE4SS Lua on these widgets: `GetWidgetFromName` is not callable, `GetAllChildren()` has no
  `ForEach` (use `GetChildrenCount()`/`GetChildAt(i)`), sub-widgets read as properties (`slot.AttachButton`),
  `IsHovered()` works for polling hover, but a left press on a plain hit-testable Image (no button) reads
  `IsHovered()` false on that tick: take the hover from the tick before the press (EWC 2026-12-18, in game).
  A row of the attach selector can be cleared from a native DLL: record the view in the fill 0x6C78B94 (rcx), set
  CurrentChooseLine (+0x3D0) and call DetachByDirection 0x6C78398 (EWC 6b, in game).
  A direction array may hold more than 4 widgets (EWC: DownSlots of 12, in game 2026-12-17). Native (retail exe
  174,769,104 bytes) fills them with Distribute RVA 0x6C79794 (entries `TArray<{int item, int sid, u8 state}>*`,
  slots `TArray<Slot*>*`, called Up, Down, Left, Right); "one per direction" is DetachByDirection 0x6C78398(view),
  run from SelectAndEquipAttach 0x6C75DB2(slot) before the slot activates (SelectedSlot is still null then). A native
  DLL hooking these three split one direction into several groups (EWC, tester-confirmed).
  Keys (`IMC_AttachSelector`, Exclusive): T hold opens, 1-4 / arrows / right stick pick, F / RMB / pad A select,
  Esc closes. `IMC_Exploration` T Down → `IA_AttachSelector` (mappable name `AttachSelector`, so players can
  rebind it; also pad D-pad Up and an empty alt row); `IMC_Inventory` T → detach all.
  The four directions are the attach's `SortGroup` (vanilla Up scopes, Left silencers, Right magazines, Down
  underbarrel; no other value is a direction) and each direction is **one choice**: selecting an attach there removes
  the others of that direction even when their `Slot`s differ (EWC: laser picked → silencer and flashlight dropped,
  tester 2026-12-14). The inventory installs by `Slot` and does not do this.
  Reflected but not Blueprint-callable (reachable only from UE4SS Lua): `AttachSelectorSlot.SelectAndEquipAttach`,
  `AttachSelectorView.DetachAllAttachByDirection`. The install/detach code itself (`InstallAttach`, `DetachAttach`,
  `AttachItemFromScene` in the exe's strings) is not reflected, so UE4SS Lua cannot call or hook it; a native DLL
  can (static, unverified in game): the selector marks a requested install and uninstalls on the held weapon's item
  data, then on close commits through a player request that queues the install (with its animation). Retail exe
  174,769,104 bytes: set requested RVA 0x68E6B30, mark uninstall 0x68E5416, commit 0x6C78248.

## Weapon parts and variant weapons (kit cfgs + retail exe, 2026-12-13)
- **The first-person weapon is drawn from static mesh parts on the skeleton's bones**: `WeaponStaticMeshParts`
  (`MeshPath` + `SocketName`, optional `Materials` per slot) in the weapon's general setup. The weapon skeletal
  meshes carry one placeholder material (`SK_AK74`: `M_Dummy`). Most weapons have the whole body in one part
  (`SM_wpn_ak74_SM_offset` on `jnt_offset`); moving parts (bolt, bullet, magazine catch) are separate parts on their
  bones, which is why a foreign montage that keys those bones shows a cartridge through the body.
- **A separate weapon SID can swap body parts by cfg alone; vanilla does it.** Unique weapons are a
  `WeaponPrototypes` entry with `refkey` = the base weapon plus their own general setup (`GunArevPrecise_AR` →
  `GunArevPrecise_AR_GS` lists `SM_Wpn_Arev_Handguard_02` / `_Stock_02` instead of `_01`; Arev has handguard and
  stock as separate parts). Arrays in a variant setup use `{bskipref}` to replace, not merge. A
  `CompatibleAttachments` entry can give an attach a weapon-specific mesh (`MeshPrototypeSID`, AK74 Phantom
  magazine). Body parts have material sections (Kharod `_removable`, SKP `Body` / `PolymerBody`), so a variant could
  hide one with a material override (untested). `MeshPrototypes` can override skeletal mesh materials too.
- **Retail exe (2.0.x, static, 2026-12-19)**: the parts are built by RVA 0x3CA8F4 `(parent, ctx, TArray<Part>*, out,
  bool)`, Part 0x38 bytes (+0x00 mesh ref, +0x20 socket FName, +0x28 materials TArray). Its caller inside
  RebuildAttachMeshes (RVA 0x3C97C9, item UID in r8d; held and world copies) passes the weapon setup + 0xF0. A native
  hook can hand it another parts array per item (installed upgrades: item data+0xA0). Not tested in game yet.
- **Upgrades cannot change static parts or meshes.** Upgrade fields: `AttachPrototypeSIDs` (several attaches per
  upgrade), `RequiredUpgradePrototypeSIDs`, `BlockingUpgradePrototypeSIDs`, `InterchangeableUpgradePrototypeSIDs`
  (options of one category), `RequiredItemPrototypeSIDs`, `EffectPrototypeSIDs`. Items take `PreinstalledUpgrades`.
  A `CompatibleAttachments` entry takes `RequiredUpgradeIDs` (247 vanilla uses: SKP scopes need the rail upgrade)
  and `BlockingUpgradeIDs` (no vanilla use). No vanilla setup lists one attach twice, and a mod must not: one
  attach listed three times (top entry blocked by two upgrades, two side entries each requiring one) could not be
  attached at all with no upgrade installed (EWC 2026-12-15). A mod upgrade shows on the screen only once it is in
  the technician's `Upgrades` list (`NPCPrototypes`, bpatch the next free index; `multik_0` inherits `Konder`). The technician screen can
  remove an upgrade (`IA_UI_Upgrades_Remove`).
  **An upgrade installs every attach in its `AttachPrototypeSIDs`; the weapon entries' `RequiredUpgradeIDs` do not
  filter the install** (EWC 2026-12-15, Buket: the vanilla rail upgrade listing [top rail, top+front bundle] put the
  bundle on although its entry required a second upgrade not yet installed). So one upgrade cannot pick among
  bundles by what else is installed. A second upgrade whose attaches share that `PlankScope` slot (entries
  cross-blocked with `BlockingUpgradeIDs`) crashed the game on install with `EXCEPTION_STACK_OVERFLOW` (four frames
  repeating). One upgrade = a fixed set of attaches; for combinations, make one upgrade per combination.
- **A mod cannot read or copy an item's own state.** The retail exe's name table has no reflected property for item
  durability, installed upgrades or installed attaches, only UI ones (`DurabilityPercent`,
  `ItemContainerData.durability_percent`); item instances are not UObjects with such fields. UE4SS Lua therefore
  cannot read them; UE4SS C++ only after reverse engineering the native inventory. Quest nodes are SID-only
  (`cfg-reference.md` § item nodes). So replacing a weapon with another SID always resets condition, upgrades and
  attaches unless the mod rebuilds them from what it tracked itself.
  Not even *which* item is held is reachable from UE4SS Lua (probe, EWC 2026-12-15): on player weapon switches
  `Obj:SetWeapon(WeaponInHandItemUID)`, `ChangeMainHandWeapon`, `AfterMainHandEquipChange_BP` and
  `OnBeforeUseItem_BP` never fire (hooked, zero calls); the held-weapon mesh's owner is the character itself (no
  weapon actor); no reflected property of the player character holds an item UID. Only the SID is readable
  (`CppMediator.GetPlayerItemInHandsData`). Telling two guns of one SID apart needs UE4SS C++.
  What native code sees (plain C++ DLL reading the held item, EWC 2026-12-16; offsets are build-specific, see
  `reverse-engineering.md`): each item has a 32-bit UID (`0x3000xxxx`) that **survives save and reload**;
  installed upgrades and installed attaches are plain arrays of prototype **indices** on the item's data block,
  next to its durability float. An attach keeps no state of its own once installed: the attach item's UID is gone
  and the weapon stores only the index, with no per-item socket (the socket comes from the weapon setup entry).
  So a native layer can key per-item data on the UID and could copy condition, upgrades and attaches across a SID swap.
  **Attach meshes are rebuilt from the setup entry every time, and a native hook can choose their socket per item**
  (EWC 2026-12-16, MinHook DLL, held, switched, dropped and NPC guns, no crash). Every attach mesh goes through one
  builder `(parent mesh, out, out2, item UID, int32* attach index, bool)` that reads the entry's socket FName and
  calls a spawn function `(parent, mesh, kind, FName socket by value, ...)`, which ends in `AttachToComponent`.
  Equip and weapon switch rebuild all attaches; installing one attach builds only that one; detaching builds none;
  dropping rebuilds on the world copy with the same UID; NPC weapons use the same path. All calls run on the game
  thread. Replacing the socket argument in the spawn call (after checking `DoesSocketExist`, vtable +0x508) moves
  the mesh for that item only, including its dropped copy, with no flicker. Retail exe
  174,769,104 bytes: builder RVA 0x3CC353, spawn RVA 0x3CAEAC, setup parser 0xEC70C8, `FName(len, wchar*, find)`
  ctor 0x24AA9B6 (callable from the DLL).
- **The weapon icon can follow too (EWC 2026-12-16, in game).** Every UI view draws a weapon as its 2D icon plus one
  full-canvas overlay texture per installed attach (`WeaponSpecificIcon` of the setup entry, position baked in).
  Three readers `void(widget, ItemEntry*)` resolve it synchronously: inventory family RVA 0x931F8C (grid and
  tooltip), upgrade screen 0x6D29090, weapon wheel 0x6CA83F6. Swapping the entry's icon index (setup element +0xD4)
  for another entry's during the call and restoring it after shows a per-item icon (confirmed inventory and
  upgrade screen). SIDs, attach SIDs and icon paths are all indices into one string table (RVA 0xB1165F8).
- The `X*` console commands are names in the exe's name table (exec functions of the cheat manager), not visible to
  editor Python; Blueprint `ExecuteConsoleCommand` runs them in the shipping game (OXA's conversion does).
  **Not in the main menu**: it has a player controller and a pawn, but `XRemoveEffectFromPlayer` there crashed the
  game (null read, 3 of 3 starts, EWC 2026-12-14). Gate X-commands on something only a real player has (an item in
  hand), not on a valid pawn.
- Quest condition types (retail exe, 47): no weapon-durability or installed-upgrade condition exists
  (`ItemInInventory`, `ItemInContainer`, `EquipmentInHands`, `ArmorState`, `IsWeaponJammed` are the item ones).
  Event types include `OnUpgradeInstall`, `OnGetCompatibleAttachment`, `OnPlayerGetItem`, `OnPlayerLostItem`.

## Player (`PC`, `/Script/Stalker2.PC`; runtime class `BP_Stalker2Character_C`)
- No Blueprint getter gives the held weapon's item identity (2026-12-14, every reflected class searched for
  item / weapon ID, UID, index, instance): `ItemUID` appears only in `CppMediator.MakeItemUID(int)`,
  `Obj.SetWeapon(WeaponInHandItemUID)` and the event `Obj.OnBeforeUseItemBP(ItemUID)` (an override on the character
  BP). The gun meshes are components of the pawn itself, not a weapon actor. So a per-weapon mod setting can key on
  the gun model (its skeletal mesh asset), not on one weapon instance.
- Class members from line ~5141. Useful BP surface: `can_use_inventory`, `contextual_action` / `bInContextualAction`
  (BP-writable, but writing it changes nothing by itself), `is_interaction_in_progress`, `is_using_pda`,
  `is_inspecting_artifact`, `start_use_pda(initial_page_type)`, `start_use_backpack()`, `consume_planned_item`,
  `SetMoveVector` / `MovementInputVector` (the game's own move feed), `IsInStaticDialog`, `IsInCinematic` (on `Obj`),
  `ResetInteractionTarget` / `GetInteractionTarget` / `SetInteractionTarget`, `EnableInputAfterInteraction`,
  `DisableInteractions` / `EnableInteractions`, `ToggleFOVAndForegroundRender`, `ChangeMainHandWeapon`,
  `EquipLastHeldItem`, `HasItemInMainHand`, `IsLeftHandBusy`, `IsUsingBackpack`.
- The native move handler drops `IA_LocomotionForward` while `IsInStaticDialog()`, but not look (Dialogue).
- `IsInStaticDialog()` is also true in story cutscenes that run through the dialogue system; guard with
  `NOT (IsInCinematic OR controller.IsLookInputIgnored)` (Dialogue 2.0.3).
- `IsInStaticDialog` reads a non-reflected pointer at `[PC+0x650]` that is null during the sleep transition (a native
  hook calling it then crashes; Blueprint callers are fine).
- The dialogue ends by distance (`DialogDistance = 5.0` in CoreVariables) possibly while a key is held, so an input
  action's `Completed` can be lost; zero anything the mod fed after a short stale window (Dialogue 2.1.1).
- `CoreVariables.cfg` `MaxInteractionDistance = 200` applies to every interaction; NPC dialogue distance is
  `MinDialogInteractDistance` / `MaxDialogInteractDistance` on the object prototypes (base `[0]`: 75 / 130; ~75 named
  NPCs override it).

## Interactions and contextual actions (Campfires)
- A campfire sit is a `PlayerContextualAction` actor (`BP_PlayerContextualAction*` next to `BP_Stalker2Bonfire*`):
  sets the contextual-action flag, clamps camera yaw/pitch to the actor's limits, pushes `IMC_PlayerCA` at priority
  Exclusive (`InputMappingContextPrototypes.cfg:294-298`).
- The game treats the sit as an **interaction in progress** for its whole length; native PDA / backpack open paths
  refuse while it is (keys and even direct `StartUsePDA` / `StartUseBackpack` calls do nothing). Clearing the
  interaction target ends the sit itself. Hence "own seated mode": take over after the vanilla sit-in, then
  `ResetInteractionTarget`, clear the flag, `EnableInputAfterInteraction`, `ToggleFOVAndForegroundRender(true)`,
  `DisableInteractions` (hides the seat prompt), and play the pose ourselves.
- **Saving stays locked after a contextual action the game did not finish itself.** Ending the campfire sit by
  `ResetInteractionTarget` (and even calling `RestoreStatesAfterInteraction` / `EnableInputAfterInteraction` after)
  left "can't save now" until a reload; the lock is not in any reflected property of the pawn or controller. Let the
  sit's own exit run: `SetInteractionTarget(<seat component>)` resumes it, `InjectInputForAction(IA_PlayerCAExit)`
  at idle exits it (Campfires v1.0.1).
- The vanilla sit's `SaveStatesBeforeInteraction` is only undone by its own exit (weapon half-state otherwise).
  Calling `SaveStatesBeforeInteraction` / `RestoreStatesAfterInteraction` from a mod stores the weapon (hand type 0)
  but pinned the view pitch at its minimum and left WASD dead after standing: don't.
- Binding `IA_PlayerCAExit` (Started) in a mod actor is fine (Campfires since build 20). The crashes once blamed on it
  were post-process ABP swaps (`animation.md`). While `IMC_PlayerCA` is applied, W/A/S/D/Space/F/Esc all arrive as
  `IA_PlayerCAExit`, not as movement; if it stays applied after a sit (e.g. after re-entering the vanilla sit from a
  mod), the player can look but not walk: remove it via the local player subsystem's `RemoveMappingContext`.
- The sit montage `MG_fp_ca_gd_bonfire`: In 0-4 s, Idle 4-10 (loops), Out 10-14. The vanilla sit waits for the
  `InteractAction` notify at 3.9996 s: `Montage_JumpToSection("Idle")` skips it and leaves the sit state unset (stuck);
  `Montage_SetPosition(3.93)` skips the sit-down and still fires it.
- Guitar: `IA_GuitarContextualAction` is in `/Game/_Stalker_2/data/input/InputActions/Guitar/`; it only works inside
  the vanilla sit (setting `bInContextualAction` and injecting the action from a mod's own seated mode does nothing).
  `AnimInstancePlayer.GuitarData.bPlayingGuitar` tells when the guitar is out.
- `Obj.ChangeMainHandWeapon(None, ...)` did nothing after a takeover; `Obj.RemoveWeaponFromHands` hides the weapon
  (the hand type stays the weapon's, so idle weapon fidgets and re-equips still play).
- `CppMediator.lerp_player_to_location_and_rotation`, `CppMediator.start_quest_node(sid)` exist (seat placement,
  time-skip leads).

## Input
- Gamepad via GameInput.dll, not XInput. DualSense without Steam Input is not an XInput device.
- Quick slots have no BP-callable entry on `PC` (only `consume_planned_item`, which needs a natively planned item).

## Camera
- `CameraModifier_LookAt` centres the camera on the NPC in dialogue; `FindCameraModifierByClass` →
  `DisableModifier(true)` → `RemoveCameraModifier` per tick removes it.
- Actor yaw drags `ControlRotation`; `bOrientRotationToMovement` rotates the actor on strafe in dialogue. Camera
  decouple = camera `Set Absolute` (rotation) + `Set World Rotation(Get Control Rotation)`, restoring the saved relative
  rotation after.
- Camera-manager view pitch/yaw limits can be set per tick for a seated look clamp.
- `PC.GetControlRotation` (pawn) and `Controller.GetControlRotation` are overridden and return the camera's view,
  not `ControlRotation`; the controller actor's rotation never updates. A pose that drives `jnt_camera` from them is a
  feedback loop (shake, no look). The first-person camera is the `jnt_camera` bone (a root child); the game's look
  pitch is `AnimInstancePlayer.CameraData.ClampedControlPitch`, the explicit time of
  `fp_bh_stand_lookvertical_idle` (mesh-space additive, 1 s: 0 = +90 deg, 1 = -90 deg); it equals `ControlRotation`
  pitch exactly. Yaw from `GetControlRotation` is fine (the actor yaw follows it).

## Player actions, sprint, reload (Reloading research, 2026-09-30)
- The player's action system is native: `ActionType` (read with `unreal.ActionType` in editor Python; includes
  `RELOAD_WEAPON`, `UNLOAD_WEAPON`, `UNJAM_WEAPON`, `SPRINT`, `RUN`, `JOGGING`, `USE_CONSUMABLE_ITEM`, `USE_PDA`,
  `USE_BACKPACK`, ...), `PlayerTriggerState` (`RELOAD_TRIGGER`, `SPRINT_TRIGGER`, `SPRINT_STARTED_TRIGGER`, ...),
  driven by montage notifies `AnimNotify_PlayerAction` (END / INTERRUPT) and `AnimNotify_PlayerActionTrigger`.
  `PC.is_action_active(ActionType)` tests whether an action runs. `MagazineReloadState`: DEFAULT, EJECTED, INSERTED,
  NONE (`Obj.get_current_reload_state`).
- `Obj` (player base) BP surface: `can_enter_to_sprint`, `is_sprinting`, `is_should_sprint`, `reload`,
  `reload_weapon`, `interrupt_reload`, `finish_reload`, `is_reload_available`, `set_speed_multiplier` /
  `get_speed_multiplier`, `update_movement_speed`, `force_set_sp` / `get_sp` / `get_max_sp` (stamina);
  `PC.velocity_multimplier` (sic, Read-Write), `PC.on_sprint_released`.
- Vanilla (player reports, to confirm): sprinting cancels a reload (it restarts from the beginning); pressing reload
  while sprinting drops to a run and reloads. No cfg field governs it; `IA_Sprint` and `IA_Reload`
  (`InputActions/Delayable/`) carry **no triggers or modifiers** (checked 2026-09-30), so there is no asset-side
  blocker: the rule is native. There is no `ReloadIPU`; `SprintIPU` is native.
- Blocking an action by data: effect `EEffectType::BlockAnimationActionType` with `BlockAnimationTypes`
  `EActionType::Sprint` (vanilla `BlockSprintEffect`, permanent, used for heavy exoskeletons; `ConcussionBlockSprint`
  is timed, `Duration = 3`). Stamina gates sprint through `StaminaDisableThresholds` (16.1) and overweight state tags.
- Reload speed by data: effect `EEffectType::ReloadingTime`, `ValueMin/Max` in %, **negative = faster**
  (`ReloadingTimeDecBy25` -25%; sleepiness applies +15% / +18.75% to the player; OXA puts them on magazines). Per
  weapon: `WeaponReloadTimePerAttachment` multipliers (lower = faster) in `WeaponGeneralSetupPrototypes.cfg`, likely
  shared with NPC weapons.
- Applying an effect from Blueprint: no direct function. Candidates: `ApplyEffectComponent.apply_effects(target)` /
  `remove_effects` (its effect list is not visible to Python; check the Details panel), or
  `CppMediator.start_quest_node(sid)` on a mod quest node `EQuestNodeType::SetCharacterEffect` (empty target = player,
  as in `QuestNodePrototypes/Benchmark_combat.cfg:273`; no "remove effect" node exists, use timed effects). Neither is
  tested yet.
- ~540 first-person reload montages (`MG_*reload*`) sit behind per-weapon `AnimCollection_fp_*` data assets
  (`PlayerFirearmAnimCollection`) and the layer graph `AnimBP_PlayerWeaponLayer` / `AnimLI_PlayerWeapon*`.

## Items and UI
- Artifact inspection has no input action of its own; it launches from the backpack UI.
- The dialogue skip hint `W_SkipHintView` has native show logic (`SkipHintView` base); the BP is layout + fade only.
- Trading opens inside the dialogue (`IsInStaticDialog` stays true) and takes UI-only input.
- No BP-exposed API opens the PDA / inventory views directly (nothing on UIManagerEx / ViewBase / CppMediator).
- The mouse cursor is a **software cursor widget** (`/Game/.../UIRemaster/CommonWidgets/W_SoftwareCursor`, set
  natively; `DefaultEngine.ini` `SoftwareCursors=()`). After a game menu such as the inventory closes, no widget is
  registered for `Default`, so a mod widget that sets `bShowMouseCursor` shows nothing and the log repeats
  `UGameViewportClient::MapCursor: Could not find cursor to map to 1` (1 = Default) every frame. Register it
  yourself when you open: `CreateWidget(W_SoftwareCursor_C)` → `PlayerController.SetMouseCursorWidget(Default, it)`
  (in-game result pending: Extended Weapon Customization 2026-12-14).

## PDA (ImmersivePDA research 2026-10-16; kit data + headless reads, not yet probed in game)
- Open: `IA_OpenPDA` (P, pad Special Left; Tap + 1 s Hold triggers) and `IA_WorldMap` / `IA_Journal` / `IA_Note` in
  `IMC_Exploration` -> native `PDAOpenIPU` -> USE_PDA (`ActionType` 24). `PC.StartUsePDA(PDAPageType)` is BP-callable
  (MAP 0, JOURNAL 1, NOTES 2, UPGRADES 3, STATISTIC 4, BESTIARY 5, TUTORIAL 6). `OnPDAUseStarted/EndedBP` exist on
  `PC` but only a pawn override can implement them; mods poll `IsUsingPDA`. Every page pushes its own **Exclusive**
  context (`IMC_PDA_Map` ... `InputMappingContextPrototypes.cfg:59-228`), none with look or walk rows; close =
  `IA_UI_PDA_Close` (Esc / M / P / pad B).
- **The upgrade screen is the PDA `UPGRADES` page, and it does not open in the field.** `PC.StartUsePDA(3)` with no
  technician (UE4SS test, EWC 2026-12-14): `IsUsingPDA` true, a loading screen, no page, closed again after ~6 s.
  `StartUsePDA(0)` (map) and `(1)` (journal) open normally through the same call. A field-upgrade mod needs another
  route (the technician dialog sets up what that page needs).
- **Field upgrades by radio work (verified in game, EWC 2026-12-15).** A mod quest node of type `SetDialog` on a
  vanilla technician's upgrade chain (e.g. `RookieVillage_Hub_multik_0_UpgradeTopic`, whose phrases carry
  `EDialogAction::OpenUpgradeMenu`), `DialogMembers [0] = <technician's GUID from the hub's SetDialog node>`,
  `TalkThroughRadio [0] = true`, `StartForcedDialog = true`, `OverrideDialogTopic = Forced`, `Repeatable = true`,
  no launchers, started with `XStartQuestNodeBySID` far from the technician: the radio dialog opens, then the full
  upgrade screen with that technician's stock. Needs no new text (vanilla phrases). A BP key can run the same
  command through `ExecuteConsoleCommand`. The technician must exist in the world (story state).
  **Use your own one-phrase chain, not the vanilla one**: vanilla upgrade phrases end with `Terminate = false` and
  return to the hub topic list on close; over the radio there is none, so a raw-SID line showed and controls stayed
  locked (Esc did nothing). A mod `DialogChainPrototype` (`DialogMembers [0] DialogMemberName = <technician>`,
  `IsPCDialogMember = false`) whose single phrase copies the vanilla upgrade phrase (same `TextToolPhraseSID`, both
  `DialogActions` and `DialogAnswerActions` = `OpenUpgradeMenu`) with `NextDialogOptions [0] { NextDialogSID = ,
  Terminate = true }` opens the screen and ends the dialog cleanly when it closes (verified 2026-12-15).
- Animation: `AnimCollection_fp_pda` -> player `MG_fp_pda` (MainActionSlot, 2.3 s: In 0-1.0, Idle loop 1.0-1.133, Out
  -1.967, OutFast -2.3) + device `MG_pda_fp` on `SK_pda` (`AnimBP_PDA`), posture `AnimBP_Player_TwoHandedItem` (as the
  backpack). `AnimNotify_UseHandItem` at 0.833 s opens the UI. No FOV / camera modifier: the device is simply held
  13 cm before the eye (fills the view), `jnt_camera` pitches to -20 deg. The device anims are in character space
  (`jnt_item` stays at the root). Unused-looking `MG_fp_pda_EMP_a` / `MG_pda_fp_EMP_a` (3 s, no UseHandItem) hold it
  ~34 cm ahead with the world around it.
- UI: `W_PDABookView` (native `PDAView`), a fullscreen UMG view with cursor (like `W_Inventory`); the map is
  `BP_WorldMapScene`'s ortho SceneCapture -> `RT_WorldMap` (2048x1024) via `M_WorldMapUIMaterial`. The device's own
  screen material `MI_PDA_Screen` is plain emissive (no texture input).
- Slop yCam suspends itself entirely while `IsUsingPDA` (`compatibility.md`).

## Pickup and looting (Looting research, 2026-10-09; kit only, not yet probed)
- Every loose item in the world is one of two generic actors, `BP_StaticItemContainer_C` /
  `BP_SkeletalItemContainer_C` (`/Game/GameLite/Blueprints/Interactable/ItemContainers/`, `CoreVariables.cfg`
  `StaticItemContainer` / `SkeletalItemContainer`), parent `InteractableItemContainer` (line 3751); visual in its
  `MeshComponent`, interaction in a native `ItemContainerInteractionComponent` plus `ItemContainerHold`. Item cfg
  `MeshPrototypeSID` → `MeshPrototypes.cfg` `MeshPath` is the world mesh; the item's own `MeshPath` is the
  first-person hand mesh.
- Pickup of a loose item is instant (no anim collection on the container BPs). Already animated in vanilla:
  artifacts (`BP_Artifact` → `AnimCollection_PickupArtifact` → `MG_FP_Player_AR/Det_ArtifactPickup_01`,
  MainActionSlot, forces `AnimBP_Player_TwoHandedItem`), mutant parts (`MutantLootAnimCollection(WithoutWidget)`,
  `UseMutantLootWithoutWidget = true` → `MG_fp_bh_creaturestash_looting_common`), body carry
  (`MG_fp_dead_body_pickup`). Corpse search and stashes only open the loot window.
- `IA_Interact` (`InputActions/Delayable/`) is mapped in `IMC_Interactivity` (F / gamepad face-left, priority High,
  `InputMappingContextPrototypes.cfg:229-235`), not `IMC_Exploration`; tap vs hold is native (`HoldTime`,
  `HoldPreventFromDefaultInteractionPercent`).
- `PC.get_interaction_target()` (5193) → `InteractionComponent` under the crosshair; `get_interacted_actor` /
  `get_interacted_component` (5191-5192). `InteractionComponent` (3823) has delegates `on_interacted_event`,
  `on_end_interacted_event`, `on_notify_interact_event`, `on_montage_ended`; `HoldComponent` (3553)
  `on_hold_started/finished/interrupted_event` (BlueprintAssignable or not: unchecked).
- No BP-visible "item added to inventory" event (`ItemManager` has no members; quest `OnPlayerGetItem` needs a fixed
  item SID; the pawn's `on_next_item_to_take_set_bp` needs a pawn override). The pickup sound
  (`PlayerItemsSounds.sfx_pick_up` → `SFX_Item_Pickup`) is posted natively.
- The loot window is the backpack view: corpse search, world stashes, the player's own stash and the I key all open
  `W_Inventory` (parent native `InventoryNew`; `CoreVariables.cfg` `InventoryWidgetClass`) with input context
  `IMC_Inventory` (Exclusive); traders use `W_Trade` / `IMC_Trade`. The widget BP has no logic (open, take, take all,
  drag/drop are native). A mod can see "window open" with `EnhancedInputLocalPlayerSubsystem.HasMappingContext`
  and read the weight texts (`...InventoryWidget / LootGridWidget → WeightBar → CurrentWeightText`, `W_Text_C`,
  `TextWidget.GetText`) by finding them by path name. World stashes (`BP_Stash*`) are subclasses of the item
  container actors; the own stash is a native `PlayerStash` (Looting research 2026-10-09, kit only).
- Which inventory an item used in the loot window came from has no BP-visible signal: the native hook is the pawn
  event `Obj.OnBeforeUseItem_BP(ItemUID)` (D2:4992; a pawn override), `ItemUID` has no BP queries, the right-click menu
  (`RightClickMenuWidget`, enum `ERightClickMenu`: Use, Take, TakeAll, Put, Drop, Equip, ... in the retail exe) is
  native. `IMC_Inventory` maps LMB double-click to both `IA_UI_Inventory_UseItem` and `IA_UI_Inventory_LootTakeItem`
  (native picks by grid); the right-click menu has its own Exclusive context `IMC_RightClickContextualMenu`. Usable
  evidence: the two weight texts (Immersive Looting 2026-11-07, unconfirmed in game).

## Quest doors and signals (ImmersiveBattleFixes 2026-11-06, SIRCAA, in game)
- Quest doors (`BP_DoorView`, double glass doors) are World Partition actors in `WorldMap_WP`, not in the quest logic
  levels. Their receivers (Lock / Unlock / Open / ForceOpen `SignalReceiverComponent`s) are found in the kit's
  `WorldMap-WindowsModEditor.pak` by pairing each GUID with its `BndEvt__BP_DoorView_<Receiver>` delegate; quest
  `SendSignal` node names often lie about the component (`..._ForceCloseReceiver` was a Lock).
- A door signal sent while the player was 40-80 m away did not take effect (E06_MQ02's unlock / open of
  `nii_Door_05` / `_06`; vanilla relies on it); the same signals sent from `Trigger` nodes when the player walks into
  the area next to the door worked. Re-send door signals from a nearby trigger (`TrackBeforeActive = true`) when a
  mod depends on them. (Assumed cause: the door actor is not loaded when the signal arrives.)
- A forced `SetDialog` gated by a `DistanceToPoint` pin (E06_MQ02 Dalin, 4 m) never started for the tester, with or
  without this mod; launching the same SetDialog from an extra launcher group 3 s after the previous dialog ends
  started it (forced dialogs start at any distance).

## Rendering: reflections and ray tracing (research 2026-11-06, game 2.1.0, retail exe + kit exe + UE 5.5 source)
- **No hardware ray tracing is possible from paks, ini or shaders.** Retail and the Zone Kit editor were both built with
  `RHI_RAYTRACING=0` (a UBT compile-time define): the `TEXT()` literals inside `#if RHI_RAYTRACING` in UE 5.5's
  renderer, D3D12 RHI and Lumen HWRT files are absent from both exes (e.g. `FLumenReflectionHardwareRayTracingCS/RGS`,
  any `/Engine/Private/RayTracing/` path, `FTrivialMaterialCHS`), the IID of `ID3D12StateObjectProperties` is absent,
  and the retail global shader map (7,688 shaders) and all 21 material shader archives hold 0 ray tracing shaders.
  Cooked with `r.RayTracing=False` (retail `Stalker2/Config/DefaultEngine.ini:149`; `r.Lumen.HardwareRayTracing=True`
  at :150 is a dead leftover). The `r.Lumen.HardwareRayTracing*` cvars and `BuildRaytracingAccelerationStructure`
  (a D3D12 method-name table) are present but inert. Only native code (injected DLL building its own DXR / inline
  RayQuery pass) could add ray tracing: a months-long project.
- Lumen is software only: screen traces, then mesh SDFs (only up to `r.Lumen.TraceMeshSDFs.TraceDistance` from the
  surface, shared with GI), then the global SDF + surface cache. Vanilla `ReflectionQuality@3` sets
  `r.Lumen.Reflections.TraceMeshSDFs=0`.
- Water is Single Layer Water. Its Lumen reflection pass (UE 5.5 `LumenReflections.cpp`) never traces mesh SDFs (opaque
  pass only), is never temporally denoised and always runs at full resolution: off-screen water reflections come from
  the global SDF (`r.LumenScene.GlobalSDF.Resolution`) + surface cache. `r.Water.SingleLayer.Reflection` 3 forces SSR.
- `r.Nanite.DisableFallbackMeshes` is a GSC cvar ("saves extra VRAM used by nanite fallback"); retail sets it True.
- A user `%LOCALAPPDATA%\Stalker2\Saved\Config\Windows\Engine.ini` is not present by default; graphics mods (Ultra+)
  set cvars at runtime from UE4SS Lua, which outranks ini values for the cvars they touch.
- `r.ReflectionMethod` is overruled by the GSC cvar `r.ReflectionMethod.Override` (scalability sets it to 1 = Lumen
  on every `ReflectionQuality` level): to switch reflection method set the `.Override` cvar (2 = SSR; tester saw the
  change, 2026-11-06). Same pattern exists for `r.DynamicGlobalIlluminationMethod.Override`.
- Planar reflections do not show (tested 2026-11-06): the code and global shaders are in retail
  (`FPlanarReflectionPS`, `TPrefilterPlanarReflectionPS`), `r.AllowGlobalClipPlane=False` (only a warning in UE 5.5),
  and a `/Script/Engine.PlanarReflection` spawned from UE4SS Lua (`World:SpawnActor`, at the player's feet, fade
  400-800 cm, 50/100 %) gets its `PlanarReflectionComponent`, but the tester saw no mirror image with Lumen or SSR
  reflections. Characters occluding the background in reflections (screen traces have no data behind them; the
  fallback is the SDF / surface cache, which has no skinned meshes) therefore has no fix short of ray tracing.
- NPC hair is Groom (HairStrands): each hairstyle = a strands groom `..._STR` plus a cards groom `..._CAR` in
  `AdditionalGrooms` (`GroomGeneratorPrototypes.cfg:95-114`; faces via `AttachMeshPrototypes.cfg` `GroomPrototypeSID`),
  quality copies picked by `mg.HairQuality`. Strands LODs are visible only at close-up screen sizes (head hair STR
  LOD2 invisible below 0.35; CAR LOD0 invisible), so strands appear only in dialogue / cutscene close-ups; stock 5.5
  groom LOD has no hysteresis. Dialogue: FOV 90 -> 70 (`CoreVariables.cfg:332-333`), DOF f/32 (:334-336), GSC cvar
  `ai.AgentLODBiasForCinematicsAndDialogs` (default -1) changes NPC mesh LOD. GSC cvar `r.HairStrands.ForceLOD`
  ("Force the hair LOD to this value", default -1). GSC loads groom data asynchronously at every LOD
  (`DefaultEngine.ini:257-259`: `r.HairStrands.Strands/Cards.BulkData.AsyncLoading=10`, stock -1 = synchronous;
  `ReleaseAfterUse=1`): until a groom LOD's curves have streamed in, stock 5.5 `FHairCommonResource::Allocate` returns
  `Loading` and that LOD is not drawn, and a finer LOD (more curves) loads again. Strands resources themselves always
  allocate async (hard-coded, `GroomManager.cpp:2729-2741`; the cvar covers guides / cards only), and a groom whose
  data is not ready after a face mesh LOD change is not drawn that frame (:2779-2785): first strands use per hairstyle
  and per mesh LOD blinks for a frame or two. `ForceLOD 1` +
  `AgentLODBiasForCinematicsAndDialogs 0` did not stop the dialogue-start hair flicker; it stopped only after the same
  conversation was entered a few times (2026-11-10). Research: ImmersiveFixes
  `zonekit/research/2026-11-06-npc-hair-flicker.md`.
- **Variable-zoom scopes exist natively but are unused**: every attach has `Scope.ZoomCoefficients` (array) +
  `BaseZoomCoefficientIndex` + `ChangeZoomScopeSound`; all vanilla scopes list one entry (1.0). The exe has
  `IA_ChangeScopeZoom` (`/Game/_Stalker_2/data/input/InputActions/`), `UChangeScopeZoomIPU`, `NewZoomIndex`, but no
  vanilla IMC maps `IA_ChangeScopeZoom` (only binocular / PDA-map zoom keys are bound). A mod's own IMC can map it;
  untested whether the native unit then steps the index (kit survey 2026-12-10).
- **Scope magnification is a camera-FOV effect, not a lens render**: each scope attach carries a permanent
  `EEffectType::AimingFOV` effect (`AimingFOVX2Effect` -43 %, X3 -51 %, X4 -60 %, X8 -70 %, `EffectPrototypes.cfg`)
  applied while aiming; the weapon keeps its own aiming FOV curve, so the lens and reticle do not grow. The exe
  names a native input-config property `IA_ChangeScopeZoom` and the handler `UChangeScopeZoomIPU`;
  `IA_ChangeScopeZoom` is Axis1D without triggers (2026-12-13).
