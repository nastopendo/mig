# Mig

Zaznaczasz tekst w dowolnym programie na Macu, naciskasz skrót i od razu masz tłumaczenie albo poprawioną wersję. Enter wkleja ją w miejsce oryginału.

### [Pobierz Miga](https://github.com/nastopendo/mig/releases/latest/download/Mig.dmg)

Potrzebny jest macOS 15 lub nowszy.

![Okno Miga](preview.png)

## Instalacja

1. Otwórz pobrany plik `Mig.dmg` i przeciągnij Miga do folderu Aplikacje.
2. Otwórz Miga.
   macOS zablokuje pierwsze otwarcie, bo aplikacja nie pochodzi ze sklepu Apple. Zamknij komunikat, wejdź w **Ustawienia systemowe → Prywatność i ochrona**, przewiń na dół i kliknij **Otwórz mimo to**. Robisz to tylko raz.

   **Widzisz komunikat, że Mig jest uszkodzony?** Plik jest w porządku, macOS tak reaguje na aplikacje spoza sklepu. Kliknij **Anuluj** (nie „Przenieś do Kosza”), sprawdź, czy Mig jest w folderze Aplikacje, otwórz **Terminal** i wklej:

   ```bash
   xattr -dr com.apple.quarantine /Applications/Mig.app
   ```

   Naciśnij Enter i otwórz Miga jeszcze raz. To polecenie usuwa z Miga znacznik „pobrane z internetu”, niczego innego nie zmienia.
3. Mig poprosi o włączenie go w **Dostępności**. Bez tej zgody nie przeczyta zaznaczonego tekstu ani nie wklei wyniku.

## Skróty

| Skrót | Co robi |
|---|---|
| ⌃⌥⌘P | tłumaczy na polski |
| ⌃⌥⌘E | tłumaczy na angielski |
| ⌃⌥⌘W | poprawia styl i błędy (Improve writing) |
| ⌃⌥⌘V | wkleja skopiowany Markdown jako sformatowany tekst |
| ⌃⌥⌘M | wyszukiwarka akcji i snippetów |

Każdy skrót zmienisz w ustawieniach. Tam też dodasz własne akcje i snippety.

## Prywatność

- Tłumaczenie domyślnie działa na Twoim Macu, przez tłumacza wbudowanego w macOS.
- Improve writing i inne akcje AI wymagają [Ollamy](https://ollama.com), która działa lokalnie, albo własnego klucza Claude API. Z Claude zaznaczony tekst jest wysyłany do Anthropic.
- Mig raz dziennie sprawdza na GitHubie, czy jest nowa wersja. Możesz to wyłączyć.

## Aktualizacje

Gdy wyjdzie nowa wersja, zobaczysz ją w menu Miga. Kliknij **Zainstaluj aktualizację**.
