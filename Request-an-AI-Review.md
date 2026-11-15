**Authors:** Darius Itam

# Request an AI Review
Ask Gemini to compare each COBOL program with its Python draft and list concerns by line.

## Before you start
* Sign in (see [[Create an Account and Sign In|Create-an-Account-and-Sign-In]]).
* Open a project that has at least one COBOL program.
* The API needs a Gemini key. For a local copy, add `LEGACYLIFT_GEMINI_API_KEY=<your key>` to `.env` and restart (see [[Run LegacyLift Locally|Run-LegacyLift-Locally]]).

## Steps
1. Open the project and go to **Convert**.
2. If the project has no Python yet, click **Convert project**. **Review with AI** stays unavailable until then, and the page shows "Convert your project to enable AI review."
3. Click **Review with AI**. The button reads "Reviewing…", and the **AI review** card shows "AI review is running."
4. Wait for the status message: "AI review found no concerns." or "AI review found *N* concern(s)."
5. Scroll to the **AI review** card below the verification result. Its badge shows **Clear** or the number of concerns, followed by the model name.
6. Open the section for a program. The program selected in the file tabs opens automatically. The header shows how many concerns it has.
7. Read each concern and its line references, for example "COBOL lines 42–45 · Python lines 88–90". Find those lines in the code panel.
8. Open **Supported behaviors** to see what Gemini found matching.
9. Decide what to do with each concern:
   * fix the Python (see [[Edit Generated Python|Edit-Generated-Python]]),
   * add a `.dat` file that exercises the logic and click **Run verification again**, or
   * note that the concern is not a real difference.

## Good to know
* AI review does not change **Verified**, **Mismatch**, or **Not compared**.
* The review describes the saved draft. Python edits in the browser are not reviewed.
* After you click **Convert project** again, request a new review for the new draft.
* Reviews are saved with the project as runs.

## If something goes wrong
| What you see | What to do |
| --- | --- |
| **Review with AI** is unavailable | Convert the project first, and check that the header says "API connected". |
| "Set LEGACYLIFT_GEMINI_API_KEY before requesting an AI review." | Add the key to `.env` and restart the local copy. |
| "The AI review timed out." or "The AI review could not reach Gemini." | Check your internet connection and try again. |
| "Gemini rejected the AI review request." | Check that the Gemini key is valid. |

Background: [[AI Review|AI-Review]].
