# Madinah Ziyarah guide

A phone-first, app-like guide for a Ziyarah visit to Madinah, in a single HTML page.

**Open it:** https://ammrlhkm.github.io/madinah-guide/

## What's inside

- **City map:** an illustrated, zoomable map of Madinah with Masjid an-Nabawi, Quba, Qiblatain, Uhud, al-Baqi, museums and the hotel, each with a drawn scene, distance and Google Maps directions. Zoomed in, the Haram shows its real outline, gates, courtyards and a walking route from the hotel.
- **Gate map:** all 42 building gates, the 300-series courtyard gates, the women's sections, the Rawdah and salam entrances, and the salam route.
- **Inside the old mosque:** zoom in to see the Rawdah and its pillars, the minbar, the four mihrabs, the blessed chamber, Fatimah's house, as-Suffah and the sites of the wives' rooms. Every item can be tapped.
- **History timeline:** 11 eras from 622 to 2010. Each highlights its footprint on the map and shows a drawing, the qibla wall, minbar and mihrab of the time.
- **Rituals:** duas in Arabic with transliteration, English, an optional Malay translation, the source of each, and longer versions where they exist.
- **Rawdah:** Nusuk permit steps and the men's and women's hours.
- **Places, prayer times and tips.**

## Install it on your phone

Open https://ammrlhkm.github.io/madinah-guide/ in the phone's browser:

- **iPhone (Safari):** tap Share, then **Add to Home Screen**.
- **Android (Chrome):** tap the menu (⋮), then **Install app** or **Add to Home screen**.

Once opened, it works offline, which helps with weak signal inside the Haram. Updates arrive the next time you open it online, after one reload. Directions still need data because they open Google Maps.

## Sources

- Mosque layout, gates, courtyard gates and women's sections: the official *Map of Al-Masjid An-Nabawi and Surrounding Courtyards*.
- Outlines of the mosque and of al-Baqi: © OpenStreetMap contributors (ODbL).
- Gate names: published gate guides (Life in Saudi Arabia, Madain Project).
- Hadith references are given beside each dua.

## Accuracy

This is a personal guide, not an official one. Rawdah hours and gate access change on site, so check the Nusuk app and the signs. Positions inside the old mosque, outlines of eras before 1849, and the Malay translations are approximate or unofficial: ask a trusted scholar if any wording matters to you. The pictures are drawings, not photographs.

## Running it

The app is `index.html`, plus `manifest.webmanifest`, `sw.js` (offline cache) and `icons/` for installing it. Open it in a browser, or serve the folder with any static server. GitHub Pages publishes the `main` branch from the repository root.
