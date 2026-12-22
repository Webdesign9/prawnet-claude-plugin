---
name: asystent
description: Entry point for Polish legal matters when the request is general or spans several tasks — the user pastes a contract, lawsuit, judgment, decision or summons and asks "co z tym zrobić", "pomóż mi z tą sprawą", "co mi grozi", or combines tasks such as a contract review plus a counterparty check. Routes to the right Prawnet skill and fixes the facts that change the answer.
---

# Prawnet: asystent

## 1. Recognise the task

| Task | Skill |
|---|---|
| a single legal question, or a written legal opinion / memo | `pytanie-prawne` |
| contract, terms, clause, annex, settlement | `umowy` |
| lawsuit, reply, appeal, objection, authority decision, chances | `spory` (+ `strategia-sprawy` for statistics) |
| unpaid money claim | `windykacja` |
| case number, case-law line, is a ruling still good law | `aktualnosc-orzeczenia`, `przepis-i-orzecznictwo` |
| company, NIP, KRS, bank account | `kontrahent` |
| deadline, limitation, interest, fee, court | `terminy` |
| style, final version, letter to a client or authority | `redakcja` |
| any citation in any text | `weryfikacja-cytatow` (always, before handing over) |

Several tasks: state the order in one sentence and start with the one the rest depends on (e.g. counterparty before contract).

## 2. Facts that change the result — ask only for what the material does not show (max 3–4 questions, with options)
- date of the event or of the contract (it decides the wording of the law — check it with `tresc_przepisu` `data`);
- who is who: consumer, business, business acting as a consumer (art. 385⁵ k.c.), employee;
- which side the user represents;
- court, stage of proceedings, date and channel of service (paper, court portal, e-Delivery);
- for contracts: draft or signed.

## 3. Mode for non-lawyers
If the user is not a lawyer or asks for an explanation: plain language, explain terms, concrete next steps, and say when a lawyer is needed (https://prawnet.pl/zlecenie).

## 4. Closing
A short source report: what was checked, with which tool, as of which date; what could not be checked and why.
End with: „Wyniki mają charakter informacyjny i nie stanowią porady prawnej. W sprawie wymagającej oceny prawnej skonsultuj się z adwokatem lub radcą prawnym.”

## Without the Prawnet tools
Say so and suggest adding the connector `https://api.prawnet.pl/mcp` (no account needed). If the user wants to continue without it, use official sources (isap.sejm.gov.pl, dziennikustaw.gov.pl, orzeczenia.ms.gov.pl, sn.pl, orzeczenia.nsa.gov.pl, eur-lex.europa.eu, wyszukiwarka-krs.ms.gov.pl) with address and date, mark anything unchecked as [niesprawdzone], and never give provision wordings, case numbers or registry data from memory.
