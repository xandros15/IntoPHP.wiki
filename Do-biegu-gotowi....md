# Ale co tutaj się dzieje?

Robi się kurs programowania w PHP. W polskim internecie brakuje takich kursów, lub są po prostu wybrakowane, efektem czego są powtarzające się pytania na forach ([pasja](http://forum.pasja-informatyki.pl)). Aby zaradzić temu postanowiłem zrobić mini projekt stworzenia własnego bloga za pomocą **czystego php**.

# Dla kogo jest ten kurs?

Dla laika, który zna już podstawową składnie php, a chciałby nauczyć się czegoś praktycznego.

# Co potrzebuję?

tldr: 
* atom/notepad++
* xampp

chcę zobaczyć coś nowego:
* atom/phpstorm
* PHP 7.1/7.2 (którą znajdziecie na [php.net](http://windows.php.net/download#php-7.2) lub w linuksowym repozytorium)
* server mysql (polecam [mariaDB](https://mariadb.org/))
* client mysql (Jakikolwiek. Może być ten instalowany wraz z serwerem, lub [phpmyadmin](https://www.phpmyadmin.net/downloads/))

Jak to wszystko zainstalować i skonfigurować macie [tutaj](https://github.com/xandros15/IntoPHP/wiki/Instalacja-%C5%9Brodowiska).

jestem devopsem:
* VIM
* Docker lub Vagrant

# Nie potrzebuje composera? No bez jaj?

Dla niewiedzących, [composer](https://getcomposer.org/doc/00-intro.md) to aplikacja do zarządzania _zewnętrznymi_ bibliotekami w projekcie PHP.

Nie potrzebujesz. Chodzi o to, by zrozumieć podstawy pisania aplikacji w php, a nie zaciągnąć jakiegoś ORMa, zmapować baze i głowić się, dlaczego to niedziała.

Oczywiście zachęcam wszystkich do używania, bo wiele rzeczy ułatwia, a biblioteki przyśpieszają pisanie aplikacji.

# Coś jeszcze muszę wiedzieć?

"Fanatyzm jest gorszy od Faszyzmu".

1. Będę używał najbardziej aktualnej składni. (obecnie PHP 7.2) [PHP 5.6 jeszcze będzie dostawał aktualizacje bezpieczeństwa przez rok, więc...](http://php.net/supported-versions.php)
2. Chcę skończyć ten projekt w ograniczonym czasie. 
3. Ma być prosty dla ludzi, którzy skrobią coś w php, ale mają z tym pewne problemy. 
4. Do zasad "[czysty kod](https://helion.pl/ksiazki/czysty-kod-podrecznik-dobrego-programisty-robert-c-martin,czykov.htm)", "[SOLID](https://pl.wikipedia.org/wiki/SOLID_(programowanie_obiektowe))", "[KISS](https://pl.wikipedia.org/wiki/KISS_(regu%C5%82a))", "[DRY](https://pl.wikipedia.org/wiki/DRY)" będę podchodził luźno, a [wzorce projektowe](https://pl.wikipedia.org/wiki/Wzorzec_projektowy_(informatyka)) będę brał jako pomoc, a nie mus.
5. Jedyny [PSR](http://www.php-fig.org/psr/), którego będę używał, to [PSR-2](http://www.php-fig.org/psr/psr-2/)
6. Pisanie obiektowo może utrudnić zrozumienie pewnych zagadnień, dlatego we wczesnych etapach będzie rzadko używane.
7. Zastrzegam sobie prawo do zmian w tych zasadach.


