# Karta odbioru widoczności quizu Moodle (27.1)

**Stan: niewykonana próba.** To dodatek do [scenariusza próbnego](27_1_proba_rol_moodle.md), nie instrukcja egzaminu ani dowód działania konfiguracji. Użyj jedynie odizolowanego kursu z czterema fikcyjnymi pytaniami. Nie zmieniaj prawdziwego quizu ani danych uczestników.

## Rozdziel zakresy

- **Quiz punktowany:** po oddaniu uczeń nie widzi podglądu, wyniku, informacji zwrotnej ani poprawnych odpowiedzi w żadnej z trzech faz. To wariant ćwiczeniowy; decyzję, kiedy udostępnić ocenę rzeczywistej edycji, podejmuje organizator.
- **Samoocena:** odrębny quiz; uczeń widzi informacje zwrotne dopiero po oddaniu, zgodnie z oczekiwaniami zapisanymi w karcie. Tych ustawień nie kopiuj do quizu punktowanego.
- **Dziennik ocen:** sprawdź widoczność oddzielnie. Brak podglądu quizu nie jest dowodem ukrycia oceny w dzienniku.

[MoodleDocs 4.5: ustawienia quizu](https://docs.moodle.org/405/en/Quiz_settings) opisuje osobne fazy przeglądu. Próba fazy „po zamknięciu” wymaga ustawionej i osiągniętej daty zamknięcia. Jeśli jej nie ma lub nie da się odtworzyć fazy bezpiecznie, zapisz „NIE_WYKONANO”, a nie „ZGODNE”. Na innej wersji Moodle odnotuj rozbieżności interfejsu.

## Jak zapisać dowód próby

Otwórz [kartę CSV z ośmioma kontrolami](27_1_karta_widocznosci_quizu.csv) w kopii roboczej. Wypełnij status `ZGODNE`, `NIEZGODNE` albo `NIE_WYKONANO`. Zapisz wersję Moodle, strefę, godzinę oddania i zamknięcia, rolę (nie login) oraz obserwację bez danych osobowych. Uczestnika i prowadzącego testuj w oddzielnych sesjach.

| Wynik | Decyzja dla pilotażu |
| --- | --- |
| Wynik 3/4 u prowadzącego, ale ocena widoczna uczestnikowi przed publikacją | Nie zaliczaj próby widoczności; sprawdź osobno dziennik ocen i opcje quizu. |
| Wynik prawidłowy, lecz etap zamknięcia nieodtworzony | Zapisz częściowy wynik. Nie zatwierdzaj nieprzetestowanego etapu. |
| R01–R08 mają wynik zgodny | Przekaż komplet dowodów prowadzącemu do niezależnego przeglądu; nie wnioskuj o gotowości kursu produkcyjnego. |
