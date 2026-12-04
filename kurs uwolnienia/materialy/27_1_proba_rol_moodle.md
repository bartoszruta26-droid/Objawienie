# Moduł 27: próba techniczna banku i ról w Moodle

**Wyłącznie dla prowadzącego i administratora w autoryzowanym środowisku testowym.** To scenariusz kontroli, nie wynik próby. Nie stosuj publicznych pytań szkoleniowych jako poufnego egzaminu. Nie pobieraj ani nie zmieniaj prawdziwych danych, konfiguracji lub kursu produkcyjnego.

## 1. Przygotowanie

- Zapisz SHA materiału, wersję Moodle, datę i stan testowanego kursu. Użyj testowego kursu bez realnych uczestników, niewidocznego dla ogółu. Jeśli tryb ukrycia blokuje nawet konto uczestnika testowego, zamiast przyznawać mu uprawnienia administracyjne skorzystaj z osobnej instancji lub odizolowanego kursu próbnego z dostępem tylko dla uzgodnionych kont.
- Użyj dwóch kont: prowadzącego i uczestnika próbnego bez uprawnień redakcyjnych i bez prawa do przeglądu ukrytych ocen. Podgląd prowadzącego nie zastępuje próby uczestnika.
- Użyj wyłącznie [czterech syntetycznych pozycji GIFT](27_1_fixture_moodle_role.gift) z identyfikatorami `UW-PILOT-01`–`UW-PILOT-04`. Są neutralne i celowo nie pochodzą z banku 50 pytań. Nie dodawaj GIFT jako zasobu do pobrania. Dla kontroli importu zacznij w pustej kategorii testowej i ustaw równą wartość punktową pytań oraz wynik maksymalny 4.
- W pierwszym wariancie testu punktowanego ustaw odroczoną informację zwrotną. Zweryfikuj ustawienia wyświetlania na etapach określonych w używanej wersji; brak jawnych etykiet nie oznacza, że w rozwiązywanym zadaniu nie widać odpowiedzi.

## 2. Próby odbioru

| ID | Rola i czynność | Warunek odbioru | Dowód |
| --- | --- | --- | --- |
| M27-1 | Prowadzący importuje GIFT w pustej kategorii i dodaje pytania do quizu. | W banku są dokładnie cztery identyfikatory, każdy z jedną poprawną odpowiedzią i trzema opcjami. | Liczba, lista identyfikatorów oraz odnotowane ostrzeżenia importu. |
| M27-2 | Uczestnik otwiera próbę punktowaną. | Pytania i odpowiedzi dostępne bez źródłowego GIFT, pliku z kluczem ani oznaczenia właściwej odpowiedzi przed oddaniem. | Lista widocznych zasobów i potwierdzona ścieżka rozwiązywania z roli uczestnika. |
| M27-3 | Uczestnik zaznacza „jabłko”, „trójkąt”, „dziesięć” i „środa”, potem oddaje próbę. | Po stronie prowadzącego wynik to **3 z 4**. Odpowiedź „dziesięć” jest niepoprawna. Po stronie uczestnika stan widoczności oceny i odpowiedzi odpowiada ustawieniom etapu. | Wynik w obu rolach zapisz oddzielnie. Nie interpretuj ukrytego wyniku jako zera. |
| M27-4 | Prowadzący w odrębnym wariancie samooceny ustawia feedback, a uczestnik kończy nową próbę. | Informacja zwrotna pojawia się tylko po właściwym zdarzeniu i jest czytelna. Nie przenosi się tej konfiguracji automatycznie do testu punktowanego. | Ustawienia, faza próby i obserwacja z konta uczestnika. |
| M27-5 | Prowadzący przygotowuje kolejną kontrolę. | Ponowienie jest w odrębnej pustej kategorii albo po bezpiecznym wyczyszczeniu wyłącznie poprzedniej kategorii próbnej. Nie zakłada się automatycznego wykrycia duplikatów. | Tożsamość obu prób i liczba pozycji po powtórzeniu. |

**Czytaj wynik lokalny osobno.** Parser sprawdza składnię. Nie testuje ról, ustawień informacji zwrotnej ani naliczenia oceny przez Moodle. Gdy pewnej fazy nie da się bezpiecznie odtworzyć, oznacz ją jako niewykonaną. Gdy faza zawiedzie, zapisz, które ustawienie oraz które konto faktycznie sprawdzono. Nie poprawiaj progów egzaminu i nie publikuj prawdziwego banku w ramach tego pilotażu.

## 3. Karta odbioru

[Osobna karta widoczności](27_1_karta_widocznosci_quizu.md) uszczegóławia próby M27-2 do M27-4, w tym kontrolę dziennika ocen niezależnie od quizu.

## 4. Dokumentacja producenta

- [Import pytań, MoodleDocs 4.1](https://docs.moodle.org/401/en/Import_questions): wybór kategorii i formatu.
- [Ustawienia quizu, MoodleDocs 4.1](https://docs.moodle.org/401/en/Quiz_settings): opcje przeglądu, moment udostępniania i różnice uprawnień. Odczyt: 4 grudnia 2026. Dopasuj nazwy i zachowanie do używanej wersji.
