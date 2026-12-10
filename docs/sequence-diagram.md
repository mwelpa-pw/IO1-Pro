# Diagram sekwencji — dodanie taska i rekalkulacja planu

Diagram przedstawia przebieg interakcji między użytkownikiem, systemem **calendarAI** oraz komponentem **Agent** podczas dodawania nowego taska (UC-03) i automatycznej rekalkulacji planu (UC-08).

![Diagram sekwencji — dodanie taska i rekalkulacja planu](media/sequence-diagram.svg)

## Uczestnicy

- **Użytkownik** — jedyny aktor zewnętrzny (zgodnie ze słownikiem domenowym i przypadkami użycia).
- **System calendarAI** — główna aplikacja odpowiedzialna za zapis danych, aktualizację kalendarza oraz komunikację z użytkownikiem.
- **Agent** — komponent systemu odpowiedzialny za przeliczanie planu na podstawie kalendarza, tasków, przedziałów chronionych, kontekstu dnia, kontekstu użytkownika i preferencji pracy.

## Przebieg scenariusza

1. **Dodanie taska (UC-03):** Użytkownik wprowadza dane nowego taska (nazwę, szacowany czas, deadline, priorytet oraz opcjonalnie miejsce). System zapisuje taska.
2. **Zlecenie rekalkulacji (UC-08):** System przekazuje do Agenta aktualny stan kalendarza, listę tasków, kontekst oraz preferencje pracy z żądaniem przeliczenia planu.
3. **Rozgałęzienie `alt` — wynik rekalkulacji:**
   - **`[Plan wykonalny]` (UC-06, UC-17):** Agent zwraca nowy plan zawierający bloki pracy (podzielone na bloki skupienia), bloki odpoczynku oraz bloki celów. System od razu zapisuje plan w kalendarzu (bez zmiany wydarzeń użytkownika — NFR-01) i prezentuje zaktualizowany kalendarz użytkownikowi.
   - **`[Brak wykonalnego planu]` (UC-09):** Gdy nie da się dotrzymać wszystkich deadline'ów, Agent zwraca informację o zagrożonych deadline'ach oraz propozycje zmian (np. przesunięcie deadline'u lub zdjęcie ochrony z przedziału chronionego). System oznacza zagrożone deadline'y flagą/ostrzeżeniem (zgodnie z decyzją z [diagramu stanów](state-diagram.md)) i wyświetla użytkownikowi ostrzeżenie wraz z propozycjami zmian.

## Powiązane źródła

- Kod źródłowy diagramu (PlantUML): [sequence-diagram.puml](media/sequence-diagram.puml)
- Przypadki użycia: [use-cases.md](use-cases.md) (UC-03, UC-06, UC-08, UC-09, UC-17)
- Słownik domenowy: [glossary.md](glossary.md)
- Diagram stanów taska: [state-diagram.md](state-diagram.md)
