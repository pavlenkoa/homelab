# Smart Home Lighting System

## Architecture Overview

All lights are Philips Hue bulbs connected via Zigbee2MQTT (z2m.pavlenko.io).
Home Assistant (ha.pavlenko.io) handles automations. MQTT is the communication layer.

**Key design decisions:**
- All "turn on" actions use **Zigbee scenes stored on bulb firmware** (`scene_recall`) instead of `light.turn_on` with color parameters. This prevents the color flash problem (see Known Issues).
- Smart knobs are **removed from z2m groups** and operate in command mode. All knob actions (toggle, brightness, color) are intercepted by HA automations and published to group MQTT topics. This prevents the knob's stuck `state: ON` from poisoning group state and eliminates the race condition between direct Zigbee commands and HA scene recalls.

## Devices

### Lights (Philips Hue bulbs)

| Z2M Name | HA Entity | Room | Group |
|----------|-----------|------|-------|
| Living Room Lamp | light.living_room_lamp | Living room | Living Room Lights |
| Kitchen Table Light | light.kitchen_table_light | Living room (kitchen area) | Living Room Lights |
| Living Room Monitor Light | light.living_room_monitor_light | Living room | — (standalone, PC-gated + Cube) |
| Bedroom Light 1 | light.bedroom_light_1 | Bedroom | Bedroom Lights |
| Bedroom Light 2 | light.bedroom_light_2 | Bedroom | Bedroom Lights |
| Bathroom Light 1 | light.bathroom_light_1 | Bathroom | Bathroom Lights |
| Bathroom Light 2 | light.bathroom_light_2 | Bathroom | Bathroom Lights |
| Hallway Light 1 | light.hallway_light_1 | Hallway | Hallway Lights |
| Hallway Light 2 | light.hallway_light_2 | Hallway | Hallway Lights |
| Hallway Light 3 | light.hallway_light_3 | Hallway | Hallway Lights |

### Matter lights

| Name | HA Entity | Room |
|------|-----------|------|
| IKEA VARMBLIXT lamp | light.varmblixt_table_wall_lamp | Living room |

It runs on Thread, so it is not in any Z2M group. The `living_room_ikea_lamp_follow` automation repeats every command sent to Living Room Lights or All Lights on it. When a scene's values change, update that automation too. A plain "turn on" (phone, HA, Apple Home) makes the Hue bulbs come up in their own last state, so the follower waits (up to 3 s) until the Living Room Lamp reports on, then copies the Living Room Lamp's actual color and brightness onto the IKEA lamp instead of guessing.

### Z2M Groups

| Group Name | ID | Members | MQTT Topic |
|------------|-----|---------|------------|
| All Lights | 1 | Living Room Lamp, Kitchen Table Light, Bedroom Light 1, Bedroom Light 2 | zigbee2mqtt/All Lights/set |
| Bedroom Lights | 2 | Bedroom Light 1, Bedroom Light 2 | zigbee2mqtt/Bedroom Lights/set |
| Bathroom Lights | 3 | Bathroom Light 1, Bathroom Light 2 | zigbee2mqtt/Bathroom Lights/set |
| Living Room Lights | 4 | Living Room Lamp, Kitchen Table Light | zigbee2mqtt/Living Room Lights/set |
| Hallway Lights | 5 | Hallway Light 1, Hallway Light 2, Hallway Light 3 | zigbee2mqtt/Hallway Lights/set |

**Note:** All Lights excludes bathroom and hallway (both are fully sensor-controlled). Knobs are NOT members of any group — they are controlled through HA automations only.

**Important:** Use group topics for simultaneous control. Publishing to individual bulbs sequentially causes visible one-by-one turn-on.

### Presence Sensors (Aqara FP300)

| Name | HA Entity | Room | Placement |
|------|-----------|------|-----------|
| Bathroom Sensor | binary_sensor.bathroom_sensor_presence | Bathroom | Battery powered, mmWave + PIR |
| Bedroom Sensor | binary_sensor.bedroom_sensor_presence | Bedroom | Ceiling-mounted, center of room above the bed. Battery powered, mmWave + PIR |
| Hallway Sensor | binary_sensor.hallway_sensor_presence | Hallway | Battery powered, mmWave + PIR |

