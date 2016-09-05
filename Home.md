Projekt - desktopApp - phone-book
using RMI-IIOP
***

Serwer ma dostęp do "bazy" numerów telefonów. Wykorzystałem mapę, w której osobom-kluczom będą przypisane numery telefonów - wartości.

![pic of application](http://www.b-white.pl/images/map_rmiiiop.png)

Serwer przez gniazda TCP/IP (z użyciem kanałów i selektorów)  obsługuje zlecenia klientów: 

* get imię (podaj numer telefonu dla wskazanej osoby),
* add imię numer (dopisz do książki osobę i jej numer telefoniczny),
* replace imię numer (zastąp w książece numer telefony pdoanej osoby nowym numerem).
* bye ( zakończenie komunikacji)

Na każde zlecenie klienta serwer odpowiada posyłając (jako jeden wiersz) kod numeryczny wyniku przetworzenia zlecenia oraz opis tego wyniku. Przy zleceniu get posyłany jest w odpowiedzi dodatkowy, kolejny wiersz zawierający numer telefonu.

Aplikacja **serwera** dostępna jest w "zad1/main".
Aplikacja **klienta** dostępna jest w "client/ClientChat".
Dostęp aplikacji do książki zrealizowany jest poprzez klasę PhoneDirectory.

Potrzebne obu klasom do działania (Default package)
AddressInfo.java
AddressInfoClient.java
AddressInfoInterface.java
AddressInfoServer.java
PhoneDirectory.java