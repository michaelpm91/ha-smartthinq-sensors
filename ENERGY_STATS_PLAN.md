# Energy Stats for Washer/Dryer (WashTower) — Implementation Plan

## Status: NOT implemented

Energy monitoring is implemented only for **AC**, **Water Heater**, and (partially) **Dehumidifier**.
Washers, dryers, and WashTower devices have **no energy/power sensors**.

---

## Why it's not showing up

The LG ThinQ API uses `airState.energy.onCurrent` as the V2 state key for power consumption.
The `airState.*` namespace is AC/climate-device-specific. Washer/dryer devices use a `washerDryer`
root data namespace (`WM_ROOT_DATA = "washerDryer"` in `washerDryer.py`).

Whether the API actually exposes a power key for wash devices depends on the device model.
LG WashTowers **may** report instantaneous power via a key like `washerDryer.energyCurrent` or
`onCurrent`, but this has not been confirmed or mapped in the codebase.

---

## What needs to be done

### Step 1 — Discover the API key

Before writing code, confirm what (if any) power-related key is present in live API responses
from the WashTower.

**How to discover it:**

Enable debug logging for the integration in `configuration.yaml`:

```yaml
logger:
  default: warning
  logs:
    custom_components.smartthinq_sensors: debug
```

Restart HA and look for log lines that contain the raw device status data dict for your
WashTower. Look for keys containing `energy`, `power`, `current`, or `watt`.

Alternatively, check `wideq/devices/washerDryer.py` — the `WMStatus` class logs data via
`_data`. Adding a temporary `_LOGGER.debug("WM data: %s", self._data)` call inside
`_update_features` will dump the full payload.

---

### Step 2 — Add `ENERGY_CURRENT` to `WashDeviceFeatures`

**File:** `custom_components/smartthinq_sensors/wideq/const.py`

Add to the `WashDeviceFeatures` enum (line ~131, alphabetically after `ENERGYSAVER`):

```python
ENERGY_CURRENT = "energy_current"
```

---

### Step 3 — Add the power state key and `energy_current` property to `WMStatus`

**File:** `custom_components/smartthinq_sensors/wideq/devices/washerDryer.py`

At the top of the file, add the state key constant (replace `"<V2_KEY>"` with the actual
key discovered in Step 1 — e.g. `"washerDryer.energyCurrent"` or `"onCurrent"`):

```python
STATE_POWER_V1 = "InOutInstantPower"   # V1 key — may not apply; verify
STATE_POWER = [STATE_POWER_V1, "<V2_KEY>"]
```

Inside `WMStatus`, add the property (after `standby_state`, before `_update_bit_features`):

```python
@property
def energy_current(self):
    """Return current power usage in watts."""
    key = self._get_state_key(STATE_POWER)
    if (value := self.to_int_or_none(self._data.get(key))) is None:
        return None
    if value <= 1 and not self.is_on:
        # suppress noise when device is off
        return None
    return self._update_feature(WashDeviceFeatures.ENERGY_CURRENT, value, False)
```

Also add it to `_update_features` (line ~1207):

```python
def _update_features(self):
    _ = [
        self.run_state,
        self.pre_state,
        self.process_state,
        self.error_msg,
        self.spin_option_state,
        self.water_temp_option_state,
        self.rinse_mode_option_state,
        self.dry_level_option_state,
        self.temp_control_option_state,
        self.eco_hybrid_option_state,
        self.energy_current,   # <-- add this
        ...
    ]
```

---

### Step 4 — Add the sensor entity description

**File:** `custom_components/smartthinq_sensors/sensor.py`

In `WASH_DEV_SENSORS` (starting line ~94), add after the `TUBCLEAN_COUNT` entry:

```python
ThinQSensorEntityDescription(
    key=WashDeviceFeatures.ENERGY_CURRENT,
    name="Energy current",
    state_class=SensorStateClass.MEASUREMENT,
    device_class=SensorDeviceClass.POWER,
    native_unit_of_measurement=UnitOfPower.WATT,
),
```

Make sure `SensorStateClass`, `SensorDeviceClass`, and `UnitOfPower` are already imported
(they are — check lines ~1–90 of `sensor.py`).

---

### Step 5 — (Optional) HA Energy Dashboard integration

The HA Energy Dashboard requires a sensor with:
- `device_class = SensorDeviceClass.ENERGY`
- `state_class = SensorStateClass.TOTAL_INCREASING`
- `unit = UnitOfEnergy.KILO_WATT_HOUR`

The LG ThinQ API does **not** appear to expose cumulative kWh for wash devices
(only instantaneous watts). If you want kWh tracking, HA's built-in
**Riemann Sum** integration (`integration` platform) can integrate the power sensor
over time automatically:

```yaml
# configuration.yaml
sensor:
  - platform: integration
    source: sensor.washtower_washer_energy_current
    name: WashTower Washer Energy (kWh)
    unit_prefix: k
    round: 2
```

This approach requires no code changes — just HA config — once the watts sensor is working.

---

## Files to change

| File | Change |
|------|--------|
| `wideq/const.py` | Add `ENERGY_CURRENT` to `WashDeviceFeatures` |
| `wideq/devices/washerDryer.py` | Add `STATE_POWER` constant + `energy_current` property |
| `custom_components/smartthinq_sensors/sensor.py` | Add sensor entity description to `WASH_DEV_SENSORS` |

---

## Key unknowns / blockers

1. **The V2 API state key** — the exact string LG uses for washer/dryer power is unknown.
   The AC key (`airState.energy.onCurrent`) won't work for washer devices. Must be confirmed
   from live device data before the property can be wired up correctly.

2. **V1 device support** — older V1 protocol devices likely don't expose power at all.
   The property should return `None` gracefully if the key is missing (handled by
   `get_model_info_key` returning `None`).

3. **WashTower sub-device routing** — WashTower exposes washer and dryer as sub-devices
   via `WM_COMPLEX_DEVICES`. The `_getkeys` helper in `WMStatus` prefixes keys with the
   sub-device key when present, so the same property should work for both sub-entities
   as long as the API returns per-unit power data.