**Sensor settings:**
As read from the devices on 2026-10-24 (all: presence_detection_options=both, pir_detection_interval=30s, detection_range=full 6 m, ai_adaptive=off):
- Bathroom Sensor: motion_sensitivity=medium, absence_delay=10s (re-paired 2026-10-24, firmware date code 20260515; was 45s before the re-pair and not yet reapplied)
- Bedroom Sensor: motion_sensitivity=high, absence_delay=45s, led_disabled_night=on, spatial_learning triggered 2026-04-01
- Hallway Sensor: motion_sensitivity=medium, absence_delay=45s
- Bedroom and Hallway sensors are on firmware 0.0.0_5841 (date code 20260105); do not OTA them to 6542, see "Sensor parent router matters" below.

### Smart Knobs (Tuya ERS-10TZBVK-AA)

| Name | MQTT Topic | Room | Operation Mode |
|------|------------|------|----------------|
| Bedroom Knob | zigbee2mqtt/Bedroom Knob | Bedroom | command |
| Living Room Knob | zigbee2mqtt/Living Room Knob | Living room | command |

**Knob architecture:** Knobs are in **command mode** but **removed from z2m groups**. In command mode, z2m still reports all actions (toggle, brightness_step_up/down, hue_move) to MQTT. HA automations (`living_room_knob`, `bedroom_knob`) intercept these actions and publish commands to the appropriate group MQTT topic.

