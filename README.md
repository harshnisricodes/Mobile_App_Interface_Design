# Leaf: Mobile App UI Design

A mobile app interface concept for **Leaf**, a plant-care reminder app. The project focuses on layout, spacing, usability and interaction flow: a clean, intuitive experience designed as three connected screens.

> **Note:** This is a concept project. The plants, dates and amounts are example content, and the design has not been tested with real users.

## Screens

| 1. Today | 2. Plant detail | 3. Add a plant |
|---|---|---|
| ![Today screen](screenshots/01-today.png) | ![Plant detail screen](screenshots/02-plant-detail.png) | ![Add a plant screen](screenshots/03-add-plant.png) |

Overview of all three screens: [`screenshots/00-overview.png`](screenshots/00-overview.png)

## The idea

The app answers one question as soon as it opens: **what does my plant need today?**

- **Today:** a summary card ("3 plants are thirsty today") with progress, a checklist of tasks with one-tap check buttons, and a preview of tomorrow.
- **Plant detail:** a hero illustration, key facts as tiles (water, light, next water), a care schedule and one main action, "Mark as watered".
- **Add a plant:** a "Step 1 of 3" progress bar, a labelled search field, selectable results and a single Continue button.

## Interaction flow

```
Today ──tap a task's check──▶ task marked done, progress updates
  │
  ├──tap a plant row──▶ Plant detail ──Mark as watered──▶ back to Today
  │
  └──tap Add tab──▶ Add a plant (Step 1 of 3) ──Continue──▶ next steps
```

## Design decisions

| Area | Decision |
|---|---|
| Layout | Single column, 20 px side margins on every screen |
| Spacing | 4/8 px scale; related items sit closer than unrelated ones |
| Containers | White cards on a soft off-white background |
| Navigation | Four labelled bottom tabs within thumb reach |
| Primary action | 56 px full-width button at the bottom of the screen |
| Icons | One stroke style (1.8 px, round caps) |

### Colour

| Token | Value | Use |
|---|---|---|
| Green | `#1F4D3A` | Brand, main buttons |
| Lime | `#C8E86B` | Progress and confirmation only |
| Mint | `#E4EFDC` | Icon tiles, selected state |
| Mist | `#F6F7F3` | Screen background |
| Ink | `#17211B` | Body text |

### Typography

[Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) loaded from Google Fonts, with system sans-serif fallbacks. Screen titles are 30 px / 800, section headings 18 px / 700, item names 16 px, supporting text 14 px.

## Usability and accessibility

- All buttons and tabs are at least 44 × 44 px.
- Text contrast is above 4.5:1, including grey supporting text.
- State is never shown by colour alone: done tasks have a checkmark and strike-through, and the selected plant has a tick.
- Icon-only buttons have accessible labels, and the search field has a visible label.
- Reduced-motion preference is respected (no animations are used).

## Files

```
.
├── index.html                 # The three screens (HTML + CSS, no JavaScript)
├── Leaf_App_Case_Study.pdf    # Full case study
├── screenshots/
│   ├── 00-overview.png
│   ├── 01-today.png
│   ├── 02-plant-detail.png
│   └── 03-add-plant.png
└── README.md
```

## Run it locally

No build step or dependencies are needed. Download or clone the repository and open `index.html` in a browser. The screens are static, so buttons do not navigate yet.

## Publish with GitHub Pages

1. Push the files to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. The page will be available at `https://<your-username>.github.io/<repo-name>/`.

## Case study

The full write-up covers the problem, users and goals, interaction flow, layout and spacing decisions, the visual system, accessibility, and next steps: [`Leaf_App_Case_Study.pdf`](Leaf_App_Case_Study.pdf).

## Next steps

- Link the screens into a tap-through prototype.
- Add a Plants list, empty and error states, and a dark mode.
- Run a five-person task test (mark a task done, find when to feed the Monstera, add a plant) and measure task time and errors.

## Tech

HTML5 and CSS3 only: CSS custom properties, flexbox and an SVG icon sprite.

