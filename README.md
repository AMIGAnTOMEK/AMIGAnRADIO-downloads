# AMIGAnRADIO – instrukcja obsługi

*Wersja programu 1.0.0 · Autor: Tomasz „AMIGAnTOMEK” Ciesielski · Pobieranie: https://github.com/AMIGAnTOMEK/AMIGAnRADIO-downloads*

## 1. Do czego służy program

AMIGAnRADIO to odtwarzacz internetowych stacji radiowych na Androida, wzorowany na klasycznym Winampie ze skórką Base. Odtwarza strumienie MP3 i AAC (HTTP i HTTPS, także adresy playlist .pls i .m3u), pokazuje tytuł granego utworu, picony (logotypy) stacji i wizualizację widma dźwięku. Ma listę ulubionych, import i eksport playlist (w tym z yoRadio), wyszukiwarkę, własne picony oraz pełną obsługę Android Auto.

## 2. Wymagania

- Android 8.0 lub nowszy.
- Połączenie z internetem (Wi-Fi albo dane komórkowe).
- Android Auto – opcjonalnie.

## 3. Instalacja i aktualizacja

1. Pobierz plik APK z repozytorium pobrań (adres u góry dokumentu).
2. Otwórz pobrany plik i zezwól przeglądarce lub menedżerowi plików na instalowanie aplikacji z nieznanych źródeł.
3. Google Play Protect może zapytać o skanowanie aplikacji. To normalne dla każdej aplikacji instalowanej spoza Sklepu Play – wybierz skanowanie albo instalację mimo to.
4. Aktualizację instalujesz na wierzch poprzedniej wersji. Działa to tylko wtedy, gdy obie wersje są podpisane tym samym kluczem. Jeśli Android zgłosi konflikt pakietów: wykonaj eksport playlisty (Opcje → Eksport), odinstaluj aplikację, zainstaluj nową wersję i zaimportuj playlistę.

**Uprawnienia.** Program wymaga dostępu do internetu, działania w tle jako odtwarzacz oraz (od Androida 13) zgody na powiadomienia – pojawi się prośba przy pierwszym uruchomieniu. Program nie żąda dostępu do plików ani lokalizacji. Dostęp do wybranego katalogu piconów dotyczy wyłącznie tego jednego katalogu.

## 4. Pierwsze uruchomienie

Przy pierwszym uruchomieniu program wczytuje wbudowaną listę startową: 127 stacji, w tym 21 ulubionych, wraz z piconami. Lista wczytuje się tylko raz – późniejsze aktualizacje programu nie nadpisują Twojej playlisty. Aby wrócić do listy startowej, użyj Opcje → PRZYWRÓĆ LISTĘ STARTOWĄ (rozdział 9.3).

## 5. Okno główne

Okno główne ma wygląd klasycznego odtwarzacza. Od góry do dołu:

- **Pasek tytułowy** z napisem AMIGAnRADIO. Przycisk ≡ po lewej stronie otwiera menu Opcje.
- **Lewy wyświetlacz:** znacznik stanu (▶ gra, ‖ pauza, ■ zatrzymano), czas odtwarzania bieżącego połączenia (mm:ss) i wizualizacja widma. Wizualizacja analizuje dźwięk w czasie rzeczywistym (18 pasm) i pracuje tylko wtedy, gdy ekran aplikacji jest widoczny, co oszczędza baterię.
- **Prawy wyświetlacz:** picon stacji, numer i nazwa stacji (przyciemniona linia), aktualnie nadawany utwór (jasna linia) oraz parametry strumienia: przepływność (kbps), częstotliwość próbkowania (kHz) i tryb mono/stereo. Długie teksty przewijają się.
- **Suwak głośności** – dotknij lub przeciągnij. Ustawienie jest zapamiętywane.
- **Przycisk PLAYLIST** – pokazuje i ukrywa okno playlisty.
- **Pasek LIVE** – napis LIVE oznacza grę na żywo, przesuwający się blok oznacza buforowanie.
- **Przyciski odtwarzania:**
  - ⏮ poprzednia stacja z playlisty,
  - ▶ odtwarzaj (bez wybranej stacji rusza ostatnia albo pierwsza z listy),
  - ⏸ pauza i wznowienie,
  - ■ zatrzymanie,
  - ⏭ następna stacja z playlisty,
  - ⏏ dodaje nową stację (otwiera okno dodawania),
  - SHUFFLE – losowa kolejność przy przechodzeniu do następnej stacji.

