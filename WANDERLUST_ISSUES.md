# Wanderlust-SPA: 20 Issues (copy-paste ready)

**How to use:** For each issue, create a **New issue** on GitHub, paste the **Title**, paste the description block into the body, then add the labels shown.

**Before the event:**
- Create labels `easy`, `medium`, `hard` (and use `good first issue` on easy ones).
- Do **Issue 13 (refactor)** yourself first, or mark it as the first task, so other contributors don't all collide in one `App.js`.
- File names below (`src/App.js`, `src/App.css`, etc.) are guesses. Adjust them to match your repo.

---

# 🟢 EASY (7)

## Issue 1
**Title:** Show a "No destinations found" message when search has no results
**Labels:** `easy`, `good first issue`

```md
## Description
When a user searches for a destination that doesn't exist, the page shows nothing. Add a friendly message so users know the search worked but found no matches.

## Tasks
- [ ] Check if the filtered destinations list is empty
- [ ] Show a message such as "No destinations found. Try a different search."
- [ ] Style the message so it is centered and easy to read

## Acceptance Criteria
- [ ] Searching "xyz" shows the message
- [ ] The message disappears as soon as matching results appear
- [ ] The message looks fine on mobile and desktop
- [ ] No console errors

## Hints
Use conditional rendering (`filtered.length === 0 && ...`).

## Files likely involved
`src/App.js`, `src/App.css`
```

## Issue 2
**Title:** Add a clear (✕) button to the search bar
**Labels:** `easy`, `good first issue`

```md
## Description
Users currently have to delete search text manually. Add a small ✕ button inside the search bar that clears the search in one click.

## Tasks
- [ ] Show the ✕ button only when the search input has text
- [ ] Clicking it clears the input and shows all destinations again
- [ ] Style the button so it sits neatly inside the search bar

## Acceptance Criteria
- [ ] The button is hidden when the input is empty
- [ ] Clicking it resets the search and shows all cards
- [ ] The input keeps focus after clearing (nice to have)
- [ ] Works on mobile and desktop

## Files likely involved
`src/App.js` (or search component), `src/App.css`
```

## Issue 3
**Title:** Add 6 new destinations to the list
**Labels:** `easy`, `good first issue`

```md
## Description
Wanderlust currently features 12 destinations. Add 6 more so users have more places to explore. This is a data-only task and needs no new logic.

## Suggested destinations
Rome, Singapore, Sydney, Maldives, Santorini, Kerala Backwaters (or choose your own!)

## Tasks
- [ ] Add 6 new destination objects following the existing format
- [ ] Include image, description, rating and category for each
- [ ] Use free-to-use images (e.g. Unsplash) and keep file sizes small

## Acceptance Criteria
- [ ] All 6 new cards render correctly
- [ ] Images load and are not broken
- [ ] Each description is 1 to 2 sentences, with no spelling mistakes
- [ ] Search finds the new destinations
- [ ] No duplicate destinations

## Files likely involved
Wherever the destinations array lives (e.g. `src/App.js` or `src/data/destinations.js`)
```

## Issue 4
**Title:** Display ratings as star icons instead of plain numbers
**Labels:** `easy`

```md
## Description
Ratings are currently shown as numbers. Show them as stars (★★★★☆) so they're easier to read at a glance.

## Tasks
- [ ] Create a small `StarRating` component that takes a rating number as a prop
- [ ] Render full, half (optional) and empty stars
- [ ] Use it on every destination card

## Acceptance Criteria
- [ ] A rating of 4 shows 4 filled and 1 empty star
- [ ] Decimal ratings (e.g. 4.5) are handled sensibly (rounded or half star)
- [ ] The numeric rating is still available (e.g. next to the stars or as a tooltip)
- [ ] Looks consistent across all cards

## Files likely involved
New `src/components/StarRating.js`, card component, `src/App.css`
```

## Issue 5
**Title:** Add a footer to the website
**Labels:** `easy`, `good first issue`

```md
## Description
The site has no footer. Add one with the project name, a short tagline, and useful links.

## Tasks
- [ ] Create a `Footer` component
- [ ] Include: "Wanderlust 🌍", a tagline, a link to the GitHub repo, and the current year
- [ ] Style it to match the site's theme

## Acceptance Criteria
- [ ] The footer appears at the bottom of the page on all screen sizes
- [ ] Links open correctly (GitHub link opens in a new tab)
- [ ] The year is generated with `new Date().getFullYear()`, not hard-coded
- [ ] It doesn't overlap or cover other content

## Files likely involved
New `src/components/Footer.js`, `src/App.js`, `src/App.css`
```

