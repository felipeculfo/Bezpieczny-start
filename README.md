> **Informacja o autorstwie:** Osoba udostępniająca to repozytorium nie jest autorem kodu ani zawartej w nim dokumentacji. Cały prototyp aplikacji oraz załączony brief zostały wygenerowane przy pomocy narzędzi sztucznej inteligencji (AI) w celach koncepcyjnych i demonstracyjnych.

# Bezpieczny Start — pakiet dla IT

- `index.html` — działający samodzielny prototyp HTML/CSS/JavaScript, bez bibliotek.
- `BRIEF_DLA_IT.md` — opis funkcji, zasady gry, wymagania dla wersji produkcyjnej i gotowy prompt dla programisty/narzędzia AI.

## Uruchomienie
Otwórz `index.html` w nowoczesnej przeglądarce. Możesz też uruchomić lokalny serwer:
`python -m http.server 8000`
i wejść na `http://localhost:8000`.

## Ograniczenia
To prototyp frontendowy. Blokada jest przechowywana w localStorage i może zostać ominięta przez wyczyszczenie danych przeglądarki lub zmianę urządzenia. W produkcji blokada musi być egzekwowana na serwerze. Brak kont, backendu, zdjęcia parkowania, AI i integracji z operatorem. Próg 17/20 i limit 1 sekundy są założeniami demonstracyjnymi, a nie potwierdzonym testem zdolności do kierowania.
