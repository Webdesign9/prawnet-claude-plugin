---
name: kontrahent
description: "Use when the user wants to check a Polish company before signing, paying or suing — by NIP, KRS number or name: who represents it, is it in liquidation or bankruptcy, is it a VAT payer, is a bank account on the VAT white list, has it been in court."
---

# Sprawdzenie kontrahenta

1. `firma_krs` (krs, nip or vat_ue) — name, legal form, registration date, capital, PKD, status, proceedings (liquidation, bankruptcy, restructuring); VAT block; VIES. It returns no natural persons: for board members point to the KRS extract link (`odpis_url`).
1a. `historia_krs` (krs) — the entry's history from the full extract: earlier names, seats and addresses, capital, representation method, board changes (functions and dates), last entries with case numbers, the last annual financial statement filed, and `sygnaly_12m` (name / seat / board / capital changes in the last 12 months, statements over 2 years old). Report the signals as register facts, not as a verdict on the company.
1b. `beneficjenci_rzeczywisci` (nip or krs) — the CRBR filing: number of beneficial owners, their citizenship and country of residence, kind and size of rights (direct / indirect), filing dates, corrections and reported discrepancies; no names. `brak_danych` can be lawful (listed companies, partnerships without the duty) — say so, never call it a violation. A foreign beneficial owner or a discrepancy is a point to ask about, not a finding.
1c. `dzialalnosc_ceidg` (nip) — when `firma_krs` finds no KRS entry (a sole trader): the CEIDG status (active, suspended, removed), start, suspension, resumption and end dates, REGON, PKD and municipality. It returns no name, address or contacts: for those point to the public CEIDG search. A suspended or removed entry is a fact to raise with the user before signing, not a verdict.
2. `sprawdz_rachunek` — if the user has an account number from an invoice or contract, check it against this company on the VAT white list (split payment and the tax-deduction risk when paying over 15 000 zł to an unlisted account).
3. `profil_procesowy` — litigation profile in published rulings. Works for entities whose names stay unanonymised (Skarb Państwa, ZUS, PZU, UFG, NFZ…) and for groups (banks, insurers); for most companies the result is `nie_rozpoznano` — say that court publications anonymise company names, not that the company has no disputes.

## Output
A counterparty card: identification | status and warnings | VAT / account | court history. Then concrete checks before signing (e.g. whether the signatory may represent the company alone, per the KRS extract).
Report facts with source and date; never rate the company's reliability in one word. Data from public registers may be up to 24 h old.
End with: informacja, nie porada prawna.
