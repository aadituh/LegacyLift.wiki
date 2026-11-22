**Authors:** Spencer Peloquin, Aaditya Ghimire

# Verify COBOL and Python Output
Check that each Python draft prints the same output as its COBOL program.

## Before you start
* Open a project that has at least one COBOL program. Add the `.dat` files the programs read.
* Use a copy of LegacyLift started with Docker (see [[Run LegacyLift Locally|Run-LegacyLift-Locally]]). Without the runner, every result is **Not compared**.

The figures on this page use the demo project (see [[Load Demo Project|Load-Demo-Project]]).

## Steps
1. Open the project and go to **Convert**.
2. Click **Convert project**. Verification starts when the conversion finishes. The message at the top reads "Converted 5 program(s). Comparing COBOL and Python outputs." and **Verify output** shows **Running**.

   **Figure 1.** Convert while verification is running.

   ![Convert page with the message "Converted 5 program(s). Comparing COBOL and Python outputs." and Verify output showing Running](images/verify-running.png)

3. Wait until **Verify output** shows a result. Select a program in the file tabs.
4. Scroll down to **Verification for** *program name*. The badge is the result for that program: **Verified**, **Mismatch**, or **Not compared**. The result for the whole project is at the top of the page, under **Verify output**.

   **Figure 2.** A **Verified** result. All 8 lines match.

   ![Verification for MONTHEND.cbl with a Verified badge, "0 of 8 output lines differ", and the Python output column all marked Match](images/verify-verified-monthend.png)

5. For a **Mismatch**, read the box under the badge (for example "The outputs differ.") and the count, such as "18 of 20 output lines differ". Differing rows are highlighted. Scroll the table sideways to see the **Python output** and **Comparison** columns.

   **Figure 3.** A **Mismatch** result, with **Run verification again** below the card.

   ![Verification for BANKMAIN.cbl with a Mismatch badge, "The outputs differ.", "18 of 20 output lines differ", highlighted rows, and the Run verification again button](images/verify-mismatch-bankmain.png)

6. A program that another program calls has no result of its own. Its card says it runs inside the caller. Open the caller's result instead.

   **Figure 4.** A called program.

   ![Verification for TXNPOST.cbl saying "TXNPOST.cbl runs inside BANKMAIN. Its output is checked with the caller."](images/verify-called-program.png)

7. To see every program on one page, set **Code view** to **Audit report**.

   **Figure 5.** The **Code view** switch and the **Convert project** button.

   ![Code view switch with Side by side, COBOL, Python, and Audit report, next to Review with AI and Convert project](images/verify-code-view.png)

   **Figure 6.** The audit report: one card for each main program, then a line for each called program.

   ![Audit report view showing verification cards for BANKMAIN (Mismatch), FEESCHED (Verified), and MONTHEND (Verified), then TXNPOST and INTCALC running inside BANKMAIN](images/verify-audit-report.png)

8. To check again without converting, click **Run verification again** (Figure 3).

## Reading the output table
| Column | Shows |
| --- | --- |
| Line | Output line number |
| COBOL output | What the original program printed |
| Python output | What the draft printed |
| Comparison | **Match** or **Differs** |

The table shows the first 200 lines. Click **Show all** *N* **rows** for the rest.

## Messages you may see
| Message | Where | What it means |
| --- | --- | --- |
| "COBOL and Python outputs match." | Next to a **Verified** badge | This program printed the same output. |
| "Outputs differed or a program failed." | Next to a **Mismatch** badge | This program printed different output, or did not compile or finish. |
| "COBOL and Python outputs matched for every program." | Top of the page | Every main program in the project printed the same output. |
| "COBOL and Python outputs differed, or a program failed to run." | Top of the page | At least one program did not match. Check each program's badge to see which one. |
| "The outputs differ." | Red box on a **Mismatch** card | This program printed different lines. Read the highlighted rows and the program's review notes. |
| "*Name* runs inside *caller*. Its output is checked with the caller." | Card of a called program | Open the calling program's result. |
| "Verification is unavailable. No outputs were compared." | Next to a **Not compared** badge | Start LegacyLift with Docker, then click **Run verification again**. |
| "You have local Python edits. Verification and AI review describe the saved generated draft. ..." | Notice above the code, after you edit Python | Your edits are not verified. Download them before refreshing or converting again. |
| "Converting again replaces local Python edits. Download them first. Continue?" | Pop-up after **Convert project** | Click Cancel and download your edits first if you want to keep them. |

## Keep a record
1. Click **Go to Export** at the top of Convert.
2. Under **Downloads**, find `audit-report.csv` and click **Download .csv**. The file lists each program's status and both outputs line by line.

   **Figure 7.** The audit report download on Export.

   ![audit-report.csv entry with the description "Saved draft verification · output comparison" and a Download .csv button](images/verify-audit-csv.png)

Background: [[Verification Against GnuCOBOL|Verification-Against-GnuCOBOL]].
