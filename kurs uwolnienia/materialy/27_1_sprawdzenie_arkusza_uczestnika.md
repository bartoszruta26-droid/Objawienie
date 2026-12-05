# 27.1. Sprawdzenie arkusza ćwiczeniowego i pustej karty

**Zakres i stan:** odczyt plików z rewizji `00a7e8ea5887188382946e8e0748ca78d2707c42`, 5 grudnia 2026 r. Jest to kontrola zgodności technicznej, nie ponowny przegląd prawny, dopuszczenie do egzaminu ani test Moodle.

| Co sprawdzono | Wynik |
| --- | --- |
| [Wersja uczestnika](27_1_arkusz_cwiczeniowy_uczestnika.md) w porównaniu z bankiem | 50 numerów od 1 do 50; treść wszystkich pytań i 200 opcji zgodna przy tej samej kolejności. Porównanie pomijało znaczniki nagłówków i spacje końcowe. |
| Mapa klucza źródłowego | Jeden wpis dla każdego numeru; wszystkie wskazują jedną z czterech opcji. Wynik nie ocenia poprawności merytorycznej rozwiązań i nie podaje ich treści. |
| [Pusta karta odpowiedzi](27_1_pusta_karta_odpowiedzi.csv) | 50 kolejnych numerów i 50 pustych pól na odpowiedź. |
| Rozdzielenie plików | W badanym Markdown uczestnika nie odnaleziono nagłówka klucza ani wierszy jego tabeli. Lokalna konwersja arkusza do HTML zakończyła się prawidłowo. |

### Co sprawdzić przed następną edycją

Powtórz odczyt dla wersji, która naprawdę trafi do uczestników. W razie zmiany kolejności porównuj treść opcji, nie samą literę. Gdy numer, tekst albo kolejność różnią się od uzgodnionego materiału, wstrzymaj wydanie robocze i odnotuj rozbieżność do sprawdzenia. Rozdzielenie treści w Markdown nie potwierdza uprawnień, poufności ani widoczności quizu na platformie. To sprawdza się oddzielnie i wyłącznie w uprawnionym środowisku testowym.

Nie zmieniono pytań, klucza, wag ani warunków zaliczenia.
