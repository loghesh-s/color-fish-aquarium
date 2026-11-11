# Reef & Fin: Color Fish Aquarium

A small aquarium website with an animated tank you can play with, a species guide and basic fish-care tips. Built with plain HTML, CSS and JavaScript, with no frameworks or build step.

## Features

- **Live tank:** fish swim around a canvas tank with swaying seaweed, light rays and a sandy floor. Feed them (they swim to food within reach), add a random fish or clear the tank.
- **Species guide:** cards for 9 species across coldwater, tropical and marine fish, each with water temperature, care level and a short description, with filters by type. Add any species straight into the tank from its card.
- **Care tips:** water quality, temperature, feeding and compatibility.
- Smooth on any screen: sharp on high-DPI displays, resizes with the window, and movement is frame-rate independent.

## Run it locally

The scripts are ES modules, so serve the folder instead of opening `index.html` directly:

```bash
git clone https://github.com/loghesh-s/color-fish-aquarium.git
cd color-fish-aquarium
python -m http.server 8000
```

Then open http://localhost:8000.

## Project structure

```
index.html        page layout: tank, species and care sections
css/base.css      colors, typography and layout
css/components.css  cards, buttons and other components
js/main.js        entry point
js/tank.js        canvas tank: drawing, fish movement and feeding
js/gallery.js     species cards and filters
js/data.js        species data
js/ui.js          navigation, scroll reveal and notifications
```

## License

MIT
