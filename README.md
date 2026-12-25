# Israel tax refund, on autopilot

Skills that let Claude get your Israeli income-tax refund (החזר מס) for you. It finds which years you're owed money for, pulls your forms, fills in the return and tells you what to expect. You log in, check the summary and make the final click.

**[עברית למטה](#עברית)**

## Use it

Open Claude somewhere it can control a browser, such as the desktop app or Claude Code with Claude in Chrome, and paste this:

```
Get me my Israeli tax refund. Follow the instructions in
https://github.com/DeanBaron/israel-tax-refund
(start with skills/tax-refund/SKILL.md)
```

To install it permanently in Claude Code:

```
/plugin marketplace add DeanBaron/israel-tax-refund
/plugin install israel-tax-refund@israel-tax-refund
```

Then just say "get me my tax refund".

## Have ready

- Your phone and ID number
- A credit card in your name, if you've never registered on the Tax Authority's site
- A bank account ownership confirmation (אישור בעלות חשבון) from your bank's app

You don't need your old 106 forms. Claude gets them from the Tax Authority's site.

## Who it's for

People who were salaried in the last six years, especially if they changed jobs, worked part of a year, or had a job that took far too much tax. Years when you were self-employed or controlled a company need a different process. Claude can still do your other years.

**Watch the deadline.** Each year expires six years after it ends. 2020 closes on 31 December 2026.

## What happens

1. A few quick questions, then you log in.
2. Claude checks every open year and estimates each refund with the Tax Authority's own simulator.
3. It fills in the return and attaches the documents.
4. You review the numbers and submit.
5. It offers to set a reminder. Simple cases are often paid within one to three months. Later, ask "what's happening with my tax refund?".

## Did it work for you?

Give the repo a ⭐. It helps other people see that this is real and worth trying.

## Good to know

You type your own ID, passwords, codes, card and bank details. Nothing is submitted without you. Your documents stay on your computer, apart from what Claude processes and what you send to the official sites.

**This is not tax advice, and you use it at your own risk.** You're responsible for what you submit. Read the [disclaimer](DISCLAIMER.md). MIT [license](LICENSE).

---

## עברית

<div dir="rtl">

סקילים שנותנים ל-Claude להוציא לכם החזר מס. הוא בודק באילו שנים מגיע לכם כסף, מושך את טופסי 106, ממלא את הדוח ואומר לכם כמה לצפות. אתם מתחברים, בודקים את הסיכום ולוחצים על ההגשה.

**איך משתמשים:** פותחים את Claude במקום שבו הוא יכול לשלוט בדפדפן (אפליקציית הדסקטופ, או Claude Code עם Claude in Chrome) ומדביקים:

</div>

```
תוציא לי החזר מס. תעבוד לפי ההוראות כאן:
https://github.com/DeanBaron/israel-tax-refund
(תתחיל מ-skills/tax-refund/SKILL.md)
```

<div dir="rtl">

**מה להכין:** טלפון, מספר תעודת זהות, אישור בעלות חשבון מאפליקציית הבנק, וכרטיס אשראי על שמכם אם אף פעם לא נרשמתם לאתר רשות המסים. לא צריך טופסי 106 ישנים.

**למי זה מתאים:** למי שהיו שכירים בשש השנים האחרונות, בעיקר אם החלפתם עבודה או עבדתם רק חלק מהשנה. שנים שבהן הייתם עצמאים או בעלי שליטה בחברה דורשות מסלול אחר, אבל Claude עדיין יכול לטפל בשאר השנים.

**שימו לב למועד:** את שנת 2020 אפשר להגיש רק עד 31.12.2026.

**עבד לכם?** תנו ⭐ לפרויקט. זה עוזר לאחרים להבין שזה אמיתי.

**זה לא ייעוץ מס, והשימוש על אחריותכם בלבד.** פרטים ב-[DISCLAIMER](DISCLAIMER.md).

</div>
