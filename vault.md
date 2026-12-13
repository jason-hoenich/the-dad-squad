# Digital Vault Setup Guide

A guide for setting up a household digital vault, built to be handed to an AI assistant (Claude, ChatGPT, Gemini, whichever you use) so it can walk you through the work.

## How to use this file

Paste this whole file into your AI assistant and say: "Follow this guide and walk me through it, one phase at a time." If your assistant can browse the web or work in your browser, let it help with the clicking. If it can't, it can still tell you exactly what to click and check your answers.

Plan on a few short sessions, not one long one. Phase 1 and Phase 3 are the ones that matter most. If you only do those two, your family is already far better off.

## Rules for the AI assistant

Read these first and follow them for the whole conversation.

1. Never ask the user to paste, type or read out a password, passcode, recovery code, backup code, PIN, Social Security number, passport number, driver license number, or any account or card number. If the user pastes one anyway, do not repeat it, store it, or put it in any file. Tell them to treat it as exposed and change it.
2. The vault map you help build holds pointers only: where a thing lives, who can get to it, and how recovery works. It never holds the secrets themselves.
3. Do not enter passwords or sign-in codes into any site for the user. The user types those and approves any prompts.
4. Ask before any action that sends, deletes, shares, or changes a setting. Deleting anything needs a clear yes from the user, with the item named.
5. Features and menus change often. Before telling the user where a setting is, check current documentation or look at the screen. Do not rely on memory for menu paths.
6. Keep answers short. Give one step at a time. Say what is done and what is next.
7. Finish a phase before starting the next one, and tell the user when a phase is done.

## Before you start: questions to ask the user

- Which password manager do you use now (Google, Apple, 1Password, Bitwarden, LastPass, Dashlane, none)?
- Which phone and email account is the center of your digital life?
- Who needs access if you are hurt or die (spouse, adult child, sibling)? Is there a second person for them?
- Do you run a business, side business or rental that others depend on?
- Which family members share devices or accounts?

Write the answers down in the conversation. Everything below depends on them.

## Phase 1: Lock the hub account

Your hub is the email or cloud account that can reset everything else. For most people that is a Google or Apple account. If someone takes it over, they can reset almost everything you own, so it gets protected first.

1. Turn on two-step verification on the hub account.
2. Add a passkey or hardware security key as the main sign-in method.
3. Register at least two ways to pass the second step: a phone, a second device, and ideally the spouse's phone.
4. Generate recovery or backup codes. Print them on paper. Do not leave them in a downloads folder, a notes app, or a cloud drive. Delete the digital copy after printing.
5. Check the recovery phone number and recovery email. Both should be ones you still control.
6. Review which devices and apps are signed in. Remove anything you don't recognize or no longer use.

Done when: the hub has two-step verification, a passkey, two second-step options, and printed backup codes stored somewhere physical.

## Phase 2: Pick one password manager and stop spreading logins around

One place for logins is easier to protect, share and recover. A built-in manager (Google, Apple) is fine if you stay inside that ecosystem. A dedicated manager (1Password, Bitwarden and similar) adds emergency access features that built-in ones often lack. Ask the assistant to compare current options for the user's setup before choosing.

If you are leaving an old manager, move the logins, confirm the new one has them, then close the old account. Don't leave an old vault open and forgotten. It is a target.

The master password or device passcode is the one secret the whole system rests on. It goes on paper in a sealed envelope, in a safe, and the spouse knows where it is.

## Phase 3: Emergency access for your person

This is the phase that protects the people you love. Decide who gets in, and set up the mechanism now, while everyone is healthy.

Check what each service offers today:

- Google: Inactive Account Manager lets you name people who receive your data after a set period of inactivity. It shares data, not passwords.
- Apple: Legacy Contact. The contact needs the access key you generate, so confirm they actually have it.
- Password managers: look for emergency access, family sharing or a recovery contact. Features and wording differ by product.
- Spouse as a second device: adding their phone as a sign-in method for the hub account means they can approve prompts if yours is gone.

