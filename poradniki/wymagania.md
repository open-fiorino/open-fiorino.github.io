# Czego potrzeba, żeby uruchomić OpenFiorino

> Komputer albo serwer NAS z Dockerem, około 2 GB pamięci na czas instalacji i około 100 MB na co dzień.

Sprawdzone na wersji 0.1.0, 2026-12-28. Strona: https://open-fiorino.github.io/poradniki/wymagania

## W skrócie

Wystarczy komputer albo serwer NAS z Dockerem. Zwykła praca zajmuje około 100 MB pamięci. Najwięcej, około 2 GB, potrzeba na chwilę przy instalacji i aktualizacji, bo program buduje się u Ciebie.

## Czego potrzeba

- Urządzenie, które jest włączone wtedy, gdy chcesz zajrzeć do finansów
- Docker z Docker Compose w wersji 2 albo nowszej
- Przeglądarka na komputerze lub telefonie. Aplikacji w sklepie nie ma i nie trzeba

## W liczbach i na co dzień

### Ile czego

| Co       | Na co dzień                                              | Przy instalacji i aktualizacji     |
| -------- | -------------------------------------------------------- | ---------------------------------- |
| Pamięć   | około 70 MB program i 20-40 MB baza                      | około 2 GB. Przy 1 GB się przerywa |
| Dysk     | obrazy: 376 MB program i 433 MB baza                     | chwilowo więcej                    |
| Internet | kursy walut i wskaźniki, a ceny akcji po wybraniu źródła | tak, do pobrania części programu   |
| Procesor | dowolny, sprawdzone na Linuksie z x86-64                 | tak samo                           |

Wgranie bardzo dużego pliku zajmuje na kilka sekund do 512 MB więcej. Na macOS, Windows i procesorach ARM jeszcze tego nie sprawdziliśmy.

### Jak się z tego korzysta

1. Raz [instalujesz program](https://open-fiorino.github.io/poradniki/instalacja.md) i zakładasz konto.

2. Otwierasz go w przeglądarce, jak zwykłą stronę. Na telefonie w domu i poza nim działa [przez Tailscale](https://open-fiorino.github.io/poradniki/dostep-z-telefonu.md).

3. Transakcje pobierają się codziennie z [połączonego banku](https://open-fiorino.github.io/poradniki/pierwsza-konfiguracja.md) (zalecane) albo wgrywasz wyciąg w **Imporcie**. Historię od maklera wgrywasz z pliku. Powtórzone operacje pomijamy.

4. Zaglądasz do [kopert](https://open-fiorino.github.io/poradniki/koperty.md), portfela albo kredytu. [Kopia danych](https://open-fiorino.github.io/poradniki/kopia-danych-i-aktualizacja.md) robi się sama codziennie, a drugą, na innym dysku, ustawiasz raz.

## Po czym poznać, że działa

Polecenie `docker compose version` wypisuje wersję 2 albo nowszą, a na dysku i w pamięci jest tyle miejsca, ile w tabeli.

## Gdy coś nie działa

- **Serwer NAS ma tylko 1 GB pamięci** Do codziennej pracy wystarczy, ale budowanie się przerwie. Zbuduj obraz na innym komputerze z takim samym rodzajem procesora i przenieś go, jak w [poradniku o instalacji](https://open-fiorino.github.io/poradniki/instalacja.md).
- **Nie wiesz, czy NAS obsługuje Dockera** Poszukaj w jego sklepie z aplikacjami pakietu Docker albo Container Manager. Bez niego program się nie uruchomi.

## Instrukcja dla agenta

```text
Zadanie: Sprawdź, czy na tym komputerze da się uruchomić OpenFiorino, i powiedz, czego brakuje.

Pełny poradnik: https://open-fiorino.github.io/poradniki/wymagania.md

Pracuj po kolei i po każdym kroku sprawdź wynik. Gdy coś się nie zgadza, zatrzymaj się i zapytaj człowieka.

Zanim zaczniesz, sprawdź:
- Dostęp do terminala na urządzeniu, na którym ma działać program

Polecenia:
docker --version
docker compose version
docker info --format '{{.MemTotal}} bajtów pamięci, {{.Architecture}}'
df -h .

Po czym poznać, że się udało:
- Docker Compose jest w wersji 2 albo nowszej
- Docker ma co najmniej 2 GB pamięci na budowanie programu
- Na dysku jest kilka GB wolnego miejsca

Zapytaj człowieka, zanim:
- zainstalujesz albo zaktualizujesz Dockera
- usuniesz cokolwiek, żeby zwolnić miejsce

Granice:
- Nie uruchamiaj `docker system prune`, bo może skasować cudze dane
```
