# Energy Flow Card by Lutarym

Version 1.7.0

[English](README.md) · **Deutsch** · [Français](README.fr.md) · [日本語](README.ja.md)

![Bildschirmfoto der Karte](https://raw.githubusercontent.com/Lutarym/Energy-Flow-Card-by-Lutarym/main/docs/screenshot-de.png)

Animierte Lovelace Karte für Home Assistant. Sie zeigt den Energiefluss zwischen PV, Akku, Netz und Haus, dazu Wärmepumpe, Wallbox und bis zu sieben weitere Verbraucher.

Die Karte ist für dynamische Stromtarife optimiert: Die Farben der Leitungen zeigen jederzeit, woher der Strom kommt und wohin er fließt, zum Beispiel wenn günstiger Netzstrom den Akku lädt.

## Funktionen

- Das Haus steht in der Mitte von sieben Plätzen für Wärmepumpe, Wallbox und weitere Verbraucher. PV, Netz und Akku stehen links, zwischen ihnen und dem Haus steht kein Verbraucher
- Jeder Kreis hat seine eigene Leitung zum Haus
- Jedes Gerät hat seine eigene Farbe. Die Leitungen zeigen, woher der Strom stammt: PV gelb, Netz blau, Akku grün, etwa blau vom Netz bis in den Akku, wenn ein dynamischer Tarif den Akku lädt. Strom aus mehreren Quellen zeigt ihre Farben anteilig, zum Beispiel jeden sechsten Strich gelb bei 1/6 PV und 5/6 Netz
- Das Tempo der Striche folgt der Leistung
- Minimalistisch: runde Knoten mit kleinen Symbolen, leuchtender Ring bei Betrieb
- Sonnenstrahlen und Lüfter der Wärmepumpe drehen mit der Leistung, das Wallbox Symbol pulsiert beim Laden
- Der Ring des Akkus zeigt den Ladestand, der Ring des Hauses die Herkunft des Stroms
- Akkusäule rechts mit 13 Animationen, übernommen aus lutarym-battery-card
- Optionale Zusatzzeile je Baugruppe, zum Beispiel Ertrag heute, Vorlauf oder Ladestand des Autos
- Klick auf Wärmepumpe, Wallbox oder einen Verbraucher zeigt seinen Verlauf der letzten 24 Stunden oder 7 Tage mit Mittel, Höchstwert und Energie, auch für einen Raum. Die Daten kommen aus der Statistik von Home Assistant, der Sensor braucht `state_class: measurement`
- Klick auf PV, Netz, Akku oder Haus öffnet die Entität in Home Assistant
- Visueller Editor, Demomodus, Englisch, Deutsch, Französisch und Japanisch

## Voraussetzungen

- Home Assistant 2024.1.0 oder neuer
- Leistungssensoren in W oder kW

## Installation

### HACS

1. HACS öffnen, Menü mit den drei Punkten, Benutzerdefinierte Repositories
2. Repository: `https://github.com/Lutarym/Energy-Flow-Card-by-Lutarym`, Kategorie: **Dashboard**
3. Nach der Karte suchen und herunterladen
4. Browser ohne Cache neu laden

### Manuell

1. `energy-flow-card-by-lutarym.js` aus dem neuesten Release laden
2. Nach `<config>/www/community/energy-flow-card-by-lutarym/` kopieren
3. Einstellungen, Dashboards, Menü mit den drei Punkten, Ressourcen, Ressource hinzufügen
4. URL `/local/community/energy-flow-card-by-lutarym/energy-flow-card-by-lutarym.js`, Typ **JavaScript-Modul**

## Konfiguration

Am einfachsten über den visuellen Editor. Eine neue Karte startet im Demomodus. Diesen ausschalten und die eigenen Entitäten zuordnen.

### Beispiel in YAML

```yaml
type: custom:energy-flow-card-by-lutarym
entities:
  pv: sensor.pv_leistung
  grid: sensor.netz_leistung
  battery: sensor.akku_leistung
  battery_soc: sensor.akku_ladestand
  heatpump: sensor.waermepumpe_leistung
  wallbox: sensor.wallbox_leistung
consumers:
  - entity: sensor.waschmaschine_leistung
    name: Waschmaschine
    icon: waschmaschine
```

### Entitäten

| Schlüssel | Bedeutung |
|---|---|
| `pv` | PV Leistung |
| `grid` | Netzleistung, positiv ist Bezug |
| `grid_import`, `grid_export` | Statt `grid`: zwei getrennte Sensoren |
| `battery` | Akkuleistung, positiv ist Entladen |
| `battery_charge`, `battery_discharge` | Statt `battery`: zwei getrennte Sensoren |
| `battery_soc` | Ladestand des Akkus in % |
| `battery_capacity` | Maximale Kapazität des Akkus in Wh oder kWh, z.B. Fronius `capacity_maximum`. Der Akku zeigt dann die gespeicherte Energie in kWh |
| `home` | Hausverbrauch. Leer: wird aus PV, Netz und Akku berechnet |
| `heatpump` | Leistung der Wärmepumpe |
| `wallbox` | Ladeleistung der Wallbox |
| `grid_import_energy` | Zählerstand Netzbezug in kWh (Energie, fortlaufend). Zeigt den Netzbezug seit dem Abrechnungsdatum |
| `grid_cost` | Optionaler Kosten-Sensor des Netzbezugs, zum Beispiel aus dem Energie-Dashboard bei dynamischem Tarif. Ersetzt kWh mal Arbeitspreis |
| `pv_secondary`, `grid_secondary`, `battery_secondary`, `home_secondary`, `heatpump_secondary`, `wallbox_secondary` | Optionale Zusatzzeile, beliebige Entität |

### Weitere Verbraucher

Bis zu sieben Einträge unter `consumers`, jeweils mit `entity`, `name`, `icon` und optional `color` (`#RRGGBB` oder `[r, g, b]`) und `position`. Ein Verbraucher bleibt sichtbar, wenn seine Entität ausfällt, und zeigt dann `n. v.`.

Statt `entity` kann ein Verbraucher einen Raum (`area`) nutzen. Die Karte zählt dann alle Leistungssensoren (W oder kW) des Raums zusammen: Sensoren, die im Raum stehen, und Sensoren, deren Gerät im Raum steht. Sensoren unter `exclude` werden ausgelassen, zum Beispiel ein Gesamtsensor, der sonst doppelt zählt. Nicht verfügbare Sensoren werden übersprungen. Name des Kreises: der Name des Raums. Sind beide gesetzt, gilt `entity`. Direkt unter dem Feld Raum listet der Editor jeden Leistungssensor des Raums mit seinem Wert, ausgeschlossene durchgestrichen. So ist doppelt Gezähltes leicht zu finden.

```yaml
consumers:
  - entity: sensor.waschmaschine_leistung
  - area: kueche
    exclude:
      - sensor.kueche_steckdose_gesamt
```
Symbole: `steckdose`, `waschmaschine`, `spuelmaschine`, `herd`, `kuehlschrank`, `computer`, `licht`, `auto`.

### Optionen

| Option | Standard | Bedeutung |
|---|---|---|
| `language` | `auto` | `auto`, `en`, `de`, `fr` oder `ja` |
| `theme` | `dunkel` | Farbschema: `auto`, `dunkel`, `hell`, `ha`, `oled`, `mitternacht`, `graphit`. `auto` folgt hell oder dunkel von Home Assistant, `ha` nimmt die Farben des aktiven Home Assistant Designs, `oled` reines Schwarz für OLED-Wandtablets, `mitternacht` Mitternachtsblau, `graphit` neutrales Grau. Die Farben von PV, Netz, Akku und Geräten bleiben in jedem Schema gleich |
| `demo` | `false` | Beispielwerte zum Ausprobieren |
| `show_names` | `true` | Namen über und unter den Kreisen anzeigen |
| `animate` | `true` | Animation zeigen |
| `animation_speed` | `1` | Faktor für die Animationsgeschwindigkeit, 0,25 bis 3 |
| `font_scale` | `1` | Faktor für alle Schriften, 0,7 bis 1,15 |
| `animation_style` | `striche` | Animation der Leitungen: `striche`, `punkte`, `perlen`, `lang`, `komet`, `morse`, `lauflicht`, `neon`, `puls`, `blitz` |
| `render_mode` | `auto` | Darstellung: `auto` (schonend auf Android), `full` (alle Effekte), `safe` (ohne Weichzeichner und Leuchtspur, max. 30 fps; hilft gegen flackernde Punkte auf manchen Android-Geräten) |
| `energy_saving` | `false` | Energiesparmodus: gleiche Optik mit allen Effekten, aber höchstens 15 Bilder je Sekunde. Spart Rechenleistung und Akku auf Tablets und Wandpanels |
| `battery_bar` | `true` | Akkusäule rechts, über die ganze Höhe der Karte. Der Fluss bleibt linksbündig, die Säule rechtsbündig |
| `battery_bar_animation` | `1` | Animation der Akkusäule, 0 bis 12: statisch, Wellen, Pulsieren, Blasen, Glitzer, sanft auffüllend, Schimmern, Blitz, Regen, Feuer, Matrix, Scanline, Herzschlag |
| `battery_bar_percent` | `true` | Prozent in der Akkusäule anzeigen |
| `battery_bar_width` | `22` | Breite der Akkusäule in % ihrer Höhe, 8 bis 80 |
| `battery_capacity_kwh` | `0` | Feste Kapazität des Akkus in kWh, falls keine Entität `battery_capacity` gesetzt ist |
| `max_power` | `10000` | Leistung in W, bei der die Striche am schnellsten laufen |
| `kw_threshold` | `1000` | Ab dieser Leistung in W wird in kW angezeigt |
| `min_flow` | `10` | Kleinere Leistung in W gilt als Stillstand |
| `grid_invert` | `false` | Vorzeichen von `grid` umkehren |
| `battery_invert` | `false` | Vorzeichen von `battery` umkehren |
| `billing_date` | | Abrechnungsdatum `JJJJ-MM-TT`. Nur Tag und Monat zählen: Jedes Jahr an diesem Tag beginnt ein neuer Abrechnungszeitraum. Die Karte zeigt Netzbezug und Kosten seit Beginn des laufenden Zeitraums |
| `price_per_kwh` | `0` | Arbeitspreis in ct/kWh |
| `base_fee_month` | `0` | Grundgebühr pro Monat, wird tageweise anteilig gerechnet |
| `heatpump_position`, `wallbox_position`, `position` eines Verbrauchers | automatisch | Platz rund um das Haus: `links_oben`, `oben`, `rechts_oben`, `rechts`, `rechts_unten`, `unten`, `links_unten`. Ohne Auswahl steht die Wärmepumpe oben, die Wallbox unten, die Verbraucher füllen die freien Plätze |
| `name_pv`, `name_grid`, `name_battery`, `name_home`, `name_heatpump`, `name_wallbox` | | Eigene Namen. Der Editor zeigt den Namen, der gerade in der Grafik steht. Feld leeren (`""`) für keine Beschriftung |

## Lizenz

GNU General Public License v3.0, siehe [LICENSE](LICENSE).
