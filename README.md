# HZSULK Events - Home Assistant Integration

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.12%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

Home Assistant custom integrace, která zobrazuje **jednotlivé zásahy hasičů v Ústeckém kraji** v okruhu kolem zvoleného místa. U každé události ukáže typ, stav, popis, adresu, polohu na mapě a zasahující jednotky s technikou.

Data pocházejí z veřejného API webu [udalosti.hzsulk.cz](https://udalosti.hzsulk.cz/) (HZS Ústeckého kraje).

## 🚀 Funkce

- **Každá událost jako entita na mapě** (`geo_location`): zobrazí se na kartě Mapa, stav entity je vzdálenost v km
- **Podrobnosti v atributech**: typ a podtyp, stav, popis pro média, adresa, čas ohlášení, zasahující jednotky a technika
- **Okruh („okolí“)** kolem zóny Domov nebo libovolného bodu na mapě; zobrazovat jde jen okolí, nebo **celý kraj**
- **Vlastní karta `custom:hzsulk-events-card`**: mapa s ikonami a propojený seznam (klik na ikonu zvýrazní událost v seznamu a naopak); registruje se automaticky
- **Binární senzor „Probíhá zásah v okolí“** a **událost `hzsulk_events_new_incident`** pro upozornění – obojí vždy jen pro okruh, i když mapa ukazuje celý kraj
- Ukončené události zmizí po uplynutí časového okna (výchozí 24 h), probíhající se zobrazují vždy
- Aktualizace každých 60 s; jednotky se u probíhajících událostí obnovují každých 5 minut

Integraci lze přidat vícekrát, např. pro domov a chalupu.

## 📋 Požadavky

- Home Assistant 2024.12 nebo novější

## 📦 Instalace přes HACS

1. Otevři HACS v Home Assistant.
2. Zvol **Custom repositories** a přidej tento repozitář jako **Integration**.
3. Nainstaluj **HZSULK Events** a restartuj Home Assistant.
4. V **Nastavení → Zařízení a služby** přidej integraci **HZSULK Events**.
5. Zvol název místa, střed a okruh na mapě (nebo celý kraj), časové okno a zda zobrazovat jen probíhající události.

Nastavení jde později změnit tlačítkem **Konfigurovat** u integrace.

## 🔌 Entity

### `geo_location.*` – jednotlivé události

Název např. `Požár – nízké budovy, Klášterec nad Ohří`, stav = vzdálenost od středu v km. Ikona odpovídá podtypu (strom, výtah, popelnice, sanitka…).

| Atribut | Popis |
|---|---|
| `event_id` | ID události v systému HZS |
| `reported` | Čas ohlášení |
| `type`, `subtype` | Typ a podtyp (např. POŽÁR / NÍZKÉ BUDOVY) |
| `status`, `active` | Stav (např. „Otevřená, SaP na místě“) a zda událost probíhá |
| `in_radius` | Zda je událost v okruhu (okolí) |
| `description` | Popis pro média (nemusí být vyplněn) |
| `address`, `municipality`, `municipality_part`, `street`, `road`, `district`, `orp` | Místo |
| `units` | Seznam zasahujících jednotek |
| `vehicles` | Technika po jednotkách, např. `HS Šluknov: cisternová automobilová stříkačka < 30, 2× dopravní automobil` |
| `latitude`, `longitude`, `source` | Poloha (`source: hzsulk_events`) |

Entity vznikají a zanikají automaticky podle aktuálních dat.

### `binary_sensor.*_probiha_zasah_v_okoli`

Zapnutý, pokud v okruhu probíhá alespoň jedna událost (i při zobrazení celého kraje). Atributy: `active_count`, `events_count` (všechny zobrazené), `radius_km`, `whole_region`, `active_events` (v okruhu, seřazené podle vzdálenosti).

### Událost `hzsulk_events_new_incident`

Integrace ji vyšle, když se v okruhu objeví **nový probíhající zásah**. Po startu HA nebo změně nastavení se pro už probíhající zásahy nevysílá, každý zásah se ohlásí jen jednou.

Data: `config_entry_id`, `place` (název integrace, např. „HZS ÚK – Domov“), `event_id`, `title`, `type`, `type_id`, `subtype`, `subtype_id`, `status`, `description`, `address`, `distance_km`, `latitude`, `longitude`, `reported`.

## 🗺️ Karta „Zásahy HZS ÚK“ (doporučeno)

Integrace s sebou přináší kartu s mapou a seznamem událostí. Klik na ikonu na mapě zvýrazní událost v seznamu, klik na událost v seznamu ji ukáže na mapě, tlačítko ⓘ otevře detail entity. Nic dalšího se instalovat nemusí – po aktualizaci integrace stačí obnovit prohlížeč.

```yaml
type: custom:hzsulk-events-card
title: Zásahy hasičů   # volitelné
map_height: 400        # výška mapy v px
list_height: 400       # max. výška seznamu v px, 0 = bez omezení
show_home: true        # značka zóny Domov
```

Podkladová mapa: © OpenStreetMap, načítaná přes proxy Home Assistantu (stejně jako vestavěná karta Mapa).

## 🗺️ Standardní karta Mapa

```yaml
type: map
geo_location_sources:
  - source: hzsulk_events
    label_mode: icon
entities:
  - zone.home
hours_to_show: 0
```

## 📝 Seznam událostí (Markdown karta)

```yaml
type: markdown
content: >
  {% for s in states.geo_location
       | selectattr('attributes.source', 'eq', 'hzsulk_events')
       | sort(attribute='attributes.reported', reverse=true) %}
  **{{ s.name }}** – {{ s.state }} km{{ ' 🔴' if s.attributes.active }}
  {{ as_timestamp(s.attributes.reported) | timestamp_custom('%d.%m. %H:%M') }} · {{ s.attributes.status }}
  {% if s.attributes.description %}_{{ s.attributes.description }}_{% endif %}
  {% for v in s.attributes.vehicles %}🚒 {{ v }}
  {% endfor %}

  {% else %}
  V okolí nejsou žádné události.
  {% endfor %}
```

## 🎨 Automatizace: upozornění na nový zásah v okolí

### Blueprint (nejjednodušší)

[![Importovat blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FPeta01%2FHZSULK-udalosti%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhzsulk_events%2Fnew_incident.yaml)

Případně v **Nastavení → Automatizace a scény → Blueprinty → Importovat blueprint** vlož adresu
`https://github.com/Peta01/HZSULK-udalosti/blob/main/blueprints/automation/hzsulk_events/new_incident.yaml`.

Pak z blueprintu vytvoř automatizaci a vyber:

- **Telefon** s aplikací Home Assistant
- **Místo** (volitelně, když máš integraci pro víc míst)
- **Max. vzdálenost** (volitelně, užší než okruh integrace)
- **Typy, na které neupozorňovat** (výchozí: formálně založené události a technologické testy)
- **Další akce** (volitelně, např. hlášení na reproduktoru)

### Vlastní automatizace

Pro vlastní automatizaci reaguj na událost integrace. Okruh se nastavuje přímo v integraci:

```yaml
automation:
  - alias: "Zásah hasičů v okolí"
    triggers:
      - trigger: event
        event_type: hzsulk_events_new_incident
    conditions:
      # volitelně: vynechat technologické testy a plané poplachy
      - condition: template
        value_template: "{{ trigger.event.data.type_id not in [3800, 3900] }}"
    actions:
      - action: notify.mobile_app_telefon
        data:
          title: "🚒 {{ trigger.event.data.title }}"
          message: >
            {{ trigger.event.data.distance_km }} km ·
            {{ trigger.event.data.description or trigger.event.data.status }}
```

Při více místech (domov, chalupa) jde událost rozlišit podmínkou na `trigger.event.data.place` nebo `config_entry_id`.

Alternativně trigger `geo_location` se zónou Home Assistantu:

```yaml
automation:
  - alias: "Zásah hasičů do 5 km"
    triggers:
      - trigger: geo_location
        source: hzsulk_events
        zone: zone.home
        event: enter
    actions:
      - action: notify.mobile_app_telefon
        data:
          title: "🚒 {{ trigger.to_state.name }}"
          message: >
            {{ trigger.to_state.state }} km ·
            {{ trigger.to_state.attributes.description or trigger.to_state.attributes.status }}
```

Trigger `geo_location` reaguje na události uvnitř zóny (např. `zone.home` s poloměrem 5 km), ale i na ukončené a po restartu HA na všechny znovu vytvořené entity.

## 🏗️ Architektura

```
custom_components/hzsulk_events/
├── __init__.py       # Setup, migrace z verze 1
├── api.py            # Klient API udalosti.hzsulk.cz
├── coordinator.py    # Stahování, filtr okruhu, doplnění jednotek
├── geo.py            # Převod S-JTSK → WGS84
├── geo_location.py   # Entity jednotlivých událostí
├── binary_sensor.py  # Probíhá zásah v okolí
├── config_flow.py    # Nastavení a možnosti
└── translations/     # cs, en
```

## 🔄 API

Základ: `https://udalosti.hzsulk.cz/api/`

| Endpoint | Obsah |
|---|---|
| `?casOd=…&casDo=…&krajId=60&stavIds=…` | Seznam událostí (čas `casOhlaseni` je v místním čase) |
| `udalosti/{id}/technika` | Zasahující jednotky a technika |
| `typy`, `podtypy`, `stavy`, `okresy` | Číselníky |

Souřadnice `gis1`/`gis2` jsou v S-JTSK (Y, X) a integrace je přepočítává na WGS84.

## 🤝 Přispívání

Vítáme pull requesty! Prosím:

1. Fork projekt
2. Vytvoř feature branch (`git checkout -b feature/nova-funkcionalita`)
3. Commituj změny (`git commit -am 'Přidej novou funkcionalitu'`)
4. Push na branch (`git push origin feature/nova-funkcionalita`)
5. Otevři Pull Request

Více informací v [CONTRIBUTING.md](CONTRIBUTING.md).

## 📝 Licence

Projekt je licencován pod [MIT License](LICENSE).

## ⚠️ Disclaimer

Tato integrace není oficiálně součástí Home Assistant nebo HZSULK. Údaje jsou čerpány z veřejného API a mohou podléhat podmínkám HZSULK.

## 🆘 Podpora

Máš problém? Otevři [issue na GitHubu](https://github.com/Peta01/HZSULK-udalosti/issues).

---

Made with ❤️ for Home Assistant enthusiasts
