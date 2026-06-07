# LG ThinQ (AC extras fork)

A fork of the Home Assistant **LG ThinQ** integration (based on HA core `2026.6.0`) that adds extra
air‑conditioner controls and pins a patched [`thinqconnect` fork](https://github.com/LukaszLapaj/pythinqconnect/tree/ac-extras).

It **overrides** the built‑in `lg_thinq` integration (same domain), so your existing config entry keeps working — you just get more entities.

## What it adds for air conditioners

Everything the built‑in integration provides, plus (all **profile‑gated** — an entity only appears if your device's ThinQ profile actually exposes it):

| Entity | Property | Notes |
|-|-|-|
| Climate `fan_mode` | `windStrength` / `windStrengthDetail` | Named, finer speeds incl. **NATURE** (quiet) / `low_mid` / `mid_high` instead of only 1–5. Requires the library fork. |
| `number` Fan step | `windStep` | Numeric 1–5, kept available alongside the named speeds. |
| `select` Display brightness | `display.light` | Display on/off toggle. |
| `sensor` Run state | `runState.currentState` | NORMAL / ERROR. |
| `select` Vane vertical/horizontal position | `windDirection.stepUpDown` / `stepLeftRight` | **Future‑proof:** appears only on units whose profile exposes discrete vane steps (most `_WW` units don't yet — see notes). |
| `sensor` Energy yesterday / this month / last month | Energy API `energyUsage` | Daily/monthly kWh (provided by the upstream component when the energy profile is available). |

> Real‑time power (W), Jet, Ionizer/UVnano and discrete vane positions are **not** in LG's public
> ThinQ Connect profile for many `_WW` air‑conditioner variants. They cannot be added by code until LG
> enriches the device profile server‑side (the `_GB` variant already exposes them via the same API).
> The mappings above are in place so those entities light up automatically if/when the profile gains them.

## Requirements

- Home Assistant **2026.4+** (minimum). The component code is taken from HA `2026.6.0`; the patched
  `thinqconnect` fork (1.0.12) is pulled in regardless of HA version, so the named fan speeds work on
  2026.4 too. If a newer-HA API in the component ever errors on an older core, rebase the component on
  your exact HA version's `lg_thinq`.
- A ThinQ **PAT** token (same setup as the official integration).

## Install via HACS

1. HACS → ⋮ → **Custom repositories** → add `https://github.com/LukaszLapaj/lg-thinq-hacs`, category **Integration**.
2. Install **LG ThinQ (AC extras fork)**, then restart Home Assistant.
3. HACS will show updates whenever a new release is tagged.

The library fork is pulled automatically via `manifest.json` `requirements`
(`thinqconnect @ git+https://github.com/LukaszLapaj/pythinqconnect@ac-extras`).

## Credits

Based on the Home Assistant `lg_thinq` integration (© LG Electronics, code owners
`@LG-ThinQ-Integration`) and the `thinqconnect` SDK. This fork only adds entity descriptions and the
patched dependency.
