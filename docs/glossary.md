# Słownik domenowy

## Użytkownik

| Pojęcie | Definicja |
|---|---|
| Użytkownik | Osoba, której kalendarz jest w aplikacji |
| Kontekst użytkownika | Długoterminowe informacje o użytkowniku: co lubi i czego nie (np. praca w bibliotece), cele (np. trening 3 razy w tygodniu i jakiego rodzaju), nawyki. Uzupełniany przez ankiety okresowe |
| Preferencje pracy | Część kontekstu użytkownika opisująca sposób pracy: długość bloku skupienia, metoda pracy, preferowane pory dnia. Ustalane w ankiecie początkowej |
| Ankieta początkowa | Pytania zadawane przy pierwszym uruchomieniu aplikacji, ustalające preferencje pracy użytkownika |
| Ankieta okresowa | Cykliczne pytania do użytkownika o to, co chciałby zmienić lub dodać. Aktualizuje kontekst użytkownika |

## Kalendarz

| Pojęcie | Definicja |
|---|---|
| Kalendarz | Zbiór wszystkich wydarzeń, bloków pracy, bloków celów i bloków odpoczynku użytkownika w czasie |
| Dzień | Jednostka kalendarza, do której przypisany jest kontekst dnia |
| Kontekst dnia | Bieżące informacje o danym dniu: pogoda, temperatura, aktywność fizyczna, jakość snu, samopoczucie |
| Dostępność | Stan przedziału czasu w kalendarzu: wolny, zajęty albo chroniony |
| Wolny | Dostępność, w której agent może planować bloki pracy |
| Zajęty | Dostępność przedziału, w którym trwa wydarzenie lub blok pracy |
| Chroniony | Dostępność przedziału, którego agent nie może używać do planowania pracy (np. sen, święta). Wskazywany przez użytkownika albo proponowany przez agenta na podstawie kontekstu użytkownika i kontekstu dnia i zatwierdzany przez użytkownika |

## Wydarzenia

| Pojęcie | Definicja |
|---|---|
| Wydarzenie | Zobowiązanie użytkownika o określonej godzinie rozpoczęcia, czasie trwania i miejscu |
| Wydarzenie cykliczne | Wydarzenie powtarzające się według reguły (np. co tydzień we wtorek) |
| Wydarzenie jednorazowe | Wydarzenie występujące tylko raz |
| Miejsce | Lokalizacja wydarzenia lub bloku pracy |
| Czas przejścia (czas buforowy) | Czas potrzebny na dojazd lub przygotowanie przed wydarzeniem lub blokiem pracy. Wyliczany automatycznie na podstawie miejsca poprzedniej i bieżącej aktywności albo podawany ręcznie przez użytkownika |

## Taski (zadania)

| Pojęcie | Definicja |
|---|---|
| Task (zadanie) | Czynność do wykonania przez użytkownika, zdefiniowana przez szacowany czas, deadline, priorytet i opcjonalnie miejsce. W przeciwieństwie do wydarzenia nie ma z góry narzuconej godziny realizacji |
| Szacowany czas | Łączny czas potrzebny na ukończenie taska, podany przez użytkownika |
| Deadline (termin) | Moment, przed którym task musi być ukończony |
| Priorytet | Waga taska wpływająca na kolejność i porę planowania bloków pracy |
| Blok pracy | Zaplanowany przez agenta przedział czasu przeznaczony na realizację części taska. Dzieli się na bloki skupienia |
| Zablokowany blok pracy | Blok pracy, który użytkownik zablokował w obecnym terminie. Rekalkulacja go nie przesuwa |
| Blok skupienia | Nieprzerwany odcinek pracy wewnątrz bloku pracy, o długości wynikającej z preferencji pracy |
| Cel | Regularna aktywność bez deadline'u, będąca częścią kontekstu użytkownika (np. trening 3 razy w tygodniu) |
| Blok celu | Zaplanowany przez agenta przedział czasu na realizację celu. Ma niższy priorytet niż blok pracy |
| Blok odpoczynku | Zaplanowany przez agenta przedział czasu na odpoczynek poza blokami pracy, zgodny z preferencjami pracy. Nie jest przerwą między blokami skupienia |
| Metoda pracy | Sposób podziału bloku pracy na bloki skupienia i przerwy (np. Pomodoro) |
| Checkpoint | Punkt kontrolny po zakończeniu bloku pracy, w którym użytkownik potwierdza, ile faktycznie zrobił (całość, część, nic) i opcjonalnie koryguje szacowany czas |
| Postęp taska | Stan realizacji taska wynikający z kolejnych checkpointów: czas już przepracowany i pozostały czas |
| Pozostały czas | Szacowany czas taska pomniejszony o przepracowany czas. Na jego podstawie agent planuje kolejne bloki pracy |

## Agent

| Pojęcie | Definicja |
|---|---|
| Agent | Komponent planujący bloki pracy w czasie wolnym na podstawie tasków, wydarzeń, kontekstu użytkownika i kontekstu dnia |
| Prompt użytkownika | Wiadomość w języku naturalnym od użytkownika do agenta (np. „nie mam dziś siły”, „przesuń naukę na wieczór”). Agent na jej podstawie aktualizuje kontekst dnia lub bloki pracy; jeśli coś zmienił, następuje rekalkulacja |
| Rekalkulacja | Ponowne przeliczenie planu po zmianie wydarzeń, tasków, przedziałów chronionych, preferencji pracy, postępu taska, kontekstu dnia, po zmianie bloków pracy przez użytkownika lub po prompcie użytkownika. Jeśli są taski do zaplanowania, układa bloki pracy i odpoczynku, a następnie bloki celów; jeśli nie istnieje wykonalny plan, agent proponuje zmianę |
| Plan | Układ bloków pracy, celów i odpoczynku w kalendarzu, w którym wydarzenia użytkownika pozostają niezmienione |
| Wykonalny plan | Plan, w którym wszystkie deadline'y są dotrzymane |

## Model domenowy

```mermaid
flowchart LR
  U["<b>Użytkownik</b><br/>Kontekst użytkownika<br/>Preferencje pracy<br/>Ankieta początkowa<br/>Ankieta okresowa"]
  K["<b>Kalendarz</b><br/>Dzień<br/>Kontekst dnia<br/>Dostępność: wolny / zajęty / chroniony"]
  W["<b>Wydarzenia</b><br/>Wydarzenie cykliczne<br/>Wydarzenie jednorazowe<br/>Miejsce<br/>Czas przejścia"]
  T["<b>Taski (zadania)</b><br/>Szacowany czas, deadline, priorytet<br/>Blok pracy → bloki skupienia<br/>Metoda pracy<br/>Checkpoint → postęp, pozostały czas"]
  A["<b>Agent</b><br/>Prompt użytkownika<br/>Rekalkulacja<br/>Plan"]

  U -->|ma| K
  U -->|dodaje| T
  U -->|prompt| A
  K -->|zawiera| W
  U -. kontekst, preferencje .-> A
  K -. kontekst dnia, wolny czas .-> A
  T -. postęp, deadline'y .-> A
  A ==>|planuje bloki pracy| K
```
