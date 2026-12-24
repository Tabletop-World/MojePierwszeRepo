# MojePierwszeRepo

Repozytorium ćwiczeniowe do nauki pracy z Git i GitHub: gałęzie, zgłoszenia (issues), pull requesty i recenzja zmian.

## Gra Saper

W folderze `Saper` znajduje się konsolowa gra Saper napisana w C#. Plansza ma 10 x 10 pól i 15 losowo rozmieszczonych bomb.

- Podaj współrzędne pola: numer kolumny (x) i numer wiersza (y) oddzielone spacją, np. `2 3`.
- Liczba na odkrytym polu mówi, ile bomb jest na sąsiednich polach.
- Odkrycie pola z `0` odsłania także sąsiednie pola.
- Gra kończy się po trafieniu na bombę albo po odkryciu wszystkich pól bez bomb.

## Uruchomienie

Wymagany jest .NET SDK 10.

```
git clone https://github.com/Tabletop-World/MojePierwszeRepo.git
cd MojePierwszeRepo
dotnet run --project Saper
```

## Pozostałe pliki

- `Witaj.txt` - pierwszy plik dodany do repozytorium
- `NowaFunkcja.txt` - plik dodany w gałęzi `rozwoj`
