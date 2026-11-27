THE PTO TRACKER — free giveaway from "Build It With AI" (Episode 21)

Who has how much time off left, what the unused time is worth, and a printable balance
statement for every person — from the two files your business already keeps.

WHAT'S IN THIS FOLDER
- PTO_Tracker.html ....... THE TOOL — the finished, tested build. One file. Open it in any
                           browser. No internet, no account, nothing you paste leaves your
                           machine, and it never reads the clock — you type the date.
- sample/staff.csv ....... the episode's sample staff list (Cedar Hollow Veterinary Clinic —
                           fictional, every address would be @example.com)
- sample/leave.csv ....... the episode's sample leave log
- PROMPTS.txt ............ the exact three prompts from the episode, word for word
- checker.py ............. the independent second implementation (Python) used to verify the
                           tool — run: python3 checker.py staff.csv leave.csv
- engine_v1.js ........... FIRST DRAFT, NOT THE TOOL — kept verbatim, bugs and all (grants the
                           whole year on day one, bills weekends, drops rows silently)
- engine_v2.js ........... SECOND DRAFT, NOT THE TOOL — kept verbatim (pre-spends pending
                           requests, charges January to December, floating-point days)

HOW TO USE IT ON YOUR OWN BOOKS
1. Open PTO_Tracker.html. Click "Try the sample business" to see it work, or drop in
   (or paste) your own two CSVs.
2. Make your staff list a CSV with columns: Employee, Started, Annual Days, Carryover, Day Rate.
   (Day Rate = what one day of that person costs you — it prices the unused balance.)
3. Make your leave log a CSV with columns: Employee, First Day, Last Day, Portion, Status, Note.
   Portion is "full" or "half"; Status is approved / requested / cancelled.
4. Type the as-of date, pick your accrual style and carryover cap, and read the refusals panel
   before you trust anything. The tool sends nothing and stores nothing.

If your export names its columns differently, hand your file and PROMPTS.txt's first prompt to
an AI assistant and tell it what your software calls things.

HONEST LIMITS
- Working days are Monday to Friday. It has no holiday calendar — book public holidays like
  any other day off, or don't log them at all; just be consistent.
- It prices the balance; it doesn't know your state's payout law. In a number of states unused
  vacation is wages owed at separation — ask your accountant which rules apply to you.
- One allowance per person per year. Mid-year allowance changes need a judgement call.
- The sample clinic is fictional. Any resemblance is coincidence.

Found a bug? Ask the AI to fix it — and make it prove the fix on the numbers, the way the
episode does, not with reassurance.
