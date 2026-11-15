**Authors:** Spencer Peloquin, Aaditya Ghimire, Darius Itam

Definitions drawn from Lab 1 [10], the Lab 2 requirements specification [11], [16], and the design presentations [12], [14]. Numbers in brackets point to the [[References|References]] page. Terms are grouped by topic and listed alphabetically within each group.

## General and product terms

**AI review:** An optional Gemini check that lists matches and concerns between a COBOL program and its Python draft, by line number [11], [27]. It is advice and never changes the verification result. See [[AI Review|AI-Review]].

**Application Programming Interface (API):** A set of operations through which one program requests services from another. The web app sends every request to the LegacyLift API.

**Audit report:** The page and `audit-report.csv` file that list each program's verification status with its COBOL and Python output line by line.

**Batch conversion:** Converting up to five standalone COBOL programs without creating a project. Batch results are not saved or verified.

**Common Business-Oriented Language (COBOL):** A language popular on corporate mainframes in the 1970s and 1980s; still embedded in finance, government, and healthcare. LegacyLift’s primary input language [17].

**Continuous Integration (CI):** Automatically running tests and checks on every code change. LegacyLift uses GitHub Actions [34].

**Copybook:** A COBOL source file (`.cpy`) holding shared record or field definitions that programs include with the COPY statement [17], [18].

**Cross-Origin Resource Sharing (CORS):** The browser rule that lets the API accept requests only from the web origins it names.

**Data file:** A `.dat` text file that a COBOL program reads as input. Verification gives the same data files to the COBOL program and the Python draft [11].

**Docker:** Platform for containerizing applications. LegacyLift starts the database, API, runner, and web app with Docker Compose for local development.

**Docker Compose:** A Docker tool that starts several containers together from one configuration file [23].

**FastAPI:** The Python web framework used to build the LegacyLift API [19].

**Functional equivalence:** New code produces identical outputs and behavior to the legacy code for the same inputs. Verify marks a program matching when COBOL and Python print exactly the same text.

**Fuzz testing:** Testing a system with malformed, unexpected, or random input to confirm it fails safely.

**Gemini:** Google’s AI model used for AI-assisted translation of review notes and for AI review of converted programs [27].

**GitHub Pages:** GitHub's static-site hosting service, which serves the LegacyLift web application [11], [28].

**GnuCOBOL (`cobc`):** Open-source COBOL compiler used in the runner container to compile and run original programs during verification [18].

**Hallucination:** An LLM error that produces output that looks valid but is logically wrong; RAG and rule-based conversion reduce this risk.

**Hashing:** A one-way transformation of a password into a fixed-length value, so the stored value cannot be turned back into the password. The LegacyLift API hashes passwords with Argon2 [35].

**Integrated Development Environment (IDE):** Collection of tools for coding, debugging, and production in one application.

**JavaScript Object Notation (JSON):** The text format of LegacyLift API requests and responses [31].

**Job Control Language (JCL):** Scripting language used alongside COBOL on enterprise mainframes.

**Large Language Model (LLM):** Software capable of generative reasoning over large datasets; used in LegacyLift for assisted translation and review, not as the sole converter.

**Login token:** A signed value the LegacyLift API returns after sign-in. The browser sends it with each request until it expires after 24 hours.

**Major Functional Component Diagram (MFCD):** The diagram of the system's components and their connections.

**Neon / Neon Auth:** A hosted PostgreSQL service and its sign-in service. LegacyLift stores accounts and projects in a Neon database, and the hosted site signs users in with Neon Auth [11], [25].

**Next.js:** A React framework for building web applications [22]. The current LegacyLift web app is built with it.

**Node Package Manager (NPM):** Content distribution framework for web packages (Lab 1 packaging discussion).

**Object-Oriented Programming (OOP):** Style that organizes code into modular classes rather than linear procedures.

**pgvector:** A PostgreSQL extension that stores embeddings and performs similarity search; the planned vector database for RAG [26].

**PostgreSQL:** An open-source relational database. LegacyLift stores accounts, projects, files, and runs in PostgreSQL [11], [24].

**Project:** A named set of COBOL programs, copybooks, and data files that are uploaded, converted, and verified together and saved to the owner's account.

**Python:** Interpreted language used for LegacyLift’s converter output and API (Python 3.12 + FastAPI).

**React:** The JavaScript library used to build the pages of the LegacyLift web application [20]. The current web app uses the Next.js React framework [22].

