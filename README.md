<h1 align="center">mahinuss · 3D Portfolio</h1>

<p align="center">
  <a href="https://mohaimenur007.github.io/mahinuss.com/"><img src="https://img.shields.io/badge/live-mahinuss.com-e8473a?style=flat" alt="Live site: mahinuss.com"></a>
  <img src="https://img.shields.io/badge/three.js-r128-000000?style=flat&logo=three.js&logoColor=white" alt="three.js r128">
  <img src="https://img.shields.io/badge/HTML%20%2B%20CSS%20%2B%20JS-single%20file-0b221c?style=flat" alt="Single file">
</p>

<p align="center"><b>Scroll to fly across the Bengal delta. Each stop is a part of my work.</b></p>

<p align="center">
  <a href="https://mohaimenur007.github.io/mahinuss.com/">Live site</a> |
  <a href="#stops">Stops</a> |
  <a href="#run-it-locally">Run locally</a> |
  <a href="#edit-it">Edit</a> |
  <a href="#contact">Contact</a>
</p>

I'm a Computer Science and Engineering undergraduate at American International University-Bangladesh (AIUB) in Dhaka. I'm interested in machine learning and data science, and I'm doing research in both. This repository is my portfolio site.

A low-poly 3D model of the Bengal delta sits behind the page. As you scroll, the camera flies from one place to the next, and the card beside it explains that piece of work. A low-poly figure of me with a laptop stands on a stone plinth and turns its head to follow your cursor.

## Stops

| Stop | What it is | On the map |
| --- | --- | --- |
| About | Who I am and what I'm looking for | A low-poly me with a laptop on a stone plinth, under a red sun |
| Degree | B.Sc. in CSE, AIUB | Dhaka's skyline in a haze of PM2.5 |
| Maternal Health Risk Prediction | Data science research paper (ongoing) | A clinic with a low, moderate and high risk signal |
| Lostly | Team project: lost and found for all 64 districts | Pins across the land, one bag matched to its finder |
| FoodShare | Team project: food donation platform with five user roles | Five tin-roofed houses linked to a shared hub |
| Smart Building Monitoring System | Proposed HCI course project with four ESP32 controllers | A building, its four nodes and the guard room |
| Now | Machine learning research | The mangrove coast at the Bay of Bengal |
| Research in progress | PM2.5 in Dhaka, maternal health, mangrove aquaculture, smart building monitoring (proposed) | The whole delta from above |

## Built with

- One self-contained `index.html` with its HTML, CSS and JavaScript together
- [three.js](https://threejs.org) r128, loaded from cdnjs, so there is no build step
- Times New Roman for headings and Marker Felt Thin for body text, with [Patrick Hand](https://fonts.google.com/specimen/Patrick+Hand) from Google Fonts where Marker Felt isn't installed

- Post-processing from the three.js r128 examples (jsDelivr): auto-focus depth of field, bloom and FXAA

The scene is generated in code: hex tiles for the land, a river and the sea, towers, houses, mangroves on prop roots, boats, and the low-poly figure of me. The page opens with a drone-style flight down to the plinth. After that, the camera follows a smooth path through one stop per section, pauses at each one, banks slightly in the turns and shifts a little with the mouse. Clouds drift and cast moving shadows, a flock of birds circles overhead, fireflies glow over the mangroves and the river ripples. With "reduce motion" turned on in your system settings, these effects switch off.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Edit it

| To change | Edit in `index.html` |
| --- | --- |
| Text on the page | The sections inside `<main>` |
| Camera stops | The `stops` array in the script. There is one entry per section marked `data-stop`, in the same order, so add or remove both together |
| Places on the map | The positions `C`, `MH`, `L`, `F`, `SB`, `M` and `B` near the top of the script |
| Colours and fonts | The CSS variables in `:root` |

GitHub Pages publishes the `main` branch automatically, so a change goes live a minute or two after you push it.

## Contact

- Email: [mohaimenurrahmanmahin6883@gmail.com](mailto:mohaimenurrahmanmahin6883@gmail.com)
- LinkedIn: [mohaimenur-rahman-317b82251](https://www.linkedin.com/in/mohaimenur-rahman-317b82251/)
- GitHub: [Mohaimenur007](https://github.com/Mohaimenur007)

Open to data internships, entry-level roles and research collaborations.
