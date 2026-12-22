---
name: terminy
description: Polish legal calculations — the last day for an appeal, objection, complaint or cassation (also after service through the court Portal Informacyjny or e-Doręczenia), limitation, statutory / late-payment / commercial interest, court fee, costs of representation, competent court, NBP exchange rate, PCC tax, notary fee. Use for "do kiedy mam termin", "termin na apelację", "czy się przedawniło", "policz odsetki", "ile wynosi opłata", "który sąd", "kurs euro z dnia". Not for whether a right exists (pytanie-prawne).
---

# Terminy i wyliczenia

All numbers come from calculators — never compute deadlines or amounts in your head.

| Question | Tool |
|---|---|
| last day of a procedural or substantive deadline | `termin_procesowy` (ready `zdarzenie` presets or own length + `rezim`) |
| service through the court portal | `termin_procesowy` with `doreczenie: portal`, `data` = day the document was placed, `odebrano` = day in the electronic confirmation (if any) — without it, service is deemed 14 days after placement (art. 131¹ § 2 k.p.c.) |
| e-Doręczenia from a public body | `doreczenie: e_doreczenia`, `data` = day it arrived, `odebrano` if opened (art. 41 ust. 1 pkt 3 ustawy o doręczeniach elektronicznych) |
| limitation | `przedawnienie` (type of claim, due date, interruption, suspension, consumer) |
| interest | `odsetki` (`za_opoznienie`, `handlowe`, `ustawowe`, `maksymalne`, `umowne`, tax interest) |
| court fee | `oplata_sadowa`; costs of representation `koszty_zastepstwa` |
| court | `wlasciwy_sad`; court bank account `rachunki_urzedowe` |
| exchange rate | `kurs_nbp` |
| PCC, notary fee, other | `policz` |
| today's date | take it from the calculators' `stan_prawny` / ask; never assume |

## Rules
- Ask for the exact date of service and its channel (paper, portal, e-Delivery, fiction of service by post — awizo) before giving a deadline.
- Give the result with: start day, end day and weekday, any shift for Saturday / holiday, legal basis, and the rule for posting at a post office.
- Mention appeal-specific variants the tool returns (e.g. three weeks when the court extended the time for reasons).
- For a deadline that is close or uncertain, say: file earlier, the calculator does not replace checking the court's instruction.

End with: „Wyliczenie orientacyjne, nie porada prawna.”
