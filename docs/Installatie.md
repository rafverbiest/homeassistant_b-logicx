---
layout: default
lang: nl
title: "Installatie"
description: "Installeren via HACS of met de hand, en daarna de gateway toevoegen."
last_modified_at: 2026-11-23
alternate: /Installation.html
permalink: /Installatie.html
---

# Installatie

## Via HACS (aanbevolen)

Vanaf Home Assistant 2026.11 staat HACS in Home Assistant zelf, onder **Instellingen → Marketplace**. Op oudere versies installeer je eerst [HACS](https://hacs.xyz/).

1. Zoek **B-Logicx** en kies **Download**.
2. **Herstart** Home Assistant.
3. **Instellingen → Apparaten en diensten → Integratie toevoegen → B-Logicx**.
4. Vul het **IP-adres** van de NWM / NWX in (standaardpoort `10001`).

Antwoordt een gateway, kies die. Anders vul je het adres zelf in.

![Gevonden gateway, of zelf een adres invoeren.](/images/discover-gateway.png)

Zie ook de [README](https://github.com/rafverbiest/homeassistant_b-logicx#installeren).

### Staat het er niet bij

Voeg de repository toe via **HACS** → rechtsboven **⋮** → **Custom repositories**, categorie **Integration**:

```text
https://github.com/rafverbiest/homeassistant_b-logicx
```

## Handmatig (zonder HACS)

1. Kopieer de map `custom_components/b_logicx` naar je HA-`config/custom_components/`-directory.
2. Herstart Home Assistant.
3. Voeg de integratie toe zoals hierboven (stap 3–4).

## Eerste configuratie

Na toevoegen van de integratie:

- Stel **adressen** in via de opties-UI (toevoegen / bewerken / verwijderen), of
- importeer ze: YAML ([YAML](/YAML.html)), of eenmalig uit BHS of uit een BLConfig-database (FDB). BHS en FDB zijn experimenteel.

Optioneel later: zet de Virtuele Status Module en de TCP bus repeater aan in de **integratie-instellingen** — zie [SoftM](/SoftM.html) en [Bus-repeater](/Bus-repeater.html).