## Issue 6
**Title:** Fix card image sizing and add proper alt text
**Labels:** `easy`

```md
## Description
Destination images may appear stretched or uneven when image sizes differ, and screen readers can't describe them without alt text. Make images consistent and accessible.

## Tasks
- [ ] Give all card images the same height with `object-fit: cover`
- [ ] Add meaningful `alt` text to every `<img>` (e.g. "Beach in Goa, India")
- [ ] Check cards at mobile, tablet and desktop widths

## Acceptance Criteria
- [ ] All card images are the same size with no stretching
- [ ] Every image has descriptive alt text (not "image" or empty)
- [ ] Layout doesn't break at 320px width
- [ ] No layout shift when images load (nice to have)

## Files likely involved
Card component, `src/App.css`
```

## Issue 7
**Title:** Update page title, favicon and meta description
**Labels:** `easy`, `good first issue`

```md
## Description
The browser tab still shows the Create React App defaults. Give Wanderlust its own identity.

## Tasks
- [ ] Change the `<title>` to "Wanderlust | Discover Amazing Destinations"
- [ ] Replace the default favicon with a travel-themed icon (🌍 or custom)
- [ ] Update the meta description in `public/index.html`
- [ ] Update `manifest.json` name and short_name

## Acceptance Criteria
- [ ] The browser tab shows the new title and icon
- [ ] No "React App" text remains in `public/index.html` or `manifest.json`
- [ ] The favicon displays correctly after a hard refresh

## Files likely involved
`public/index.html`, `public/manifest.json`, `public/favicon.ico`
```

---

# 🟡 MEDIUM (7)

## Issue 8
**Title:** Add category filter buttons (Beach, Heritage, Hill Station, City)
**Labels:** `medium`

```md
## Description
Users should be able to filter destinations by category using clickable buttons, in addition to searching.

## Tasks
- [ ] Add category buttons: All, Beach, Heritage, Hill Station, City (adjust to match your data)
- [ ] Track the selected category with `useState`
- [ ] Use `.filter()` to show only matching destinations
- [ ] Highlight the active button

## Acceptance Criteria
- [ ] Clicking a category shows only destinations in that category
- [ ] "All" shows everything
- [ ] Category filter works together with the search box
- [ ] The active category button is visually highlighted
- [ ] Shows the "No destinations found" message when nothing matches

## Files likely involved
`src/App.js`, new `src/components/CategoryFilter.js`, `src/App.css`
```

## Issue 9
**Title:** Add a sort dropdown (by rating or name)
**Labels:** `medium`

```md
## Description
Let users sort destinations to find the best-rated or browse alphabetically.

## Tasks
- [ ] Add a dropdown with: Default, Rating (high to low), Name (A to Z)
- [ ] Store the sort option in state
- [ ] Sort a copy of the array (don't mutate the original data!)

## Acceptance Criteria
- [ ] Each sort option reorders the cards correctly
- [ ] Sorting works together with search and category filter
- [ ] Choosing "Default" restores the original order
- [ ] The original destinations array is never mutated

## Hints
Use `[...array].sort(...)` instead of `array.sort(...)`.

## Files likely involved
`src/App.js`, `src/App.css`
```

## Issue 10
**Title:** Add a dark mode toggle
**Labels:** `medium`

```md
## Description
Add a button that switches the site between light and dark themes.

## Tasks
- [ ] Add a toggle button (🌙 / ☀️) to the navbar
- [ ] Store the current theme in state
- [ ] Apply the theme with a CSS class or CSS variables
- [ ] Style navbar, cards, search bar, buttons and footer for dark mode

## Acceptance Criteria
- [ ] Clicking the toggle switches the whole page theme
- [ ] Text remains readable in both modes (good contrast)
- [ ] No elements are left with light-only colors in dark mode
- [ ] Works on mobile and desktop

## Files likely involved
`src/App.js`, `src/App.css` (or `index.css`)
```

## Issue 11
**Title:** Show destination details in a modal when a card is clicked
**Labels:** `medium`

