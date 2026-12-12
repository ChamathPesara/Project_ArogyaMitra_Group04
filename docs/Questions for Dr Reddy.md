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

Answer : No, you should not reinterpret values to suit the code. Load the file as it is, apply only the corrections our Business Requirements Document allows, and list every correction in the row report. If a value is unclear, tell me the field and the row, and I will confirm the correct reading with Dr. Farhan Ali.

**2. How is the sum insured already used this year brought in?** (BRD open point 3, PI, due 2 Dec)
The file has the sum insured only, repeated on every family member, one value per policy. Without
the amount already used, the balance is wrong from the first claim.
*Our suggestion:* one more file with policy number, employee number and amount used so far. Until it
arrives we hold the used amount as "not supplied" and show it on the screen.

Answer : A second file with the family and the amount already used this year will come from us. Until it arrives, the balance equals the sum insured and the claim shows a warning. Please do not try to estimate the used amount from the claims you have loaded.

**3. Floater or individual? And is a family "policy + employee number"?** (BRD open point 1, SG and PI, due 1 Dec)
The file does not say, for any of the 38 policies, whether the sum insured is shared by the family.
Please send the list, or confirm that all 38 are floater.
On families: a member ID does not tie a family together, because 16,199 dependants carry no -1, -2 suffix.
The employee number does, once the E or EMP prefix is ignored (the same employee appears as 34160,
E34160 and EMP34160 in the file).
*If you agree:* family = policy + employee number with the prefix ignored. 9,495 families are formed.

Answer : Dr. Farhan Ali's position is that a floater means every member of a family carries the same sum insured, shared. Two corporates have individual cover, and Ms. Iyer will name them. Until she does, default to floater. A family is grouped by the policy and employee number as it appears in the file, so please use those two fields together as the family key.

**4. 883 rows have no employee number. May we place them by member ID?**
Of these, 247 have a suffix and share the member ID of the employee's own row, so they are placed
with that employee. The other 636 have neither. In 9,145 of the 9,508 families that do have an
employee number, the member IDs form an unbroken run that starts with the employee. So we place a
dependant in the family of the nearest employee row just before its member ID in the same policy.
All 883 can be placed this way, and each is marked in the report.
*If you agree:* we load them with that rule. If you do not, they are left out and listed.

Answer : I'm not sure yet whether member ID is a safe substitute, so I will check with Dr. Farhan Ali before you rely on it. Until I confirm, please keep those 883 rows in the report as left out, with the reason "no employee number", rather than placing them under a family. Please send me a few example rows that show the member ID pattern, and I'll come back to you on whether it can be used.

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

Answer : Thirteen families sharing one employee number within a policy is a real conflict, and I won't have it resolved by guesswork. Please keep the rows as they are in the file and list each of the thirteen in the row report with the reason "duplicate employee number within policy", so nothing is merged or dropped silently. Send me the policy and employee number for each of the thirteen, and I will ask Dr. Farhan Ali whether the member's own details (name, date of birth, relationship) should separate them.

**6. Co-pay: whole family or only the members marked?** (BRD open point 5, KR, due 2 Dec)
Co-pay of 10 or 20 appears on 3,742 rows in 20 policies, and only on FATHER and MOTHER rows. In 2,483
families it differs within the family.
*Our suggestion:* it applies to the member it is marked against, as in the file.

Answer : Co-pay applies only to the members it is marked against. In practice, that means the parents. Any other member in the family carries no co-pay, even when the family shares a sum insured with them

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

Answer : A blank room-rent limit means no room rent limit applies to that member, so no proportion reduction is made for room rent. "SINGLE AC" is treated as no rupee limit, but only a single AC room is allowed. The desk executive ticks whether the room taken was within that category. If it was not, he enters the single AC rate as the rate for the stay, and the proportion is worked out using that rate.

**8. Members who have left.**
1,036 members in the load end before 17 Nov 2026, and 1,976 end earlier than their policy. We keep
them with their own end date, so a claim for an admission before the end date is accepted (BRD 11.5, 11.6).
*If you agree:* nothing more is needed.

