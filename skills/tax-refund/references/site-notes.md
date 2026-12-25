# Site notes

Observed on real filings between October and December 2026. Treat them as hints from someone who was there recently, not as a script. Check anything that looks different.

## Where things are

| What | Where |
|---|---|
| Personal area (אזור אישי), including registration | `gov.il/he/service/personal_area_taxes` |
| 106 forms per year | Personal area → טפסי 106 |
| Letters and assessments | Personal area → המכתבים שלי |
| Debts and credits | Personal area → ריכוז יתרות |
| Refund simulator, no login | `gov.il/he/service/simulator-employee` |
| Refund request, official page | `gov.il/he/service/itc135` |
| Online return (form 1301 system) | `secapp.taxes.gov.il/shdochshana1301` |
| Bituach Leumi personal area | `ps.btl.gov.il` → אישורים |
| Tax Authority phone line | *4954 |

gov.il tends to block automated fetching, so use the real browser.

## How the pieces fit

The refund request is known as form 135, but online it's a two-part process:

1. **Open a refund case** (פתיחת תיק להחזר מס) and pick the years. This isn't a business file.
2. **Fill in the regular annual return, form 1301,** in its version that includes documents and online submission. The sections relevant to a refund are framed in yellow.

If the return system says the person isn't registered for a year, the case for that year hasn't been opened yet.

## Registration and login

- Registration asks for identity proof, such as a credit card in the person's own name or figures from a 106. One proof may be enough. The page says so.
- The error "אחד הנתונים שגויים" after the SMS code may mean a wrong permanent code, an old SMS, or a problem on their side. If fresh attempts fail, try again later.
- Sessions expire quietly, and a click can land on the login page. The return may have been saved as a draft. The return system's menu has a status check (בדיקת מצב שידור).

## Figures on the return

The 106 prints the return's field numbers next to its amounts, which makes the mapping easy. When a line shows two numbers, they're for the registered spouse and the other spouse. The ones that usually matter:

| Field | Meaning |
|---|---|
| 158 / 172 | Salary |
| 194 / 196 | Bituach Leumi payments received as an employee |
| 244 / 245 | Insured income |
| 248 / 249 | Employer pension deposits |
| 045 / 086 | Employee pension deposits, which earn a credit |
| 042 | Income tax withheld, all payers together |
| 020 | Israeli resident credit |

Field numbers can change between years, so go by the label.

## Traps

- **Radio buttons that look selected but aren't.** Setting values by script often doesn't register. Use real clicks, then confirm the state.
- **Answers that vanish after saving or uploading.** The new-immigrant question did this every time, even when the answer was "not relevant". Re-check every tab after returning from the document upload.
- **Contradictory optional answers.** If the person was unmarried that year, leave the spouse's questions blank. If they were married, see the couples rule in `entitlements.md` first. Filling in optional sections that don't apply causes validation errors.
- **Page elements move after every reload.** Find them again each time.
- **Locked bank fields.** If an account is already on record, tick the box saying the account changed and proof is attached, if that's true.
- **Uploads.** There are several hidden file inputs. Check that every file is listed as received (נקלט בהצלחה).
- **Blocked downloads.** Browsers may stop a second automatic download from the same page. The person can allow it, or you can reload and fetch one file at a time.
- **An earlier request for the same year.** An old one may have been sent and never processed. Check for an assessment, missing documents and the balance. A new return replaces the old one, so tell the person before they agree to that.
- **Adding documents after submission** is possible from the return system's menu, but not while the return is still being processed.
- **Bituach Leumi certificates** are sometimes unavailable for a while. Try the other certificates, the letters, or another day.
