---
layout: default
lang: en
title: "Installation"
description: "Install with HACS or by hand, then add the gateway."
last_modified_at: 2026-11-23
alternate: /Installatie.html
permalink: /Installation.html
---

# Installation

## Via HACS (recommended)

From Home Assistant 2026.11, HACS is part of Home Assistant, under **Settings → Marketplace**. On older versions, install [HACS](https://hacs.xyz/) first.

1. Search for **B-Logicx** and choose **Download**.
2. **Restart** Home Assistant.
3. **Settings → Devices & services → Add integration → B-Logicx**.
4. Enter the **IP address** of the NWM / NWX (default port `10001`).

When a gateway answers, pick it. Otherwise type the address.

![Found gateway, or enter an address yourself.](/images/discover-gateway.png)

Also see the [README](https://github.com/rafverbiest/homeassistant_b-logicx/blob/main/README.en.md#install).

### If it is not listed

Add the repository via **HACS** → top-right **⋮** → **Custom repositories**, category **Integration**:

```text
https://github.com/rafverbiest/homeassistant_b-logicx
```

## Manual (without HACS)

1. Copy the `custom_components/b_logicx` folder into your HA `config/custom_components/` directory.
2. Restart Home Assistant.
3. Add the integration as above (steps 3–4).

## First configuration

After adding the integration:

- Configure **addresses** in the options UI (add / edit / remove), or
- import them: YAML ([YAML](/YAML-en.html)), or once from BHS or from a BLConfig database (FDB). BHS and FDB are experimental.

Optional later: turn on the Virtual Status Module and the TCP bus repeater in **integration settings** — see [SoftM](/SoftM-en.html) and [Bus repeater](/Bus-repeater-en.html).
