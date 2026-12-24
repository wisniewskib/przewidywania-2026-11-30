# Przewidywania z 30 listopada 2026

W pliku [PRZEWIDYWANIA.md](../PRZEWIDYWANIA.md) spisałem, co ktoś może mi zarzucić. Skrót (hash) tej listy trafił do blockchaina Bitcoina **30.11.2026**, więc nie da się jej dopisać później.

## Sprawdź sam

**1. Czy plik jest ten sam**

Policz SHA-256 pliku `PRZEWIDYWANIA.md` i porównaj z pierwszą linią w `SHA256SUMS`:

```
99654fe6bdccf47f15a09e0873152f39c304a0bfd231a82ba6476d3dc489704f
```

W terminalu, w folderze z plikami: `sha256sum -c --ignore-missing SHA256SUMS`

**2. Kiedy powstał**

1. Pobierz `SHA256SUMS` i `SHA256SUMS.ots`.
2. Wejdź na [opentimestamps.org](https://opentimestamps.org/) i wrzuć najpierw `SHA256SUMS.ots`, potem `SHA256SUMS`.
3. Strona poda blok Bitcoina: [978216](https://blockstream.info/block-height/978216), 30.11.2026, 17:26 UTC.

Drugi, niezależny znacznik czasu (DigiCert, RFC 3161, 30.11.2026, 16:42:03 UTC) jest w `SHA256SUMS.tsr`:

`openssl ts -reply -in SHA256SUMS.tsr -text`

## Czego tu nie ma

`SHA256SUMS` wymienia jeszcze trzy pliki: roboczy opis, prywatną wiadomość i zrzut ekranu. Nie publikuję ich, bo to prywatna korespondencja. Nie są potrzebne do sprawdzenia daty.

`SHA256SUMS.ots` uzupełniłem 23.12.2026 o numery bloków Bitcoina. Data i hash się od tego nie zmieniają.
