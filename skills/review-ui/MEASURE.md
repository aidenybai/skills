# Measuring

Scripts for the rules in [RUBRIC.md](RUBRIC.md) that need a number. They use Playwright, because it can hold requests, throttle the CPU, and inject a script before the page's own code runs. Adapt them to the project's browser tooling if it has its own.

## Track layout shifts on every frame

The Layout Instability API misses two cases. It reports 0 when React replaces a skeleton with new nodes, and it drops shifts within 500 ms of input. This script records both the API's entries and the position of probe elements on every frame for 15 seconds.

Pick probes that exist in both the skeleton and the content, such as the page title, the main table, and the tab list. Add `data-probe` to any other element you want to track. Probes are keyed by selector and index, so a skeleton row swapped for a real row still counts as the same probe.

```js
// track-shifts.js
(() => {
  const probes = ["header", "nav", "main h1", "main table", "[role=tablist]", "[data-probe]"];
  const seen = new Map();
  const moves = [];
  const api = [];
  const start = performance.now();

  const sample = () => {
    for (const selector of probes) {
      document.querySelectorAll(selector).forEach((element, index) => {
        const rect = element.getBoundingClientRect();
        const box = [rect.x, rect.y + window.scrollY, rect.width, rect.height].map(Math.round);
        const key = `${selector}#${index}`;
        const previous = seen.get(key);
        if (previous && previous.some((value, i) => value !== box[i])) {
          moves.push({ ms: Math.round(performance.now() - start), key, from: previous, to: box });
        }
        seen.set(key, box);
      });
    }
    if (performance.now() - start < 15000) requestAnimationFrame(sample);
  };
  requestAnimationFrame(sample);

  new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
      api.push({ ms: Math.round(entry.startTime), value: entry.value, hadRecentInput: entry.hadRecentInput });
    }
  }).observe({ type: "layout-shift", buffered: true });

  window.__layout = { moves, api };
})();
```

```js
await page.addInitScript({ path: "track-shifts.js" });
await page.goto(url);
await page.waitForTimeout(15000);
const { moves, api } = await page.evaluate(() => window.__layout);
```

A clean run has an empty `moves` list and no `api` entries. Report each move with its time, probe, and the box before and after.

## Hold JavaScript, fonts, and the network

Hold the client bundles to see the paint before hydration. Hold fonts to see the fallback font. Throttle to see skeletons and slow paths.

```js
const hold = (ms) => (route) => setTimeout(() => route.continue(), ms);

await page.route("**/_next/static/chunks/**/*.js", hold(5000)); // paint before hydration
await page.route("**/*.{woff,woff2}", hold(4000));              // fallback font

const cdp = await page.context().newCDPSession(page);
await cdp.send("Emulation.setCPUThrottlingRate", { rate: 4 });
await cdp.send("Network.emulateNetworkConditions", {
  offline: false,
  latency: 2000,                        // Slow 3G
  downloadThroughput: (400 * 1024) / 8, // bytes per second
  uploadThroughput: (400 * 1024) / 8,
});
```

The chunk pattern matches only JavaScript, because Turbopack also serves CSS from `chunks/` and holding it would break the paint you are testing. Change the pattern to match the framework's bundle path. CPU throttling and network emulation through CDP work only in Chromium.

## Find horizontal overflow

Run this at every width in the test matrix. Elements inside a container that scrolls on purpose (a code block, a wide table wrapper) show up too, so check each result before you report it.

```js
const width = document.documentElement.clientWidth;
const pageScrolls = document.documentElement.scrollWidth > width;
const offenders = [...document.querySelectorAll("body *")]
  .filter((element) => {
    const rect = element.getBoundingClientRect();
    return rect.width > 0 && (rect.right > width + 0.5 || rect.left < -0.5);
  })
  .map((element) => element.outerHTML.slice(0, 120));
```

## Check touch targets

A target passes when points 22px from its center in each direction still hit it. This counts invisible hit areas made with padding or a pseudo-element. Scroll so the targets are in the viewport, because `elementFromPoint` returns `null` outside it.

```js
const selector = "a, button, input, select, textarea, [role=button], [tabindex]:not([tabindex='-1'])";
const small = [...document.querySelectorAll(selector)].filter((element) => {
  const rect = element.getBoundingClientRect();
  if (!rect.width || !rect.height || rect.bottom < 0 || rect.top > innerHeight) return false;
  const x = rect.x + rect.width / 2;
  const y = rect.y + rect.height / 2;
  const points = [[x - 22, y], [x + 21, y], [x, y - 22], [x, y + 21]];
  return points.some(([px, py]) => {
    const hit = document.elementFromPoint(px, py);
    return !hit || (hit !== element && !element.contains(hit));
  });
});
```

A target that fails because a neighbor's hit area covers it is an overlap. Report it as an overlap, not as a small target.

## Report numbers

Run each measurement at least 5 times on the branch and on the merge base, with the same data and the same conditions, and interleave the runs. Report the median. When timings are noisy, report counts instead: requests, renders, and DOM nodes.
