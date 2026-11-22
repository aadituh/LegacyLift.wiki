**Authors:** Spencer Peloquin, Darius Itam, Aaditya Ghimire

# Welcome to LegacyLift
> "AI Pipeline for Legacy Code Modernization"

Developed by: LegacyLift Team, Old Dominion University CS411W

# What is LegacyLift?

As of 2026, about 95% of U.S. ATM transactions still run on COBOL-based systems [4], [16], and over 60% of U.S. hospitals run critical applications on legacy software such as COBOL and Fortran [4]. LegacyLift is an AI-assisted legacy code analysis and modernization toolchain that analyzes dependencies and incrementally converts legacy systems to modern infrastructure while keeping compatibility with existing data and workflows [10], [16].

LegacyLift ingests COBOL programs and procedures, performs automated parsing, dependency mapping, and data-flow analysis, then uses rule-based conversion, with Gemini as an AI reviewer [27], to produce functionally equivalent modern Python [11]. The goal of LegacyLift is to reduce security risk and technical debt while preserving critical business logic—especially for small and medium financial and accounting firms [10].



# How Does LegacyLift Operate?
LegacyLift allows a user to:
* Upload COBOL programs (`.cbl` / `.cob`), copybooks (`.cpy`), and data files (`.dat`) as one project (up to ten files)
* Analyze divisions, fields, paragraphs, and every COPY, CALL, and PERFORM link
* Convert each program to Python with fixed rules; unsupported lines become review notes (never guessed)
* Verify by running GnuCOBOL and the generated Python on the same data, then comparing printed output character for character [18]
* Optionally request an AI review that reports matches and concerns by line without changing the verify result (see [[AI Review|AI-Review]])

# Product goals
1. Functional equivalence between COBOL and Python for the same inputs  
2. Lower technical debt and maintenance cost without a full-time COBOL bench  
3. Safer path toward modern / cloud-native environments  
4. Logically compatible output that can be reviewed beside the original  
5. Support for consultants and organizations modernizing enterprise systems  

# Thank you for Choosing LegacyLift!
This wiki covers processes, interfaces, and tasks behind LegacyLift, drawn from Lab 1 [10], the Lab 2 requirements specification [11], [16], and the formal design presentations [12], [14]. Sources are listed on [[References|References]]. Browse the sidebar for workflows and how-to pages.

Live demo: https://aadituh.github.io/LegacyLift/
