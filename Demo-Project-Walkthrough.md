**Authors:** Spencer Peloquin, Aaditya Ghimire

# Demo Project Walkthrough
The built-in scenario is a small bank's October month-end close: an accountant moves COBOL to Python and checks that the Python prints the same numbers. This page follows the demo from upload to proof.

## Sample files
| File | Role |
| --- | --- |
| `BANKMAIN.cbl` | Nightly batch: posts transactions, adds interest, prints a statement |
| `TXNPOST.cbl`, `INTCALC.cbl` | Called by BANKMAIN to post one transaction and add one account's interest |
| `MONTHEND.cbl` | Month-end close: savings interest, checking fees, ledger totals |
| `FEESCHED.cbl` | Prints the fee schedule |
| `ACCTDEF.cpy`, `TXNDEF.cpy`, `FEERATES.cpy` | Copybooks: record layouts shared by the programs |
| `accounts.dat`, `transactions.dat` | Data files the programs read |

## Steps
1. **Upload.** On Upload, click **Load demo project** (see [[Load Demo Project|Load-Demo-Project]]), then **Continue to Convert**.
2. **Convert.** Click **Convert project**. Fixed rules write the Python. Lines the rules do not cover are listed under **Lines to review**; nothing is guessed.
3. **Dependencies.** Select `BANKMAIN.cbl` in the file tabs and scroll below the code to **Dependencies for BANKMAIN.cbl**. It shows 2 shared definitions (COPY), 2 other programs (CALL), and 5 local routines (PERFORM).

   **Figure 1.** The dependency map for BANKMAIN.

   ![Dependencies for BANKMAIN.cbl: COPY ACCTDEF.cpy and TXNDEF.cpy, CALL INTCALC.cbl and TXNPOST.cbl, and PERFORM local routines such as FIND-ACCOUNT and LOAD-ACCOUNTS](images/demo-dependencies.png)

4. **Verify.** Verification starts by itself. LegacyLift runs the COBOL with GnuCOBOL and the Python with the same data files, and compares what they print (see [[Verify COBOL and Python Output|Verify-COBOL-and-Python-Output]]). This needs LegacyLift started with Docker.
5. **AI review (optional).** Click **Review with AI** for advice by line. It needs an AI key set up where LegacyLift runs (see [[Request an AI Review|Request-an-AI-Review]]). It never changes the verification result.
6. **Export.** Click **Go to Export** to download the Python files and `audit-report.csv`.

## Verification results for the demo
| Program | Result |
| --- | --- |
| `MONTHEND` | **Verified**: 8 of 8 lines match |
| `FEESCHED` | **Verified**: 5 of 5 lines match |
| `BANKMAIN` | **Mismatch**: 18 of 20 lines differ |
| `TXNPOST`, `INTCALC` | Checked inside BANKMAIN; no separate result |

**Figure 2.** The audit report after verifying the demo.

![Audit report with BANKMAIN marked Mismatch and FEESCHED and MONTHEND marked Verified](images/verify-audit-report.png)

Rules do the conversion, GnuCOBOL gives the proof, and AI reviews on top.
