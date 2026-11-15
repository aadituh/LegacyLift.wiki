**Authors:** Darius Itam

# AI Review
AI review asks Google's Gemini model to read each COBOL program beside its Python draft and point out where they may behave differently [11], [27]. It gives the reviewer advice by line number. It does not prove anything and never changes the verification result.

## Verification is proof. AI review is advice.
| | Verification (GnuCOBOL) | AI review (Gemini) |
| --- | --- | --- |
| How it works | Runs both programs on the same data files | Reads the COBOL, the Python, and the review notes |
| What you get | **Verified** or **Mismatch**, with a line-by-line output comparison | Matches and concerns, by line number |
| How far to trust it | Proof, for the data in the project | Advice. A person checks each concern. |

Verification shows *which output lines* differ. AI review points to the *COBOL and Python lines* that may explain the difference, and can flag logic that the project's data never reaches [12].

## What LegacyLift sends
For each converted program in the latest convert run, LegacyLift sends Gemini one request containing:
* the COBOL source, with line numbers,
* the saved Python draft, with line numbers, and
* the converter's review notes, which are the lines the conversion rules could not translate.

Gemini is asked to check the review-note lines first, then flag any other place where the Python may not keep the COBOL behavior.

## What comes back
| Item | Meaning |
| --- | --- |
| **Concern** | Behavior that is missing, unproven, or possibly different in the Python. |
| **Supported behavior** (a match) | Behavior Gemini could justify from both the COBOL and the Python. |
| Line references | Each concern and match lists its COBOL lines and Python lines, with a one-sentence detail. |
| Overall result | **Clear** when no program has a concern, otherwise the number of concerns. |

Each AI review is saved to the project as a run, alongside its analyze, convert, and verify runs [11].

## Model and settings
* Model: `gemini-3.5-flash-lite`, the name shown on the AI review card. It follows a fixed answer format and is fast enough to review one program at a time [12], [27].
* LegacyLift asks for a fixed JSON format and the most repeatable answers (temperature 0) [31].
* Each program's request may take up to 30 seconds before it times out.

## Requirements covered
Lab 2 §3.1.9 [11]: on request, the AI review compares each program with its Python, reports an overall result with matches and concerns, gives the COBOL and Python line numbers of each, and shows the result on the project page beside the output comparison without changing the verify status.

## Limits and privacy
* AI review needs a Gemini API key on the API (`LEGACYLIFT_GEMINI_API_KEY`). The API never writes the key into the prompt, the response, or its logs [11].
* The project must be converted first. The review reads the **saved** draft, not Python you edited in the browser.
* Your COBOL and Python are sent to Google's Gemini API. Check your organization's data policy before reviewing proprietary code [16].
* Gemini can be wrong. Treat each concern as something to check, and keep the verification result as the evidence.

## Messages
| Message | Meaning |
| --- | --- |
| "Convert the project before requesting an AI review." | No convert run exists yet. |
| "Set LEGACYLIFT_GEMINI_API_KEY before requesting an AI review." | The API has no Gemini key. |
| "The AI review timed out." | Gemini took longer than 30 seconds. Try again. |
| "Gemini rejected the AI review request." | The key is wrong or Gemini refused the request. |
| "The AI review could not reach Gemini." | The API could not connect to Gemini. |
| "Gemini returned a review that was not the expected JSON." | Gemini's answer was not in the agreed format. Try again. |

## Planned next steps
These are planned and not yet part of the prototype [12]:
* routing each review to the AI model that best fits the task,
* plain-language explanations of existing COBOL,
* reviewer feedback on line-by-line findings, and
* comparing the reviews of several AI models side by side.

Steps: [[Request an AI Review|Request-an-AI-Review]]. Related: [[Verification Against GnuCOBOL|Verification-Against-GnuCOBOL]].
