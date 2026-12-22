---
name: weryfikacja-cytatow
description: Use whenever a Polish case number (sygnatura, e.g. "III CZP 6/21", "I ACa 1890/22", "KIO 1000/24") or a Polish statute provision appears in the user's text, in a document, in your own draft or in another AI's answer — before citing it, quoting it or relying on it. Checks that rulings exist and provisions say what is claimed.
---

# Weryfikacja cytatów (Prawnet)

Never cite a Polish ruling or provision from memory. Verify it first with the Prawnet tools.

## Case numbers
1. Collect every case number. Send up to 50 at once to `sprawdz_sygnature` (a whole paragraph is fine).
2. When the text gives a court and date next to a case number, check that one separately with the `sad` and `data` (YYYY-MM-DD) fields — only then do you get `w_podanym_sadzie` and `data_zgodna`.
3. Read the status:
   - `znaleziono` — exists; cite it with court, date and the prawnet.pl link from `citations`.
   - `brak` — strong signal the ruling is made up. Do not cite it; say so plainly.
   - `poza_zakresem` — Prawnet does not know. Do not claim it exists or not; point to the official source.
   - `inny_sad`, `niejednoznaczne` — the number belongs to another court or to several; ask or show the candidates.
   - warning `numer_nietypowy` — number higher than any issued that year: likely typo or invention.
4. Never "correct" the court or date in the user's citation to the one in our database — show the mismatch instead.
5. Resend anything listed in `ostrzezenia` / `fragmenty_nierozpoznane`.

## Provisions
- `sprawdz_cytat` (act year and position, article, `cytat` = the quoted wording, optional `data` = date of the document or event) — verdict `zgodny` / `drobne_roznice` / `rozbiezny` / `nie_odnaleziono`, word-level differences and the correct fragment (`cytat_poprawny`). Use it for every quoted provision; for a reference without a quotation use `tresc_przepisu` and check that the article says what the document attributes to it.
- For a document with a date, `sprawdz_pismo` with `data_pisma` checks all provisions at once and flags wording changed after that date.
- Status `nie_znaleziono` = no such article or act: say the citation is wrong. `brak_tekstu` = we lack the text, not that the article does not exist.

## Output
A table: citation as written | status | court and date per Prawnet | link | remark. Then a one-line summary (e.g. "2 of 14 case numbers not found").
End with: wyniki mają charakter informacyjny i nie są poradą prawną.
