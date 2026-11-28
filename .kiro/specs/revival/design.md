# Design: revival

## Summary
- Repository: `shannonmoeller/handlebars-layouts` (https://github.com/shannonmoeller/handlebars-layouts)
- Time of death: 2018-01-20T22:36:38.000Z (last commit on `master`)
- Verdict: Fossilized, revivability score 0/100
- Findings: 21; revival tasks: 22
- Evidence fetched at 2026-11-28T22:25:47.734Z (engine 0.0.0)

## Verification commands
- Package manager: npm
- Install: `npm install --no-audit --no-fund`
- Test: `npm test`

## Baseline
Task 1 gets the existing test suite green on Node.js 24. Kiro records the result here when that task is done; every later task keeps this test count or explains the change.
- Test count: 17 mocha tests (6 in `test/handlebars-layouts.spec.js`, 11 in `test/handlebars-layouts.e2e.js`), all passing on Node.js 24. `test/express.js` is a manual demo server, not a test.
- First failure before the change: `npm install` ran `prepublish` (`gulp build`), and gulp 3 crashed on Node.js 24 with `ReferenceError: primordials is not defined` (graceful-fs 3 via vinyl-fs 0.3). vinyl-fs 1 (used by the e2e test) fails the same way.
- Toolchain changes:
  - Removed the gulp 3 pipeline (`gulpfile.js`, `gulp`, `gulp-eslint`, `gulp-istanbul`, `gulp-mocha`, `gulp-prettify`, `jshint-stylish`).
  - `npm test` now runs `c8 --reporter=lcov --reporter=text mocha "test/*.{e2e,spec}.js"`: the same test glob and spec reporter as `gulp test`; c8 (^12) replaces gulp-istanbul and still writes `coverage/lcov.info` for `npm run report`. Added `mocha` ^11.7.0 and `c8` ^12.0.0.
  - `gulp build` became `npm run build` (`browserify index.js --standalone handlebars-layouts -o dist/handlebars-layouts.js`, same options). It runs from `prepublishOnly` instead of `prepublish`, so it no longer runs on every `npm install`.
  - The lint step (gulp-eslint 0.14) is not part of `npm test` any more. It only printed results and never failed the build. `.eslintrc` is kept for a later ESLint setup.
  - `vinyl-fs` ^1.0.0 -> ^3.0.3 (test-only dependency of the e2e test), the smallest major that loads on Node.js 24. vinyl-fs 4 also loads but its streamx-based `src` re-throws the error that the "should throw an error if partial is not registered" test expects to catch, so the move to 4 was left to task 19. With through2 5 (readable-stream 4, task 18) the error reaches the test's handler and vinyl-fs 4 passes.
  - No library source and no test changed.

## Node.js target
The repository declares an end-of-life Node.js release. The revival targets Node.js 24.
- Evidence: Declared in engines.node: >= 0.10 (GitHub, https://github.com/shannonmoeller/handlebars-layouts/blob/50b533b0c02b47d57a6ee4f81531c9e52213b10c/package.json)
- Evidence: Node.js 0.10 end of life: Node.js 0.x and io.js 1-3 reached end of life by 2016; endoflife.date lists Node.js 4 and later (endoflife.date, https://endoflife.date/nodejs)

## Replacement decisions
| Package | Finding | Decision |
|---|---|---|
| babel-eslint | deprecated-dependency:babel-eslint | Remove without replacement. It was added in 91b2f12 but never set as `parser` in `.eslintrc` (or anywhere else), and the code is plain ES5 that ESLint's default parser handles. The maintained successor `@babel/eslint-parser` would also go unused, since the code has no Babel config. Task 1 already took the gulp-eslint lint step out of `npm test`. |
| consolidate | deprecated-dependency:consolidate | Upgrade to `consolidate@^1.0.4`, the maintained line that the deprecation message itself points to (maintained by Forward Email/ladjs). `consolidate.handlebars` keeps the same API, so `test/express.js` (the manual demo server) needs no change. This also does task 9. |

## Task notes
- Task order: task 5 (handlebars) ran before task 4 (consolidate). consolidate 1.x declares the optional peer `handlebars@^4.7.6`, and npm refuses to install it next to handlebars 3.x.
- Task 5, handlebars `~3.0` -> `^4.7.10`: this is a major jump, and it is the only fix. GHSA-765h-qjxv-5f44 and GHSA-f2jv-r9rf-7988 are fixed only in 4.7.7, GHSA-9prh-257w-9277 only in 4.0.0, and GHSA-p8wg-vrv2-v86f (affects every release from 3.0.0) only in 4.7.10, so 4.7.10 is the smallest version that fixes all of them. This also does task 17.
- Handlebars 4.0 changed `../` scoping: block helpers that call `options.fn(this)` without changing the context no longer add a depth level. Two e2e fixtures (`test/fixtures/templates/embed.html`, `hash.html`) used `{{../../x}}` inside `{{#content}}` within `{{#each}}`. Under Handlebars 4 the same lookup is written `{{../x}}`. The fixtures were updated, and the expected output files and assertions are unchanged. Library source is unchanged.
