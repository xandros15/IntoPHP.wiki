# Wesja dla okienek

Ściągamy ostatnią wersje NTS PHP z tej [strony](http://windows.php.net/download/).
Ściągamy i instalujemy odpowiednią wersje CRT. Odnośniki do strony microsoftu powinniście znaleźć po lewej stronie [downloadu php](http://windows.php.net/download/) na zakładce **VC11, VC14 & VC15**.

Instalujemy VC zgodny z architekturą naszego procesora.

Wypakowujemy np. do `C:\php`.

Pobieramy i instalujemy [mariaDB](https://mariadb.org/download/).
Podczas instalacji wybieramy ``Modify password for database user 'root'`` i wpisujemy hasło do zarządzania bazą. Dodatkowo ``Use UTF8 as...`` nie zaszkodzi.
Jako serwis MySQL, Pozwalamy na połączenia na porcie 3306.

Aby php i mysql działał z lini wiersza poleceń musimy dodać katalogi z binarkami do zmiennych środowiskowych:

``Win+R`` i wpisujemy ``SystemPropertiesAdvanced.exe``, klikamy ``enter``, klikamy ``zmienne środowiskowe...``, zaznaczamy zmienną ``Path``, klikamy ``Edytuj...`` i dodajemy ścieżki ``C:\php`` oraz `C:\Program Files\MariaDB 10.2\bin`

Wraz z mariaDB zainstalował nam się klient z GUI HeidiSQL, którego możemy używać, do zarządzania bazą.

# Wersja dla pingwinków

Zależnie jakiej dystrybucji używacie, większość sprowadzać się będzie do wpisania komendy:

```sudo apt update && sudo apt install php7.2 mariadb-server```

lub

```sudo apt update && sudo apt install php7.1 mariadb-server```, jeżeli jeszcze nie ma dostępnej paczki php7.2 w repozytorium.

# Uruchomienie

Wchodzimy w terminal jako administrator. Wpisujemy komende:

`php -S localhost:80 -t \sciezka\do\mojej\strony\web` gdzie `\sciezka\do\mojej\strony`, to pełna ścieżka do folderu z waszą aplikacja.

W przypadku linuxa, rozpoczynamy komende `sudo php -S...`
