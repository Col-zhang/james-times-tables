# James's maths practice

An interactive mental-maths practice app for James (ages ~11–12). Organised as
**subjects → levels**; each level just answers, scores, times, and emails the
result home. Open `index.html` in any browser, or visit the GitHub Pages site.

## Subjects & levels
- **Times tables** — multiplication mixed with matching division
  (Levels 1–5 from easy tables to a mixed challenge, plus Daily 10 and a custom set)
- **Addition & subtraction** — within 20, within 100, within 1000
- **Square numbers** — up to 10² and up to 12²

Each level remembers James's personal best (accuracy + time) on the device, and
emails a summary home after every finished set.

Single self-contained HTML file — no build step, works offline.

## How to add a new kind of practice
Everything is data-driven inside the `<script>` in `index.html`. Two steps:

1. **Write a generator.** A generator is a function returning a function that
   yields one question `{ text: 'display', answer: <number> }`. Examples live
   under the `QUESTION GENERATORS` banner (`genTimes`, `genAddSub`, `genSquares`).

   ```js
   function genHalves(maxN){
     return function(){ var n=2*(1+randInt(maxN)); return {text:'½ of '+n, answer:n/2}; };
   }
   ```

2. **Register a topic/level.** Add to the `TOPICS` array under the
   `TOPIC / LEVEL REGISTRY` banner:

   ```js
   {id:'halving', name:'Halving', blurb:'Halve even numbers',
    levels:[ {id:'h1', name:'Up to 50', desc:'Halve numbers to 50', count:20, gen:genHalves(25)} ]}
   ```

The quiz engine, scoring, best-score storage, and email reporting all work
automatically — no other changes needed. Commit and push; GitHub Pages rebuilds.

## Email reporting
After each finished level the app POSTs the result to a Google Apps Script web
app, which emails a summary home. The endpoint is the `REPORT_URL` constant near
the top of the script. Set it to `''` to disable email.