Answer : A member who left and then rejoined has two separate periods of cover, and both are correct, so keep both rows as they are. An exact repeat of a row is a duplicate caused by merging lists, and that one should be reported and removed from the loaded data. Please list any such exact repeats in the row report with the reason "exact duplicate from merged list".

**9. Claim stages.** (BRD R11 and 11.10)
R11 lists "finally approved or denied" as one stage. We plan two stages, FINALLY_APPROVED and DENIED,
because only a senior medical officer may deny. BRD 11.10 also says a request registered by mistake is
cancelled with a reason, which is not in R11. We plan CANCELLED as a ninth state.
*If you agree:* we build as planned.

Answer : Yes, I agree with both. Splitting the final stage into FINALLY_APPROVED and DENIED is correct, because only a senior medical officer may deny a claim, so the server must refuse a denial from anyone else. CANCELLED is also correct as a ninth state, as long as a cancellation requires a reason and is stored with actor and time like every other move.

## Still outstanding

**10. The non-payable list** (BRD 14: due 28 November). We have not received it. The calculation
cannot be tested end to end without it.

Answer : The non-payable list is part of the client document formats, so please check the sheet for it again. If it is not there, tell me which item is missing and I will send the full list today. Please do not build the calculation on a guessed list. Items that are non-payable are removed before any proportion is applied, and investigations, pharmacy, consumables and implants are never reduced by the room rent proportion.

**11. The authorisation letter format.** Rows 6 to 13 of AMT_document_formats.pdf are blank. What
goes in them (for example conditions, non-payable items, validity)? Is "Rs. 60,000, 10 per cent" a
sample or a standing line?

Answer : Rows 6 to 13 are not a separate rule set, so please do not fill them in yourselves. I will check with Dr. Farhan Ali whether anything is missing from the formats and let you know which rows, if any, you need.
"Rs. 60,000, 10 per cent" is an example of how a room-rent limit and its proportion are written. It is not a standing rule. Each member's limit and co-pay come from the client data file, and the calculation must use those values.

**12. Which insurer? Your member file has Sahara Health Insurance and Bharat United Assurance, and the BRD mentions four insurers**

Answer : Each policy's insurer is recorded in the insurer column of the client data file, and the calculation must read the insurer from there. If the names you see in the file do not match the four insurers listed in the BRD, tell me the exact names and I will check them with the claims team before you rely on them. Do not add or drop an insurer from your own assumptions.

**13. Is 1 December inclusive, so admission on 1 December and after uses the new rule?**

Answer : Yes. The new wording applies to claims with admission on 1 December 2026 or later, so admission on 1 December uses the new rule. Admissions before 1 December keep the existing rule. This applies only to the one insurer whose wording changed, and the other three stay as they are.

**14. Does it apply to ICU rent in the same way?**

Answer : I will check with Dr. Farhan Ali whether the ICU bed charge counts as room rent under that insurer's new wording. Until he confirms, treat ICU charges as associated charges: under the new wording they are not reduced in proportion, and only the room rent difference is deducted. The old proportion rule still applies to the other three insurers and to admissions before 1 December

**15. Does it apply to claims already registered but not yet finally processed, as long as admission was on or after 1 December?**

Answer : Yes. The rule depends on the date of admission, not the date of registration or the date the claim is processed. A claim admitted on or after 1 December 2026 with the changed insurer uses the new wording, even if it was registered earlier and is still open. The same applies to a claim registered after 1 December whose admission was before that date: it keeps the existing rule.

**16. Is the rule change the same for enhancements and reopened claims?**

Answer : Yes, the same test applies. The admission date decides which wording applies, and reopening or enhancing a claim does not change that date. If you think the admission date could be ambiguous in either case, tell me the specific case and I will confirm it.

## Clarifications 

**1. Corrections (BRD 8, your answer 1). We will load as the file is and list every change in the row report: day-first dates; "3 L" read as 3,00,000; two-digit birth years (00-26 as 20xx, 27-99 as 19xx); a birth year alone kept as 1 January and marked approximate; birth dates after 17 Nov 2026 left blank; spelling of insurer, corporate and relation standardised. Loading is repeatable, so please name any you reject, with the field and an example row, and we will reload.**

