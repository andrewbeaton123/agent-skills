# Quality checklist (run before replying)

**Numbers**
- [ ] Every number in the report and read-aloud file appears in a saved table or the script output.
- [ ] Group comparisons are backed by a test of the difference, not two separate results.
- [ ] Intervals or effect sizes accompany every p-value; null centre and width are stated.
- [ ] Exclusions are stated with counts.
- [ ] Sanity checks passed (totals add up, shares sum to one, independent route agrees).
- [ ] Any earlier statement this work contradicts has been corrected and its file updated.

**Figures**
- [ ] Every figure has been opened and looked at (no clipped or duplicate titles, no label collisions, no literal `\n`, legends clear of data).
- [ ] One claim per chart; style follows the project rules; colour only where it carries meaning.

**Words**
- [ ] The abstract states what was asked, the data, the headline numbers, the verdict and a caution.
- [ ] Association is not presented as cause; exploratory results are labelled; nulls are called nulls.
- [ ] Report length matches the size of the analysis.
- [ ] `read-aloud.txt` has no markdown, symbols or parentheses, and ends with the closing line.

**Files**
- [ ] Script is numbered, uses the project environment and a fixed seed, and writes into `outputs/<topic>/<question>/`.
- [ ] `outputs/methods-guide.md` updated (new methods, where-used table, date).
- [ ] `outputs/README.md` index updated.
- [ ] The final message gives headlines, file locations, assumptions and what was not tested.
