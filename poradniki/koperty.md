# Czym są koperty i jak ich używać

> Koperta to kwota na miesiąc dla jednego rodzaju wydatków. Przykład, pierwsze ustawienie i codzienne używanie.

Sprawdzone na wersji 0.1.0, 2026-12-26. Strona: https://open-fiorino.github.io/poradniki/koperty

## W skrócie

Koperta to kwota, którą chcesz wydać w miesiącu na jedną rzecz, na przykład na jedzenie. Zakupy z banku same do niej trafiają, więc widać, ile jeszcze zostało. Pieniądze cały czas leżą na Twoim koncie.

## Czego potrzeba

- Uruchomiony program z włączonym filarem Oszczędzanie
- Najlepiej transakcje z trzech ostatnich miesięcy, z [połączonego banku](https://open-fiorino.github.io/poradniki/pierwsza-konfiguracja.md) albo z wyciągu. Bez nich wpiszesz kwoty ręcznie

## Jak to działa

### Przykład

Do domu wpływa 8400 zł. Tak można to rozdzielić:

| Dokąd              | Kwota   | Co to jest                               |
| ------------------ | ------- | ---------------------------------------- |
| Stałe opłaty       | 840 zł  | czynsz i abonamenty. Suma liczy się sama |
| Koperta Jedzenie   | 720 zł  | tu trafią zakupy z Lidla i Biedronki     |
| Koperta Transport  | 250 zł  | tu trafi paliwo                          |
| Pozostałe koperty  | 300 zł  | na mieście, zdrowie, rozrywka            |
| Skarbonka Wakacje  | 600 zł  | zbiera się z miesiąca na miesiąc         |
| Do rozdysponowania | 5690 zł | jeszcze bez zadania                      |

Po zakupach za 472 zł w kopercie Jedzenie zostaje 248 zł. To wszystko, o co chodzi w tej metodzie.

### Ustaw je pierwszy raz

1. Połącz bank albo wgraj wyciąg w **Imporcie**, a potem otwórz **Koperty**.

2. Sprawdź proponowane kwoty. To średnia z trzech pełnych miesięcy, w górę do 10 zł. Niepotrzebne koperty pomiń.

3. Kliknij **Zaczynamy**.

4. Zieloną kwotę **do rozdysponowania** podziel przyciskiem **Rozdziel** albo zostaw jako zapas.

### Na co dzień

1. Patrz na kopertę, zanim coś kupisz. Duża liczba to tyle, ile jeszcze zostało.

2. Gdy gdzieś zabraknie, przeciągnij jedną kopertę na drugą i wpisz kwotę. Na telefonie służy do tego **Przenieś pieniądze** w środku koperty.

3. Na koniec miesiąca reszta wraca do puli albo zostaje w kopercie. Wybierasz to osobno dla każdej.

### Koperta, opłata czy skarbonka

| Rodzaj       | Kiedy                                  | Co się dzieje po miesiącu |
| ------------ | -------------------------------------- | ------------------------- |
| Na wydatki   | pilnujesz, ile zostało                 | zaczyna się od nowa       |
| Stała opłata | kwota jest co miesiąc podobna          | czeka na następny termin  |
| Skarbonka    | odkładasz na cel albo na niespodzianki | pieniądze się zbierają    |

Nowe dodasz przyciskiem **Nowa koperta**.

## Po czym poznać, że działa

Na ekranie **Koperty** każda koperta ma kwotę i pasek, a nowe zakupy zmniejszają to, co zostało.

## Gdy coś nie działa

- **Zakup trafił do złej koperty** Otwórz kopertę, kliknij zakup i wskaż właściwą. To zmienia tylko ten jeden. Żeby sklep trafiał gdzie indziej zawsze, otwórz właściwą kopertę, kliknij **Zmień** i dopisz go w części **Co tu trafia samo**.
- **Część wydatków jest „Bez koperty”** To sklepy, których program nie zna. Wskaż kopertę raz, a następne zakupy trafią tam same.
- **„Rozdzielone za dużo”** Koperty, opłaty i skarbonki dają razem więcej niż wpływy. Zmniejsz jedną z kwot.
- **Przelew na własne konto wygląda jak wydatek** Połącz też bank drugiego konta albo wgraj jego wyciąg. Wtedy program rozpozna przelew między swoimi.

## Pytania

### Czy koperty to osobne konta?

Nie. Pieniądze zostają tam, gdzie są. Koperta to kwota na miesiąc dla jednego rodzaju wydatków.

### Czy domownik zobaczy moje wydatki?

Tylko te, które pokażesz. Przy każdym koncie wybierasz: pełny podgląd, samo saldo albo ukryte. Prezent też da się ukryć.

## Instrukcja dla agenta

```text
Zadanie: Pokaż człowiekowi, gdzie w tym miesiącu kończą się pieniądze w kopertach programu OpenFiorino, i zaproponuj przesunięcia.

Pełny poradnik: https://open-fiorino.github.io/poradniki/koperty.md

Pracuj po kolei i po każdym kroku sprawdź wynik. Gdy coś się nie zgadza, zatrzymaj się i zapytaj człowieka.

Zanim zaczniesz, sprawdź:
- Człowiek utworzył klucz w Ustawienia aplikacji → Twoje konto → Agent AI (MCP). Do samego czytania wystarczy zakres „tylko odczyt”
- Ten komputer otwiera adres programu

Polecenia:
# Claude Code; w innym programie podaj ten sam adres i nagłówek
claude mcp add --transport http openfiorino http://localhost:4400/api/mcp --header "Authorization: Bearer KLUCZ"
# potem narzędzia MCP:
get_envelopes              # koperty, opłaty i skarbonki miesiąca
search_bank_transactions   # co złożyło się na wydatki
move_envelope_money        # przesunięcie; najpierw z dryRun: true

Po czym poznać, że się udało:
- Suma tego, co zostało w kopertach, zgadza się z ekranem Koperty
- Odpowiedź z dryRun ma `saved: false`, a po zgodzie człowieka `saved: true`

Zapytaj człowieka, zanim:
- przesuniesz jakiekolwiek pieniądze (pokaż wynik próby i kwoty)
- zmienisz kategorię zakupu albo dodasz regułę na przyszłość

Granice:
- Nie zmieniaj kwot kopert na stałe. Tego narzędzia MCP nie robią, więc powiedz człowiekowi, co wpisać
- Nie wklejaj klucza do plików, poleceń w repozytorium ani do rozmowy z innym narzędziem
- Nie doradzaj inwestycji. Pokazuj liczby
```
