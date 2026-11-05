# Przypadki użycia — calendarAI

Jedyny aktor to **Użytkownik**. Agent jest komponentem systemu (zob. glossary), a nie aktorem. Każda zmiana danych wywołuje rekalkulację planu (UC-08), a ta opcjonalnie układa bloki pracy i odpoczynku (UC-06) oraz bloki celów (UC-17) albo zgłasza brak wykonalnego planu (UC-09).

## Diagram

```mermaid
flowchart LR
    U["👤 Użytkownik"]

    subgraph System["calendarAI"]
        direction LR

        subgraph IN["Akcje użytkownika"]
            UC01(["UC-01<br/>Dodanie wydarzenia"])
            UC02(["UC-02<br/>Edycja lub usunięcie wydarzenia"])
            UC03(["UC-03<br/>Dodanie taska"])
            UC04(["UC-04<br/>Edycja lub usunięcie taska"])
            UC05(["UC-05<br/>Oznaczenie przedziałów chronionych"])
            UC10(["UC-10<br/>Zapisanie checkpointu"])
            UC11(["UC-11<br/>Zmiana planu promptem"])
            UC13(["UC-13<br/>Zmiana preferencji pracy"])
            UC15(["UC-15<br/>Podanie kontekstu dnia"])
            UC16(["UC-16<br/>Przesunięcie lub zablokowanie bloku pracy"])
            UC18(["UC-18<br/>Zatwierdzenie proponowanego przedziału chronionego"])
        end

        subgraph OTHER["Pozostałe akcje użytkownika"]
            UC07(["UC-07<br/>Przegląd kalendarza"])
            UC12(["UC-12<br/>Ankieta początkowa"])
            UC14(["UC-14<br/>Ankieta okresowa"])
        end

        subgraph SYS["Reakcja systemu"]
            UC08(["UC-08<br/>Rekalkulacja planu"])
            UC06(["UC-06<br/>Zaplanowanie bloków pracy i odpoczynku"])
            UC09(["UC-09<br/>Obsługa braku wykonalnego planu"])
            UC17(["UC-17<br/>Zaplanowanie bloków celów"])
        end
    end

    U --- UC01
    U --- UC02
    U --- UC03
    U --- UC04
    U --- UC05
    U --- UC10
    U --- UC11
    U --- UC13
    U --- UC15
    U --- UC16
    U --- UC07
    U --- UC12
    U --- UC14
    U --- UC08
    U --- UC06
    U --- UC09
    U --- UC17
    U --- UC18

    UC01 -.->|«include»| UC08
    UC02 -.->|«include»| UC08
    UC03 -.->|«include»| UC08
    UC04 -.->|«include»| UC08
    UC05 -.->|«include»| UC08
    UC10 -.->|«include»| UC08
    UC11 -.->|«include»| UC08
    UC13 -.->|«include»| UC08
    UC15 -.->|«include»| UC08
    UC16 -.->|«include»| UC08
    UC18 -.->|«include»| UC08

    UC06 -.->|«extend»| UC08
    UC09 -.->|«extend»| UC08
    UC17 -.->|«extend»| UC08
```

> Mermaid nie obsługuje pełnej notacji UML dla przypadków użycia, więc to flowchart ją naśladujący. Strzałka `«extend»` idzie od rozszerzenia do rozszerzanego przypadku.

## Katalog

| ID    | Przypadek użycia                          | Aktor      | Wymagania                  |
| ----- | ----------------------------------------- | ---------- | -------------------------- |
| UC-01 | Dodanie wydarzenia                        | Użytkownik | FR-01, FR-08               |
| UC-02 | Edycja lub usunięcie wydarzenia           | Użytkownik | FR-01, FR-08               |
| UC-03 | Dodanie taska                             | Użytkownik | FR-02, FR-08               |
| UC-04 | Edycja lub usunięcie taska                | Użytkownik | FR-02, FR-08               |
| UC-05 | Oznaczenie przedziałów chronionych        | Użytkownik | FR-13, FR-08               |
| UC-06 | Zaplanowanie bloków pracy i odpoczynku    | Użytkownik | FR-03, FR-04, FR-05, FR-15 |
| UC-07 | Przegląd kalendarza                       | Użytkownik | FR-12, NFR-05              |
| UC-08 | Rekalkulacja planu                        | Użytkownik | FR-08, NFR-01              |
| UC-09 | Obsługa braku wykonalnego planu           | Użytkownik | FR-09                      |
| UC-10 | Zapisanie checkpointu                     | Użytkownik | FR-07, FR-08               |
| UC-11 | Zmiana planu promptem                     | Użytkownik | FR-06, FR-08               |
| UC-12 | Ankieta początkowa                        | Użytkownik | FR-10                      |
| UC-13 | Zmiana preferencji pracy                  | Użytkownik | FR-10, FR-08               |
| UC-14 | Ankieta okresowa                          | Użytkownik | FR-11                      |
| UC-15 | Podanie kontekstu dnia                    | Użytkownik | FR-16, FR-08               |
| UC-16 | Przesunięcie lub zablokowanie bloku pracy | Użytkownik | FR-14, FR-08               |
| UC-17 | Zaplanowanie bloków celów                 | Użytkownik | FR-17                      |
| UC-18 | Zatwierdzenie proponowanego przedziału chronionego | Użytkownik | FR-13, FR-08      |

