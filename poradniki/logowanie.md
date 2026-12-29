# Logowanie: hasło, klucz dostępu, własny dostawca

> Trzy sposoby logowania, jak je włączyć i jak wrócić na konto po zgubieniu telefonu albo hasła.

Sprawdzone na wersji 0.1.0, 2026-12-26. Strona: https://open-fiorino.github.io/poradniki/logowanie

## W skrócie

Na początku działa hasło, a do niego warto włączyć dwuetapowe logowanie. Klucz dostępu zastępuje jedno i drugie palcem, twarzą albo PIN-em, ale wymaga adresu z HTTPS. Zanim wyłączysz hasło, każdy musi mieć drugi sposób.

## Czego potrzeba

- [Zainstalowany program](https://open-fiorino.github.io/poradniki/instalacja.md) i dostęp do terminala w jego folderze
- Do kluczy dostępu adres z HTTPS i domeną, na przykład [z Tailscale](https://open-fiorino.github.io/poradniki/dostep-z-telefonu.md). Na próbę wystarczy `localhost`
- Do logowania przez dostawcę własny serwer OpenID Connect, na przykład Authentik, Keycloak albo Pocket ID

## Krok po kroku

### Który wybrać

| Sposób        | Czego wymaga                    | Gdy zniknie telefon    |
| ------------- | ------------------------------- | ---------------------- |
| Hasło         | niczego, działa od razu         | kod zapasowy           |
| Klucz dostępu | HTTPS z domeną albo `localhost` | drugi klucz albo hasło |
| Dostawca      | serwera OpenID Connect          | zależy od dostawcy     |

Można włączyć kilka naraz. Dwuetapowe logowanie opisuje [pierwsza konfiguracja](https://open-fiorino.github.io/poradniki/pierwsza-konfiguracja.md).

> Klucze i dostawcę sprawdziliśmy z wirtualnym urządzeniem w przeglądarce Chromium i z udawanym dostawcą. Prawdziwego telefonu, Authentika, Keycloaka ani Google jeszcze nie.

### Włącz klucze dostępu

1. Ustal adres na stałe. **Klucz działa tylko pod adresem, pod którym powstał.** Po zmianie domeny każdy dodaje klucze od nowa.

2. Wpisz do pliku `.env` adres i sposoby.

   ```
   PUBLIC_URL=https://serwer.twoja-siec.ts.net
   SIGN_IN_METHODS=password,passkey
   ```

3. Wczytaj zmianę.

   ```
   docker compose up -d
   ```

4. Każdy dodaje klucz u siebie: **Ustawienia aplikacji → Twoje konto → Sposoby logowania → Dodaj klucz dostępu**. Dodaj też zapasowy na drugim urządzeniu.

Przy logowaniu kluczem program nie pyta o kod, bo urządzenie samo sprawdza palec, twarz albo PIN.

### Podłącz własnego dostawcę

1. U dostawcy załóż klienta z sekretem („confidential”). Adres powrotu to Twój `PUBLIC_URL` z końcówką:

   ```
   https://serwer.twoja-siec.ts.net/api/auth/oidc/return
   ```

2. Wpisz do pliku `.env` dane od dostawcy. `OIDC_ISSUER` musi być co do znaku taki, jak go podaje, i zaczynać się od `https://`.

   ```
   SIGN_IN_METHODS=password,oidc
   OIDC_ISSUER=https://auth.example.com/application/o/openfiorino/
   OIDC_CLIENT_ID=identyfikator
   OIDC_CLIENT_SECRET=sekret
   OIDC_NAME=Authentik
   ```

   Ten przykład ma postać z Authentika. W Keycloaku adres wygląda tak: `https://auth.example.com/realms/nazwa`.

3. Uruchom `docker compose up -d`. Każdy loguje się jeszcze raz po staremu i w **Sposobach logowania** łączy swoje konto.

### Wyłącz hasło bez odcinania nikogo

1. Sprawdź, co ma każda osoba. Kto ma w kolumnie `SIGN-IN` samo `password`, najpierw dodaje klucz albo łączy dostawcę.

   ```
   docker compose exec app openfiorino accounts
   ```

2. Usuń `password` z `SIGN_IN_METHODS` i uruchom `docker compose up -d`. Gdyby ktoś został bez wejścia, program nie wystartuje i poda numer konta. Nic wtedy nie ginie: przywróć poprzednią wartość.

### Wróć na konto

Program nie wysyła maili. Pomaga osoba, która ma dostęp do serwera.

| Co się stało                         | Co zrobić                                                            |
| ------------------------------------ | -------------------------------------------------------------------- |
| Zapomniane hasło albo zgubiony klucz | `docker compose exec app openfiorino link ola@example.com`           |
| Nie ma telefonu ani kodów zapasowych | `docker compose exec app openfiorino two-factor off ola@example.com` |
| Program nie startuje                 | `docker compose run --rm app openfiorino accounts`                   |

Link działa raz, przez godzinę. Pozwala dodać klucz, ustawić hasło albo połączyć dostawcę i wylogowuje pozostałe urządzenia. Kto otworzy go pierwszy, może przejąć konto, więc przekaż go bezpiecznie.

## Po czym poznać, że działa

Na ekranie logowania widać tylko włączone sposoby, a `docker compose exec app openfiorino accounts` pokazuje w kolumnie `SIGN-IN`, czego używa każda osoba.

## Gdy coś nie działa

- **Program nie startuje po zmianie sposobów logowania** Powód jest w `docker compose logs app`. Najczęściej ktoś zostałby bez wejścia albo brakuje jednego z ustawień `OIDC_…`. Przywróć poprzednią wartość i uruchom `docker compose up -d`.
- **„Klucze dostępu działają tylko pod adresem…”** Program jest otwarty pod innym adresem niż `PUBLIC_URL`, na przykład po numerze IP. Wejdź pod adres z komunikatu.
- **„To konto … nie jest połączone z żadnym kontem”** Zaloguj się jak dotąd i połącz konto dostawcy w **Ustawienia aplikacji → Twoje konto → Sposoby logowania**. Taki sam e-mail nie wystarczy.
- **„To ostatni sposób logowania na to konto”** Dodaj najpierw inny sposób, potem usuń ten.
- **Zniknął telefon z kluczem dostępu** Zaloguj się inaczej i usuń jego klucz. Bez drugiego sposobu poproś o jednorazowy link, jak w części „Wróć na konto”.

## Pytania

### Czy zaloguję się bez hasła?

Tak, kluczem dostępu: palcem, twarzą albo PIN-em urządzenia. Osoba, która prowadzi serwer, włącza go jednym ustawieniem, a program musi mieć adres z HTTPS. Można też podłączyć własny serwer OpenID Connect. Na początku działa hasło.

## Instrukcja dla agenta

```text
Zadanie: Włącz w programie OpenFiorino wybrane sposoby logowania tak, żeby nikt nie stracił dostępu.

Pełny poradnik: https://open-fiorino.github.io/poradniki/logowanie.md

Pracuj po kolei i po każdym kroku sprawdź wynik. Gdy coś się nie zgadza, zatrzymaj się i zapytaj człowieka.

Zanim zaczniesz, sprawdź:
- Jesteś w folderze programu, a `docker compose ps` pokazuje healthy przy app
- Człowiek wybrał sposoby. `password` zostaje, dopóki nie poprosi o jego wyłączenie
- Do `passkey`: `PUBLIC_URL` w .env ma https i domenę albo localhost, i to jest adres na stałe
- Do `oidc`: człowiek założył u dostawcy klienta z sekretem i adresem powrotu PUBLIC_URL/api/auth/oidc/return

Polecenia:
docker compose exec -T app openfiorino accounts     # kolumna SIGN-IN: sposoby każdej osoby
cp .env .env.przed-zmiana && chmod 600 .env.przed-zmiana
# w .env ustaw jedną linię:
#   SIGN_IN_METHODS=password,passkey
# a przy dostawcy SIGN_IN_METHODS=password,oidc i cztery wartości:
#   OIDC_ISSUER=  OIDC_CLIENT_ID=  OIDC_CLIENT_SECRET=  OIDC_NAME=
docker compose up -d
docker compose ps
docker compose logs app --tail 20
# powrót, gdy program nie startuje:
#   cp .env.przed-zmiana .env && docker compose up -d
# lista kont, gdy program nie startuje:
#   docker compose run --rm app openfiorino accounts

Po czym poznać, że się udało:
- `docker compose ps` pokazuje healthy przy app
- W `openfiorino accounts` nikt nie ma dopisku „cut off”
- Człowiek potwierdził, że zalogował się nowym sposobem

Zapytaj człowieka, zanim:
- wyłączysz `password`. Najpierw każda osoba musi mieć inny sposób na tym serwerze
- zmienisz `PUBLIC_URL`, bo stare klucze dostępu przestaną działać
- zmienisz `OIDC_ISSUER`, bo połączone konta trzeba będzie łączyć od nowa
- utworzysz jednorazowy link albo wyłączysz komuś dwuetapowe logowanie

Granice:
- Nie ustawiaj `SIGN_IN_CUT_OFF=allow`, żeby obejść odmowę startu. To odcina ludzi od kont
- Sekretu dostawcy nie wypisuj w rozmowie. Niech człowiek wpisze go do `.env` sam
- Nie proś o hasła, kody ani jednorazowe linki innych osób
```
