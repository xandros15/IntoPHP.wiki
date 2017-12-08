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

Wpierw musimy dodać repozytorium z najnowszym php (o ile go jeszcze nie mamy).

Prosta komenda: 

(debian [Jessie\Stretch]): 
```
sudo apt install apt-transport-https lsb-release ca-certificates
sudo wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list
sudo apt update
```

(Ubuntu 14.04, 16.04, 17.04, & 17.10 i pochodne aka mint)
```
sudo add-apt-repository ppa:ondrej/php
sudo apt update
```

I pozostaje instalacja:

``sudo apt install php7.2-cli``

# Configuracja

@todo

# Uruchomienie

Wchodzimy w terminal jako administrator. Wpisujemy komende:

`php -S localhost:80 -t \sciezka\do\mojej\strony\web` gdzie `\sciezka\do\mojej\strony`, to pełna ścieżka do folderu z waszą aplikacja.

W przypadku linuxa, rozpoczynamy komende `sudo php -S...`

Mała konkluzja:

Serwer, który odpalamy z lini poleceń, jest serwerem deweloperskim. Od takie proste narzędzie do testów.

## Żródła
[https://www.phpdevs.pl/wstep-do-php/6-instalacja-php](https://www.phpdevs.pl/wstep-do-php/6-instalacja-php)
[https://www.colinodell.com/blog/201711/installing-php-72](https://www.colinodell.com/blog/201711/installing-php-72)
