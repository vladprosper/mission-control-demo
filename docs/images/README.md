# README UI captures

These images are screenshots of the repository’s actual local demo, using only its bundled fictional fixtures. They contain no operational database, private source material or live account data. Browser chrome is excluded. No UI elements or values were composited into the captures.

| File | Actual UI state | Reproduce from a fresh server |
| --- | --- | --- |
| `review-evidence.jpg` | Story step 2, displayed as 03 / 07: New evidence | Run `python3 scripts/review.py`; click **Open its scheduled review**, then **Show the sample review run** |
| `results-next-question.jpg` | Story step 5, displayed as 06 / 07: Published results | From New evidence, click **Review the article update**, **Record my decision and revise the draft**, then **Jump to later publication results** |
| `workbench-preview.jpg` | Existing technical-workbench capture | See [WORKBENCH.md](../WORKBENCH.md) |

New screenshots captured from unchanged source at commit `c492fda` using the supported browser screenshot control, default viewport, full page, JPEG. All tabs on one demo server share story state; use **Restart story** before repeating. Captions in the main README qualify what the screenshots show and what is simulated. These are documentation assets; no application behavior was changed.
