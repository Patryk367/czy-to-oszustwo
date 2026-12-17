# Czy to oszustwo?

Prosta aplikacja dla seniorów do sprawdzania podejrzanych SMS-ów, maili i linków.
Działa w przeglądarce, da się ją dodać do ekranu telefonu jak zwykłą aplikację i działa też bez internetu.

Pomysł: dziadek. Wykonanie: wnuk.

## Co jest w środku

| Plik | Do czego służy |
|---|---|
| `index.html` | Cała aplikacja |
| `manifest.webmanifest` | Nazwa, kolory i ikona aplikacji na telefonie |
| `sw.js` | Działanie bez internetu |
| `icons/` | Ikony aplikacji |
| `fonts/` | Czcionka Atkinson Hyperlegible Next (licencja SIL OFL, plik `fonts/OFL.txt`) |

## Jak włączyć aplikację w internecie za darmo (GitHub Pages)

Pliki są już w tym repozytorium. Zostały dwa kroki:

1. **Zmień repozytorium na publiczne.** Darmowe GitHub Pages działa tylko dla publicznych repozytoriów.
   Wejdź w **Settings**, przewiń na sam dół do **Danger Zone**, kliknij **Change visibility** i wybierz **Public**.
   W kodzie nie ma żadnych prywatnych danych: numer telefonu bliskiej osoby zapisuje się tylko w telefonie, na którym go wpisano.
2. **Włącz Pages.** Wejdź w **Settings**, potem **Pages** (menu po lewej).
   - W części **Build and deployment**, w polu **Source** wybierz **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**, kliknij **Save**

Po 1 do 2 minut odśwież stronę ustawień. Pojawi się adres:
`https://patryk367.github.io/czy-to-oszustwo/`

Ten adres wyślij dziadkowi.

## Jak dodać aplikację na telefon dziadka

**Android (Chrome):** otwórz adres. Na górze aplikacji pojawi się zielone pole **Dodaj na ekran**. Jeśli go nie ma: menu z trzema kropkami, potem **Dodaj do ekranu głównego** lub **Zainstaluj aplikację**.

**iPhone (Safari):** otwórz adres w Safari, naciśnij **Udostępnij** (kwadrat ze strzałką w górę), potem **Do ekranu początkowego**.

Na ekranie pojawi się zielona ikonka z tarczą i podpisem "Oszustwo?".
Warto od razu wejść w zakładkę **Bliscy** i wpisać swój numer telefonu.

## Jak wprowadzać poprawki

1. Zmień plik (np. `index.html`) i wgraj go ponownie do repozytorium (**Add file**, potem **Upload files**, albo przez git).
2. W pliku `sw.js` zwiększ numer wersji w linijce `const CACHE = 'czy-to-oszustwo-v1';` (na `v2`, `v3` itd.).
3. Telefon dziadka pobierze nową wersję przy następnym otwarciu aplikacji z internetem.

## Ważne

To pomocnik, a nie gwarancja. Sprawdza typowe sygnały oszustwa na podstawie reguł, ale nie zna każdej sztuczki.
Zielony wynik nigdy nie oznacza "na pewno bezpieczne". Wiadomości wklejone do aplikacji nie są nigdzie wysyłane.
