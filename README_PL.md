# Analog Tremolo Guitar Effect — instrukcja (po polsku)

To repozytorium zawiera mój projekt analogowego efektu gitarowego typu tremolo. Układ wykorzystuje multiwibrator astabilny do migania diodą LED; dioda oświetla fotorezystor (LDR), co powoduje zmianę tłumienia wejścia wzmacniacza operacyjnego i daje efekt tremolo.

## Zawartość

- `assets/tremolo-1.mp3` — nagranie testowe 1 (gitara przez efekt)
- `assets/tremolo-2.mp3` — nagranie testowe 2 (gitara przez efekt)
- `assets/tremolo-3.mp3` — nagranie testowe 3 (gitara przez efekt)
- `assets/oscilloscope-astable-output.bmp` — zdjęcie z oscyloskopu pokazujące wyjście multiwibratora
- `assets/tremolo-schematic.jpg` — pełny schemat układu

Poniżej znajdują się schemat i obraz z oscyloskopu osadzone bezpośrednio:

![Schemat](assets/tremolo-schematic.jpg)

![Ślad oscyloskopu](assets/oscilloscope-astable-output.bmp)

## Jak to działa (krótko)

- Multiwibrator astabilny generuje sygnał migający, który steruje jasnością diody LED.
- Diode LED oświetla fotorezystor (LDR). Zmiana oporu LDR powoduje modulację amplitudy sygnału wyjściowego wzmacniacza operacyjnego — to jest efekt tremolo.

## Uwagi techniczne

- **Sztuczna masa (R1, R2):** Rezystory `R1` i `R2` tworzą dzielnik, który wyznacza w przybliżeniu połowę napięcia zasilania (~4,5 V) i pełni rolę wirtualnej masy. Ta wirtualna masa jest konieczna do poprawnej pracy wzmacniacza operacyjnego z zasilaniem jednobiegunowym.
- **Wygładzanie (C2):** Kondensator `C2` wygładza prostokątny sygnał wyjściowy multiwibratora — na zdjęciu z oscyloskopu (`assets/oscilloscope-astable-output.bmp`) widoczny jest ukształtowany sygnał wynikowy.
- **Izolacja optyczna:** Dioda LED i fotorezystor muszą być odizolowane od światła zewnętrznego. Umieść LDR i LED w rurce lub obudowie nieprzepuszczającej światła, aby tylko LED oświetlała LDR. Światło otoczenia zaburza pracę i głębokość tremolo.

## Użytkowanie / testy

1. Zmontuj układ na płytce stykowej lub PCB według `assets/tremolo-schematic.jpg`.
2. Zasil układ zgodnie z wartościami na schemacie (zwróć uwagę na polaryzację i bezpieczne wartości napięć).
3. Ważne: użyj dwóch mono gniazd jack (6,35 mm) — jedno na wejście instrumentu, drugie na wyjście. Połącz wyjścia (sleeve, masa) obu jacków z masą układu (`GND`), a końcówki tip przekaż do wejścia i wyjścia układu. Prawidłowe podłączenie mas zapobiega brumom i zapewnia poprawną pracę odniesienia wzmacniacza operacyjnego.
4. Podłącz gitarę do gniazda wejściowego, a wyjście do wzmacniacza lub interfejsu audio.
5. Dostosuj kontrolki prędkości (rate) i głębokości (depth) i nagraj sygnał, aby porównać z dostarczonymi próbkami (`assets/tremolo-1.mp3`, `assets/tremolo-2.mp3`, `assets/tremolo-3.mp3`).

## Dołączone pliki

- Pliki audio to nagrania MP3 z gitarą przechodzącą przez efekt.
- `assets/oscilloscope-astable-output.bmp` to zrzut z oscyloskopu pokazujący wyjście multiwibratora, które steruje LED.
