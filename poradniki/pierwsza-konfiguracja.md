# Pierwsza konfiguracja

> Nazwa domu, dwuetapowe logowanie, pierwszy plik, połączenie z bankiem i domownicy. Potem ustawienia, które warto znać.

Sprawdzone na wersji 0.1.0, 2026-12-26. Strona: https://open-fiorino.github.io/poradniki/pierwsza-konfiguracja

## W skrócie

Nazywasz dom, wybierasz filary i wgrywasz jeden plik z banku albo od maklera. Zaraz potem włączasz dwuetapowe logowanie. Reszta może poczekać.

## Czego potrzeba

- [Zainstalowany program](https://open-fiorino.github.io/poradniki/instalacja.md) i pierwsze konto
- Plik z banku albo od maklera. Na próbę jest gotowy plik ze zmyślonymi transakcjami
- Aplikacja do kodów w telefonie, na przykład Aegis, Google Authenticator albo 1Password

## Krok po kroku

### Zacznij

1. Wpisz nazwę domu i wybierz filary: **Oszczędzanie**, **Inwestowanie**, **Zobowiązania**. Menu pokaże tylko je. Zmienisz to później w **Ustawieniach aplikacji**. Są w menu pod Twoim imieniem, a na telefonie w menu, razem z ekranem **Domownicy**.

2. Wskaż bank albo maklera i wgraj plik. Zobaczysz podgląd, a dopiero po kliknięciu **Zapisz** dane trafią do programu.

3. Nie masz pliku pod ręką? Pobierz [przykład ze zmyślonymi transakcjami](https://github.com/the-attic-lab/open-fiorino/raw/main/integrations/xtb/examples/cash.xlsx) i wgraj go. Cofniesz go w Imporcie.

Program mówi językiem przeglądarki, po polsku albo po angielsku. Inny wybierzesz w **Ustawienia aplikacji → Twoje konto → Imię i dom**.

### Zabezpiecz konto

1. Otwórz **Ustawienia aplikacji → Twoje konto → Dwuetapowe logowanie** i kliknij **Włącz**.

2. Zeskanuj kod QR telefonem i wpisz 6 cyfr.

3. Zapisz 10 kodów zapasowych poza telefonem. Program pokazuje je tylko raz.

Masz adres z HTTPS? Wtedy zamiast hasła możesz używać [klucza dostępu](https://open-fiorino.github.io/poradniki/logowanie.md).

Pokazujesz komuś ekran? Oko na pasku u góry (**Ukryj kwoty**) zasłania wszystkie kwoty. Procenty i daty zostają.

### Połącz z bankiem (zalecane)

Transakcje i salda pobierają się wtedy same, raz dziennie. Program może je tylko czytać. Łączy się przez firmę Enable Banking, która widzi numery połączonych kont, ich właściciela, salda i transakcje.

> **Nie sprawdziliśmy tego jeszcze z prawdziwym bankiem.** Po pierwszym pobraniu porównaj kilka transakcji i saldo z bankiem.

1. Potrzebny jest adres z HTTPS, na przykład [z Tailscale](https://open-fiorino.github.io/poradniki/dostep-z-telefonu.md). Wpisz go w pliku `.env` w linii `PUBLIC_URL`.

2. Jeśli w `.env` nie ma jeszcze `OPENFIORINO_SECRET_KEY` z wartością, dodaj ten klucz. Szyfruje on dane do banku. Zapisz go też w menedżerze haseł.

   ```
   echo "OPENFIORINO_SECRET_KEY=$(openssl rand -base64 48 | tr -d '\n')" >> .env && docker compose up -d
   ```

3. W **Imporcie** wybierz **Połącz z bankiem** i skopiuj adres powrotu.

4. Sprawdź warunki i ewentualne koszty, a potem załóż konto w [Enable Banking](https://enablebanking.com/cp/applications) i dodaj aplikację „Production”. Klucz wygeneruj w przeglądarce, a jako adres powrotu wklej ten skopiowany. Przeglądarka pobierze plik `.pem`.

5. Przy tej aplikacji wybierz „Activate by linking accounts” i połącz swoje konta. Program zobaczy tylko te.

6. Wróć do programu, upuść plik `.pem`, zaznacz zgodę i zapisz. Wybierz bank, zgódź się na jego stronie i wskaż, dokąd mają trafiać transakcje z każdego konta.

Zgoda trwa tyle, ile pozwala bank, najwyżej 180 dni. Program przypomni o niej, a **Odnów zgodę** pobierze brakujące dni. Ten tryb Enable Banking jest tylko do własnych kont i użytku prywatnego, więc każdy domownik ma swój klucz.

### Skąd wziąć pliki

To druga droga do transakcji z banku, a przy maklerze jedyna obok wpisania ręcznie.

| Skąd                                                         | Plik                      | Co z niego będzie           |
| ------------------------------------------------------------ | ------------------------- | --------------------------- |
| Alior, Erste, ING, mBank, Millennium, Pekao, PKO BP, Revolut | CSV                       | wydatki, wpływy, koperty    |
| BNP Paribas                                                  | Excel                     | wydatki, wpływy, koperty    |
| Inny bank                                                    | MT940 albo CSV            | to samo, kolumny wskazujesz |
| XTB                                                          | Excel, CSV, HTML          | portfel dzień po dniu       |
| Bossa                                                        | CSV                       | portfel dzień po dniu       |
| Interactive Brokers                                          | XML albo CSV z Flex Query | portfel dzień po dniu       |
| Inny makler                                                  | CSV albo Excel            | to samo, kolumny wskazujesz |

Przy części banków układ pliku znamy tylko z opisu. Import mówi o tym przy wgrywaniu. Wtedy porównaj kilka operacji i saldo.

### Wybierz źródło cen akcji

Nowa instalacja nie pobiera cen akcji. Wykres działa od razu, ale między transakcjami jest tylko szacunkiem z ich cen. Bieżącą cenę wpiszesz ręcznie: otwórz spółkę w **Aktywach** i kliknij **Wpisz cenę**.

Możesz też wybrać źródło, jedno dla całego serwera:

| Źródło  | Co daje                                | O czym pamiętać                                                                                                                                                  |
| ------- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `off`   | nic nie pobiera, tak jest na początku  | ceny wpisujesz ręcznie                                                                                                                                           |
| `yahoo` | ceny, splity i dywidendy z wielu giełd | **regulamin Yahoo nie pozwala na automatyczne pobieranie danych.** Decyzja i odpowiedzialność są po Twojej stronie                                               |
| `eodhd` | to samo, z własnym kluczem EODHD       | [cennik](https://eodhd.com/pricing) z 25 grudnia 2026: cały świat za 19,99 USD miesięcznie, za darmo 20 zapytań dziennie i rok historii. Bez giełdy w Mediolanie |

> EODHD sprawdziliśmy tylko z udawanym serwerem, jeszcze nie z prawdziwym kluczem.

1. Wpisz wybór do pliku `.env`, a przy EODHD także klucz.

   ```
   PRICE_SOURCE=eodhd
   PRICE_API_KEY=twoj-klucz
   ```

2. Uruchom `docker compose up -d`.

Kursy walut z NBP, ceny obligacji i inflacja pobierają się same, także przy `off`. Zmiana źródła nie kasuje zapisanych cen, a ceny wpisane ręcznie liczą się w dniach bez kursu.

### Zaproś domowników

1. Na ekranie **Domownicy** kliknij **Zaproś osobę**, wpisz jej e-mail i wybierz rolę.

2. Skopiuj link i przekaż go domownikowi. Działa raz, przez 7 dni.

| Rola             | Co może                                       |
| ---------------- | --------------------------------------------- |
| Administrator    | wszystko: zmienia dane, zaprasza, nadaje role |
| Import i eksport | ogląda, wgrywa pliki, pobiera dane            |
| Tylko odczyt     | tylko ogląda                                  |
| Konto dziecka    | widzi swoje konta, koperty i skarbonki        |

Przy każdym swoim koncie wybierasz, czy inni widzą je w całości, tylko saldo, czy wcale.

### Ustawienia serwera

Są w pliku `.env`. Dopisz tylko te, które chcesz zmienić, a potem uruchom `docker compose up -d`.

| Ustawienie               | Po co                                                                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `OPENFIORINO_PORT`       | inny port niż 4400                                                                                                                                |
| `OPENFIORINO_VERSION`    | zostań przy tej wersji gotowego obrazu, na przykład `0.2.0`. Bez tego [aktualizacja](https://open-fiorino.github.io/poradniki/kopia-danych-i-aktualizacja.md) bierze najnowszą |
| `PUBLIC_URL`             | adres, pod którym otwierasz program. Od niego zaczynają się linki do hasła                                                                        |
| `TRUST_PROXY`            | `1`, gdy program stoi za Tailscale albo innym proxy                                                                                               |
| `SIGNUP`                 | `first`: tylko pierwsze konto, `closed`: nikt. Zaproszenia do domu działają zawsze                                                                |
| `SIGN_IN_METHODS`        | [sposoby logowania](https://open-fiorino.github.io/poradniki/logowanie.md): `password`, `passkey`, `oidc`. Na początku samo hasło                                                  |
| `PRICE_SOURCE`           | źródło cen akcji: `off`, `yahoo` albo `eodhd`, opisane wyżej                                                                                      |
| `OPENFIORINO_SECRET_KEY` | włącza łączenie z bankiem, import z poczty i hasła do plików PDF. Zapisz go osobno od kopii                                                       |
| `BACKUPS_KEPT`           | ile codziennych [kopii bazy](https://open-fiorino.github.io/poradniki/kopia-danych-i-aktualizacja.md) zostaje, na początku 14                                                      |
| `SALES_REGISTER`         | `on` pozwala pytać publiczny rejestr o ceny mieszkań w okolicy, gdy ktoś zgodzi się na to w formularzu domu. Dostaje tylko przybliżoną okolicę    |
| `BOND_TABLES`            | `on`, gdy masz obligacje skarbowe z odsetkami co miesiąc (ROR, DOR)                                                                               |

Do źródeł cen i kursów wychodzą symbole, numery ISIN, nazwy spółek i daty, nigdy kwoty. Transakcje z połączonego banku przechodzą przez Enable Banking.

## Po czym poznać, że działa

Pulpit pokazuje Twoje liczby, a w **Ustawienia aplikacji → Twoje konto** przy dwuetapowym logowaniu nie ma już słowa „Wyłączone”.

## Gdy coś nie działa

- **Przy spółce jest „bez notowań” albo wartość stoi w miejscu** Nowa instalacja nie pobiera cen akcji. Wpisz cenę przy spółce albo wybierz źródło, jak w części „Wybierz źródło cen akcji”.
- **Program nie rozpoznaje pliku** Wskaż, czy jest z banku, czy od maklera, a potem kolumny z datą, kwotą i opisem.
- **Zniknął telefon z kodami i kody zapasowe** Osoba, która prowadzi serwer, wyłącza drugi krok poleceniem `docker compose exec app openfiorino two-factor off ola@example.com`.
- **Ktoś zapomniał hasła** Program nie wysyła maili. Jednorazowy link, ważny godzinę, daje `docker compose exec app openfiorino link ola@example.com`.
- **Zmiana w `.env` nie działa** Uruchom `docker compose up -d`. Samo `docker compose restart` nie czyta tego pliku.

## Pytania

### Skąd biorą się ceny akcji?

Z wybranego przez Ciebie źródła. Na początku jest wyłączone i ceny wpisuje się ręcznie. Można podać własny klucz EODHD albo włączyć Yahoo Finance, ale jego regulamin nie pozwala na automatyczne pobieranie danych. Kursy walut z NBP pobierają się same.

### Czy OpenFiorino wyśle za mnie PIT-38?

Nie. Pokazuje kwoty do przepisania w zeznaniu, z wydrukiem i plikiem CSV.

## Instrukcja dla agenta

```text
Zadanie: Pomóż dokończyć konfigurację programu OpenFiorino po instalacji. Zmieniaj tylko ustawienia serwera, a resztę człowiek robi w przeglądarce.

Pełny poradnik: https://open-fiorino.github.io/poradniki/pierwsza-konfiguracja.md

Pracuj po kolei i po każdym kroku sprawdź wynik. Gdy coś się nie zgadza, zatrzymaj się i zapytaj człowieka.

Zanim zaczniesz, sprawdź:
- Jesteś w folderze programu, tam gdzie leży `compose.yml`
- `docker compose ps` pokazuje healthy przy app i db

Polecenia:
docker compose exec -T app openfiorino accounts
# źródło cen akcji, dopiero po decyzji człowieka: w .env ustaw PRICE_SOURCE=off, yahoo albo eodhd
# przy eodhd człowiek sam wpisuje PRICE_API_KEY do .env
# klucz do łączenia z bankiem, skrzynki mailowej i haseł do plików PDF, tylko gdy człowiek tego chce
# i gdy w .env nie ma jeszcze OPENFIORINO_SECRET_KEY z wartością:
grep -v '^OPENFIORINO_SECRET_KEY=' .env > .env.new
echo "OPENFIORINO_SECRET_KEY=$(openssl rand -base64 48 | tr -d '\n')" >> .env.new
mv .env.new .env && chmod 600 .env
docker compose up -d

Po czym poznać, że się udało:
- `docker compose ps` znów pokazuje healthy przy app
- W wyniku `openfiorino accounts` kolumna TWO-STEP mówi, kto ma włączone dwuetapowe logowanie

Zapytaj człowieka, zanim:
- zmienisz cokolwiek w `.env`
- ustawisz `PRICE_SOURCE`. Przy `yahoo` powiedz, że regulamin Yahoo nie pozwala na automatyczne pobieranie, a przy `eodhd`, że potrzebny jest własny klucz i zwykle płatny plan
- utworzysz link do hasła albo wyłączysz komuś dwuetapowe logowanie

Granice:
- Nie zastępuj istniejącego `OPENFIORINO_SECRET_KEY`, bo przepadną zapisane hasła i klucze do banku
- Nie zmieniaj `POSTGRES_PASSWORD` w działającej instalacji
- Nie włączaj `yahoo` bez wyraźnej decyzji człowieka, nawet gdy brakuje cen
- Nie proś o wklejenie do rozmowy klucza EODHD, hasła do konta, kodów, plików z banku ani pliku `.pem` z Enable Banking
```
