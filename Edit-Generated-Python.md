**Authors:** Darius Itam

# Edit Generated Python
Change the Python draft directly on the **Convert** page, for example to fix a line flagged by a review note or an AI review concern.

## Before you start
Open a project that has been converted (see [[Convert a Project|Convert-a-Project]]).

## Steps
1. Go to **Convert** and select the program in the file tabs.
2. Set **Code view** to **Side by side** or **Python**.
3. Click inside the panel labeled **PYTHON / EDITABLE DRAFT** and type your change. The COBOL panel is read only.
4. The Python panel's badge changes to **Edited**, its footer reads "Local edits · download to keep changes", and a warning explains that verification and AI review describe the saved draft.
5. To keep your changes, go to **Export** and click **Download .py** for the program.

## Code panel tools
| Tool | What it does |
| --- | --- |
| Search icon | Finds text in the COBOL or the Python. |
| Copy icon | Copies all of the COBOL or all of the Python. |
| **Wrap lines** | Wraps long lines instead of scrolling sideways. |
| **Focus code** | Opens the code panels full screen. Click **Exit focus** to return. |

## Edits are not saved to the project
Edits stay in this browser tab. LegacyLift warns you before you lose them:

| When you | LegacyLift asks |
| --- | --- |
| Click **Convert project** | "Converting again replaces local Python edits. Download them first. Continue?" |
| Add files to the project | "Adding files will reset generated results and local Python edits. Download your edits first. Continue?" |
| Remove a file | "Removing this file will discard local Python edits. Continue?" |
| Click **Sign out** | "Sign out and discard local Python edits? Download them first to keep your changes." |
| Close or refresh the tab | Your browser asks whether to leave the page. |

## Good to know
* **Verification** and **AI review** always use the saved generated draft, not your edits.
* To check edited Python against the COBOL, run it outside LegacyLift with the same data files.

Related: [[Convert Page|Convert-Page]], [[Request an AI Review|Request-an-AI-Review]].