Then:

1. Set up the emergency mechanism for each service that offers one.
2. Share the household logins your spouse needs (utilities, streaming, insurance, school portals, shared bank access) through the manager's sharing feature.
3. Make sure your person knows where the paper envelope is and what is in it. Do a real walkthrough, not a mention.

Done when: your person can get into the hub account and the household logins without you.

## Phase 4: Build the access map

Ask the assistant to build a private spreadsheet. Pointers only, no secrets. Suggested columns:

| System | Category | Owner | Login ID | Where the credential lives | 2-step method | Recovery code location | Emergency access | Recovery path | Last reviewed |

Rows to include: hub email, phone and carrier account, home router, password manager, banks, credit cards, brokerage and retirement, insurance, utilities, taxes (IRS and state), the accountant's portal, the estate attorney's vault, domain registrar, any business accounts, and anything that would stop a bill from getting paid or a deadline from being met.

For a business or side business, add a separate tab with a column for who else has access. A business that only one person can open is a single point of failure.

Keep this file out of any shared folder and never create a public link for it. It tells an attacker where to look.

## Phase 5: Clean up the vault

Do this after the first four phases, not before.

1. Run the manager's security check (compromised, reused and weak passwords).
2. Delete saved logins for accounts you no longer use. Deleting the saved login does not close the account, and you can always recover one through its email.
3. For sites that matter, use the reset-from-the-site flow: go to the site, choose "forgot password", set a new generated password, and let the manager save it. Work in this order: email, banks and cards, brokerage, insurance, government, work, then everything else.
4. For sites that offer passkeys, switch to the passkey and delete the old password.
5. Leave the long tail of low-value logins for later. Fixing the top 30 accounts removes most of the risk.

Two warnings about bulk shortcuts:
- Exporting your passwords to a CSV, editing it and re-importing it works, but the file holds every password in plain text. If you do it, filter it with a script that never displays values, delete the file and the trash copy the moment you finish, and expect passkeys and shared items not to come back.
- Never paste passwords or an export into a chat window.

## Phase 6: Pointers to your documents

Add a second tab to the map for physical and digital documents. Again, locations only.

- Passports, driver licenses and REAL ID status, with expiration dates
- Birth certificates, marriage certificate, Social Security cards (where they are, not the numbers)
- Will, trust, powers of attorney, health care directive, guardian designations
- Insurance policies (home, auto, life, umbrella, disability), with renewal dates
- Vehicle titles and registrations, with VINs (VINs are fine in the sheet)
- Deeds, mortgage, property tax dates
- Tax returns for the last seven years and where the accountant's copies live
- Beneficiary forms for retirement accounts and life insurance (these override a will, so check them)

For numbers you want to be able to find, add a column called "Number on file" that says where the number lives (for example "locked note: Family IDs" or "password manager secure note"). The number itself does not go in the sheet.

## Phase 7: Break-glass checklist

A one-page checklist for the day something goes wrong. Ask the assistant to turn these into a list with a status column (Not started, In progress, Done):

- Printed hub backup codes in the safe
- Sealed envelope with the master password and phone passcode
- Spouse is a second sign-in device on the hub account
- Emergency access set up on each service that offers it
- Household logins shared with the spouse
- Spouse has done one real walkthrough
- Business accounts have a second person with access
- Estate documents located and the executor knows where they are
- Old password manager account closed

## Phase 8: Keep it alive

A vault that is not reviewed goes stale. Put these on your calendar:

- Quarterly: scan the map for changed logins, new accounts, closed accounts
- Yearly: test the emergency path (can your person really get in?), reprint backup codes if they changed, review beneficiaries and insurance renewals
- After any life event: move, new job, new account, divorce, birth, death. Update the map the same week

## What to expect

Phases 1 to 3 take a few hours spread over a few days. Phase 4 takes an evening. The cleanup in Phase 5 can run for weeks in short sittings, and that is fine. The first time your spouse signs in without you, you will know it worked.
