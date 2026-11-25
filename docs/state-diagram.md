
## 1. Czy ryzyko niedotrzymania deadline’u powinno być osobnym stanem?

**Problem:** Po zmianie kalendarza może się okazać, że nie ma już planu pozwalającego dotrzymać deadline’u.

**Alternatywy:** Wprowadzić stan „Zagrożony” albo pozostawić stan taska bez zmian i oznaczyć zagrożony deadline ostrzeżeniem lub flagą.

**Wybór:** Ostrzeżenie lub flaga ryzyka, bez osobnego stanu „Zagrożony”.

**Uzasadnienie i konsekwencje:** Ryzyko deadline’u opisuje wykonalność planu, a nie postęp taska, więc może zmieniać się niezależnie od jego stanu. Takie podejście upraszcza diagram stanów i odpowiada UC-09, w którym zagrożone deadline’y są oznaczane. System musi aktualizować flagę po rekalkulacji i usunąć ją, gdy plan znów będzie wykonalny.

## 2. Czy plan agenta wymaga zatwierdzenia?

**Problem:** Zatwierdzanie każdej zmiany daje użytkownikowi kontrolę, ale może dodawać dużo klikania.

**Alternatywy:** Pokazywać propozycję do zatwierdzenia albo od razu zapisywać plan w kalendarzu.

**Wybór:** Plan trafia do kalendarza automatycznie, a użytkownik może przesunąć lub zablokować blok pracy.

**Uzasadnienie i konsekwencje:** To ogranicza liczbę interakcji; z drugiej strony automatyczne zmiany mogą zaskoczyć, więc użytkownik powinien móc je skorygować. Ten wybór jest opisany w założeniach przypadków użycia.

![Diagram stanów taska](media/state-diagram.svg)