## Scenariusze

### UC-01 Dodanie wydarzenia

1. Użytkownik podaje godzinę rozpoczęcia, czas trwania, miejsce i opcjonalnie regułę powtarzania oraz czas przejścia (domyślnie wyliczany automatycznie).
2. System zapisuje wydarzenie.
3. System wykonuje rekalkulację (UC-08).

**Alternatywy:** 2a. Brak wymaganych danych: system prosi o uzupełnienie. 2b. Wydarzenie nakłada się na inne: system informuje o konflikcie i zapisuje wydarzenie po potwierdzeniu przez użytkownika.

### UC-02 Edycja lub usunięcie wydarzenia

1. Użytkownik wybiera wydarzenie i zmienia je lub usuwa.
2. System zapisuje zmianę.
3. System wykonuje rekalkulację (UC-08).

**Alternatywy:** 1a. Wydarzenie cykliczne: system pyta, czy zmiana dotyczy jednego wystąpienia, czy całej serii. 2a. Brak wymaganych danych: system prosi o uzupełnienie. 2b. Zmienione wydarzenie nakłada się na inne: jak w UC-01 2b.

### UC-03 Dodanie taska

1. Użytkownik podaje nazwę, szacowany czas, deadline, priorytet i opcjonalnie miejsce.
2. System zapisuje taska.
3. System wykonuje rekalkulację (UC-08).

**Alternatywy:** 2a. Brak wymaganych danych lub deadline w przeszłości: system prosi o poprawę.

### UC-04 Edycja lub usunięcie taska

1. Użytkownik wybiera taska i zmienia go lub usuwa.
2. System zapisuje zmianę (usunięcie taska usuwa też jego bloki pracy).
3. System wykonuje rekalkulację (UC-08).

**Alternatywy:** 2a. Brak wymaganych danych lub deadline w przeszłości: system prosi o poprawę.

### UC-05 Oznaczenie przedziałów chronionych

1. Użytkownik wskazuje przedział (np. sen, weekend, święto) i oznacza go jako chroniony.
2. System zapisuje przedział.
3. System wykonuje rekalkulację (UC-08).

**Alternatywy:** 3a. Przedział koliduje z blokiem pracy potrzebnym do deadline'u: rekalkulacja przechodzi do UC-09.

### UC-06 Zaplanowanie bloków pracy i odpoczynku

_Rozszerza UC-08. Warunek: są taski do zaplanowania._

1. System wybiera wolne przedziały przed deadline'ami, pomijając chronione.
2. System uwzględnia priorytety, kontekst dnia i preferencje pracy.
3. System uwzględnia czas przejścia między miejscami.
4. System rozmieszcza bloki pracy, dzieli je na bloki skupienia i wstawia bloki odpoczynku.
5. System zapisuje plan w kalendarzu i pokazuje go użytkownikowi.

### UC-07 Przegląd kalendarza

1. Użytkownik wybiera widok dnia, tygodnia lub miesiąca.
2. System pokazuje wydarzenia, bloki pracy i odpoczynku oraz wyróżnione deadline'y.

**Alternatywy:** 2a. Brak połączenia: system pokazuje ostatnio zapisany kalendarz (tylko do odczytu).

### UC-08 Rekalkulacja planu

_Warunek: zaszła zmiana z UC-01–05, 10, 11, 13, 15, 16 lub 18._

