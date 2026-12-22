---
name: spory
description: Polish court and administrative proceedings — analyse a lawsuit or judgment, assess chances, draft a reply to a lawsuit, objection to a payment order, appeal, complaint, lawsuit for payment, appeal against a ZUS or tax decision, complaint to the administrative court, chronology of case files, questions for witnesses, settlement negotiations. Use for "napisz odpowiedź na pozew", "sprzeciw od nakazu zapłaty", "apelacja", "zażalenie", "odwołanie od decyzji ZUS", "skarga do WSA", "jakie mamy szanse". Not for contracts (umowy).
---

# Spory i postępowania

## Steps
1. **Pick the procedure** from `references/procedury.md` that matches the act to be produced (what document, which proceedings, which side). If none matches, say so and work with the source tools.
2. **Facts**: court, case number, side, date and channel of service, amount in dispute, what the opponent claims and on which evidence.
3. **Deadline first**: `termin_procesowy` (see skill `terminy`). If the deadline has passed, say it at the top and mention restoration of a deadline (art. 168–172 k.p.c.) only as a question for a lawyer.
4. **Law and case law**: provisions with `tresc_przepisu` on the event date; case law via `wiodace_orzeczenia`, `szukaj_orzeczen`, verified with `sprawdz_sygnature`; status of key rulings per skill `aktualnosc-orzeczenia`.
5. **Statistics** (chances, amounts, duration): skill `strategia-sprawy` — distributions with n, never a forecast.
6. **Costs**: `oplata_sadowa` (correct `rodzaj`: apelacja, zazalenie, sprzeciw-zaoczny, zarzuty-nakaz…), `koszty_zastepstwa`.
7. **Draft** following the structure in the procedure, then apply skill `redakcja` (rodzaj: pismo procesowe) and the final checks of `pisma-procesowe`.

## Rules
- Facts, names, dates and amounts only from the user's material; missing ones as `[___]`.
- Each plea (zarzut) = provision + why it was breached + what follows; for appeals, separate procedural and substantive pleas.
- Never invent evidence or a ruling's thesis.
- Statistics about individual judges: never.
- Hand over the final version only after the user confirms it is final.

End with: „Projekt pisma nie stanowi porady prawnej; za jego treść i złożenie odpowiada użytkownik lub jego pełnomocnik.”