**Real World Product (RWP):** The complete commercial LegacyLift product, as distinct from the prototype built in CS 411W.

**Render:** A cloud hosting service that runs the LegacyLift API [11], [29].

**Retrieval-Augmented Generation (RAG):** Technique that retrieves relevant code, documentation, and patterns before generation so the model sees real context instead of guessing.

**Review note:** A COBOL line the rule-based converter cannot translate, kept as a comment with the original text and line number for human (or AI-assisted) follow-up.

**Run:** One saved execution of the analyze, convert, or verify step on a project, with its time and results.

**Runner:** Isolated Docker service with GnuCOBOL and Python; the only place uploaded COBOL and generated Python execute.

**Software Requirements Specification (SRS):** The Lab 2 document that states what the prototype must do.

**Structured Query Language (SQL):** Default format for enterprise databases such as PostgreSQL (Neon hosts LegacyLift accounts and projects) [24], [25].

**Technical debt:** Accumulated cost of maintaining outdated code; inherent in legacy systems that need specialized knowledge to operate.

**Vector database:** Store optimized for semantic search of embeddings (used with RAG / pgvector for similar verified examples).

**Verification:** Running COBOL and Python on the same project data files and comparing their printed output [11]. A verify run is saved as `verified`, `mismatch`, or `not_verified`. The page shows these as **Verified**, **Mismatch**, or **Not compared**.

**Vite:** A build tool and development server for web front ends [21]. The Demo 2 web app used React with Vite [12].

## COBOL terms

**CALL statement:** A COBOL statement that runs another program and then returns to the statement after the CALL [17]. LegacyLift lists each CALL and compiles a called program together with the program that calls it [11].

**COPY statement:** A COBOL statement that inserts the text of a copybook into a program before it is compiled [17]. LegacyLift replaces each COPY with the project copybook it names before converting [11].

**DATA DIVISION:** The division of a COBOL program that describes its data items, such as records, files, and working storage [17].

**DISPLAY statement:** A COBOL statement that prints data to standard output [17]. LegacyLift converts DISPLAY to a helper that prints in the COBOL format, so verification can compare output exactly [12].

**Division:** One of the four main parts of a COBOL program: IDENTIFICATION, ENVIRONMENT, DATA, and PROCEDURE [17]. LegacyLift lists the divisions of each uploaded program [11].

**Fixed format:** The column layout of IBM-style COBOL source: columns 1 to 6 are the sequence area, column 7 is the indicator area, and code starts in column 8 [18]. LegacyLift reads COBOL in this format [11].

**Level number:** The number at the start of a COBOL data description, such as 01, 05, or 77, that shows how data items nest inside a record [17]. LegacyLift lists each field with its level number [11].

**Main program:** A program that verification runs directly. Programs it calls are compiled with it and checked through its output, so they have no result of their own [11].

**MOVE, ADD, and SUBTRACT statements:** COBOL statements that copy a value into a data item or change its value arithmetically [17]. LegacyLift converts them into Python assignments [12].

**Paragraph:** A named group of statements in the PROCEDURE DIVISION that a PERFORM statement can run [17]. LegacyLift lists the paragraphs of each program [11].

**PERFORM statement:** A COBOL statement that runs a paragraph or section and then continues with the statement after the PERFORM [17]. LegacyLift lists every PERFORM link [11].

**PICTURE (PIC) clause:** The part of a data description that gives an item's type and size, for example `PIC 9(4)` for a four-digit number [17]. LegacyLift's Python prints numbers in the same format, so 14 in a `PIC 9(4)` field prints as `0014` [12].

**PROCEDURE DIVISION:** The division of a COBOL program that holds its executable statements, organized into paragraphs [17].

**PROGRAM-ID:** The paragraph in the IDENTIFICATION DIVISION that names a COBOL program [16], [17].

## Data terms

**Comma-separated values (CSV):** A plain-text table format with one record per line and fields separated by commas [32]. LegacyLift's audit report downloads as `audit-report.csv` [11].

**Line-by-line difference (diff):** A comparison that lines up two outputs line by line and marks each line that differs. Verification shows one for each program whose outputs do not match [11].

**Standard output (stdout):** The stream a program prints its output to [33]. Verification compares what the COBOL program and its Python draft print to standard output [11].

**UTF-8:** A character encoding for Unicode text that is compatible with ASCII [30]. LegacyLift accepts only uploaded files that are UTF-8 text [11].
