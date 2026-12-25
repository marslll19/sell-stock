SELL STOCK – instrukcja uruchomienia

W PAKIECIE:
- index.html – prototyp aplikacji magazynowej.

WAŻNE:
1. Skanowanie aparatem wymaga strony HTTPS i zgody Safari na aparat.
2. Prototyp korzysta z biblioteki html5-qrcode ładowanej z internetu (unpkg).
3. Dane są zapisywane lokalnie w Safari na tym iPhonie (localStorage). Nie synchronizują się automatycznie z innymi urządzeniami.
4. Przed czyszczeniem danych Safari pobierz kopię JSON. Eksport CSV zapisuje historię sprzedaży.
5. Kod EAN w tym prototypie musi być taki sam dla sprzedawanego produktu. Kategorię A/B/C wybiera się ręcznie.
6. Koszt jednej sztuki jest liczony jako koszt palety / ilość początkowa. Zysk nie uwzględnia prowizji, wysyłki, zwrotów i innych kosztów.

URUCHOMIENIE:
Najprościej opublikować folder z index.html jako statyczną stronę HTTPS, np. przez GitHub Pages:
- utwórz repozytorium na GitHub,
- dodaj index.html do repozytorium,
- w Settings > Pages wybierz publikowanie z gałęzi main i folderu /(root),
- otwórz otrzymany adres https://... w Safari na iPhonie,
- wybierz Udostępnij > Dodaj do ekranu początkowego.
Przy pierwszym skanowaniu wybierz Zezwól na dostęp do aparatu.

To jest prototyp do testów, nie system produkcyjny ani kopia w chmurze.
