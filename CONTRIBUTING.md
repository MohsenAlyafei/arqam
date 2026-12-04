# Contributing to Arqam

Thank you for helping. Arqam writes numbers as Arabic (and English) words, so every change is checked against the
rules of Arabic grammar and against the tests below.

## Reporting a problem

- **Wrong Arabic words:** use the "Wrong Arabic words" form. Give the number, the options and the words you
  expected, with a reference if you have one.
- **Bug or error:** use the "Bug report" form, with the call that fails.
- **A new feature, currency or unit:** use the "Feature request" form.
- **Anything else:** use the "Something else" form, or open a blank issue.

## Making a change

1. Fork the repository and make a branch.
2. Install: `npm install` (Node 20 or later for the tests; the library itself runs on Node 14.13 or later).
3. Make the change in `src/`. The files in `dist/` are built from it, and minified: `npm run build`. The build needs
   terser 5.51.4, a build tool only: `npm install --prefix ~/terser terser@5.51.4`, then `ARQAM_TERSER=~/terser npm run build`.
4. Run the tests: `npm test` (about 12 minutes), or `npm run test:quick` (about one minute) while you work.
5. Open a pull request. The same tests run on GitHub, and the pull request shows the result.

## The rules of the code

- **No change of words without a review.** If a change alters any words Arqam writes or reads, list the old and
  the new words in the pull request. The maintainer approves them before release.
- **Every fix comes with a test** that fails without the fix (`tests/arqamAR.test.js` for the engine,
  `tests/w2n.test.js` for the reader).
- **One place for each thing:** share code rather than copying it.
- **No dependencies:** Arqam runs on its own, on the user's device.
- **Each function starts with its comment block** (Purpose, Input, Returns), as in `src/arqamAR.js`.
- **UK English** in comments and documents.
- **One layout:** the library's source is laid out by Prettier with `.prettierrc.json` (120 characters a line). Run
  `node tools/format.js` before a pull request (it needs prettier 3, a tool only: `npm install --prefix ~/prettier
  prettier@3`, then `ARQAM_PRETTIER=~/prettier node tools/format.js`); `--check` lists any file that is not laid out.
  `src/arqamUnits.js` is built by `tools/build_units.js` and keeps its own table layout.

## Licence

By contributing, you agree that your work is published under the MIT licence of the project.
