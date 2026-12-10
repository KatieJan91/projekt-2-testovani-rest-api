# Projekt 2 – Testování REST API

Finální projekt č. 2 z kurzu **Testing Akademie ENGETO**.

Testovala jsem REST API aplikace pro správu studentů (https://test-app.engeto.cz/students). Požadavky jsem posílala v **Postmanu** a každý výsledek ověřovala **SQL dotazem přímo v databázi** v **DBeaveru**. Nestačilo mi, co API odpoví: kontrolovala jsem, co se opravdu uložilo.

## Co jsem testovala

| Metoda | Endpoint | Funkce |
| --- | --- | --- |
| POST | `/login` | přihlášení a získání tokenu |
| POST | `/students/` | vytvoření studenta |
| GET | `/students/{id}` | získání studenta |
| PUT | `/students/{id}` | úprava studenta |
| DELETE | `/students/{id}` | smazání studenta |

## Výsledky

- **24 testovacích scénářů**: pozitivní, negativní a hraniční hodnoty
- **Exekuce:** 12 testů prošlo, 12 selhalo
- **Bug report:** 8 nalezených chyb, z toho 3 kritické

## Nalezené chyby

| ID | Chyba | Závažnost |
| --- | --- | --- |
| BUG-01 | Příjmení se při vytvoření ukládá velkými písmeny | střední |
| BUG-02 | PSČ (zipCode) se neuloží do databáze u žádného studenta | kritická |
| BUG-03 | Požadavek bez tokenu vrací 403 místo 401 | střední |
| BUG-04 | API nekontroluje formát e-mailu | střední |
| BUG-05 | API vytvoří studenta bez jakýchkoli údajů | střední |
| BUG-06 | GET a DELETE na neexistujícího studenta vrací 500 místo 404 | střední |
| BUG-07 | PUT přepíše i pole, která nebyla v požadavku | kritická |
| BUG-08 | DELETE ohlásí úspěšné smazání, ale záznam v databázi zůstane | kritická |

Ke každé chybě jsem v PDF uvedla očekávané a skutečné chování, pravděpodobnost, závažnost, návrh opravy a testy pro retest.

## Ukázka ověření v databázi

```sql
SELECT * FROM students
WHERE email = 'harry.potter.tc03@test.cz';
```

## Co jsem se naučila

- Status kód `200 OK` ještě neznamená, že je všechno v pořádku. Data je potřeba ověřit i v databázi.
- Psát bug report tak, aby vývojář chybě porozuměl napoprvé a věděl, co po opravě znovu otestovat.

## Výstup

📄 [`Projekt2_Testovani_REST_API.pdf`](Projekt2_Testovani_REST_API.pdf): testovací scénáře, exekuce testů a bug report

Autor: Bc. Kateřina Jančářová
