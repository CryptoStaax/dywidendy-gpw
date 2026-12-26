# Dywidendy GPW: wypłaty spółek z rynku głównego od 2015 roku

Otwarty zbiór danych o dywidendach spółek z Giełdy Papierów Wartościowych w Warszawie (rynek główny): dywidendy uchwalone przez walne zgromadzenia i zaliczki postanowione przez zarządy, z terminami, stopą i linkiem do źródła: raportu spółki, a gdzie go nie ma na gpw.pl, jej dokumentu albo strony.

**Stan na 26.12.2026: 1967 wypłat z 270 spółek**, pierwsze notowanie bez dywidendy od 09.01.2015 do 23.12.2026.

Ten sam plik, odświeżany po sesjach GPW, jest do pobrania w kalendarzu dywidend na staax.pl: [staax.pl/stockstaax/dywidendy](https://staax.pl/stockstaax/dywidendy/). Tam też strona każdej spółki z historią wypłat, najbliższe dywidendy i kalendarz do subskrypcji (Google, Apple, Outlook).

## Plik

[`dane/dywidendy-gpw.csv`](dane/dywidendy-gpw.csv): jeden wiersz to jedna wypłata (bez skupów akcji i bez wypłat bez kwoty). Zapis pod polskiego Excela: UTF-8 z BOM, separator średnik, przecinek dziesiętny, daty RRRR-MM-DD. W Pythonie: `pandas.read_csv("dane/dywidendy-gpw.csv", sep=";", decimal=",", encoding="utf-8-sig")`.

| Kolumna | Co znaczy |
|---|---|
| spółka, ticker, ISIN | spółka, która dziś jest na rynku głównym GPW (nazwa dzisiejsza) |
| rok obrotowy | za który rok spółka płaci (przy roku obrotowym innym niż kalendarzowy, np. 2026/27) |
| rodzaj | dywidenda, zaliczka, dywidenda nadzwyczajna albo wypłata z zysków lat ubiegłych; przy ratach z numerem raty |
| kwota na akcję, waluta | kwota z uchwały (PLN, a u spółek zagranicznych także EUR, USD, CZK albo HUF) |
| kwota na dzisiejszą akcję | ta sama kwota po podziałach i scaleniach akcji, które były później |
| ostatni dzień z prawem | ostatnia sesja, na której kupione akcje dają prawo do tej wypłaty; puste, gdy dokumenty spółki go nie podają (dzień z innej giełdy stoi wtedy w uwadze) |
| notowanie bez dywidendy | pierwsza sesja bez prawa do wypłaty (w kalendarium GPW: „bd”); puste, gdy GPW nie ma jej w kalendarium, np. przy wypłatach z czasów NewConnect i terminach dopiero ogłoszonych |
| dzień dywidendy | dzień ustalenia prawa do dywidendy |
| dzień wypłaty | dzień wypłaty; puste, gdy dokumenty spółki podają tylko termin („najpóźniej…”, stoi w uwadze) albo nic |
| status | wypłacona, uchwalona albo decyzja o zaliczce |
| stopa (%) | kwota podzielona przez kurs zamknięcia z ostatniego dnia z prawem (z kursu odniesienia GPW z pierwszego dnia bez dywidendy, a gdy go brak, z archiwum notowań GPW albo z Yahoo Finance); przed ostatnim dniem z prawem: przez ostatnie zamknięcie z archiwum notowań GPW; puste przy wypłatach w innej walucie niż złoty i gdy nie ma kursu z tego dnia |
| w sumie za rok | „nie” przy wypłatach, które nie wchodzą do sumy dywidend za rok (nadzwyczajne i z zysków lat ubiegłych) |
| uwaga | wyjaśnienie nietypowej wypłaty |
| raport spółki | adres źródła: raport spółki na gpw.pl albo w PAP, a gdzie go nie ma, jej dokument lub strona (kilka adresów rozdzielonych spacją) |
| strona na staax.pl | strona spółki z historią wypłat |

## Skąd dane

- Kwoty i daty z raportów bieżących spółek (ESPI), a przy 48 z 1967 wypłat z dokumentów i stron samych spółek (głównie zagranicznych, np. Banco Santander, UniCredit, MOL). Dni notowania bez dywidendy z kalendarium GPW. Każda wypłata ma link do źródła.
- Kwoty są porównywane z kursem odniesienia GPW z pierwszego dnia bez dywidendy (GPW obniża go o kwotę dywidendy).
- Czego nie da się potwierdzić w dokumencie spółki, nie ma w pliku. Inne kalendarze dywidend służą tylko do szukania różnic, nigdy jako źródło kwoty.
- W pliku są spółki, które dziś są na rynku głównym GPW. Wypłat spółek, które zeszły z giełdy, tu nie ma.
- Wszystkie dni „bd” tych spółek z kalendarium GPW od 2015 roku są rozliczone. Luka jest możliwa tam, gdzie GPW nie ma wypłaty w kalendarium, np. w czasach NewConnect.

## Licencja

[CC BY 4.0](LICENSE): wolno kopiować, zmieniać i używać, także komercyjnie, z podaniem źródła „Staax, staax.pl” i linkiem do [staax.pl/stockstaax/dywidendy](https://staax.pl/stockstaax/dywidendy/).

## Zastrzeżenie

Zestawienie faktów, nie rekomendacja ani porada inwestycyjna. Dane mogą zawierać błędy: przed decyzją sprawdź raport spółki. Kwota albo data nie zgadza się z raportem? [Napisz przez stronę kontaktu](https://staax.pl/kontakt/), podając spółkę i wypłatę.

## English

Open dataset of dividends since 2015 paid by companies listed today on the main market of the Warsaw Stock Exchange (GPW): dividends approved by general meetings and interim dividends decided by management boards, with record and payment dates, yield and a link to the source (the company's current report or, where there is none, its own document or website). Companies that have left the exchange are not included; payouts missing from the exchange's own calendar, for example from a company's NewConnect period, may be incomplete. As of 26.12.2026: 1967 payouts from 270 companies. Semicolon-separated UTF-8 CSV with BOM, decimal comma, ISO dates; column names in Polish (see the table above). Licence: CC BY 4.0, attribution "Staax, staax.pl" with a link to https://staax.pl/stockstaax/dywidendy/. Facts only, not investment advice.