Przyciski ⏮ i ⏭ przechodzą po liście, z której aktualnie gra radio: po zakładce WSZYSTKIE albo po ULUBIONYCH, jeśli stacja została uruchomiona z ulubionych. Po ostatniej stacji następuje powrót na początek. Przy włączonym SHUFFLE przycisk ⏭ wybiera stację losowo.

Gdy na ekranie pojawia się klawiatura (wyszukiwanie), okno główne chowa się, żeby zrobić miejsce na wyniki.

## 6. Okno playlisty

### 6.1 Wiersz stacji

Każdy wiersz zawiera numer, picon, nazwę i gwiazdkę. Gwiazdka ☆/★ po prawej dodaje stację do ulubionych albo ją z nich zdejmuje.

- **Dotknięcie** wiersza uruchamia stację. Dotknięcie grającej stacji wstrzymuje ją albo wznawia.
- **Przytrzymanie** zaznacza stację (patrz 6.4). Gdy cokolwiek jest zaznaczone, dotknięcie zaznacza lub odznacza kolejne stacje.
- Grająca stacja jest wyróżniona kolorem białym, zaznaczone mają niebieskie tło.
- Przeciągany **pasek przewijania** przy prawej krawędzi pozwala szybko poruszać się po długiej liście.

### 6.2 Zakładki

**WSZYSTKIE** – cała lista stacji. **★ ULUBIONE** – osobna lista ulubionych z własną kolejnością, niezależną od listy głównej. W nawiasie widać liczbę stacji.

### 6.3 Wyszukiwarka

Pole u góry wyszukuje na bieżącej zakładce. Wielkość liter i polskie znaki nie mają znaczenia (wpisanie „zlote” znajdzie „Złote Przeboje”). Szukane jest w nazwach i adresach stacji. Numeracja zostaje taka jak na pełnej liście. Znak ✕ czyści pole. W trakcie wyszukiwania nie można zmieniać kolejności stacji.

### 6.4 Zaznaczanie wielu stacji i pasek akcji

Po zaznaczeniu stacji pasek tytułowy pokazuje „ZAZNACZONO: N”, a dolny pasek zmienia się na akcje:

- **−REM** (zakładka WSZYSTKIE) – usuwa zaznaczone stacje po potwierdzeniu, także z ulubionych.
- **−FAV** (zakładka ULUBIONE) – usuwa zaznaczone stacje tylko z ulubionych; same stacje zostają na liście głównej.
- **★** – jeśli wszystkie zaznaczone są ulubione, zdejmuje je z ulubionych, w przeciwnym razie dodaje do ulubionych.
- **▲ ▼** – przesuwa zaznaczone o jedną pozycję. Długie przytrzymanie przenosi je na początek (▲) albo na koniec (▼) listy.
- **EDIT** – pojawia się, gdy zaznaczona jest dokładnie jedna stacja; otwiera okno edycji.
- **SEL** – menu: zaznacz wszystko (widoczne), odwróć zaznaczenie, odznacz wszystko.

### 6.5 Zwykły dolny pasek

- **+ADD** – dodaje stację.
- **SEL** – menu zaznaczania (jak wyżej).
- **SORT** – sortowanie alfabetyczne A → Z albo Z → A bieżącej zakładki. Sortowanie trwale zmienia kolejność, dlatego program pyta o potwierdzenie.
- **OPCJE** – otwiera menu Opcje.
- Po prawej licznik stacji (przy wyszukiwaniu: wyniki/wszystkie).

## 7. Dodawanie i edycja stacji

Okno otwierasz przyciskiem +ADD, ⏏ albo EDIT.

- **Nazwa** – wyświetlana na liście i w Android Auto. Od niej zależy też nazwa pliku piconu.
- **Adres streamu (URL)** – adres http lub https. Adres bez przedrostka zostanie uzupełniony o http://. Obsługiwane są także adresy playlist .pls i .m3u (program sam znajdzie właściwy strumień).
- **Picon:** podgląd bieżącego piconu i jego źródło. Przyciski:
  - **Z galerii** – wybierasz własny obraz,
  - **Usuń własne** – wraca picon automatyczny,
  - pole **Adres piconu (URL)** – możesz wpisać adres obrazu z internetu,
  - **Szukaj piconu automatycznie** – ponownie wyszukuje picon (wymaga włączonego automatycznego pobierania).

