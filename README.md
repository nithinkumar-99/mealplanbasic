# Meal Plan Basic

A browser-based meal planner: pick a week on the calendar, fill breakfast/lunch/dinner slots, keep a shopping list, and track daily calories. Optional AI features call Google Gemini when you supply an API key.

![Meal Planning Calendar](docs/screenshot.png)

## Built with

- Single-page HTML, CSS, and JavaScript (`mealplan-basic/index.html`)
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- Browser `localStorage` for profile, meals, shopping list, and calorie data
- Google Gemini API for optional meal generation and calorie estimates

## Run it

No build step. From the repo root:

1. Open `mealplan-basic/index.html` in a browser, or serve the folder locally:

```powershell
cd mealplan-basic
npx --yes serve -p 8765
```

2. Visit `http://localhost:8765`.
3. Complete the onboarding form (name, age, weight, height, daily calories). Data stays in that browser's local storage.

Verified by serving `mealplan-basic` with a local static server and walking through onboarding, calendar, weekly planning, shopping list, calorie tracker, and meal editing.

## Optional AI setup

AI buttons (weekly meal plan, single-meal suggestions, calorie estimates) need a Gemini API key. In `mealplan-basic/index.html`, find `GEMINI_API_KEY` and replace the placeholder `YOUR_GEMINI_API_KEY_HERE` with your key. Without a key, those flows show a prompt and the rest of the app still works. Do not commit a real key; a client-side page cannot keep one secret.

## How it is organized

```
mealplanbasic/
├── README.md
├── docs/screenshot.png
└── mealplan-basic/
    └── index.html    # UI, styles, and all app logic
```

Everything lives in one HTML file: onboarding, calendar, weekly meal grid, shopping list, calorie tracker, and modals. There is no backend in this repo.
