# Prototyp E2: checklista i ścieżka NFZ

Klikalna makieta mobilna (390 px) do eksperymentu E2 z Supersprintu EndoKompasu.
Statyczny HTML zbudowany z `../design system/`. Ten folder jest katalogiem głównym (Root Directory) projektu na Vercelu.

- Plan eksperymentu: `super-brain/3-Projects/endokompas/supersprint/2026-10-31-dzienniczek-i-wizyta/experiments/bet-pack.md` (E2)
- Szkice treści: `.../experiments/materials.md`
- Link, zrzuty i notatki: `super-brain/3-Projects/endokompas/prototypes/2026-12-03-e2-checklista-i-sciezka-nfz/`

Prototyp nie ma formularzy wysyłanych na serwer. Od 2026-12-15 ma PostHog (analityka i nagrania sesji, `assets/posthog.js`).

Adres: https://endokompas-prototype-x79b.vercel.app/

## Sprawdzenie po publikacji

Po każdym wdrożeniu, przed sesją, na telefonie (ok. 3 minuty):

1. Otwórz adres. Ekran Dziś się ładuje, fonty i ikony wyglądają normalnie, dolne menu stoi na dole.
2. Dziś → Checklista przed wizytą: zaznacz jedno pole, potem „Wróć”.
3. Dziś → Ścieżka NFZ → dowolny ośrodek → „Wróć” na ścieżkę.
4. Dolne menu → Wiedza → jeden artykuł się otwiera.
5. Na Vercelu (Deployments) najnowsze wdrożenie ma status Ready i opis zgodny z ostatnim commitem.

Jeśli któryś krok się nie uda, nie wysyłaj linku osobom badanym i przejdź do planu poniżej.

## Kto reaguje i co robić, gdy link nie działa

- **Reaguje:** Beata, prowadząca sesje i właścicielka projektu na Vercelu.
- **W czasie sesji:** nie naprawiaj na żywo. Udostępnij ekran ze zrzutami (`*-390.png` i `arena/` w folderze prototypu w super-brain) i prowadź zadanie na nich. Zanotuj, co się stało i o której.
- **Po nowym wdrożeniu, które coś zepsuło:** Vercel → projekt → Deployments → poprzednie działające wdrożenie → menu ⋯ → Instant Rollback. Potem powtórz „Sprawdzenie po publikacji”.
- **Gdy nie działa cały Vercel:** przełóż sesję albo prowadź ją na zrzutach.

## Jak zauważamy błędy

Od 2026-12-15 prototyp wysyła zdarzenia i nagrania sesji do PostHoga (projekt „Default project”, region US, bez identyfikacji osób, pola maskowane). Poza tym problemy wychodzą na dwa sposoby:

- prowadząca notuje w notatce z sesji, co nie zadziałało (ekran, krok, telefon i przeglądarka), bez danych osoby badanej;
- Vercel pokazuje stan każdego wdrożenia (Deployments) i wysyła e-mail, gdy wdrożenie się nie uda.
