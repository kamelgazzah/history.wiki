
# Timeline of Dominant Powers

Welcome to the wiki for the **Timeline of Dominant Powers** project, an interactive tool to explore the history of empires and powers throughout time.



## Table of Contents

1. [[Introduction](https://chatgpt.com/c/695e8dbe-3378-8332-a7c4-28fefbb8a59a#introduction)](#introduction)
2. [[Overview](https://chatgpt.com/c/695e8dbe-3378-8332-a7c4-28fefbb8a59a#overview)](#overview)
3. [[JSON Data](https://chatgpt.com/c/695e8dbe-3378-8332-a7c4-28fefbb8a59a#json-data)](#json-data)
4. [[Usage](https://chatgpt.com/c/695e8dbe-3378-8332-a7c4-28fefbb8a59a#usage)](#usage)
5. [[Conventions and Style](https://chatgpt.com/c/695e8dbe-3378-8332-a7c4-28fefbb8a59a#conventions-and-style)](#conventions-and-style)
6. [[Contributions](https://chatgpt.com/c/695e8dbe-3378-8332-a7c4-28fefbb8a59a#contributions)](#contributions)
7. [[Licenses and Credits](https://chatgpt.com/c/695e8dbe-3378-8332-a7c4-28fefbb8a59a#licenses-and-credits)](#licenses-and-credits)



## Introduction

This project allows you to **visualize the evolution of global and regional powers over time**. It is designed to be:

* **Educational**: see the periods of domination by each empire.
* **Interactive**: hover over the bars to see exact dates.
* **Multilingual**: French, English, and Arabic.
* **Modular**: easily add new areas or civilizations via JSON files.



## Overview

* **Main Chart**: horizontal or vertical timeline of dominant powers.
* **Dropdown “Area”**: choose a region or country (e.g., World, Tunisia, Algeria, Morocco, etc.).
* **Language Switch**: change between French, English, and Arabic.
* **Tooltips**: display the exact period of domination.
* **Colors**: each empire or power has a distinct color to distinguish periods.



## JSON Data

* Each JSON file corresponds to a **geographical area** (`world.json`, `tunisia.json`, `algeria.json`, etc.).
* **Typical structure**:

```json
{
  "languages": ["fr", "en", "ar"],
  "titles": {
    "fr": {"x": "Années","y": "Puissance","heading": "Puissances mondiales dominantes à travers l’histoire"},
    "en": {"x": "Years","y": "Power","heading": "World Dominant Powers Throughout History"},
    "ar": {"x": "السنوات","y": "القوة","heading": "القوى العالمية المهيمنة عبر التاريخ"}
  },
  "ui": {
    "fr": {"from": "De","to": "à"},
    "en": {"from": "From","to": "to"},
    "ar": {"from": "من","to": "إلى"}
  },
  "powers": [
    {"id":"empire_id","start":-3500,"end":-2300,"type":"dynasty","name":{"fr":"Nom FR","en":"Name EN","ar":"الاسم AR"},"color":"#hexcolor"}
  ]
}
```

* **start / end**: start and end year of the empire.
* **type**: dynasty, invasion, colonization, etc.
* **name**: multilingual.
* **color**: optional, otherwise default color is used.

---

## Usage

1. Clone the project or download the ZIP.
2. Open `index.html` in a modern browser.
3. Choose an area from the dropdown menu.
4. Hover over bars to see exact dates.
5. Change the language using the switch buttons.

**Technical notes**:

* The dropdown modifies the URL using `?area=zone` to save the selection.
* Power colors can be customized in the JSON files.
* Partial control periods or invasions use special styles.



## Conventions and Style

* Each power has its **own distinct bar**.
* Areas partially controlled by an empire are noted in parentheses (e.g., `Eastern Algeria`).
* Temporary invasions or occupations use **hatched styles** or specific colors.
* Timelines are **ordered by start date**.
* Spacing between bars is reduced to show more powers.



## Contributions

You can contribute by:

* Proposing new geographical areas.
* Adding new empires or missing periods.
* Improving the graphical interface or interactions.
* Correcting or enriching historical data.

**How to contribute**:

1. Fork the project on GitHub.
2. Create a branch for your changes.
3. Submit a pull request with your additions.

**Contributor**: **Kamel El Gazzah (Aka Kemal Al Gazzah)**



## Licenses and Credits

* Project is under the **MIT License**.
* Uses **Chart.js** for rendering charts.
* Historical data is based on publicly available sources and reliable references.

**Suggested references**:

* [[Wikipedia – History of Civilizations](https://en.wikipedia.org/wiki/History_of_civilization)](https://en.wikipedia.org/wiki/History_of_civilization)
* [[Chart.js Documentation](https://www.chartjs.org/docs/latest/)](https://www.chartjs.org/docs/latest/)
* [Historical sources for each country/empire included in the JSON]



