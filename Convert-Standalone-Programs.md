**Authors:** Aaditya Ghimire

# Convert Standalone Programs
Convert up to five COBOL programs without creating a project.

## Before you start
* Sign in.
* Have 1 to 5 `.cbl` or `.cob` files ready. Each must be UTF-8 text of at most 200 KB.

## Steps
1. Click **Batch conversion** in the top bar.
2. Click **Choose COBOL files** and select your files. To try the page without files, click **Load small sample**.
3. Check that the file names appear under the buttons and the message at the top says how many files are ready, for example "1 file(s) ready for batch conversion."

   **Figure 1.** The sample file chosen and ready to convert.

   ![Batch conversion page with the message "1 file(s) ready for batch conversion.", hello_team.cbl listed under the buttons, and the Convert files button](images/batch-sample-chosen.png)

4. Click **Convert files**. The message changes to "Converted 1 file(s). Download your Python drafts below."
5. Select a program in the file tabs to see its COBOL beside the Python draft. You can edit the Python on the right.

   **Figure 2.** The COBOL and the Python draft for `hello_team.cbl`.

   ![COBOL / Read only panel with the HELLO-TEAM program beside the Python / Editable draft panel with hello_team.py](images/batch-code-panel.png)

6. If the page shows **Lines to review**, read each entry. Each is a COBOL line the converter did not translate. The sample has none, so the card does not appear for it.
7. Under **Downloads**, click **Download .py** for each program you want to keep.

   **Figure 3.** The download button for each converted program.

   ![Downloads card with hello_team.py and a Download .py button](images/batch-downloads.png)

## Messages you may see
| Message | What to do |
| --- | --- |
| "*file* must be a .cbl or .cob file." | Choose COBOL program files only. Copybooks (`.cpy`) and data files (`.dat`) need a project. |
| "*file* must be 200 KB or less." | Split the program or use a smaller file. |
| "Choose up to 5 files." | Convert the files in groups of five or fewer, or create a project. |

## Good to know
* Download before you refresh or close the tab. Batch results are not saved.
* The download contains the Python as it appears on the page, including your edits.
* To verify a program against the original COBOL, add it to a project instead (see [[Upload Project Files|Upload-Project-Files]]).

Page reference: [[Batch Conversion Page|Batch-Conversion-Page]].
