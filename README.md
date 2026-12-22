# Dywidendy GPW: wypłaty spółek z rynku głównego od 2015 roku

Otwarty zbiór danych o dywidendach spółek z Giełdy Papierów Wartościowych w Warszawie (rynek główny): dywidendy uchwalone przez walne zgromadzenia i zaliczki postanowione przez zarządy, z terminami, stopą i linkiem do raportu spółki na gpw.pl.

**Stan na 22.12.2026: 1724 wypłaty z 245 spółek**, pierwsze notowanie bez dywidendy od 09.01.2015 do 21.12.2026.

Ten sam plik, odświeżany po sesjach GPW, jest do pobrania w kalendarzu dywidend na staax.pl: [staax.pl/stockstaax/dywidendy](https://staax.pl/stockstaax/dywidendy/). Tam też strona każdej spółki z historią wypłat, najbliższe dywidendy i kalendarz do subskrypcji (Google, Apple, Outlook).

## Plik

[`dane/dywidendy-gpw.csv`](dane/dywidendy-gpw.csv): jeden wiersz to jedna wypłata (bez skupów akcji i bez wypłat bez kwoty). Zapis pod polskiego Excela: UTF-8 z BOM, separator średnik, przecinek dziesiętny, daty RRRR-MM-DD. W Pythonie: `pandas.read_csv("dane/dywidendy-gpw.csv", sep=";", decimal=",", encoding="utf-8-sig")`.

| Kolumna | Co znaczy |
|---|---|
| spółka, ticker, ISIN | spółka z rynku głównego GPW |
| rok obrotowy | za który rok spółka płaci (przy roku obrotowym innym niż kalendarzowy, np. 2026/27) |
| rodzaj | dywidenda, zaliczka, dywidenda nadzwyczajna albo wypłata z zysków lat ubiegłych; przy ratach z numerem raty |
| kwota na akcję, waluta | kwota z uchwały (PLN, a u spółek zagranicznych EUR, USD albo CZK) |
| kwota na dzisiejszą akcję | ta sama kwota po podziałach i scaleniach akcji, które były później |
| ostatni dzień z prawem | ostatnia sesja, na której kupione akcje dają prawo do tej wypłaty |
| notowanie bez dywidendy | pierwsza sesja bez prawa do wypłaty (w kalendarium GPW: „bd”) |
| dzień dywidendy | dzień ustalenia prawa do dywidendy |
| dzień wypłaty | dzień wypłaty |
| status | wypłacona, uchwalona albo decyzja o zaliczce |
| stopa (%) | kwota podzielona przez kurs zamknięcia z ostatniego dnia z prawem (z kursu odniesienia GPW z pierwszego dnia bez dywidendy, a gdy go brak, z archiwum notowań GPW albo z Yahoo Finance); przed ostatnim dniem z prawem: przez ostatnie zamknięcie z archiwum notowań GPW |
| w sumie za rok | „nie” przy wypłatach, które nie wchodzą do sumy dywidend za rok (nadzwyczajne i z zysków lat ubiegłych) |
| uwaga | wyjaśnienie nietypowej wypłaty |
| raport spółki | adres raportu spółki na gpw.pl (kilka rozdzielonych spacją) |
| strona na staax.pl | strona spółki z historią wypłat |

## Skąd dane

- Terminy z kalendarium GPW (dzień notowania bez dywidendy), kwoty i daty z raportów bieżących spółek (ESPI) na gpw.pl. Każda wypłata ma link do raportu.
- Kwoty są porównywane z kursem odniesienia GPW z pierwszego dnia bez dywidendy (GPW obniża go o kwotę dywidendy).
- Czego nie da się potwierdzić w raporcie i w kalendarium GPW, nie ma w pliku. Agregatory nigdy nie są jedynym źródłem.
- U spółek, których raporty na gpw.pl nie podają kwoty w treści (np. Krka, ČEZ), kwoty pochodzą z uchwał walnych i raportów samych spółek.
- Zbiór nie jest kompletny: brakuje wypłat, których kwoty nie udało się odczytać z raportów (głównie spółki zagraniczne z raportami po angielsku albo tylko w PDF). Na stronach spółek na staax.pl takie dni są oznaczone.

## Licencja

[CC BY 4.0](LICENSE): wolno kopiować, zmieniać i używać, także komercyjnie, z podaniem źródła „Staax, staax.pl” i linkiem do [staax.pl/stockstaax/dywidendy](https://staax.pl/stockstaax/dywidendy/).

## Zastrzeżenie

Zestawienie faktów, nie rekomendacja ani porada inwestycyjna. Dane mogą zawierać błędy: przed decyzją sprawdź raport spółki. Kwota albo data nie zgadza się z raportem? [Napisz przez stronę kontaktu](https://staax.pl/kontakt/), podając spółkę i wypłatę.

## English

Open dataset of dividends paid by companies listed on the main market of the Warsaw Stock Exchange (GPW): dividends approved by general meetings and interim dividends decided by management boards, with record and payment dates, yield and a link to the company's current report on gpw.pl. Not complete: payouts whose amounts could not be read from the reports are missing. As of 22.12.2026: 1724 payouts from 245 companies. Semicolon-separated UTF-8 CSV with BOM, decimal comma, ISO dates; column names in Polish (see the table above). Licence: CC BY 4.0, attribution "Staax, staax.pl" with a link to https://staax.pl/stockstaax/dywidendy/. Facts only, not investment advice.
