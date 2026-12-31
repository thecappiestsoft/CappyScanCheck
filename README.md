# CappyScanCheck – kartkówki sprawdzone kamerą

🌐 **Opis, zrzuty ekranu i wskazówki dla nauczycieli:** [CappyScanCheck na CappySoft.pl](https://cappysoft.pl/2026/12/25/cappyscancheck/)

**Aplikacja: https://app.cappysoft.pl/CappyScanCheck/**

Narzędzie dla nauczyciela. Drukujesz karty odpowiedzi, a potem pokazujesz je kamerze laptopa albo wczytujesz zdjęcia. Program odczytuje zamalowane kółka, porównuje je z kluczem i liczy punkty.

Otwórz `index.html` w przeglądarce. Nie trzeba niczego instalować ani zakładać konta. Aplikacja działa po polsku i po angielsku.

## Co jest w środku

- **Karta:** od 1 do 60 pytań, od 2 do 5 odpowiedzi (także prawda/fałsz), do czterech grup. Na stronie A4 mieszczą się cztery karty (do 10 pytań), dwie (do 30) albo jedna. Numery z dziennika mogą być od razu zamalowane.
- **Klucz:** osobny dla każdej grupy, punkty za pytanie, kilka dobrych odpowiedzi, punkty częściowe. Po zmianie klucza wyniki przeliczają się same.
- **Skan:** kamera, zdjęcia JPG i PNG (także kilka kart na jednym) i skan w PDF. Zdjęcia HEIC działają tylko tam, gdzie otwiera je przeglądarka.
- **Kontrola:** słabe i podwójne zaznaczenia, nieczytelny albo powtórzony numer trafiają do ręcznego sprawdzenia, z powiększeniem.
- **Wyniki:** punkty, procent, ocena według własnej skali, CSV i kartki dla uczniów.
- **Pytania:** udział dobrych odpowiedzi, rozkład odpowiedzi, różnica między najlepszymi i najsłabszymi wynikami, wskazanie pytań do przejrzenia.
- **Rzutnik:** instrukcja wypełniania karty.

## Dokładność

`tools/test.js` tworzy 120 sztucznych zdjęć kart (obrót, perspektywa, cień, szum, rozmycie, niestaranne i blade zaznaczenia) i sprawdza, czy żadna odpowiedź nie została odczytana źle bez ostrzeżenia. Prawdziwe drukarki i kamery bywają różne, więc pierwsze karty z nowej drukarki warto porównać z papierem.

## Dane uczniów

Na karcie jest numer z dziennika, bez nazwiska. Zdjęcia nie są zapisywane i znikają po zatwierdzeniu karty. Wyniki zostają w przeglądarce na tym komputerze, nic nie jest wysyłane. Na inny komputer dane przenosi się plikiem, który można zabezpieczyć hasłem (AES-GCM). „Sesja tymczasowa” nie zostawia niczego po zamknięciu karty przeglądarki.

Lista klasy (format `KapiRoster`) jest wspólna dla narzędzi Kapi otwieranych pod tym samym adresem.

## Testy

    node tools/test.js
    node tools/przegladarka.js

Drugi wymaga Chrome. `node tools/ogladanie.js` zapisuje zrzuty ekranów w `tools/out`.

Licencja MIT. © 2026 [CappySoft.pl](https://cappysoft.pl/)

## Program na Windows, macOS i Linux

Gotowe wersje, które działają bez internetu i przeglądarki, są w [wydaniach](https://github.com/thecappiestsoft/CappyScanCheck/releases/latest). Nie mają płatnego podpisu, więc przy pierwszym uruchomieniu system pokaże ostrzeżenie.

Buduje je GitHub Actions z folderu [`desktop/`](desktop): podnieś wersję w `desktop/package.json`, scal zmianę i dodaj tag z tym samym numerem, np. `v1.0.1`. Paczki trafią do szkicu wydania.
