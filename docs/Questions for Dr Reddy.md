# ClaimFlow: questions for Dr. Reddy

To: Dr. Kavitha Reddy, Head of Claims, Arogya Mitra TPA
From: ClaimFlow project team, LogicVeda
Date: 3 December 2026
Re: BRD v1.0 and the member file AMT_MEMBERS_17NOV.csv (32,656 rows)

We have read the BRD, the document formats and the member file, and have run a dry load of the file.
Every row is accounted for: 12,641 loaded as they are, 19,455 loaded with a stated correction, and
560 left out with a reason (32,656 in all). Questions 1 to 6 decide how the file is loaded. Each has
the rule we will apply if you simply reply "agree". The BRD's own open points 1 to 6 are due 1 to 4
December and are included here.

## Needed before the final load (7 December)

**1. Is it acceptable that we reinterpret these values?** (BRD section 8)
Corrections we make, with the rows affected: insurer spelled several ways, 6,480 rows; corporate
spelled several ways, 1,817 rows (94 spellings become the 38 corporates); relation words such as
Wife, EMP, CHILD 2, 7,517 rows; "3 L" read as 3 lakh, 1,576 rows; "Rs." removed, 899 rows; birth year
written in two digits, 6,009 rows (00 to 26 read as 20xx, 27 to 99 as 19xx; no parent falls in the
first range and no child in the second); birth date given as a year only, 1,623 rows (kept as a year);
birth date after 17 Nov 2026, 52 rows (cleared, not guessed). All dates are read day first: no date in
the file has a month above 12 in the second place, while over 15,000 have a day above 12 in the first.
*If you agree:* we load as described.

**2. How is the sum insured already used this year brought in?** (BRD open point 3, PI, due 2 Dec)
The file has the sum insured only, repeated on every family member, one value per policy. Without
the amount already used, the balance is wrong from the first claim.
*Our suggestion:* one more file with policy number, employee number and amount used so far. Until it
arrives we hold the used amount as "not supplied" and show it on the screen.

**3. Floater or individual? And is a family "policy + employee number"?** (BRD open point 1, SG and PI, due 1 Dec)
The file does not say, for any of the 38 policies, whether the sum insured is shared by the family.
Please send the list, or confirm that all 38 are floater.
On families: a member ID does not tie a family together, because 16,199 dependants carry no -1, -2 suffix.
The employee number does, once the E or EMP prefix is ignored (the same employee appears as 34160,
E34160 and EMP34160 in the file).
*If you agree:* family = policy + employee number with the prefix ignored. 9,495 families are formed.

**4. 883 rows have no employee number. May we place them by member ID?**
Of these, 247 have a suffix and share the member ID of the employee's own row, so they are placed
with that employee. The other 636 have neither. In 9,145 of the 9,508 families that do have an
employee number, the member IDs form an unbroken run that starts with the employee. So we place a
dependant in the family of the nearest employee row just before its member ID in the same policy.
All 883 can be placed this way, and each is marked in the report.
*If you agree:* we load them with that rule. If you do not, they are left out and listed.

**5. Thirteen families with one employee number used twice in one policy** (BRD open point 6, SG, before loading)
In 13 families (93 rows, listed in `families_needing_decision.csv`), two separate runs of member IDs
carry the same employee number, for example 9 IDs under 84073 in policy GHP/BU/20001. Either two employees
share a number, or one family was listed twice, for instance after a prefix change from E to EMP.
We cannot tell which, and a wrong guess gives a wrong balance. These 93 rows are held back for now.
*Please tell us:* for each, one family or two. If two, which number belongs to which run of IDs.
Also three pairs look like the same person under two member IDs (same policy, name and date of birth):
AM40050211 and AM40049572-1, AM40066983-1 and AM40066618, AM40034265-3 and AM40034808-2. Which ID is right?
We found no member ID that repeats with different dates. We removed 467 rows that repeat an earlier
row exactly.

**6. Co-pay: whole family or only the members marked?** (BRD open point 5, KR, due 2 Dec)
Co-pay of 10 or 20 appears on 3,742 rows in 20 policies, and only on FATHER and MOTHER rows. In 2,483
families it differs within the family.
*Our suggestion:* it applies to the member it is marked against, as in the file.

## Needed before the calculation is built (11 December)

**7. Room-rent limit: what does a blank mean, and what is "SINGLE AC"?** (BRD open points 2 and 4, FA)
Blank appears on 9,780 rows and covers all members of 11 of the 38 policies. "NO LIMIT" is separate
(3 policies). "SINGLE AC" covers 2,097 rows in 3 policies. The rest are a rupee amount (10 policies) or
a percentage of the sum insured (11 policies).
*Our suggestion:* blank is stored as "not stated", and the system applies no limit to such a policy
until you tell us whether blank means no limit. For SINGLE AC please give the rule when a hospital has
several such rooms.
Also: which charges are reduced in proportion when the room rent is above the limit? BRD 11 excludes
pharmacy and consumables. Is it all of the rest, or only some categories?

**8. Members who have left.**
1,036 members in the load end before 17 Nov 2026, and 1,976 end earlier than their policy. We keep
them with their own end date, so a claim for an admission before the end date is accepted (BRD 11.5, 11.6).
*If you agree:* nothing more is needed.

**9. Claim stages.** (BRD R11 and 11.10)
R11 lists "finally approved or denied" as one stage. We plan two stages, FINALLY_APPROVED and DENIED,
because only a senior medical officer may deny. BRD 11.10 also says a request registered by mistake is
cancelled with a reason, which is not in R11. We plan CANCELLED as a ninth state.
*If you agree:* we build as planned.

## Still outstanding

**10. The non-payable list** (BRD 14: due 28 November). We have not received it. The calculation
cannot be tested end to end without it.

**11. The authorisation letter format.** Rows 6 to 13 of AMT_document_formats.pdf are blank. What
goes in them (for example conditions, non-payable items, validity)? Is "Rs. 60,000, 10 per cent" a
sample or a standing line?

## What we are doing meanwhile
Loading everything the rules above cover. The 93 rows of question 5 are the only rows held for your answer.
