# T234 Graduate Phonology presentation v2

[Live slides](https://yangyang-shengming.github.io/vowel-harmony/) · [English script](https://yangyang-shengming.github.io/vowel-harmony/?view=script)

This folder contains Simon Yang’s eight-slide English web talk on Hungarian vowel harmony in Taiwanese place names, adapted from the v4 squib. The site is a standalone HTML file with inline CSS, SVG and JavaScript. It works on GitHub Pages and from a local copy. There are no packages, network dependencies or build commands.

## Editing the talk

- Open `index.html`. Its eight sections inside `#stage` contain the slide layouts. The `talk` array supplies the English titles, short sources, verbatim script and target durations. Each `parts` item is a pair of seconds and spoken text. Keep `SCRIPT.md` in sync with the array.
- The 16 spoken paragraphs contain 477 words. The target is 6 minutes 27 seconds at about 80 words per minute plus 30 seconds of pauses. This is a plan for rehearsal. No human delivery has been timed. The limit is 7 minutes. The author records the talk. The public site contains no voice recording, participant name or personal files.
- Each paragraph corresponds to one visual state. Indexing starts at zero in the code. The URL uses one-based numbers, e.g. `#6-3` for the winning OT candidate. The functions `setPart`, `show` and `recalc` handle visual changes. Print uses a static composite for each slide. Check both slide and script print previews.
- The audience window owns the timeline. Press P to open the speaker window from it. The two windows use postMessage with source and origin checks. A direct presenter URL cannot connect to an unrelated tab. Keep the speaker script out of the shared audience window. Narrow portrait screens show a rehearsal transcript, which disappears in clean mode or landscape.
- Work inside this folder. The parent repository hosts unrelated projects. Preserve their files and the existing .nojekyll file. Keep the page unlisted from the homepage.

## Evidence and interpretation

This presentation covers one Hungarian and Mandarin speaker. The paper reports AI use for transcription, acoustic scripts, analysis, drafting and revision. No human verification of suffix labels was available. The speaker wrote Táinán with two instances of á, a back vowel for Hungarian harmony. The vowel mapping is an assumption. Front unrounded vowels can be transparent. Treat full transparency as a deliberately strict comparison for these forms. The comparisons illustrate a pattern within this sample.

1. The recordings cover eight names and three cases, with 23 distinct name–case combinations after merging a duplicate Tainan inessive. Zhunan inessive is missing. Keep the four matched names as the main comparison. The two nán names contribute five shared back matches. Only the six běi forms discriminate the two accounts.
2. Keep the Hungarian long vowels distinct. Front forms are -ben, -be and -ről. Back forms are -ban, -ba and -ról. The provisional labels are Zhubei delative D7 and Zhunan illative G4. The function recalc reads the actual core forms from cases. The table below gives expected matches for local agreement and full transparency.

| D7 | G4 | Local | Transparent |
|---|---|---|---|
| Back | Back | 10/11 | 6/11 |
| Front | Back | 11/11 | 5/11 |
| Back | Front | 9/11 | 5/11 |
| Front | Front | 10/11 | 4/11 |
| Back | Omit | 9/10 | 5/10 |
| Front | Omit | 10/10 | 4/10 |
| Omit | Back | 10/10 | 5/10 |
| Omit | Front | 9/10 | 4/10 |
| Omit | Omit | 9/9 | 4/9 |

3. After both omissions only Taipei–Tainan remains fully paired within cases. The apparent Zhubei exception cannot establish free variation. A separate final harmony domain remains possible.
4. For the inessive, assume a back suffix input. The model ranks STEM and NEAR above BACK and SUF. The order within each group is unresolved. The same rankings work with /-ben/. Changing the input shifts the SUF marks, so keep all stars on slide 6 tied to /-ban/. This simplified classroom analysis is specific to these data. The help panel and SCRIPT.md identify the sources.

## Smoke test

Open the HTML in Chrome. Press R, then P. Test forward and backward navigation from both windows, timer pause and reset, and Auto. The right arrow or Space advances one paragraph, numbers 1 through 8 jump to a slide, F enters fullscreen, H hides controls and S opens the full script. Test the predictions on slide 4, the emerging comparison on slide 5, the three tableau stages on slide 6 and the nine coding combinations on slide 7. Inspect every slide at 1366 × 768 and check portrait rehearsal at 390 × 844. Print slides as eight landscape pages and the script as four A4 pages.
