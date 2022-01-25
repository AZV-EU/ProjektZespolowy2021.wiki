# Działanie Aplikacji (Projekt Zespołowy 2021-2022)

## Logowanie do aplikacji

Logowanie do aplikacji odbywa się poprzez wpisanie maila oraz hasła.

Dane te przechowywane są w bazie danych i szyfrowane za pomocą SHA-256.

## Z perspektywy pracownika

Pracownik może w każdym momencie przejść do okna zadań poprzez przycisk HOME w lewym górnym rogu strony.

Pracownik może również wylogować się wciskając Logout w lewym górnym rogu strony.

### Okno "Tasks" (zadań)

Po zalogowaniu użytkownikowi zaprezentowane są wszystkie zadania mu przypisane.
Zadania są pobierane z baz danych przy każdym odświeżeniu strony.

Przy każdym zadaniu wyświetlane jest:

* Name - nazwa/tytuł zadania.
* Due date - na kiedy zadanie miało być ukończone.
  * W przypadku nieukończenia zadania w terminie, data zostaje wyświetlona na czerwono.
* Actions - akcje jakie użytkownik może podjąć z tym zadaniem.
  * W przypadku pracownika jest to przejście do szczegółów zadania.

### Okno "Task Details"

Po wciśnięciu "Here" w akcji zadania, pracownik przechodzi do okna Task Details (szczegóły zadania).

W oknie szczegółów wyświetlane jest:

* Name - nazwa/tytuł zadania.
* Due date - na kiedy zadanie miało być ukończone.
  * W przypadku nieukończenia zadania w terminie, data zostaje wyświetlona na czerwono.
* Created by - mail użytkownika, który utworzył to zadanie dla pracownika.
* Created at - data utworzenia zadania przez ww. użytkownika.
* Content - pełen opis zadania.

## Z perspektywy administratora (pracodawcy/pracownika nadrzędnego)

Jeśli pracownik jest administratorem, może przejść do panelu administracji wciskając przycisk Admin panel w lewym górnym rogu strony.

### Panel Administratora

