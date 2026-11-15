**Authors:** Darius Itam, Spencer Peloquin

# Create an Account and Sign In
Create a LegacyLift account, sign in, and sign out. Your projects are saved to your account, and other accounts cannot see them.

## Before you start
* Open the live site, <https://aadituh.github.io/LegacyLift/>, or a local copy at <http://localhost:8080> (see [[Run LegacyLift Locally|Run-LegacyLift-Locally]]).
* A local copy needs `LEGACYLIFT_TOKEN_SECRET` in its `.env` file before anyone can sign in.

## Create an account
1. Click **Create account** in the top bar.
2. Enter your **Full name** (1 to 100 characters).
3. Enter your **Email address**.
4. Enter a **Password** of 8 to 128 characters with at least one letter and one number. Click the eye button to check what you typed.
5. Click **Create account**.
6. One of two things happens:
   * LegacyLift signs you in and opens **Upload**, or
   * the **Sign in** page opens with "Account created. Sign in to open your workspace." In that case, continue with the steps below.

## Sign in
1. On the **Sign in** page, enter your **Email address** and **Password**.
2. Click **Sign in**.
3. LegacyLift opens **Upload**. Your initials and **Sign out** appear in the header.

You stay signed in after a refresh. If you see "Please log in again.", your session has expired, so sign in again.

## Sign out
1. If you edited any Python, download it first from **Export** (see [[Edit Generated Python|Edit-Generated-Python]]).
2. Click **Sign out** in the header.
3. If LegacyLift asks "Sign out and discard local Python edits?", click **OK** to sign out or **Cancel** to go back.
4. The **Sign in** page opens.

## If something goes wrong
| What you see | What to do |
| --- | --- |
| "Password must be 8 to 128 characters and include a letter and a number." | Choose a longer password, or add a letter or a number. |
| "Enter a valid email address." | Check the address for typos. |
| "Invalid email or password." | Check both fields. The message does not say which one is wrong. |
| **Reconnect saved session** button | The sign-in service could not be reached. Click the button to try again. |
| "Set LEGACYLIFT_TOKEN_SECRET before signing in." | Add the secret to `.env` and restart the local copy. |
| You are signed out after restarting a local copy | The secret changed. Keep the same `LEGACYLIFT_TOKEN_SECRET` and sign in again. |

Page reference: [[Login and Registration|Login-and-Registration]].
