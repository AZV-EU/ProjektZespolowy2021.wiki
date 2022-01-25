# Logowanie do aplikacji

Logowanie do aplikacji odbywa się poprzez wpisanie maila oraz hasła.

Dane te przechowywane są w bazie danych i szyfrowane za pomocą SHA-256.

Proces logowania jest ten sam dla każdego użytkownika, bez względu na ich rolę w systemie.

***

# Z perspektywy pracownika (rola "User")

Pracownik może w każdym momencie przejść do okna zadań poprzez przycisk HOME w lewym górnym rogu strony.

Pracownik może również wylogować się wciskając Logout w lewym górnym rogu strony.

## Okno "Tasks" (zadań)

Po zalogowaniu użytkownikowi zaprezentowane są wszystkie zadania mu przypisane.
Zadania są pobierane z baz danych przy każdym odświeżeniu strony.

Przy każdym zadaniu wyświetlane jest:

* Name - nazwa/tytuł zadania.
* Due date - termin ukończenia zadania.
  * W przypadku nieukończenia zadania w terminie, data zostaje wyświetlona na czerwono.
* Actions - akcje jakie użytkownik może podjąć z tym zadaniem.
  * W przypadku pracownika jest to przejście do szczegółów zadania.

## Okno "Task Details"

Po wciśnięciu "Here" w akcji zadania, pracownik przechodzi do okna Task Details (szczegóły zadania).

W oknie szczegółów wyświetlane jest:

* Name - nazwa/tytuł zadania.
* Due date - termin ukończenia zadania.
* Created by - mail użytkownika, który utworzył to zadanie dla pracownika.
* Created at - data utworzenia zadania przez ww. użytkownika.
* Content - pełen opis zadania.

***

# Panel administratora (rola "Admin")

Jeśli pracownik jest administratorem, może przejść do panelu administracji wciskając przycisk Admin panel w lewym górnym rogu strony.

Po przejściu do panelu administratora użytkownik znajduje się w sekcji "Users".

Po lewej stronie panelu znajdziemy przejście do trzech sekcji:

* Website - przechodzi do strony z perspektywy Pracownika
* Users - przechodzi do sekcji zarządzania użytkownikami
* Tasks - przechodzi do sekcji zarządzania zadaniami dla użytkowników

## Sekcja "Users" (użytkownicy)

W sekcji Users (użytkowników) administrator może wyświetlić wszystkich użytkowników w systemie oraz nadać im zadania do wykonania.

Przy każdym użytkowniku administrator może zobaczyć:

* ID - identyfikator użytkownika w bazie systemu
* Email - email użytkownika.
* Roles - rola użytkownika w systemie (admin/user).
* Tasks - ilość zadań przypisanych użytkownikowi do wykonania.
* Trzy kropki - po kliknięciu wyświetla opcje usunięcia i [edycji użytkownika](https://github.com/Senzaa/ProjektZespolowy2021/wiki/Dzia%C5%82anie-Aplikacji-(Projekt-Zespo%C5%82owy-2021-2022)#edycja-u%C5%BCytkownika).

## Sekcja "Tasks"

W sekcji Tasks (zadania) administrator może wyświetlić lub edytować zadania.

Aby edytować zadanie, administrator musi kliknąć na menu "trzech kropki" po prawej stronie wpisu zadania w liście.

Podczas wyświetlania zadań, administrator może zobazyć:

* ID - identyfikator zadania w bazie systemu.
* Name - nazwa/tytuł zadania.
* Content - opis szczegółowy zadania.
* User - email użytkownika przypisanego do zadania.
* Due Date - termin ukończenia zadania.
* Created At - data utworzenia zadania.
* Updated At - data ostatniej zmiany zadania.
* Created By - email użytkownika, który utworzył to zadanie.
* Updated By - email ostatniego użytkownika, który wykonał zmiany.
* Trzy kropki - przechodzi do [formularza edycji zadania](https://github.com/Senzaa/ProjektZespolowy2021/wiki/Dzia%C5%82anie-Aplikacji-(Projekt-Zespo%C5%82owy-2021-2022)#edycja-i-tworzenie-zada%C5%84-u%C5%BCytkownika).

W prawym górnym rogu znajduje się przycisk "Add Tasks", który otwiera [formularz tworzenia nowego zadania](https://github.com/Senzaa/ProjektZespolowy2021/wiki/Dzia%C5%82anie-Aplikacji-(Projekt-Zespo%C5%82owy-2021-2022)#edycja-i-tworzenie-zada%C5%84-u%C5%BCytkownika).

## Edycja i tworzenie zadań użytkownika

Do tworzenia jak i edycji zadań administrator może utworzyć/zmienić:

* Name - nazwę zadania.
* Content - rozszerzony opis zadania.
* User - użytkownik przypisany do zadania.
* Due Date - termin ukończenia zadania.

Przycisk "Save and continue editing" w prawym górnym rogu powoduje zapis bez wychodzenia z formularza.

Przycisk "Save changes" powoduje zapis i powrót do listy zadań.

## Edycja użytkownika

Administrator może edytować:

* Email - email użytkownika.
* Roles - role użytkownika (Admin/User)