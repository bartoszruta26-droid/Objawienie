# Standard identyfikacji i cytowania kanonów — projekt 1.0

## 1. Cel i zakres

Wynik AUD-02–04: identyfikator kanonu bez oznaczenia księgi nie zawsze pozwala ustalić normę. Zachowanie numeracji źródłowej jest priorytetem redakcyjnym. Niniejszy standard projektowy nie dokonuje renumeracji, nie rozstrzyga obowiązywania poszczególnych redakcji i nie stanowi aktu promulgacji.

## 2. Identyfikator podstawowy

`CODEX:<księga>:<kanon>`, np. `CODEX:Ia:14a`, `CODEX:IIa:14a`, `CODEX:VIa:1`, `CODEX:XCII:92.6`, `CODEX:97*:639^21`.

| Część | Zasada |
|---|---|
| Przestrzeń nazw | CODEX — wewnętrzny zbiór, nie KPK/KKKW |
| Księga | Dosłowne oznaczenie, z zachowaniem sufiksu redakcji i gwiazdki |
| Kanon | Numer i sufiks; numer kropkowany pozostaje w całości |
| Superskrypt | Zapis maszynowy ^n; tekst 639²¹ odpowiada 639^21, nie 63921 |
| Paragraf | Opcjonalny segment :P<n> |
| Punkt | Opcjonalny segment :PT<n>, tylko gdy istnieje w źródle |
| Podpunkt | Opcjonalny segment :SUB<oznaczenie> |
| Wersja | Odrębne pola commit, blob i ścieżka; nie część stałego klucza normy |

Przykład pełnego odwołania: `CODEX:VIIIa:395:P1:PT4` (Księga VIIIa, kan. 395 § 1 pkt 4). Nie tworzy się segmentu paragrafu ani punktu na podstawie domysłu; trzeba sprawdzić oznaczenie w źródle. Gdy identyfikator występuje wielokrotnie w jednej księdze, nie rozstrzyga się automatycznie, które wystąpienie jest normą: rozróżnia się lokalizację, cytat, wariant i treść.

## 3. Cytowanie ludzkie i odsyłacze

- Podaje się księgę oraz kanon, także gdy numer wydaje się unikalny.
- Dla prawa katolickiego stosuje się odrębne oznaczenia: KPK 1983, KKKW, KKK; przy innym źródle podaje się jego autora lub tytuł.
- W przypadku redakcji historycznej wskazuje się ją wprost, np. „dawna Księga IV, kan. 263; redakcja IVa, kan. 218”. Nie zastępuje się automatycznie jednego numeru drugim.
- Odesłanie do projektu ma zawierać oznaczenie księgi i numer kanonu. Sam wiek, tytuł ani numer podrozdziału objaśniającego nie stanowi podstawy uprawnienia.
- Link do pliku nie jest linkiem do konkretnego kanonu. Numery wierszy należy odnosić do niezmiennego SHA, nie do ruchomej gałęzi. Kotwic nie uznaje się za istniejące bez walidacji.
- Cytat historyczny pozostaje cytatem, nawet gdy używa oznaczenia identycznego z normą aktualnej redakcji.

## 4. Przykłady rozróżnień

| Odwołanie niejednoznaczne | Dwie lub więcej możliwych interpretacji | Postępowanie |
|---|---|---|
| kan. 14a | Ia / IIa | Ustalić przedmiot i wskazać księgę |
| kan. 1 | IVa / VIa / XIV / XCIV i inne | Nie rozstrzygać według numeru |
| kan. 263 | IV (historyczny) / numer przywołany w innym pliku | Weryfikować konkordancję i cytat |
| kan. 92.6 | XCII | Zachować pełny numer kropkowany; nie mylić kanonu z podrozdziałem 92.6.1 |
| kan. 639²¹ | 97* | Zachować sufiks, nie spłaszczać cyfr |
| kan. 1003 | KPK 1983 | Nie utożsamiać z prawem własnym |

## 5. Rejestr i kontrola

Rejestr maszynowy jest migawką określonej wersji repozytorium. Każdy rekord zawiera źródło, identyfikator tekstowy, klucz maszynowy, wiersz oraz informacje o klasyfikacji dokumentu. Heurystyczne rozpoznanie nagłówków nie oznacza potwierdzenia, że każdy nagłówek jest samodzielną normą: może to być cytat, aneks źródłowy lub wariant. Status tekstu pozostaje do weryfikacji merytorycznej.

Minimalne kontrole: zgodność źródłowego bloba, kompletność zakresu, poprawne zachowanie sufiksów, odrębność kluczy różnych ksiąg, wykrycie wielokrotnych wystąpień w jednej księdze, rozdzielenie numeracji zewnętrznej. Zmiana tekstu wymaga odświeżenia wierszy i SHA; przenumerowanie wymaga odrębnego planu migracji.

## 6. Procedura korekty odsyłacza

1. Odczytać zdanie i otaczający kontekst.
2. Ustalić porządek prawny, księgę, numer i redakcję.
3. Porównać treść normy z zakresem odsyłacza.
4. Jeżeli istnieje tylko jeden potwierdzony cel, dopisać księgę i poprawić link.
5. Przy rozbieżności pozostawić oznaczenie do recenzji, nie dokonywać masowej zamiany.
6. Zaktualizować raport, wskazać SHA zmiany i ponownie odczytać zapis.

Zob. [spis treści](./99_spis_tresci.md), [Księga XCII](./92_ksiega_XCII_trzy_poslugi_i_trzy_postacie_kosciola.md) i [konkordancja IV/IVa](./konkordancja_Ksiegi_IV_z_IVa.md).
