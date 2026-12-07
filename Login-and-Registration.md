**Authors:** Darius Itam, Spencer Peloquin

# Login and Registration
The **Sign in** and **Create account** pages come before everything else in LegacyLift. The workspace pages (Upload, Convert, Export, and Batch conversion) open only for a signed-in account, and each project is visible only to the account that created it [11], [12].
<img width="789" height="928" alt="LegacyLift-Login-Page" src="https://github.com/user-attachments/assets/c27418d5-3533-4350-9b10-1d6b477cb646" />


## Where to find the pages
| Page | Address | How to open it |
| --- | --- | --- |
| Sign in | `/sign-in` | Open LegacyLift while signed out, or click **Sign in** in the top bar. |
| Create account | `/sign-up` | Click **Create account** in the top bar, or **Create an account** under the sign-in form. |

If you open a workspace page while signed out, LegacyLift shows "Checking session…" and then sends you to **Sign in**.

## Parts of the page
| Part | What it does |
| --- | --- |
| **Full name** (Create account only) | The name for the account, 1 to 100 characters. Its first two letters appear in the app header. |
| **Email address** | The address you sign in with. |
| **Password** | 8 to 128 characters with at least one letter and one number. The eye button shows or hides what you typed. |
| **Create account** / **Sign in** | Sends the form. While it works, the button reads "Creating account…" or "Signing in…". |
| **Already have an account? Sign in** / **New to LegacyLift? Create an account** | Switches between the two pages. |
| **Reconnect saved session** | Appears only when LegacyLift could not reach the sign-in service to restore an earlier session. Click it to try again. |
| **How it works** | Jumps to a three-step summary: understand your source, review the Python draft, verify the behavior. |
| Theme menu | Changes the color theme of the page. |

## After you sign in
* LegacyLift opens **Upload**.
* The header shows the API status ("API connected" or "API offline"), your initials, and **Sign out**.
* You stay signed in when you refresh or reopen the tab, until you sign out or the session expires. An API login token lasts 24 hours.

## Signing out
**Sign out** in the header ends the session and returns you to **Sign in**. If you have Python edits you have not downloaded, LegacyLift first asks: "Sign out and discard local Python edits? Download them first to keep your changes."

## Messages
| Message | What it means |
| --- | --- |
| "Enter your name." | **Full name** is empty. |
| "Password must be 8 to 128 characters and include a letter and a number." | The password does not meet the rule. |
| "Enter a valid email address." | The email address is not in the form `name@example.com`. |
| "Account created. Sign in to open your workspace." | The account exists. Sign in with it now. |
| "Invalid email or password." | The email or the password is wrong. For security, the message does not say which one. |
| "Please log in again." | Your session expired. Sign in again. |
| "Signed out locally. The identity service could not be reached." | You are signed out in this browser, but the sign-in service was offline at the time. |
| "Set LEGACYLIFT_TOKEN_SECRET before signing in." | A local copy was started without its sign-in secret. See [[Run LegacyLift Locally|Run-LegacyLift-Locally]]. |

## How sign-in works
* **Two sign-in paths.** When the site has Neon Auth configured, LegacyLift creates and checks accounts through Neon Auth [25]. Otherwise, for example in a local Docker copy, it uses the LegacyLift API routes `/api/auth/register`, `/api/auth/login`, and `/api/auth/me` [19].
* **Passwords.** The API stores only an Argon2 hash of each password [35]. It never saves, logs, or returns the password itself [11].
* **Sessions.** An API login returns a signed token that the browser keeps and sends with each request. A wrong email and a wrong password give the same 401 error.
* **Private projects.** Each new project stores its owner. Any other account that asks for it gets "not found" [12].

## Differences from the requirements
Lab 2 §3.1.1–3.1.2 [11] describes a username of 3 to 30 characters and a 30-minute lockout after five failed logins. The prototype works differently:
* Accounts use an **email address** and a **full name** instead of a username.
* A password must also contain a letter and a number.
* The LegacyLift API does not yet lock an account after failed logins.

## Supported browsers
LegacyLift runs in current versions of Chrome, Edge, and Firefox without installing anything. Each error appears on the page where it happened [11].

Steps: [[Create an Account and Sign In|Create-an-Account-and-Sign-In]].
