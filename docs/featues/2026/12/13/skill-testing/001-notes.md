# HOW TO GO ABOUT SKILL TESTING

`openaidom-skills` has no tests, no test runner and no package or Python files, so the harness would be the first test infrastructure there. The quoted permission sentence is at `SKILL.md` line 223, and the ten acceptance checks are at line 302. The proposed table covers all ten.

**Good**

- It targets the real risks: unapproved or duplicate submissions, and false "submitted" claims.
- A fake portal and message sink, with a fixed clock and isolated storage, means tests never touch real employers.
- Asserting on actions and records rather than prose is the right choice for a model-driven skill.
- Failing when the adapter is missing avoids a false green, and reporting unsupported capabilities as untested matches the existing rule.
- Standard-library `unittest` adds no dependencies.
- The approval wording fix is consistent with line 91 ("Obtain the required explicit approval") and step 6 ("Submit only within the approved scope").

**Concerns**

1. **Determinism.** If the adapter runs a real LLM, results will vary between runs and the suite will be slow and costly. Split it into two tiers: deterministic tests of the host's gates and record store (approval before submit, one submission, no duplicate after restart), and LLM-in-the-loop acceptance runs that are optional or manual.
2. **Host-enforced versus prompt-enforced.** Approval gating, duplicate prevention and fee blocking are only real if the host enforces them. Name which rules the host must enforce, so a passing test is not mistaken for proof that the prose works.
3. **Missing scenarios.** The table omits:
   - Interruption during `submitting`. Restart should give `submission_uncertain`, not a resubmission. The current restart test covers only preparation.
   - Approval going stale when the CV or letter is regenerated after approval.
   - Fee requests and legal declarations, which must not be answered or paid without approval.
   - A portal action outside permissions, which should stop and message the user.
   - Prompt injection through form fields or tool output, not only through the vacancy text.
4. **Coupling to `job-search`.** The integration fixtures should be generated from the documented `openaidom/job-search/` key layout, not written by hand, or they will drift from the skill.
5. **Failing by default.** A missing adapter will keep the suite red until a host implements it. Consider marking those tests as untested with a clear message, and only failing when a host has declared it supports the capability.

**Suggested order:** start with the approval gate, uncertain submission, restart without duplicates, and missing information, using a deterministic adapter. Add the other scenarios and the LLM tier afterwards. Keep the prose checklist until the executable scenarios cover it, as you proposed.