```md
## Description
Clicking a destination card should open a popup (modal) with more details: bigger image, full description, rating, category, and best time to visit.

## Tasks
- [ ] Create a `DestinationModal` component
- [ ] Track the selected destination in state
- [ ] Add extra fields (e.g. `bestTime`) to the data for at least 3 destinations
- [ ] Add a close button (✕)

## Acceptance Criteria
- [ ] Clicking a card opens the modal with that destination's info
- [ ] The modal closes via the ✕ button, clicking outside, and the Esc key
- [ ] Background scrolling is disabled while the modal is open
- [ ] Looks good on mobile

## Files likely involved
New `src/components/DestinationModal.js`, `src/App.js`, `src/App.css`
```

## Issue 12
**Title:** Add a favorites (♥) feature with a counter in the navbar
**Labels:** `medium`

```md
## Description
Let users mark destinations as favorites and see how many they've saved.

## Tasks
- [ ] Add a ♥ button to each card that toggles favorite status
- [ ] Store favorite destination ids in state
- [ ] Show the favorites count in the navbar (e.g. "♥ 3")
- [ ] Add a "Show favorites only" toggle or filter

## Acceptance Criteria
- [ ] Clicking ♥ toggles filled/empty instantly
- [ ] The navbar counter updates correctly when adding and removing
- [ ] "Favorites only" view shows just the saved destinations
- [ ] Shows a helpful message if there are no favorites yet
- [ ] Clicking ♥ does not open the details modal (if Issue 11 is done)

## Files likely involved
`src/App.js`, card component, navbar, `src/App.css`
```

## Issue 13
**Title:** Refactor: move data to its own file and split the UI into components
**Labels:** `medium`
**Note for maintainer:** Do this first, or assign it to someone before the others start.

```md
## Description
Most of the code lives in one file, which makes it hard to read and causes merge conflicts when many people contribute. Split it into small, reusable components.

## Tasks
- [ ] Move the destinations array to `src/data/destinations.js`
- [ ] Create components: `Navbar`, `SearchBar`, `DestinationCard`, `DestinationList`
- [ ] Pass data via props
- [ ] Keep all existing behavior exactly the same

## Acceptance Criteria
- [ ] The app looks and behaves identically to before
- [ ] No component file is longer than about 80 lines
- [ ] Each component is in its own file under `src/components/`
- [ ] No unused imports or console warnings
- [ ] README has a short "Project Structure" section

## Files likely involved
`src/App.js`, new files in `src/components/` and `src/data/`
```

## Issue 14
**Title:** Improve search: case-insensitive and match category and description
**Labels:** `medium`

```md
## Description
Search should feel smarter. It should work regardless of capitalization and also match category and description text, not only the name.

## Tasks
- [ ] Make the search case-insensitive
- [ ] Trim extra spaces from the query
- [ ] Match against name, category and description
- [ ] (Bonus) Highlight the matched text in the results

## Acceptance Criteria
- [ ] "goa", "GOA" and "Goa" return the same results
- [ ] Searching "beach" returns beach destinations like Goa and Bali
- [ ] Searching with extra spaces ("  paris  ") still works
- [ ] Empty search shows all destinations

## Files likely involved
`src/App.js` (filter logic)
```

---

# 🔴 HARD (6)

## Issue 15
**Title:** Persist favorites using localStorage
**Labels:** `hard`
**Depends on:** Issue 12

```md
## Description
Favorites disappear on page refresh. Save them in the browser so they persist.

## Tasks
- [ ] Save favorites to `localStorage` whenever they change
- [ ] Load saved favorites when the app starts
- [ ] Handle empty or corrupted data safely (try/catch around `JSON.parse`)
- [ ] Use `useEffect` for syncing (consider a small `useLocalStorage` custom hook)

## Acceptance Criteria
- [ ] Favorites remain after a page refresh and after closing the tab
- [ ] The app doesn't crash if localStorage is empty or has invalid data
- [ ] The navbar counter is correct on load
- [ ] Removing a favorite also updates localStorage

## Files likely involved
`src/App.js`, optional `src/hooks/useLocalStorage.js`
```

## Issue 16
**Title:** Add React Router with a dedicated page for each destination
**Labels:** `hard`

