# VPet po polsku

**[Pobierz spolszczenie ZIP](https://github.com/moreusz-svg/VPet-Polski/releases/latest/download/VPet-Polski.zip)** · [Wszystkie wydania](https://github.com/moreusz-svg/VPet-Polski/releases) · [Zgłoś błąd](https://github.com/moreusz-svg/VPet-Polski/issues)

Nieoficjalne polskie tłumaczenie [VPet-Simulator na Steam](https://store.steampowered.com/app/1920960/VPet/) dla Windows. Paczka dodaje język **polski (`pl-PL`)** do ustawień gry. Wystarczy skopiować jeden folder. Nie potrzeba instalatora, dodatkowej wtyczki ani zmian w zapisach gry.

## Co jest po polsku?

| Część gry | Co obejmuje tłumaczenie |
| --- | --- |
| Menu i ustawienia | Grafika, sterowanie, interakcje i zapisy gry |
| Opieka nad zwierzakiem | Stan, potrzeby, sklep BetterBuy, ekwipunek i opisy przedmiotów |
| Zajęcia | Praca, nauka, harmonogram, premie i utrudnienia |
| Rozmowy i wydarzenia | Dialogi Lolis, reakcje na kliknięcia, święta i galeria zdjęć |
| Narzędzia | Komunikaty o błędach, obsługa modów i narzędzie naprawcze VPet |

Wydanie **1.0.0** sprawdzono z kompilacją Steam **27659208**. W 39 plikach językowych znajdują się tłumaczenia wszystkich 3451 unikalnych wpisów z angielskiego katalogu tej wersji oraz dwa dodatkowe wpisy modułu podstawowego. Część napisów wbudowanych w program, tekst na grafikach i treści z innych modów mogą pozostać w oryginale.

## Instalacja w Windows

1. **Zamknij VPet**, również jeśli działa w zasobniku systemowym obok zegara.
2. [Pobierz plik `VPet-Polski.zip`](https://github.com/moreusz-svg/VPet-Polski/releases/latest/download/VPet-Polski.zip) i wybierz **Wyodrębnij wszystkie**.
3. W bibliotece Steam kliknij prawym przyciskiem myszy **VPet-Simulator** i wybierz **Zarządzaj → Przeglądaj pliki lokalne**.
4. W folderze gry otwórz `mod\0000_core\lang`. Skopiuj do niego cały rozpakowany folder **`pl-PL`**. Jeżeli folder o tej nazwie już istnieje, najpierw przenieś go w bezpieczne miejsce poza katalog gry.
5. Uruchom VPet i kliknij zwierzaka prawym przyciskiem myszy. Otwórz ustawienia zgodnie z tabelą poniżej. Na liście **Language** wybierz **`pl-PL`**, a następnie zamknij i ponownie uruchom VPet.

| Obecny język gry | Gdzie znaleźć listę Language |
| --- | --- |
| Angielski | System → Settings → Graphics |
| Chiński uproszczony | 系统 → 设置面板 → 图形 |
| Chiński tradycyjny | 系統 → 設定選單 → 顯示 |
| Polski | System → Ustawienia → Grafika |

### Prawidłowa ścieżka od folderu gry

```text
mod\0000_core\lang\pl-PL\Base2306.lps
```

## Najczęstsze pytania

**Dlaczego nie widzę `pl-PL` na liście?**

Sprawdź, czy po rozpakowaniu nie powstał dodatkowy folder, np. `pl-PL\pl-PL`. Pliki `.lps` muszą leżeć bezpośrednio w pierwszym folderze `pl-PL`. Zamknij VPet całkowicie i uruchom ponownie. Język wybiera się w oknie VPet.

**Jak przesunąć Lolis i zostawić ją w wybranym miejscu?**

Przytrzymaj lewy przycisk myszy na jej głowie. Gdy się podniesie, przeciągnij ją i puść przycisk. W menu **Ustawienia → Interakcje** możesz wyłączyć **Samodzielny ruch**. W zakładce **Grafika** wybierz **Ostatnia pozycja**, aby VPet zapamiętał położenie po zamknięciu. Sama paczka nie zmienia tych ustawień.

**Co zrobić po aktualizacji gry?**

Jeśli zniknął język polski, sprawdź folder `pl-PL` i ponownie skopiuj go z [najnowszego wydania](https://github.com/moreusz-svg/VPet-Polski/releases/latest). Nowe funkcje gry mogą wymagać kolejnej wersji tłumaczenia.

**Jak usunąć spolszczenie?**

Wybierz inny język, np. `en`, zamknij VPet i przenieś folder `mod\0000_core\lang\pl-PL` poza katalog gry. Jeśli wcześniej używano innego polskiego tłumaczenia, przywróć jego kopię.

## Zgłoszenia i autorzy

W [zgłoszeniu na GitHubie](https://github.com/moreusz-svg/VPet-Polski/issues) podaj wersję gry i paczki, miejsce wystąpienia błędu oraz tekst, który wymaga poprawy. Nie dołączaj plików ustawień ani zapisów gry.

Polską wersję opracowano w projekcie [moreusz-svg/VPet-Polski](https://github.com/moreusz-svg/VPet-Polski) na podstawie tekstów [VPet](https://github.com/LorisYounger/VPet) i [wcześniejszego tłumaczenia Juzlusa](https://github.com/Juzlus/VPet.Lang.Polish). Część przekładu powstała z pomocą tłumaczenia maszynowego i przeszła dodatkową redakcję.

[Informacje o źródłach i zmianach](NOTICE.txt) · [Licencja VPet](LICENSES/VPet-Apache-2.0.txt) · [Licencja tłumaczenia Juzlusa](LICENSES/Juzlus-MIT.txt)
