# VPet po polsku

**[Otwórz w Warsztacie Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3865669235)** · [Pobierz ZIP](https://github.com/moreusz-svg/VPet-Polski/releases/latest/download/VPet-Polski.zip) · [Wszystkie wydania](https://github.com/moreusz-svg/VPet-Polski/releases) · [Zgłoś błąd](https://github.com/moreusz-svg/VPet-Polski/issues)

Nieoficjalne spolszczenie [VPet-Simulator na Steam](https://store.steampowered.com/app/1920960/VPet/) dla Windows. Dodaje język **polski (`pl-PL`)** do menu, dialogów i opisów przedmiotów.

## Instalacja w Windows

**Wybierz jedną metodę.** Jeśli korzystasz z [Warsztatu Steam](#warsztat-steam), Steam pobierze pliki za Ciebie. [Instalacja z pliku ZIP](#instalacja-z-pliku-zip) wymaga ręcznego skopiowania jednego folderu.

### Warsztat Steam

1. Zamknij VPet, także w zasobniku systemowym obok zegara.
2. Otwórz [VPet po polsku w Warsztacie Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3865669235), kliknij **Zasubskrybuj** i poczekaj, aż Steam pobierze mod.
3. Uruchom VPet przez Steam. Kliknij zwierzaka prawym przyciskiem myszy i wybierz **System → Settings → MOD Management**.
4. Zaznacz **VPet po polsku**. Jeśli mod jest wyłączony, kliknij **Enable** i uruchom VPet ponownie.
5. Kliknij zwierzaka prawym przyciskiem myszy i wybierz **System → Settings → Graphics**. Na liście **Language** wybierz **`pl-PL`** i jeszcze raz uruchom VPet.

Jeśli masz chińskie menu, skorzystaj z [tabeli nazw opcji](#nazwy-opcji-w-grze). Po zmianie języka w menu zwierzaka zobaczysz **System → Ustawienia**.

### Instalacja z pliku ZIP

1. Zamknij VPet, także w zasobniku systemowym obok zegara.
2. [Pobierz plik `VPet-Polski.zip`](https://github.com/moreusz-svg/VPet-Polski/releases/latest/download/VPet-Polski.zip) i wybierz **Wyodrębnij wszystkie**.
3. W bibliotece Steam kliknij prawym przyciskiem myszy **VPet** i wybierz **Zarządzaj → Przeglądaj pliki lokalne**.
4. Skopiuj rozpakowany folder **`pl-PL`** do `mod\0000_core\lang`. Jeśli w tym miejscu jest już folder `pl-PL`, najpierw przenieś go w bezpieczne miejsce poza katalog gry.
5. Uruchom VPet, kliknij zwierzaka prawym przyciskiem myszy i wybierz **System → Settings → Graphics**. Na liście **Language** wybierz **`pl-PL`** i uruchom VPet ponownie.

Przykładowa ścieżka po rozpakowaniu to `mod\0000_core\lang\pl-PL\Base2306.lps`.

### Nazwy opcji w grze

Kliknij zwierzaka prawym przyciskiem myszy. Po otwarciu ustawień wybierz zakładkę modów, aby włączyć spolszczenie z Warsztatu, lub zakładkę grafiki, aby zmienić język. Lista **Language** zachowuje angielską nazwę.

| Język menu | Jak otworzyć ustawienia | Zakładka modów | Włącz mod | Zakładka grafiki |
| --- | --- | --- | --- | --- |
| Angielski | System → Settings | MOD Management | Enable | Graphics |
| Chiński uproszczony | 系统 → 设置面板 | MOD管理 | 启用该模组 | 图形 |
| Chiński tradycyjny | 系統 → 設定選單 | 模組管理 | 啟用本模組 | 顯示 |
| Polski | System → Ustawienia | Mody | Włącz | Grafika |

## Co jest po polsku?

| Część gry | Co obejmuje tłumaczenie |
| --- | --- |
| Menu i ustawienia | Grafika, sterowanie, interakcje i zapisy gry |
| Opieka nad zwierzakiem | Stan, potrzeby, sklep BetterBuy, ekwipunek i opisy przedmiotów |
| Zajęcia | Praca, nauka, harmonogram, premie i utrudnienia |
| Rozmowy i wydarzenia | Dialogi Lolis, reakcje na kliknięcia, święta i galeria zdjęć |
| Narzędzia | Komunikaty o błędach, obsługa modów i narzędzie naprawcze VPet |

Wydanie **1.0.0** sprawdzono z kompilacją Steam **27659208**. W 39 plikach językowych znajdują się tłumaczenia wszystkich 3451 unikalnych wpisów z angielskiego katalogu tej wersji oraz dwa dodatkowe wpisy modułu podstawowego. Część napisów wbudowanych w program, tekst na grafikach i treści z innych modów mogą pozostać w oryginale.

## Najczęstsze pytania

**Dlaczego nie widzę `pl-PL` na liście?**

- **Warsztat Steam** — sprawdź, czy Steam zakończył pobieranie i czy **VPet po polsku** jest włączony w **MOD Management**. Po włączeniu moda zamknij VPet całkowicie i uruchom go przez Steam.
- **Plik ZIP** — sprawdź, czy pliki `.lps` leżą bezpośrednio w folderze `pl-PL`. Jeśli widzisz `pl-PL\pl-PL`, przenieś pliki z wewnętrznego folderu do zewnętrznego. Uruchom VPet ponownie.

**Jak przejść z wersji ZIP na Warsztat Steam?**

W VPet wybierz inny język, np. `en`, i zamknij grę. Przenieś folder `mod\0000_core\lang\pl-PL` poza katalog gry jako kopię zapasową. Następnie wykonaj [kroki instalacji przez Steam](#warsztat-steam).

**Jak przesunąć Lolis i zostawić ją w wybranym miejscu?**

Przytrzymaj lewy przycisk myszy na jej głowie. Gdy się podniesie, przeciągnij ją i puść przycisk. W menu **Ustawienia → Interakcje** możesz wyłączyć **Samodzielny ruch**. W zakładce **Grafika** wybierz **Ostatnia pozycja**, aby VPet zapamiętał położenie po zamknięciu. Sama paczka nie zmienia tych ustawień.

**Co zrobić po aktualizacji gry?**

Jeśli zniknął język polski, sprawdź, czy mod z Warsztatu jest włączony. Przy instalacji ręcznej możesz ponownie skopiować folder `pl-PL` z [najnowszego wydania](https://github.com/moreusz-svg/VPet-Polski/releases/latest). Nowe funkcje gry mogą wymagać kolejnej wersji tłumaczenia.

**Jak usunąć spolszczenie?**

Najpierw wybierz inny język, np. `en`, i zamknij VPet.

- **Warsztat Steam** — anuluj subskrypcję na [stronie moda](https://steamcommunity.com/sharedfiles/filedetails/?id=3865669235).
- **Plik ZIP** — przenieś folder `mod\0000_core\lang\pl-PL` poza katalog gry. Jeśli wcześniej używano innego polskiego tłumaczenia, przywróć jego kopię.

## Zgłoszenia i autorzy

W [zgłoszeniu na GitHubie](https://github.com/moreusz-svg/VPet-Polski/issues) podaj wersję gry i paczki, miejsce wystąpienia błędu oraz tekst, który wymaga poprawy. Nie dołączaj plików ustawień ani zapisów gry.

Polską wersję opracowano w projekcie [moreusz-svg/VPet-Polski](https://github.com/moreusz-svg/VPet-Polski) na podstawie tekstów [VPet](https://github.com/LorisYounger/VPet) i [wcześniejszego tłumaczenia Juzlusa](https://github.com/Juzlus/VPet.Lang.Polish). Część przekładu powstała z pomocą tłumaczenia maszynowego i przeszła dodatkową redakcję.

[Informacje o źródłach i zmianach](NOTICE.txt) · [Licencja VPet](LICENSES/VPet-Apache-2.0.txt) · [Licencja tłumaczenia Juzlusa](LICENSES/Juzlus-MIT.txt)