Zmiana adresu streamu powoduje ponowne wyszukanie piconu.

## 8. Picony

Picon to obrazek stacji, kwadrat 256×256 bez białej ramki. Obrazy zbliżone do kwadratu wypełniają całość, szerokie są wpisywane na tło w kolorze z rogu obrazu.

**Źródła i kolejność wyboru** (od najważniejszego):

1. **Własny picon** (z galerii lub z adresu) – zawsze ma pierwszeństwo.
2. **Katalog piconów** wskazany w Opcjach (patrz 9.1).
3. **Picony wbudowane** w program (dla stacji z listy startowej).
4. **Automatyczne pobieranie z internetu** – serwis radio-browser.info, najpierw po adresie strumienia, potem po nazwie stacji. Jeśli nic nie znajdzie, ponowna próba nastąpi po około tygodniu.

Picony są widoczne na liście, w oknie głównym, w powiadomieniu i w Android Auto. Można je wyłączyć w Opcjach (dotyczy wyglądu samej aplikacji).

## 9. Opcje

Menu Opcje otwierasz przyciskiem ≡ w pasku tytułowym albo przyciskiem OPCJE w playliście.

### 9.1 Picony

- **Automatyczne pobieranie piconów z internetu** – włącza lub wyłącza wyszukiwanie piconów w internecie. Po wyłączeniu program używa tylko własnych, katalogu i wbudowanych. Domyślnie włączone.
- **Wyświetlaj picony** – pokazuje lub ukrywa picony w aplikacji (lista i okno główne). W Android Auto picony pozostają widoczne. Domyślnie włączone.
- **Katalog piconów** – wybierasz folder w pamięci telefonu, w którym program przechowuje picony. Przyciski:
  - **WYBIERZ** – otwiera systemowy wybór folderu i przyznaje programowi dostęp tylko do niego,
  - **SYNCHRONIZUJ** – wczytuje picony zapisane w katalogu (mają pierwszeństwo) i zapisuje do niego te, których brakuje,
  - **WYŁĄCZ** – program przestaje używać katalogu (pliki w nim pozostają).
- **SZUKAJ BRAKUJĄCYCH PICONÓW** – uruchamia wyszukiwanie piconów dla stacji, które ich nie mają.

**Zasady katalogu piconów:**

- Każdy picon zapisuje się jako plik „nazwa stacji.png”. Znaki niedozwolone w nazwach plików (\\ / : \* ? „ < > |) zamieniane są na podkreślenie, nazwa jest skracana do 100 znaków.
- Zapisany w katalogu picon ma pierwszeństwo przed pobieraniem z internetu.
- Gdy picon się zmieni, np. z automatycznego na własny, plik w katalogu jest nadpisywany.
- Zmiana nazwy stacji tworzy nowy plik pod nową nazwą, stary pozostaje.
- Wskazanie katalogu jest zapisywane w eksporcie playlisty.

### 9.2 Odtwarzanie

- **Bufor przed startem odtwarzania** – WYŁ., 1, 2, 3, 4 lub 5 sekund (domyślnie 2 s). Mniejszy bufor to szybszy start i mniejsze opóźnienie względem anteny, większy to mniej przerw przy słabym zasięgu. Zmiana działa od następnego uruchomienia stacji.

### 9.3 Playlista

- **EKSPORT** – zapisuje plik AMIGAnRADIO z całą listą, ulubionymi i informacją o katalogu piconów.
- **IMPORT** – wczytuje playlistę z pliku (formaty w rozdziale 10).
- **Eksport dla yoRadio** – zapisuje sam plik playlist.csv (bez ulubionych) w formacie urządzeń yoRadio.

* **PRZYWRÓĆ LISTĘ STARTOWĄ** – zastępuje całą listę i ulubione listą wbudowaną w program (po potwierdzeniu). Własne stacje i ich picony zostaną usunięte, dlatego wcześniej wykonaj eksport. Przydatne po aktualizacji programu, bo lista startowa wczytuje się tylko przy pierwszym uruchomieniu.

### 9.4 O programie