1. System wykrywa zmianę.
2. System przelicza plan na podstawie kalendarza, tasków, postępu taska, kontekstu dnia, kontekstu użytkownika i preferencji pracy.
3. Jeśli nie istnieje wykonalny plan: UC-09. W przeciwnym razie, jeśli są taski do zaplanowania: UC-06, a następnie, jeśli są cele: UC-17.
4. System pokazuje użytkownikowi zaktualizowany kalendarz.

System nigdy nie zmienia ani nie usuwa wydarzeń użytkownika (NFR-01).

**Alternatywy:** 3a. Brak tasków do zaplanowania: plan bez zmian.

### UC-09 Obsługa braku wykonalnego planu

_Rozszerza UC-08. Warunek: żaden plan nie dotrzymuje wszystkich deadline'ów._

1. System informuje, których deadline'ów nie da się dotrzymać.
2. System proponuje zmianę (np. przesunięcie deadline'u, zdjęcie ochrony z przedziału chronionego).
3. Użytkownik wybiera propozycję.
4. System stosuje zmianę i wraca do kroku 2 UC-08.

**Alternatywy:** 3a. Użytkownik odrzuca propozycję: bloki pracy zostają w dotychczasowym układzie, zagrożone deadline'y pozostają oznaczone.

### UC-10 Zapisanie checkpointu

_Warunek: zakończył się blok pracy._

1. Użytkownik wskazuje, ile zrobił (całość, część, nic) i opcjonalnie koryguje szacowany czas.
2. System aktualizuje postęp taska i pozostały czas.
3. System wykonuje rekalkulację (UC-08).

**Alternatywy:** 1a. Użytkownik nie zapisuje checkpointu: postęp taska bez zmian.

### UC-11 Zmiana planu promptem

1. Użytkownik wpisuje prompt w języku naturalnym (np. „nie mam dziś siły”).
2. Agent interpretuje prompt i aktualizuje kontekst dnia lub bloki pracy.
3. System wykonuje rekalkulację (UC-08).

Wydarzenie agent zmienia tylko na wyraźne polecenie i po potwierdzeniu użytkownika (NFR-01).

**Alternatywy:** 2a. Prompt niezrozumiały: agent prosi o doprecyzowanie, bez rekalkulacji.

### UC-12 Ankieta początkowa

_Warunek: pierwsze uruchomienie aplikacji._

1. System pyta o preferencje pracy (długość bloku skupienia, metoda pracy, pory dnia).
2. Użytkownik odpowiada.
3. System zapisuje preferencje.

**Alternatywy:** 2a. Użytkownik pomija pytanie: system używa wartości domyślnej.

### UC-13 Zmiana preferencji pracy

1. Użytkownik zmienia preferencje pracy.
2. System zapisuje zmiany.
3. System wykonuje rekalkulację (UC-08).

**Alternatywy:** 2a. Niepoprawna wartość (np. zerowa długość bloku skupienia): system prosi o poprawę.

### UC-14 Ankieta okresowa

_Warunek: minął okres między ankietami._

1. System pyta, co użytkownik chce zmienić lub dodać (zainteresowania, cele, nawyki).
2. Użytkownik odpowiada.
3. System aktualizuje kontekst użytkownika.

Nie wywołuje rekalkulacji: plan zmieni się dopiero przy następnej.

**Alternatywy:** 2a. Użytkownik odkłada ankietę: kontekst bez zmian.

### UC-15 Podanie kontekstu dnia

1. Użytkownik podaje informacje o danym dniu (sen, samopoczucie, aktywność).
2. System zapisuje kontekst dnia.
3. System wykonuje rekalkulację (UC-08).

**Alternatywy:** 1a. Użytkownik nie podaje kontekstu dnia: system planuje bez niego.

### UC-16 Przesunięcie lub zablokowanie bloku pracy

1. Użytkownik wybiera blok pracy i przesuwa go na inny termin albo blokuje w obecnym.
2. System zapisuje zmianę.
3. System wykonuje rekalkulację (UC-08); zablokowanego bloku nie rusza.

**Alternatywy:** 1a. Nowy termin jest zajęty lub chroniony: system odrzuca przesunięcie. 1b. Nowy termin jest po deadline'ie taska: system ostrzega i prosi o potwierdzenie.

### UC-17 Zaplanowanie bloków celów

_Rozszerza UC-08. Warunek: kontekst użytkownika zawiera cele (UC-14)._

1. System wybiera wolny czas pozostały po zaplanowaniu bloków pracy, pomijając przedziały chronione.
2. System rozmieszcza bloki celów zgodnie z ich częstotliwością (np. trening 3 razy w tygodniu), uwzględniając czas przejścia.
3. System zapisuje bloki celów w kalendarzu.

Bloki celów mają niższy priorytet niż bloki pracy: rekalkulacja może je przesunąć lub usunąć, aby dotrzymać deadline'ów.

**Alternatywy:** 2a. Brak wolnego czasu na wszystkie wystąpienia celu: system planuje tyle, ile się da, i informuje użytkownika.

### UC-18 Zatwierdzenie proponowanego przedziału chronionego

_Warunek: agent na podstawie kontekstu użytkownika lub kontekstu dnia wskazał przedział, który powinien być chroniony (np. sen po nieprzespanej nocy)._

1. Agent proponuje przedział jako chroniony i podaje uzasadnienie.
2. Użytkownik zatwierdza propozycję, opcjonalnie zmieniając granice przedziału.
3. System zapisuje przedział chroniony.
4. System wykonuje rekalkulację (UC-08).

**Alternatywy:** 2a. Użytkownik odrzuca propozycję: przedział pozostaje wolny, bez rekalkulacji.

## Założenia i zmiany w wymaganiach

- **Plan trafia do kalendarza od razu**, bez zatwierdzania. Użytkownik koryguje go przez UC-16 (pytanie otwarte z requirements).
- **Kontekst dnia (UC-15) jest wpisywany ręcznie**, z wyjątkiem pogody i temperatury, które system pobiera automatycznie (pytanie otwarte z requirements).
- **Czas przejścia jest wyliczany automatycznie** na podstawie miejsc albo podawany ręcznie przez użytkownika (pytanie otwarte z requirements).
- **Miejsce taska jest opcjonalne.** Bloki pracy przejmują miejsce taska; bez miejsca czas przejścia nie jest liczony.
- **Cele bez deadline'u** (z kontekstu użytkownika) są planowane jako bloki celów o niższym priorytecie niż bloki pracy (UC-17, pytanie otwarte z requirements).
- **Agent może proponować przedziały chronione**, ale zapisuje je dopiero po zatwierdzeniu przez użytkownika (UC-18).
- **Checkpoint nie jest obowiązkowy.** Bez checkpointu postęp taska się nie zmienia (UC-10 1a, pytanie otwarte z requirements).
- **Kolizja przedziału chronionego z blokiem pracy** prowadzi do UC-09; system nie zdejmuje ochrony bez zgody użytkownika (UC-05 3a, pytanie otwarte z requirements).
- **Nakładające się wydarzenia** są dozwolone po potwierdzeniu przez użytkownika (UC-01 2b, pytanie otwarte z requirements).
- **FR-08 do zmiany:** „System wykonuje rekalkulację po każdej zmianie wydarzeń, tasków, przedziałów chronionych, preferencji pracy, postępu taska, kontekstu dnia, po zmianie bloków pracy przez użytkownika oraz po prompcie użytkownika, który coś zmienił.”
- **Nowe FR-14:** System umożliwia użytkownikowi przesunięcie lub zablokowanie bloku pracy zaplanowanego przez agenta.
- **Nowe FR-15:** System planuje bloki odpoczynku zgodnie z preferencjami pracy użytkownika.
- **Nowe FR-16:** System umożliwia użytkownikowi ręczne podanie kontekstu dnia.
- **FR-02 do zmiany:** „…tasków (zadań) z szacowanym czasem, deadline'em (terminem), priorytetem i opcjonalnie miejscem.”
- **FR-05 do zmiany:** „System uwzględnia czas przejścia między wydarzeniami i blokami pracy w różnych miejscach. Czas przejścia jest wyliczany automatycznie albo podawany przez użytkownika.”
- **FR-13 do zmiany:** „System umożliwia użytkownikowi oznaczenie przedziałów jako chronione (np. sen, weekendy, święta) oraz zatwierdzanie przedziałów chronionych zaproponowanych przez agenta.”
- **Nowe FR-17:** System planuje cele użytkownika bez deadline'u (np. trening 3 razy w tygodniu) jako bloki celów o niższym priorytecie niż bloki pracy.