This design:
- **Eliminates the color flash** on toggle (scene_recall is the only command, no race with direct Zigbee toggle)
- **Fixes group state tracking** (knob's permanent `state: ON` no longer poisons the group entity)
- **Allows time-aware scene selection** (HA picks the correct scene for the time of day)
- **Trade-off:** Brightness rotation goes through HA→MQTT→z2m instead of direct Zigbee, adding some latency. The step size is scaled down (raw * 3/13) and uses absolute brightness with 0.3s transition. Brightness is tracked via `input_number` helpers to avoid spring-back from stale z2m state.

## Zigbee Scenes

Scenes are stored on each bulb's firmware, indexed by `(group_id, scene_id)`. The scene_recall command turns the light on AND sets color/brightness/transition atomically — no flash.

| Scene ID | Name | Color | Brightness | Transition | Use Case |
|----------|------|-------|------------|------------|----------|
| 1 | reading_presence | 2890K (color_temp: 345) | 254 | 1.5s | Presence sensor on |
| 2 | red_presence | xy 0.69/0.31 | 254 | 1.5s | Presence sensor on |
| 3 | reading_transition | 2890K (color_temp: 345) | 254 | 30s | Time-based transition (sunset, 06:00/10:00) |
| 4 | red_transition | xy 0.69/0.31 | 254 | 30s | Time-based transition (23:00) |
| 5 | reading_toggle | 2890K (color_temp: 345) | 1 | 0s | Knob/button toggle on — daytime (sun elevation ≥ 3°) |
| 6 | red_toggle | xy 0.69/0.31 | 1 | 0s | Knob/button toggle on (night) |
| 7 | red_dim_presence | xy 0.69/0.31 | 102 | 1.5s | Dim red (40%) for presence in late-night windows (hallway 00-07, bathroom 02-07) |
| 8 | red_dim_transition | xy 0.69/0.31 | 102 | 30s | Time-based transition to dim red (hallway 00:00, bathroom 02:00) |
| 9 | evening_reading_presence | 2700K (color_temp: 370) | 254 (hallway 152) | 1.5s | Evening reading — used when sun elevation < 3° in the reading window |
| 10 | evening_reading_transition | 2700K (color_temp: 370) | 254 (hallway 152) | 30s | Evening reading at sunset and time-boundary transitions when sun elevation < 3° |
| 11 | evening_reading_toggle | 2700K (color_temp: 370) | 1 | 0s | Knob/button toggle on — evening (sun elevation < 3°) |

- Scenes 1–4 exist on all four room groups (Bedroom Lights group 2, Bathroom Lights group 3, Living Room Lights group 4, Hallway Lights group 5).
- Scenes 5–6 exist on Living Room Lights and Bedroom Lights only (bathroom and hallway have no knob).
- Scenes 7–8 exist on Bathroom Lights and Hallway Lights only (late-night dim, no equivalent in bedroom/living since they already have their own late-night handling).
- Scenes 9–10 exist on all four room groups. Scene 11 exists on Living Room Lights and Bedroom Lights only (toggle scenes — bathroom and hallway have no knob).
- **Hallway Lights override:** scenes 1/3/9/10 stored on hallway bulbs use brightness 152 (~60%) instead of 254. Three stacked bulbs deliver enough light at 60% for a transit space. Color/transition match the table.
- **Daytime vs evening split:** automations select between scenes 1/3/5 (day, 2898K) and 9/10/11 (evening, 2700K) based on sun elevation — threshold `sun.sun` elevation ≥ 3°. Templates in the automation payload pick the scene id at fire time. Arrival and sunset are already evening-only, so they use the fixed evening scene. Red scenes (2/4/6/7/8) are unaffected.
- No group-0 (individual-bulb) scenes exist.
- Hue bulbs support ~16 scene slots per group.

### Storage rule (important)

Which scene gets recalled depends on the MQTT topic the command was published to:

- **Group topic** (`zigbee2mqtt/Bedroom Lights/set`) → uses scenes in that group's table (group 2 for Bedroom, etc).
- **Individual bulb topic** (`zigbee2mqtt/Bedroom Light 1/set`) → uses scenes in **group 0** on that bulb.

All current automations publish to group topics only. Publishing scene_add/scene_recall to an individual bulb topic will create/read group-0 scenes, which nothing else touches — avoid doing this by mistake (it silently drifts the state).

**Adding a scene via MQTT** (publish to the group topic):
```json
{"scene_add": {"ID": 1, "name": "reading_presence", "color_temp": 345, "brightness": 254, "transition": 1.5, "state": "ON"}}
{"scene_add": {"ID": 2, "name": "red_presence", "color": {"x": 0.69, "y": 0.31}, "brightness": 254, "transition": 1.5, "state": "ON"}}
```

`scene_add` with an existing ID overwrites.

**Recalling:** `{"scene_recall": 1}` — transition is baked into the scene; scene_recall does not accept a transition parameter.

**Removing:** `{"scene_remove": 5}` — removes from the scope implied by the topic (group topic → that group's table, individual topic → group 0).

## Vibe (cube side picks the color for all lights)

The side of the `Cube` facing up sets `input_select.vibe`:

| Cube side | Vibe | Lights |
|-----------|------|--------|
| 1 | auto | The normal schedule (white by day, warmer after sunset, red from 23:00) |
| 2 | daylight | Warm white (about 2500K) at any hour |
| 3 | red | All red |
| 4 | purple | All purple |
| 5 | twilight | Living room: violet and orchid mix; other rooms: warm rose |
| 6 | sunset | Living room: amber, orange, pink and magenta mix; other rooms: warm amber |

- **Apple Home:** six switches (`switch.vibe_auto`, `_daylight`, `_red`, `_purple`, `_twilight`, `_sunset`) mirror the vibe and are exposed through the HomeKit bridge, named Auto Lights, Warm White, Night Red, Purple, Twilight and Sunset. Turning one on selects it and the others show off; turning the active one off goes back to Auto; turning Auto off does nothing. They are template switches in `configuration.yaml` that read and set `input_select.vibe`, so the cube and the phone always agree. Add new vibes in both places.
- A vibe stays until the cube goes back to side 1. It survives HA restarts.
- Flipping recolors only lights that are already on; brightness is kept.
- Presence, knobs, arrival and time schedules recall the vibe scenes instead of their normal ones. Brightness rules (late-night dim, bedroom blackout) are unchanged. A knob long press still overrides the color until the next recall.

**Scenes:** on each flip to sides 2-6, `vibe_apply` rewrites three scenes on every bulb (`scene_add` on the bulb topic with `group_id`, so each bulb keeps its own color under the same id): 20 = full (hallway 152), 21 = dim 102, 22 = knob toggle, brightness 1 (living room and bedroom only).

**Outside Z2M groups:** `vibe_monitor_light` colors the Monitor Light, `living_room_ikea_lamp_follow` and `vibe_apply` color the IKEA lamp. Colors are defined in `vibe_apply`, `vibe_monitor_light` and the IKEA follower; change all three together.

## HA Helpers

| Helper | Type | Range | Purpose |
|--------|------|-------|---------|
| `input_number.living_room_brightness` | input_number | 0–255 | Tracks living room brightness for knob rotation (avoids stale z2m state) |
| `input_number.bedroom_brightness` | input_number | 0–255 | Tracks bedroom brightness for knob rotation |
| `input_select.vibe` | input_select | auto, daylight, red, purple, twilight, sunset | Current vibe, set by the cube |

Defined in `configuration.yaml`. On toggle-on, brightness fades to the helper value (minimum floor of 2). On dim-to-off, helper retains its last value above the threshold so toggle-on restores a meaningful brightness. On rotation-on from off, helper resets to the first step value and climbs from there.

## Light Schedule

```
06:00  ──── Reading mode (2890K, warm white) ────  Sunset
                                                      │
Sunset ──── Reading mode continues ───────────── 23:00
                                                      │
23:00  ──── Red mode (xy 0.69/0.31) ─────────── 00:00
                                                      │
00:00  ──── Red dim 45% (brightness 115) ─────── 02:00
                                                      │
00:00  ──── Bedroom blackout (no lights) ─────── 10:00
```

## Automations

### Applying automation changes

`kubernetes/apps/home-assistant/files/automations.yaml` is **not** deployed by the chart or
ArgoCD — only `configuration.yaml` is (via `forceInit`). The live file sits on the HA PVC, so a
change merged to git does nothing until it is copied in by hand:

```bash
# back up the live file, then replace it with the repo version
kubectl -n smarthome exec home-assistant-0 -c home-assistant -- \
  cp /config/automations.yaml /config/automations.yaml.$(date +%Y%m%d).bak
kubectl -n smarthome cp kubernetes/apps/home-assistant/files/automations.yaml \
  home-assistant-0:/config/automations.yaml -c home-assistant
```

Then reload without restarting: HA UI → Developer tools → YAML → **Automations** → Reload
(the `pan-agent` HA user is non-admin, so the reload service can't be called with its token).
Diff the live file against git first (`kubectl ... cat /config/automations.yaml | diff - files/automations.yaml`)
— edits made in the HA UI land in the live file only and would be overwritten.


### Living Room - Knob Controller
**ID:** `living_room_knob`

Handles all knob actions for living room via group MQTT topic:

| Action | Time | Result |
|--------|------|--------|
| Toggle (lights off) | 06:00–23:00 | scene_recall 5 (reading_toggle) → brightness fade-in 0.5s |
| Toggle (lights off) | 23:00–06:00 | scene_recall 6 (red_toggle) → brightness fade-in 0.5s |
| Toggle (lights on) | any | `{"state": "OFF", "transition": 0.5}` via group topic |
| Rotation up (lights off) | 06:00–23:00 | scene_recall 5 → climb brightness from zero |
| Rotation up (lights off) | 23:00–06:00 | scene_recall 6 → climb brightness from zero |
| Rotation up (lights on) | any | `{"brightness": X, "transition": 0.3}` via group topic (absolute value, scaled step) |
| Rotation down (lights on) | any | `{"brightness": X, "transition": 0.3}` via group topic. Dims to off when brightness ≤ 2 (sends OFF with 0.5s fade, helper retains last value). |
| Long press (hue_move) | any | Toggle between reading (2890K) and red (0.69/0.31) via group topic |

**Toggle-on sequence:** Scene_recall (brightness 1, correct color, 0s transition) instantly sets the right color at minimal brightness, then a second command fades brightness to the helper value over 0.5s (minimum brightness floor of 2). This gives a smooth fade-in with correct color from the start — no wrong-color flash, no full-brightness flash.

**Rotation-on sequence:** When rotating up while lights are off, recalls the correct scene for time of day (sets color), then starts climbing brightness from zero. Each subsequent tick increases normally.

**Dim-to-off:** Rotating down past brightness 2 sends OFF (0.5s fade) instead of reaching brightness 0. The helper keeps its last value above the threshold, so toggle-on has a meaningful brightness to restore.

**Brightness tracking:** Uses `input_number.living_room_brightness` helper to track current brightness locally. Each rotation tick updates the helper immediately (no waiting for z2m state), then publishes the new value to the group. This prevents the "spring-back" effect caused by calculating brightness from stale z2m state.

**Mode:** restart (rapid rotations cancel previous)

### Bedroom - Knob Controller
**ID:** `bedroom_knob`

Same as living room but:
- Uses Bedroom Knob MQTT topic
- Uses Bedroom Lights group topic
- Time boundary is 10:00 (not 06:00) — aligned with blackout window
- Checks `light.bedroom_light_1` for state
- Uses `input_number.bedroom_brightness` helper for brightness tracking

### Living Room - Home presence logic
All living room presence rules use `binary_sensor.anyone_home` (template sensor in `configuration.yaml`): `on` when any of `device_tracker.andriis_iphone`, `device_tracker.tanias_iphone`, `device_tracker.moms_iphone` is `home`. The lights follow the household, not one person: stay on while at least one person is home, off only when everyone has left.

| Situation | Result |
|-----------|--------|
| Someone leaves, someone else still home | Lights stay on |
| Everyone away for 5 minutes | Lights off (3s fade) |
| Sunset, anyone home | Evening reading transition, even if Andrii is out |
| Anyone arrives home, lights off, sun elevation < 3° | Arrival scene |

**ID:** `living_room_sunset_reading` — At sunset, if `anyone_home` → scene_recall 10 (evening_reading_transition) via group topic.

**ID:** `living_room_arrival` — When any tracker (Andrii, Tania, mom) changes to home, living lights are off and sun elevation < 3° → scene_recall 9 (evening reading) 06:00–23:00, scene_recall 2 (red_presence) 23:00–00:00, scene_recall 2 + dim to 115 otherwise. Elevation threshold (vs fixed sunset offset) adapts to season automatically. Trackers are router-based (MikroTik integration, by MAC); the entities are disabled by default when newly discovered and must be enabled/renamed manually.

**ID:** `living_room_departure` — When `anyone_home` has been `off` for 5 minutes and living lights are on → OFF with 3s fade. The 5-min debounce is the sole safeguard against quick walks (the router flips a tracker to not_home within seconds of Wi-Fi loss).

**ID:** `living_room_red_mode` — At 23:00, if living lights on → scene_recall 4 (red_transition) via group topic.

**ID:** `living_room_morning_reading` — At 06:00, if living lights on → scene_recall 3 (reading_transition) via group topic. Transitions already-on lights from red to reading.

### Presence-based (Bathroom)
**ID:** `bathroom_presence`

| Trigger | Time | Action |
|---------|------|--------|
| Presence ON | 06:00–23:00 | scene_recall 1 (reading_presence, 1.5s) via group topic |
| Presence ON | 23:00–02:00 | scene_recall 2 (red_presence, 1.5s) |
| Presence ON | 02:00–06:00 | scene_recall 7 (red_dim_presence, 40% brightness, 1.5s) |
| 23:00 hits | if presence ON | scene_recall 4 (red_transition, 30s) |
| 02:00 hits | if presence ON | scene_recall 8 (red_dim_transition, 40%, 30s) |
| 06:00 hits | if presence ON | scene_recall 3 (reading_transition, 30s) |
| Presence OFF | any | `{"state": "OFF", "transition": 3}` via group topic (3s fade) |

### Monitor Light + Cube

Monitor Light (Aqara LED Strip T1 behind the desk monitor) is controlled as a standalone bias light:
- Power gated by the workstation `tiny` (ping watchdog + PC agent webhook)
- Color follows the vibe (see "Vibe" below); the `Cube` (Aqara Cube T1 Pro) rotates for brightness and shakes to toggle
- Removed from `Living Room Lights` and `All Lights` groups so room automations don't touch it

See [`monitor-light-cube.md`](./monitor-light-cube.md) for the full design.

### Presence-based (Hallway)
**ID:** `hallway_presence`

Same schedule as bathroom but the dim window starts at 00:00 (not 02:00):

| Trigger | Time | Action |
|---------|------|--------|
| Presence ON | 06:00–23:00 | scene_recall 1 |
| Presence ON | 23:00–00:00 | scene_recall 2 |
| Presence ON | 00:00–06:00 | scene_recall 7 (dim 40%) |
| 23:00 hits | if presence ON | scene_recall 4 |
| 00:00 hits | if presence ON | scene_recall 8 (dim 40%) |
| 06:00 hits | if presence ON | scene_recall 3 |
| Presence OFF | any | `{"state": "OFF", "transition": 3}` |

### Presence-based (Bedroom)
**ID:** `bedroom_presence`

Same as bathroom but:
- Uses Bedroom Sensor instead of Bathroom Sensor
- **Blackout period 00:00–10:00** — entire automation has condition `after: 10:00, before: 00:00`
- Time triggers are 23:00 and 10:00 (not 06:00)
- Uses Bedroom Lights group topic
- Presence-OFF fades over 3s via group topic payload `{"state": "OFF", "transition": 3}`

During the blackout window (00:00–10:00), the `bedroom_knob` automation handles manual knob presses — it always recalls scene 6 (red_toggle) in that period.

### Late Night Dim
**ID:** `late_night_dim` — At 00:00, if living room or bedroom lights are on → dim to 45% brightness (115/255) with 30s transition via group MQTT topics. Aligns with bedroom sensor blackout window start.

### Safety net
**ID:** `lights_off_2am` — At 02:00, publishes `{"state": "OFF", "transition": 10}` directly to Living Room Lights and Bedroom Lights group topics. Does not touch bathroom (sensor-controlled). Uses group MQTT topics instead of `light.all_lights` to ensure proper state sync.

## Known Issues & Solutions

### Color flash on turn-on (SOLVED)
**Problem:** When using `light.turn_on` with color parameters, bulbs first restore their last state (e.g. red), then transition to the new color. Visible flash of wrong color.

**Solution:** Use Zigbee scenes (`scene_recall`). Scenes are stored on bulb firmware and apply color + brightness + transition atomically. The scene also turns the light on, so no separate `light.turn_on` is needed.

### Knob race condition / color flash (SOLVED)
**Problem:** When knobs were in the z2m group (direct Zigbee binding), pressing toggle caused the bulb to turn on with last state via direct Zigbee, then HA's scene_recall arrived ~200ms later causing a visible flash of wrong color.

**Solution:** Removed knobs from z2m groups. Knobs stay in command mode (z2m still reports actions via MQTT) but no longer send direct Zigbee commands to bulbs. All commands go through HA automations → group MQTT topic. Scene_recall is the only command that reaches the bulb, so no race condition.

### Knob poisoning group state (SOLVED)
**Problem:** Tuya TS004F knobs in command mode permanently report `state: ON`. When the knob was a group member, z2m calculated the group state as ON (because one member was ON), even when all bulbs were off. This broke state-based automation triggers.

**Solution:** Removed knobs from z2m groups. The knob's state no longer affects group state calculation. All knob control goes through HA automations.

### Knob brightness spring-back (SOLVED)
**Problem:** With knobs removed from z2m groups, brightness rotation goes through HA. Fast rotation caused "spring-back" — brightness would jump then bounce back — because each tick read the current brightness from z2m state, which lagged behind the actual bulb state.

**Solution:** Track brightness locally via `input_number` helpers (`input_number.living_room_brightness`, `input_number.bedroom_brightness`). Each rotation tick updates the helper immediately, then publishes the helper value to the group MQTT topic. The helper is always up-to-date, eliminating stale-state calculations. On toggle-on, the helper resets to 254 (scene default brightness).

### Bulbs turning on one-by-one (SOLVED)
**Problem:** Publishing scene_recall to individual bulb topics sequentially caused visible staggered turn-on.

**Solution:** Publish to the Z2M group topic (e.g. `zigbee2mqtt/Bathroom Lights/set`). The group command is sent as a single Zigbee broadcast.

### Bedroom sensor not detecting lying on side (SOLVED)
**Problem:** FP300 Bedroom Sensor stopped detecting user lying on their side in bed.

**Solution:**
1. Triggered spatial learning (recalibration) via `button.bedroom_sensor_spatial_learning`
2. Disabled AI adaptive sensitivity (`ai_sensitivity_adaptive` = off) — the adaptive algorithm was reducing sensitivity over time
3. Set motion sensitivity to "high"

### lights_off_2am not properly turning off lights (SOLVED)
**Problem:** `lights_off_2am` used `light.turn_off` on `light.all_lights` (HA group entity). The z2m state for individual room groups didn't always update, causing `light.living_room_lights` to appear "on" even after bulbs were off. This cascaded: `morning_reading_mode` falsely triggered at 06:00.

**Solution:** Changed `lights_off_2am` to publish `{"state": "OFF", "transition": 10}` directly to each room's group MQTT topic. This ensures z2m updates the state for each group properly.

### Group membership drift: knobs missing from groups yet "already exist" (OPEN, observed 2026-10-24)
**Problem:** Devices silently vanished from Z2M groups. Re-adding them in the UI failed with "device already exists" although they were not listed as members. Group commands (knob brightness) were unreliable, some lights did not react, and sensors "sometimes" did not react.

**Findings (root cause unconfirmed):**
- Z2M has three membership records: `groups.yaml` (no `devices:` lists at all here), the herdsman `database.db` (this is what the UI and `zigbee2mqtt/bridge/groups` show; the two agreed), and the group table stored on each end device itself.
- Re-adding the original knobs returned `Failed to add to group (Status 'DUPLICATE_EXISTS')`: the device already holds the group in its own table while the database does not list it. So membership was removed from the database but never cleared on the (sleepy) knob.
- Consequence: the original knobs still send group-addressed commands directly (`action_group: 4` / `2` appears in their MQTT payloads), in addition to the HA knob automation. That reintroduces the double-command path described under "Knob race condition".
- `Bedroom Knob 2` and `Living Room Knob 2` are actual members of groups 2 and 4 in the database, which contradicts the "knobs are not group members" rule above.
- Bulb membership in all five groups matches the table in "Z2M Groups".
- `Publish 'set' ... to '<group>' failed ... status=BUSY` (38 in the log window, mostly Living Room Lights during knob rotation) and `ROUTE_ERROR_NO_ROUTE_AVAILABLE` for 0x464B (Living Room Knob 2). Three battery devices (Bedroom Sensor, Living Room Knob, Living Room Knob 2) are parented by the Aqara strip (Living Room Monitor Light, 0xAA50).

**Status:** Diagnosis only, nothing changed. Fix plan: remove the Knob 2 units from groups 2/4, clear the group on the original knobs, then re-verify with a membership snapshot.

### Sensor parent router matters (observed 2026-10-24)
**Problem:** The Bathroom Sensor (FP300) kept missing entries (`pir_detection: true` but `presence: false`), then held `presence: true` for minutes to half an hour after the room was empty, and went silent for minutes at a time. Resets, battery pulls, spatial learning, sensitivity and absence-delay changes only helped briefly.

**What changed it:** Its parent router. Sensors are end devices: they talk only to one parent, chosen when they join. After a re-pair with "Permit join (All)" it picked the Aqara strip (Living Room Monitor Light, 0xAA50) as parent at link quality 127. After removing it and re-pairing it through **Bathroom Light 2 only** (Permit join dropdown, pick the bulb), the parent was Bathroom Light 2 at link quality 212 and it turned the lights on when someone walked in. While it was on the strip it did not work at all.

**Caveat:** Two things changed together (firmware moved to date code 20260515 at the first re-pair, and the parent changed at the second), so the parent is the best explanation, not a proven sole cause. The Hallway Sensor also missed a walk-through once while on a strong parent (Kitchen Table Light, 188).

**Rules:**
- Pair every battery device via a specific router (Z2M: arrow next to "Permit join" -> pick the nearest Hue bulb), not "All". The Z2M docs call out Aqara as awkward in router selection.
- Prefer Hue (Signify) bulbs as parents. The Aqara strip is the only non-Hue router. It currently parents Bedroom Sensor (178), Living Room Knob (195) and Living Room Knob 2 (191). They work, so leave them, but if one misbehaves, re-pair it through the nearest bulb (Bedroom Sensor: Bedroom Light 1).
- A link quality of about 150+ to the parent is good, below about 130 is suspect.

**Mesh notes (network map 2026-10-24):**
- It is not a chain. Every router has a direct link to the coordinator (126 to 244), so no bulb needs swapping. Kitchen Table Light (244 to coordinator) and Living Room Lamp (242) are the best-connected routers: do not move them.
- Weak spot: Bedroom Light 1/2 hear Hallway and Bathroom bulbs poorly (0 to 40). Bedroom Light 2 and Hallway Light 1 show the most route errors. If it matters, add a mains-powered router (Hue or IKEA plug/bulb) between bedroom and hallway.
- Bedroom Knob is parented by Bedroom Light 2 at 95, the weakest child link.

**FP300 notes:**
- Do not update Bedroom/Hallway sensors to firmware 6542 (reports in the Aqara, Homey and Home Assistant forums of presence/PIR latching or no autonomous reports). The Bathroom Sensor is on the newer firmware.
- The Z2M converter (26.115.1) sets `presence` from the 0x00F7 struct read in `fp300BatteryPoll`; Z2M issue #13371 / PR #13372 (2026-10-03) says this can flip `presence` to false right after someone walks in on 6542. Re-check after a Z2M update.
- Z2M's records show presence/PIR reporting (min 0, max 3600, change 1) and the coordinator bind configured on all three sensors, so Reconfigure is not needed unless a sensor goes silent.

### Knob-initiated off transition
Knob turn-off (toggle or dim-to-off) uses `{"state": "OFF", "transition": 0.5}` via the group MQTT topic (handled by HA automation). Presence sensor turn-off uses 3s fade. The `lights_off_2am` safety net uses 10s fade.

## Inspecting Scenes

```bash
kubectl -n smarthome exec zigbee2mqtt-0 -- cat /app/data/database.db | python3 -c "
import json, sys
for line in sys.stdin:
    try: d = json.loads(line)
    except: continue
    for ep_id, ep in (d.get('endpoints') or {}).items():
        scenes = ep.get('meta', {}).get('scenes', {})
        if scenes:
            print(d.get('ieeeAddr'), scenes)"
```
Scene keys in metadata are formatted `<sceneID>_<groupID>` (e.g. `1_2` = scene 1 in group 2).

## Configuration Files

Source of truth for HA config is stored in git at `kubernetes/apps/home-assistant/files/`:
- `configuration.yaml` — HA config (input_number helpers, `binary_sensor.anyone_home` template, integrations)
- `automations.yaml` — all automations

**Update workflow:**
1. Edit the file in the git repo
2. Copy to the HA pod: `kubectl -n smarthome cp <file> home-assistant-0:/config/<file>`
3. Reload automations: call `automation.reload` via HA API. For `configuration.yaml` changes, restart HA.
4. Test, then commit and push.