Numer wersji i kompilacji, autor, adres repozytorium pobrań (dotknięcie otwiera przeglądarkę), animowane logo programu (wieża nadawcza z falami i obracający się Boing Ball) oraz informacja o narzędziu, którym program został stworzony: Claude (Anthropic).

## 10. Import i eksport playlist

**Import** obsługuje trzy formaty:

1. **yoRadio** – plik playlist.csv; każda linia: nazwa, TAB, adres, TAB, głośność.
2. **M3U / EXTM3U** – standardowa playlista z liniami #EXTINF.
3. **AMIGAnRADIO** – jak yoRadio, z nagłówkiem #AMIGAnRADIO-PLAYLIST, linią #LOGODIR (katalog piconów), czwartą kolumną z nazwą pliku piconu i sekcją #FAVORITES z adresami ulubionych w ich kolejności.

Przy imporcie dodawane są tylko nowe stacje – stacje o adresie, który już jest na liście, są pomijane. Ulubione z pliku są dopasowywane po adresie i dopisywane na koniec ulubionych. Jeśli plik wskazuje katalog piconów, a program ma już do niego dostęp i nie wybrano innego katalogu, zostanie on użyty od razu. W przeciwnym razie program pokaże komunikat z nazwą katalogu do wskazania w Opcjach. Picony z katalogu wczytywane są w pierwszej kolejności, przed pobieraniem z internetu.

**Eksport** zapisuje wskazany przez Ciebie plik. Przed odinstalowaniem aplikacji zawsze wykonaj eksport – tylko on zachowa listę, ulubione i kolejność.

## 11. Android Auto

**Pierwsza konfiguracja.** Ponieważ program jest instalowany spoza Sklepu Play, w aplikacji Android Auto na telefonie włącz tryb dewelopera (dotknij 10 razy w pozycję „Wersja”), a następnie w Ustawieniach dewelopera zaznacz „Nieznane źródła”. Po podłączeniu do samochodu AMIGAnRADIO pojawi się wśród aplikacji multimedialnych.

**Co zobaczysz:**