```md
## Description
Give each destination its own page and URL (e.g. `/destination/paris`) so users can share links and use the browser's back button.

## Tasks
- [ ] Install and set up `react-router-dom`
- [ ] Routes: `/` (home) and `/destination/:id` (details)
- [ ] Create a `DestinationDetails` page
- [ ] Clicking a card navigates to its details page
- [ ] Add a "Back to all destinations" link
- [ ] Add a 404 page for unknown routes

## Acceptance Criteria
- [ ] Opening `/destination/paris` directly in the browser works
- [ ] The browser back and forward buttons work correctly
- [ ] An invalid id shows a friendly "Destination not found" page
- [ ] Search/filter state is not broken when returning home
- [ ] No console errors or warnings

## Files likely involved
`src/index.js`, `src/App.js`, new `src/pages/` files, `package.json`
```

## Issue 17
**Title:** Add a live weather widget to destination details
**Labels:** `hard`
**Depends on:** Issue 11 or Issue 16

```md
## Description
Show the current weather for a destination on its details view using the free Open-Meteo API (no API key needed).

## Tasks
- [ ] Add `lat` and `lon` to each destination's data
- [ ] Fetch current weather with `fetch` inside `useEffect`
- [ ] Display temperature and a simple weather description or icon
- [ ] Handle loading and error states

## Acceptance Criteria
- [ ] Weather loads and displays for at least 5 destinations
- [ ] A "Loading..." state shows while fetching
- [ ] A friendly error message shows if the request fails
- [ ] No API keys are committed to the repo
- [ ] Switching destinations doesn't show stale data

## Useful link
https://open-meteo.com/en/docs

## Files likely involved
New `src/components/WeatherWidget.js`, destinations data file
```

## Issue 18
**Title:** Add unit tests with React Testing Library
**Labels:** `hard`

```md
## Description
The project has no meaningful tests. Add tests so future changes don't break existing features.

## Tasks
- [ ] Write at least 5 tests using React Testing Library (included with Create React App)
- [ ] Cover: the app renders destination cards, search filters results, "no results" message appears, category filter works, favorite toggle works (if implemented)
- [ ] Add a "Running Tests" section to the README

## Acceptance Criteria
- [ ] `npm test -- --watchAll=false` passes with 5 or more tests
- [ ] Tests don't depend on each other
- [ ] Tests use accessible queries (`getByRole`, `getByText`, etc.)
- [ ] No tests are skipped or commented out

## Files likely involved
`src/App.test.js`, other `*.test.js` files
```

## Issue 19
**Title:** Deploy the site and add a GitHub Actions CI workflow
**Labels:** `hard`

```md
## Description
Make Wanderlust publicly viewable online and automatically check every pull request.

## Tasks
- [ ] Deploy using GitHub Pages, Netlify or Vercel
- [ ] Add the live link to the top of the README
- [ ] Create `.github/workflows/ci.yml` that runs on pull requests: install, test, build
- [ ] Add a CI status badge to the README

## Acceptance Criteria
- [ ] The live site loads and works correctly (including after refresh)
- [ ] The workflow runs automatically on every PR
- [ ] A failing build or test shows a red check on the PR
- [ ] The README documents how deployment works

## Hints
For GitHub Pages, add `"homepage"` in `package.json` and use the `gh-pages` package.

## Files likely involved
`.github/workflows/ci.yml`, `package.json`, `README.md`
```

## Issue 20
**Title:** Accessibility audit and improvements
**Labels:** `hard`

```md
## Description
Make Wanderlust usable for everyone, including keyboard and screen reader users.

## Tasks
- [ ] Run a Lighthouse accessibility audit and note the score
- [ ] Make all interactive elements keyboard accessible (Tab, Enter, Esc)
- [ ] Add `aria-label`s to icon-only buttons (♥, ✕, theme toggle)
- [ ] Ensure visible focus outlines on buttons, links and inputs
- [ ] Check color contrast in light and dark mode
- [ ] Use semantic HTML (`<nav>`, `<main>`, `<footer>`, `<button>`)

## Acceptance Criteria
- [ ] Lighthouse accessibility score is 90 or above
- [ ] The whole app can be used with the keyboard only
- [ ] All icon buttons have accessible names
- [ ] Focus is clearly visible on every interactive element
- [ ] The PR description includes before and after Lighthouse scores

## Files likely involved
Most component files and `src/App.css`
```

---

## ✅ Quick checklist before submitting
- [ ] Repo is public
- [ ] LICENSE (MIT), README, CONTRIBUTING.md are on `main`
- [ ] 10 to 25 issues created, each with `easy` / `medium` / `hard`
- [ ] Setup tested from a fresh clone in under 30 minutes