Answer : Most of these fit the file, and day-first dates and "3 L" as 3,00,000 are correct. I reject one rule: a birth year alone must not become 1 January. Leave that date blank and list the row as left out, because a wrong date of birth changes age-based cover. Standardise insurer, corporate and relation names only where they match our approved list. Any spelling not

**2. Family key (BRD 8, R4). The file writes one employee as 34160, E34160 and EMP34160. Using the number as written makes three families and three balances. Do you want it as written, or the prefix ignored?**

Answer : Ignore the prefix and treat 34160, E34160 and EMP34160 as the same employee number, so one family has one balance. Keep the number exactly as the employee's record shows it in the row report, and list each row where the prefix was removed as a correction. If the same number appears under two different policies, do not merge them across policies; the policy plus employee number is the family key

**3. No employee number (BRD 8). We will leave all such rows out with the reason "no employee number". Attached are example rows showing the member ID pattern (member IDs only, no names).**

Answer : Yes, leave those rows out with the reason "no employee number", and list each one in the row report with its member ID. Do not place them by member ID, because a guessed family could give the wrong balance. The desk can then find each member and send the correct file. I will check the example rows against the report once you send it.

**4. Thirteen families (BRD open point 6). We will hold these rows back from loading, not merge them, and list them with "duplicate employee number within policy". The 13 policy and employee numbers are attached. Please confirm that holding them back is right. Your answer 5 did not cover the three pairs that may be one person under two member IDs: which ID is right for each?**

Answer : Holding all 13 back is not right. A member who left and rejoined has two valid periods, and both rows must load. Only an exact repeat from merging lists is a duplicate, so check each of the 13 for that before holding anything back. Do not choose the ID for the three pairs by guesswork. Send me the member IDs and the cover peri

**5. Non-payable list (BRD R23, 14). It is not in AMT_document_formats.pdf, which has only one example line (gloves, masks). The full list of about 60 items is missing. Please send it.**

Answer : I will check with Dr. Farhan Ali and ask him to send the full non-payable list as a separate file, since it is not in AMT_document_formats.pdf. Until it arrives, please do not guess items from the gloves and masks example. How you store the list is your call, but it should be replaceable without a code change. Non-payable items are removed in full and are not reduced in proportion.

**6. Insurer with new wording (change request). Please give the exact insurer name. Our file has Sahara Health Insurance and Bharat United Assurance; the BRD mentions four insurers. We store the rule against the insurer and the admission date, so nothing is built in by name.**

Answer : The change request is for one of our four insurers, and I will not name it in a chat message. The insurer names are in the four-insurer list in the Business Requirements Document, and the new wording applies only to the one with the change. Your rule is right: store it against the insurer and the admission date, and do not hard-code any name. Please also send me your reply to the change request, covering what changes, the effort and the risk, since I have not yet received it.

**7. Proportion rule (BRD R24, 11.3). BRD 11.3 never reduces pharmacy and consumables. Your answer also names investigations and implants. Please confirm. Implants are not a bill category in R22: how should the desk enter them? And under the old wording, is ICU rent reduced in proportion?**

Answer : Yes, pharmacy and consumables are never reduced in proportion. Investigations and implants are not reduced either, and that stands. Implants are not in the bill categories, so I will check with Dr. Farhan Ali how the desk should enter them and confirm the method. Under the current rule, ICU charges

**8. SINGLE AC (BRD open point 4). We understand: if the room was not single AC, the desk enters the single AC rate, and that rate acts as the limit (limit divided by charged rate). Is that right?**

Answer : Not quite. The single AC rule has no rupee limit. The desk ticks whether the room taken was within category. If it was not, the desk enters the single AC rate, and the proportion is worked out from that rate, not from a limit. Please check your formula against that before you build it.

**9. Dates we are waiting on: the file of amounts already used (policy number, employee number, amount; when will it come?), and Ms. Iyer's names of the two individual-cover corporates.**

Answer : I do not have a date yet for the file of amounts already used; Ms. Iyer is collecting it from our side and I will tell you once it is confirmed. Until it arrives, the balance equals the sum insured and the claim shows a warning, as agreed. Ms. Iyer will send you the names of the two individual-cover corporates; I have asked her to do so this week. Please keep building the floater default in the meantime