- Na górze listy folder **★ Ulubione** (jeśli masz ulubione) i kafelek **Ostatnio grane** z ostatnią stacją.
- Dla list do 100 stacji – zwykła lista. Dla dłuższych – foldery alfabetyczne (A–Z oraz #) z liczbą stacji w nazwie.
- Na ekranie odtwarzania: **tytuł utworu** jako tytuł, **nazwa stacji** jako wykonawca, **picon** jako okładka. Gdy stacja nie nadaje tytułów, widać samą nazwę stacji.
- Przyciski poprzednia i następna przechodzą po liście, z której uruchomiono stację (ulubione albo wszystkie), uwzględniając SHUFFLE.
- Przewijanie długich tytułów zależy od samochodu – program nie ma na nie wpływu.

**Wznawianie.** Po podłączeniu do samochodu, po pauzie, po rozmowie telefonicznej i po zerwaniu połączenia program łączy się z ostatnio uruchomioną stacją od nowa i gra na żywo, a nie wznawia stary bufor. Aby muzyka ruszała sama po podłączeniu, włącz w ustawieniach Android Auto opcję automatycznego odtwarzania (nazwa zależy od wersji).

## 12. Rozmowy telefoniczne, słuchawki i powiadomienie

- Podczas dzwonka i rozmowy (także w komunikatorach) radio jest wstrzymywane, a po jej zakończeniu wraca na żywo. Na Androidzie starszym niż 12 działa standardowa obsługa fokusu audio systemu.
- Odłączenie słuchawek wstrzymuje odtwarzanie.
- Odtwarzanie trwa w tle. Powiadomienie i ekran blokady mają przyciski sterowania, nazwę stacji, tytuł utworu i picon.

## 13. Tytuły utworów

Tytuły (tzw. RDS) pochodzą z metadanych strumienia ICY (Icecast, Shoutcast), jeśli stacja je nadaje. Program czyta je z odtwarzanego strumienia, a dodatkowo, gdy stacja ich tam nie wysyła, co kilkanaście sekund próbuje odczytać je osobnym krótkim połączeniem. Część stacji, w tym duże sieci komercyjne, nie nadaje tytułów lub wysyła puste pole – wtedy w drugiej linii prawego wyświetlacza pojawia się podpowiedź:

- „czekam na tytuł utworu…” – serwer nadaje metadane, ale tytuł jeszcze nie dotarł,
- „stacja nie nadaje tytułów” – serwer w ogóle nie wysyła metadanych,
- „brak danych o utworze” – stan nie jest jeszcze znany.

## 14. Wskazówki

- Przytrzymaj stację, zaznacz kilka i usuń je jednym ruchem.
- Wpisz fragment nazwy w wyszukiwarce, wybierz SEL → Zaznacz wszystko i dodaj wyniki do ulubionych gwiazdką ★.
- Ustaw własną kolejność ulubionych w zakładce ★ ULUBIONE – będzie tak samo w Android Auto.
- Ustaw katalog piconów, aby picony przetrwały przeinstalowanie aplikacji.

## 15. Rozwiązywanie problemów

- **Stacja nie gra.** Adres mógł się zmienić albo wygasnąć (część linków zawiera tymczasowe znaczniki). Otwórz EDIT i sprawdź adres, wypróbuj go w przeglądarce. Dotknięcie ▶ ponownie łączy się ze stacją.
- **Przerwy w dźwięku.** Zwiększ bufor w Opcjach do 3–5 s.
- **Długi start stacji.** Zmniejsz bufor.
- **Brak piconów.** Sprawdź, czy automatyczne pobieranie jest włączone i czy jest internet, użyj SZUKAJ BRAKUJĄCYCH PICONÓW lub ustaw własny picon. Jeśli używasz katalogu piconów, upewnij się, że program ma do niego dostęp (WYBIERZ ponownie).
- **Brak tytułów utworów.** Patrz rozdział 13 – to cecha stacji.
- **Program nie widać w Android Auto.** Włącz „Nieznane źródła” w ustawieniach dewelopera Android Auto i uruchom ponownie połączenie.
- **Nie można zainstalować aktualizacji.** Wersje są podpisane różnymi kluczami – patrz punkt 4 rozdziału 3.
- **Radio samo się zatrzymuje w tle.** W ustawieniach Androida wyłącz dla programu oszczędzanie baterii.

* **Po aktualizacji nadal widzę starą listę stacji.** Lista startowa wczytuje się tylko raz. Użyj Opcje → PRZYWRÓĆ LISTĘ STARTOWĄ. Numer kompilacji sprawdzisz w Opcjach, w sekcji O programie.

## 16. Dane i prywatność

Program nie ma kont, reklam ani analityki i nie zbiera danych osobowych. Lista stacji, ulubione, picony i ustawienia są zapisane tylko w telefonie. Kopia zapasowa Androida obejmuje listę i ulubione, ale nie picony. Program łączy się z serwerami wybranych stacji (ich operatorzy widzą adres IP odbiorcy) oraz, przy włączonym automatycznym pobieraniu, z serwisem radio-browser.info (przekazywana jest nazwa lub adres strumienia stacji).

## 17. O programie

Autor: Tomasz „AMIGAnTOMEK” Ciesielski. Pobieranie i informacje: https://github.com/AMIGAnTOMEK/AMIGAnRADIO-downloads. Program stworzony przy pomocy narzędzia Claude (Anthropic). Program jest nieoficjalny i nie jest powiązany z właścicielami znaków „Amiga” i „Boing Ball”.

## 18. Licencja

**Licencja AMIGAnRADIO do użytku niekomercyjnego, wersja 1.0.** Copyright © 2026 Tomasz „AMIGAnTOMEK” Ciesielski. Wszelkie prawa zastrzeżone, z wyjątkiem praw wyraźnie przyznanych poniżej. Wersja angielska znajduje się w pliku LICENSE.md.

**1. Definicje.** „Program” – aplikacja AMIGAnRADIO wraz z kodem źródłowym, plikami graficznymi, listą startową stacji i dokumentacją, dostarczone przez Autora. „Autor” – Tomasz „AMIGAnTOMEK” Ciesielski. „Użytek niekomercyjny” – użytek osobisty, rodzinny, hobbystyczny, edukacyjny lub naukowy, a także użytek w organizacjach niedochodowych, o ile nie służy bezpośrednio ani pośrednio uzyskaniu korzyści majątkowej. „Użytkownik” – każda osoba korzystająca z Programu.

**2. Przyznane prawa.** Autor udziela Użytkownikowi bezpłatnej, niewyłącznej i nieprzenoszalnej licencji na wykorzystanie Programu wyłącznie w ramach Użytku niekomercyjnego, w tym na: (a) instalowanie i uruchamianie Programu na dowolnej liczbie własnych urządzeń; (b) wykonywanie kopii na własne potrzeby; (c) analizowanie i modyfikowanie kodu źródłowego na własny użytek; (d) nieodpłatne udostępnianie niezmodyfikowanych lub zmodyfikowanych kopii innym osobom do Użytku niekomercyjnego, pod warunkiem dołączenia niniejszej licencji, zachowania informacji o autorze i wyraźnego oznaczenia wprowadzonych zmian.

**3. Zakazy.** Bez odrębnej pisemnej zgody Autora zabrania się: (a) sprzedaży, wynajmu, dzierżawy lub licencjonowania Programu albo jego kopii za opłatą; (b) udostępniania Programu w sklepach z aplikacjami lub innych kanałach dystrybucji odpłatnie albo z pobieraniem jakichkolwiek opłat za dostęp; (c) włączania Programu lub jego części do produktów lub usług płatnych albo oferowanych w celach zarobkowych; (d) czerpania z Programu lub jego zmodyfikowanych wersji korzyści majątkowych, w szczególności przez reklamy, subskrypcje, zakupy w aplikacji, sponsoring lub darowizny uzależnione od dostępu; (e) używania Programu w działalności gospodarczej, w tym do odtwarzania muzyki klientom lub pracownikom w lokalach i pojazdach firmowych; (f) usuwania lub zmieniania informacji o autorstwie, nazwy Autora i tej licencji; (g) przedstawiania Programu jako własnego dzieła.

**4. Użytek komercyjny.** Wykorzystanie komercyjne wymaga odrębnej, pisemnej licencji udzielonej przez Autora. Kontakt: przez repozytorium https://github.com/AMIGAnTOMEK/AMIGAnRADIO-downloads.

**5. Elementy stron trzecich.** Licencja obejmuje wyłącznie utwory Autora. Nie obejmuje: (a) nazw, logotypów i piconów stacji radiowych – należą do ich właścicieli i znajdują się w Programie wyłącznie w celu identyfikacji stacji; (b) nazw i oznaczeń „Amiga”, „Boing Ball” i innych znaków towarowych należących do ich właścicieli – Program jest nieoficjalny i nie jest powiązany z tymi właścicielami; (c) czcionki Topaz, która podlega własnej licencji; (d) bibliotek zewnętrznych (m.in. AndroidX, Jetpack Compose, Kotlin, AndroidX Media3), które podlegają swoim licencjom (Apache License 2.0); (e) strumieni audio i treści nadawanych przez stacje – Autor nie jest ich właścicielem ani dostawcą; odnośniki do strumieni są publicznie dostępne, a korzystanie z nich podlega regulaminom nadawców.

**6. Brak gwarancji.** PROGRAM JEST DOSTARCZANY „TAK JAK JEST” (AS IS), BEZ JAKICHKOLWIEK GWARANCJI, WYRAŹNYCH LUB DOROZUMIANYCH, w szczególności co do przydatności do określonego celu, nieprzerwanego działania, dostępności stacji lub braku błędów.

**7. Ograniczenie odpowiedzialności.** W granicach dozwolonych prawem Autor nie ponosi odpowiedzialności za szkody wynikające z używania lub niemożności używania Programu, w tym za utratę danych, koszty transmisji danych, szkody w pojeździe lub wypadki. Użytkownik, w tym kierowca korzystający z Android Auto, używa Programu na własną odpowiedzialność i zgodnie z przepisami ruchu drogowego.

**8. Wygaśnięcie.** Naruszenie licencji powoduje automatyczne wygaśnięcie przyznanych praw. Po wygaśnięciu Użytkownik powinien zaprzestać używania i rozpowszechniania Programu.

**9. Prawo właściwe.** Licencja podlega prawu polskiemu.

**10. Postanowienia końcowe.** Nieważność któregokolwiek postanowienia nie wpływa na ważność pozostałych. Autor może wydawać nowe wersje licencji; prawa udzielone do posiadanych już wersji Programu pozostają w mocy. Program powstał przy pomocy narzędzia Claude (Anthropic).
