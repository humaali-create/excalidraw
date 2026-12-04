# Investigation: flaky FontPicker test

**Status:** investigating. The cause is unknown and there is no fix yet.

- Test: "keeps focus in the popup after a keep-open selection while editing"
- File: `packages/excalidraw/components/FontPicker/FontPicker.test.tsx` (line 1611)
- Error: `AssertionError: expected null not to be null`, while waiting for
  `.properties-content .QuickSearch__input`
- Tested on my Mac, `master` at `c2fe37986`. I ran these with help from Claude.

## Results

| Date | Setup | Result |
|---|---|---|
| Dec 3 | Test unchanged (first run was the whole file) | 7 runs: 5 passed, 2 failed |
| Dec 3 | Temporary 5000 ms wait | 1 run passed |
| Dec 3 | Temporary 5000 ms wait, repeated | 20 runs: 19 passed, 1 failed after 5137 ms |
| Dec 4 | Temporary log in `FontPickerList.tsx` | 20 runs: all passed |
| Dec 4 | Same log, up to 50 runs | Runs 1-44 passed, run 45 failed |
| Dec 4 | Temporary `onTimeout` log in the test | Runs 1-50 passed, run 51 failed |

A teammate also saw 1 failure in 3 runs on Dec 2.

## What the logs showed

- Run 45 failure: the styles panel mode was `full` (search meant to show).
  It was logged once, compared with 13 times in passing runs.
- Run 51 failure, at timeout: `openPopup` was `fontFamily`, but
  `.properties-content` was not on the page and there were 0 search inputs.

## What this means so far

- A longer wait alone did not stop the failure.
- In the run 51 failure, the app state said the font popup was open while its
  content was not on the page.

## Not known yet

- Whether the popup never appeared, or appeared and then disappeared.
- Whether the problem is in the app or in the test setup.
- Whether it happens on the latest upstream code.

The two logged failures were separate runs. All temporary code was removed.

## Next steps

1. At failure, check whether the font button is on the page and marked open.
2. Check whether text editing is still active.
3. Run the test on the latest upstream code.
