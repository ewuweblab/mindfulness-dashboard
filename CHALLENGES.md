# Mindfulness Dashboard — Learning Challenges

Five bite-sized challenges to get comfortable with how this project works.
Each one targets a specific skill used in the codebase.

---

## Challenge 1 — Wire Up the Streak Widget

**Skill: calling a function and displaying the result in the DOM**

`getDayStreak()` already exists in `js/streakOfDays.js` but it is never called.
Follow the same pattern used for `calculateAgeOf` at the bottom of `js/script.js`
to make the streak widget show a real number.

Steps:
1. Pick a start date in `"YYYY-MM-DD"` format (e.g. the day you started a habit).
2. In `js/script.js`, call `getDayStreak(startDate)` and store the result.
3. Query the `.streakOfDays` element and set its `textContent` to the result.

Expected result: the "Days of streaks" widget on the page shows an actual number.

---

## Challenge 2 — Wire Up the Days-Until-Event Widget

**Skill: passing a future date to a function and updating the DOM**

`getDaysUntilEvent()` in `js/daysTillEvent.js` is also never called.
Wire it up the same way you did in Challenge 1.

Steps:
1. Pick a future date for an event you care about (e.g. a holiday or birthday).
2. In `js/script.js`, call `getDaysUntilEvent(eventDate)` and store the result.
3. Query the `.daysUntilEvent` element and set its `textContent` to the result.

Expected result: the "Days until an Event" widget shows the correct countdown.

---

## Challenge 3 — Write a Console Unit Test for `getDayStreak`

**Skill: understanding how the existing unit test in `script.js` works**

Look at lines 12–17 in `js/script.js`. There is a simple unit test for
`calculateAgeOf` that logs the result to the console. Write the same style of
test for `getDayStreak`.

Steps:
1. Choose a start date you can verify mentally (e.g. exactly 7 days ago).
2. Call `getDayStreak(thatDate)` and `console.log` the result.
3. Open the browser DevTools console and confirm the number is correct.

**Bonus:** What happens if you pass today's date? What about a date in the future?

---

## Challenge 4 — Switch the Clock to 24-Hour Format

**Skill: reading and modifying logic inside an existing function**

Open `js/clock.js`. The clock currently converts hours to 12-hour AM/PM format
using two lines of logic (lines 27–29). Remove that conversion so the clock
shows hours from 0 to 23 instead, and hide the AM/PM label.

Steps:
1. Remove or comment out the AM/PM assignment (`gotAmOrPm = ...`) and the
   12-hour conversion (`gotHours = gotHours % 12 || 12`).
2. In `index.html`, remove or hide the `<span class="amOrPm">` element.

Expected result: the clock shows times like `14:05:32` instead of `02:05:32 PM`.

---

## Challenge 5 — Add a Static "Quote of the Day" Widget

**Skill: adding a new bento card to the HTML layout**

The bento grid in `index.html` has five `<section>` cards. Add a sixth card
that displays a motivational quote as plain static text — no JavaScript needed.

Steps:
1. In `index.html`, copy one of the existing `<section class="bento-item">`
   blocks and paste it after the last one.
2. Replace the inner content with a `<blockquote>` (or just a `<p>`) containing
   a short quote of your choice.
3. Open the page and confirm the new card appears in the grid.

**Bonus:** Give the new card a unique background colour by adding a rule like
`.feature-4 { background-color: #fef9c3; }` in `css/bentoLayout.css` and
adding `feature-4` to the section's class list.
