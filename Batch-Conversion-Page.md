**Authors:** Aaditya Ghimire

# Batch Conversion Page
The **Batch conversion** page converts a few standalone COBOL programs without creating a project. Open it from **Batch conversion** in the top bar, or from **Just a few files? Try batch** on Upload.

Use a project instead when your programs share copybooks, call each other, or need verification. The link **Working with dependencies? Use a project →** at the top of the page opens Upload.

**Figure 1.** The Batch conversion page before any files are chosen.

![Batch conversion page with the heading "A quick lift for your code.", The Path Forward steps, and the Choose COBOL files and Load small sample buttons](images/batch-page.png)

## Parts of the page
| Part | What it does |
| --- | --- |
| **The path forward** | Shows how far you are: **Upload source**, **Convert to Python**, and **Verify output**. Verify always says **Projects only** here. |
| **Choose COBOL files** | Selects up to 5 `.cbl` or `.cob` files, UTF-8 text, 200 KB each. The chosen file names appear under the buttons. |
| **Load small sample** | Chooses one sample program, `hello_team.cbl`, to try. |
| **Convert files** | Converts the chosen files. |
| File tabs | Switch between the converted programs. |
| Code panel | Shows the COBOL (read only) beside the Python draft (editable). **Wrap lines** and **Focus code** change how the code is shown. |
| **Lines to review** | Appears when the selected program has COBOL lines the converter did not translate, and lists them. |
| **Downloads** | **Download .py** for each converted program. |

**Figure 2.** After **Convert files**: the file tab, the code panel, and the Python draft.

![Batch results for hello_team.cbl with COBOL / Read only on the left and Python / Editable draft on the right, plus Wrap lines and Focus code](images/batch-code-panel.png)

**Figure 3.** The **Downloads** card.

![Downloads card listing hello_team.py, "Python draft · from hello_team.cbl", with a Download .py button](images/batch-downloads.png)

## Limits
* Nothing on this page is saved. Files, results, and edits stay in the browser tab and are cleared on refresh. The page says so at the bottom: "Verify — projects only. Batch files and local edits stay in this tab and are cleared on refresh."
* Batch files are not verified and have no audit report.
* Copybooks and data files cannot be added here.

Steps: [[Convert Standalone Programs|Convert-Standalone-Programs]].
