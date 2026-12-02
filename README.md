# Kalkulator opłacalności fotowoltaiki i magazynu energii

Odpowiada na pytanie „czy fotowoltaika i magazyn energii mi się opłacą" nie przez mnożenie
rocznych sum przez zgadnięte współczynniki, tylko przez **symulację godzina po godzinie
na zmierzonym roku pracy realnego domu**.

Profil odniesienia pochodzi z domu w Musułach pod Warszawą: drewniany szkieletowy, 125 m²,
w pełni elektryczny, pompy ciepła, PV 9 kWp i magazyn 15 kWh. Rok pomiarów VIII 2025 -
VII 2026 z loggera falownika co 5 minut, zweryfikowany fakturami. Kalkulator powstał dla
sąsiadów z tego osiedla i stąd bierze się jego podstawa - ale liczy dziś dla całej Polski:

- **pięciu operatorów sieci** ze stawkami i godzinami stref z ich taryf,
- **dziesięć lokalizacji** nasłonecznienia z PVGIS plus nachylenie i orientacja dachu,
- **cztery sposoby ogrzewania**, zrekonstruowane z tego samego zmierzonego roku,
- **własny plik godzinowy z licznika**, jeśli go masz - wtedy liczy na Twoich danych.

## Dlaczego nie kolejny kalkulator z internetu

Typowy kalkulator net-billingu pyta użytkownika o **autokonsumpcję** - czyli o liczbę,
której użytkownik nie zna, a która najmocniej decyduje o wyniku. Ten ją **liczy**,
bo ma zmierzony profil produkcji i zużycia co godzinę. Dzięki temu potrafi odpowiedzieć
na pytanie, które generyczne kalkulatory obchodzą bokiem: **czy magazyn się zwraca**.

## Co wychodzi w sprawie magazynu

Na profilu domu odniesienia (9 kWp, zużycie 11 MWh, taryfa G12w) odpowiedź jest
niewygodna i dlatego warto ją mieć wprost:

| Pojemność | Autokonsumpcja | Oddane do sieci | Zwrot całości | Zwrot samego magazynu |
|---|---|---|---|---|
| brak | 40% | 5 257 kWh | 3,1 roku | - |
| 5,12 kWh | 52% | 4 231 kWh | 3,8 roku | 10,2 roku |
| 10,24 kWh | 60% | 3 482 kWh | 4,3 roku | 10 lat |
| 15,36 kWh | 67% | 2 946 kWh | 4,8 roku | 10,8 roku |
| 20,48 kWh | 70% | 2 625 kWh | 5,3 roku | 11,8 roku |

(9 kWp, zużycie 11 MWh, taryfa G12w, profil zmierzony bez dodatkowej korekty orientacji,
ceny sprzętu ze sklepu producenta z sierpnia 2026 plus montaż, zaokrąglone do 100 zł,
magazyn z modułów 5,12 kWh, ulga 12%, wzrost cen energii 4% rocznie, bez zasilania awaryjnego)

Magazyn robi dokładnie to, czego się po nim spodziewamy: podnosi autokonsumpcję z 40%
do 67% i zatrzymuje w domu ponad 2 300 kWh rocznie, które inaczej poszłyby do
sieci za ułamek ceny. Ale **wydłuża czas zwrotu całej inwestycji**, bo kosztuje więcej,
niż oszczędza. Kupuje się nim niezależność od sieci i zasilanie awaryjne, a nie szybszy
zwrot. Kalkulator mówi to wprost, zamiast chować za jedną sumaryczną liczbą.

Widać też, że sam magazyn wypada najlepiej w okolicach **10 kWh** - mniejszy nie zdąży
się nasycić przez dobę, większy stoi pusty przez większość roku. A powyżej ok. 25 kWh
każde kolejne 2,5 kWh pojemności podnosi autokonsumpcję o mniej niż punkt procentowy.

## Jak sprawdzono, że nie zmyśla

`test/validate.test.mjs` uruchamia silnik na zmierzonym profilu i porównuje wynik
z tym, co naprawdę pokazały liczniki:

| Wielkość | Symulacja | Pomiar | Odchyłka |
|---|---|---|---|
| Pobór z sieci | 5 603 kWh | 5 642 kWh | -0,7% |
| Oddanie do sieci | 2 354 kWh | 2 236 kWh | +5,3% |
| Udział taniej strefy G12w | 75,9% | 78,1% | -2,2 pkt proc. |
| Największy błąd miesięczny | - | - | 74 kWh |

Uwaga do wiersza o strefach: pomiar i model liczą dziś strefy tą samą definicją, czyli
według sezonu z taryfy (lato 1.04 - 30.09), a nie według zmiany czasu. Generator
w prywatnym repozytorium robił to wcześniej inaczej i podawał 77,5%; po poprawce
(8.09.2026) jego maski stref zgadzają się z kalkulatorem co do godziny przez cały rok.
Różnica 2,2 punktu procentowego jest więc w całości błędem modelu, a nie różnicą definicji.

Dwa parametry modelu (pobór własny układu i poziom dobierania magazynu z sieci)
są skalibrowane na tym samym roku, więc roczna zgodność jest częściowo z definicji.
Niezależnym sprawdzianem jest **rozkład miesięczny**: dwiema rocznymi stałymi nie da
się dopasować kształtu dwunastu miesięcy naraz.

Testy są bramką w CI - strona nie trafi na produkcję, jeśli przestaną przechodzić.

## Prywatność

Strona jest statyczna i liczy wyłącznie w przeglądarce. Nie ma serwera, backendu,
bazy ani analityki. Dane (profile godzinowe i ceny giełdowe) są **wbudowane w pliki
źródłowe**, więc po załadowaniu strony nie leci już żadne zapytanie - i dlatego
działa też otwarta z dysku. Parametry zapisujemy we fragmencie adresu po `#`,
który nigdy nie trafia do serwera.

## Struktura

```
index.html            strona
src/engine.js         symulacja 8760 h: PV, dom, magazyn, siec (bez DOM, testowalny z Node)
src/domy.js           archetypy ogrzewania z dekompozycji zmierzonego roku
src/import.js         wczytywanie wlasnego profilu godzinowego z pliku CSV
src/pv.js             wybor profilu naslonecznienia i mnoznik nachylenia dachu
src/zones.js          strefy taryfowe z kalendarza: swieta, dni wolne, sezon taryfowy
src/pricing.js        taryfy pieciu operatorow, oplaty, net-billing, taryfa dynamiczna
src/economics.js      pozycje kosztowe, dotacje, ulga, kaskada nakladu, czas zwrotu
src/charts.js         wykresy, znacznik punktu zwrotu, diagram przeplywu energii
src/format.js         formatowanie liczb po polsku (kwoty, procenty, odmiana lat)
src/ui.js             warstwa interfejsu - nie liczy niczego sama
data/profiles.js      profile godzinowe (anonimowe: same znormalizowane ksztalty)
data/rce.js           godzinowe ceny RCE z API PSE
test/                 testy jednostkowe i bramka walidacyjna
```

Profile generuje skrypt `analyze/kalkulator/build_profiles.py` w prywatnym repozytorium
z danymi źródłowymi. Do tego repozytorium trafia wyłącznie gotowy, anonimowy artefakt -
bez adresu, numerów PPE, kwot faktur i numerów seryjnych.

## Stan przepisów i programów (zweryfikowany 11.08.2026, PME 2 - 6.10.2026)

- **Mój Prąd 6.0** - zamknięty 12.09.2025, wyczerpana pula. Dawał do 7 000 zł na
  fotowoltaikę z magazynem, do 16 000 zł na magazyn energii i do 5 000 zł na magazyn
  ciepła, przy czym dofinansowanie nie mogło przekroczyć **połowy kosztów
  kwalifikowanych**. Warto o tym pamiętać, czytając stare kosztorysy: limit na magazyn
  był ponad dwa razy wyższy niż na fotowoltaikę, a po pełne 16 000 zł dało się sięgnąć
  dopiero przy magazynie wycenionym na jakieś 32 000 zł. Rozbicie z tamtych dokumentów
  mówi więc więcej o konstrukcji programu niż o wartości sprzętu.
- **Przydomowe Magazyny Energii cz. 1 (KPO)** - nabór 30.03 - 19.06.2026, zamknięty.
  Był zwrotem kosztów instalacji **już wykonanych** (wydatki 1.08.2024 - 31.10.2025),
  do 28 000 zł i do 50% kosztów. Dla decyzji podejmowanej dziś bez znaczenia.
- **Przydomowe Magazyny Energii cz. 2 (Fundusz Modernizacyjny)** - nabór ciągły od
  20.10.2026 do 1.10.2027 albo do wyczerpania budżetu 1 mld zł, warunki sprawdzone
  z regulaminem naboru. Dotacja na magazyn to **30% kosztów, nie więcej niż 800 zł/kWh
  i nie więcej niż 16 000 zł** przy net-billingu (8 000 zł przy starych opustach).
  Minimum **10 kWh**, koszt zakupu z montażem do 3 000 zł/kWh, rozpoczęcie przedsięwzięcia
  nie wcześniej niż 1.11.2025. Osobno do 2 000 zł na falownik hybrydowy wyprodukowany
  w Unii i do 1 000 zł na magazyn ciepła, razem nie więcej niż 19 000 zł na punkt poboru.
  Kalkulator **pokazuje szacunek, ale domyślnie nie wlicza go w wynik** - pieniądze
  przychodzą dopiero po rozpatrzeniu wniosku.

  Warto wiedzieć, co z tych limitów wynika: przy realnych cenach magazynu (ok. 1 100 zł/kWh)
  **zawsze wiąże 30% kosztu**, nigdy 800 zł/kWh ani 16 000 zł. Żeby wyjąć pełne 16 000 zł,
  faktura musiałaby pokazać magazyn za ponad 53 000 zł, czyli **około dwuipółkrotność ceny
  sprzętu** - i mieściłoby się to w limicie 3 000 zł/kWh.

  Kluczowe jest jednak co innego: **dotacja liczy się od pozycji „magazyn", a nie od kwoty
  łącznej**. Wykonawca może wycenić niżej fotowoltaikę z falownikiem, a wyżej magazyn,
  i przy tej samej sumie dotacja wyjdzie większa. Dokładnie ten mechanizm było widać na
  fakturze za instalację odniesienia, gdzie przy jednej cenie łącznej w ofercie pozycja
  magazynu była na fakturze mniej więcej dwukrotnością ceny sklepowej sprzętu, a część PV
  odpowiednio niższa. Dlatego kalkulator radzi **porównywać oferty
  po kwocie łącznej**, a cenę magazynu za kWh podaje obok jako punkt odniesienia, nie
  jako kryterium wyboru. Mówi też wprost o efekcie cenowym dopłat: tam, gdzie jest
  dofinansowanie, stawki rosną i część dotacji zostaje u wykonawcy.
- **Ulga termomodernizacyjna** (art. 26h ustawy o PIT) - limit 53 000 zł na podatnika,
  małżonkowie współwłaściciele łącznie 106 000 zł. Budynek musi być oddany do użytku
  (progu wieku nie ma, dom w budowie się nie kwalifikuje). Od 2025 katalog obejmuje
  także **magazyny energii i magazyny ciepła**, nie tylko panele. Odliczyć można
  wyłącznie część pokrytą z własnych środków.
- **Net-billing** - instalacje przyłączone od 1.07.2024 rozliczane godzinowym RCE,
  bez powrotu do miesięcznego RCEm. Przy ujemnej cenie depozyt się nie zmniejsza.
  Wartość depozytu za dany miesiąc jest **powiększana o współczynnik 1,23** i przypisywana
  do konta w miesiącu następnym (przepis od 1.02.2025). Środki można rozliczać przez
  12 miesięcy, niewykorzystana nadwyżka wraca do 20% wartości depozytu miesięcznego.

## Taryfa dynamiczna: co kalkulator zakłada i czego jeszcze nie ma na rynku

Wariant dynamiczny liczymy **na harmonogramie stref G12w**: magazyn pracuje według
z góry ustawionych okien, a rozliczenie idzie po cenach giełdowych. To celowo ostrożne
założenie, odpowiadające zwykłemu falownikowi z trybem Time of Use, a nie takiemu, który
sam śledzi ceny godzinowe. Drogie godziny na giełdzie i tak wypadają w powtarzalnych
oknach, zbliżonych do stref taryfowych, więc dla domu bez samochodu elektrycznego to
przybliżenie jest uczciwe.

Zimą ta taryfa niewiele różni się od strefowej, bo w drogich godzinach ceny bywają
wtedy bardzo wysokie. Więcej daje latem, gdy tanich godzin jest wyraźnie więcej niż
w taryfie dwustrefowej.

**Czego brakuje, żeby wycisnąć z niej resztę.** Największa wartość dodana to nie tańszy
zakup, tylko **sprzedawanie nadwyżek wtedy, gdy są drogie**, zamiast w południe, gdy
świeci pełne słońce i energia w sieci jest warta najmniej albo nic. Wymaga to falownika,
który sam handluje: trzyma energię w magazynie i oddaje ją w drogich godzinach.

Taka usługa już istnieje - Pstryk sprzedaje ją jako **Pstryk Connect** za 30 zł
miesięcznie od domu (pierwsze trzy miesiące bez opłaty). Opisuje ją tak: „Pstryk zarządza
magazynem analizując ceny i Twój profil zużycia, by automatycznie kupować tani prąd
i sprzedawać nadwyżki z zyskiem jeśli masz PV". Problem jest gdzie indziej: **lista
obsługiwanych magazynów jest krótka**.

Widać to po proporcjach (stan na 17.08.2026, źródło: aplikacja Pstryka). Ładowarek
samochodowych obsługuje osiemnaście marek, między innymi Easee, Wallbox, Teslę, Kebę,
Zaptec i Myenergi. **Magazynów energii - dwie: Sigenergy i Solax** (ten drugi przez
dedykowany klucz API). Pomp ciepła - jedną. Sterowanie samym samochodem jest zapowiadane
jako „już wkrótce". Innymi słowy: przy ładowarkach ta usługa jest dojrzała, przy
magazynach dopiero raczkuje, choć lista sukcesywnie rośnie.

Dlatego właściciel domu odniesienia **zrezygnował z taryfy dynamicznej i został przy
G12w**. Nie dlatego, że automatyczny handel energią nie działa, tylko dlatego, że
**jego falownik Sofar nie jest obsługiwany**. To decyzja do rewizji, gdy lista
integracji się poszerzy.

Da się to obejść własnymi rękami: falownik Sofar ma tryb, w którym można ustawić
harmonogram pracy, a resztę dołożyć automatyką w Home Assistant. Tylko że to nie jest
rozwiązanie dla każdego - dużo konfigurowania, a potem utrzymywanie tego, sprawdzanie,
czy naprawdę robi to, co miało robić, i poprawianie, gdy coś się zmieni. Właściciel domu
odniesienia napisał sobie taką automatykę **tylko do ładowarki samochodu**, żeby ładować
nadwyżkami ze słońca: tam zysk był na tyle duży i klarowny, że praca się zwróciła.
Przy samym magazynie uznał, że woli rozwiązanie działające bez dłubania - i to jest
uczciwe założenie także dla kogoś, kto czyta ten kalkulator.

Wniosek praktyczny dla kogoś, kto dopiero wybiera: **jeśli myślisz o taryfie dynamicznej,
sprawdź listę obsługiwanych urządzeń, zanim wybierzesz falownik** - a nie odwrotnie.

## Dla kogo ten wynik jest wiarygodny

Kalkulator liczy autokonsumpcję godzina po godzinie, więc jakość wyniku zależy od tego,
skąd biorą się dwa profile: produkcji i zużycia.

**Profil zużycia:**

- **Twój własny plik z licznika** - wariant najmocniejszy i jedyny, który opisuje
  naprawdę Twój dom. Wgrywasz CSV (Moje IRE, eLicznik, aplikacja sprzedawcy), a kalkulator
  pokazuje wczytany profil na wykresie, zanim cokolwiek policzy. Plik zostaje
  w przeglądarce - nie jest nigdzie wysyłany ani zapisywany, nie ma go też w linku
  z parametrami.
- **Profil domu odniesienia** - kształt zużycia domu w pełni elektrycznego z pompami
  ciepła, przeskalowany do Twojego rocznego zużycia. Im bardziej Twój dom przypomina ten
  wzorzec, tym lepiej.

- **Archetyp ogrzewania** - rekonstrukcja. Ten sam zmierzony rok rozłożony na składnik
  bytowy i grzewczy, a potem złożony z powrotem dla innego sposobu ogrzewania. Kształty
  są zmierzone, zmienia się proporcja między nimi.

**Profil produkcji:**

- **Profil zmierzony (dom odniesienia, Musuły)** - domyślny. Realny rok pracy instalacji
  9 kWp: 1 008 kWh z każdego kWp, razem z kształtem dachu, zacienieniem i przerwami
  falownika. Najmocniejszy wariant, ale opisuje jeden konkretny dom.
- **Miasto z PVGIS** - model. Dobrze oddaje nasłonecznienie regionu, ale zakłada czysty
  dach 35° na południe, bez zacienienia.

Porównanie obu (kalibracja uczciwości): zmierzony rok dał 1 008 kWh/kWp, PVGIS dla
Warszawy 1 049 - różnica 4% w skali roku. **Rozkład miesięczny rozjeżdża się mocniej**:
zmierzony sierpień i wrzesień 2025 wypadły o 30-35% poniżej typowych, a marzec-lipiec 2026
o kilkanaście procent powyżej. To pogoda tamtego konkretnego roku plus przerwy falownika,
nie błąd modelu - ale trzeba o tym wiedzieć, czytając wykres miesięczny.

Mnożniki za ustawienie dachu też pochodzą teraz z PVGIS (siatka nachyleń i azymutów dla
środkowej Polski), a nie z oszacowania. Przy okazji wyszło, że dach wschód-zachód traci
21%, a nie 15%, jak zakładała poprzednia wersja.

## Jak liczymy dom ogrzewany inaczej

Zmierzony rok domu odniesienia rozkładamy na dwa składniki, regresją zużycia dobowego
względem temperatury (Open-Meteo ERA5 dla tego samego roku):

- **próg grzewczy wyszedł z danych na 15,5°C**, ale jest słabo określony - progi od 15,0
  do 16,5°C tłumaczą dane praktycznie tak samo dobrze, a R² całej regresji to 0,553.
  Podajemy to wprost, zamiast udawać precyzję;
- **składnik bytowy: 7 210 kWh rocznie** (w dni ciepłe cały zmierzony prąd zostaje
  składnikiem bytowym bez ucinania szczytów AGD), **składnik grzewczy: 4 242 kWh prądu**
  (wyłącznie w dni chłodniejsze niż próg grzewczy).

Z tego powstają cztery warianty do wyboru:

| Wariant | Ogrzewanie w rocznym zużyciu | Autokonsumpcja przy 9 kWp i 15,36 kWh | Zwrot |
|---|---|---|---|
| Pompa ciepła (profil zmierzony) | 37% | 67% | 4,8 roku |
| Ogrzewanie elektryczne bez pompy | 69% | 55% | 5,3 roku |
| Ogrzewanie elektryczne akumulacyjne (nocne) | 69% | **43%** | **6,6 roku** |
| Ogrzewanie nieelektryczne (gaz, pellet, węgiel) | 0% | 72% | 4,5 roku |

Najciekawszy jest wiersz trzeci: **ogrzewanie akumulacyjne obniża autokonsumpcję z 67%
na 43% i wydłuża zwrot o niemal dwa lata**, bo prąd idzie nocą, kiedy fotowoltaika nie pracuje.
Sam rachunek bez instalacji jest za to najniższy z całej czwórki (9 202 zł wobec 11 198),
bo całe grzanie wpada w tanią strefę.

**Czego ta rekonstrukcja nie wie:** przeliczenie prądu pompy na ciepło opiera się na
modelu COP (ułamek sprawności Carnota, zasilanie 35°C), z którego wychodzi sezonowy COP
3,7. To założenie, nie pomiar. W zmierzonym roku **nie widać przyspieszenia zużycia przy
mrozie** - nadwyżka na stopień jest podobna przy -10°C i przy +8°C - więc nie modelujemy
załamania COP, choć teoria by je przewidywała.

## Źródła stawek

Kalkulator liczy dla pięciu operatorów sieci. Wszystkie stawki pochodzą z wyciągów
z taryf OSD i z taryf sprzedawców zatwierdzonych przez Prezesa URE na 2026 r.:

| Operator | Sprzedawca | Dokument |
|---|---|---|
| PGE Dystrybucja | PGE Obrót | Taryfa na 2026, tekst jednolity od 1.02.2026, pkt 2.2.8 i 7.9 |
| TAURON Dystrybucja | TAURON Sprzedaż | Wyciąg z Taryfy na 2026 dla grup G, pkt 2.2 i 7.1 |
| ENEA Operator | ENEA S.A. | Wyciąg z Taryfy na 2026, pkt 2.2.5 i 7.2 |
| Energa-Operator | ENERGA-OBRÓT | Wyciąg z Taryfy na 2026, pkt 3.2 i 9.2 |
| Stoen Operator | E.ON Polska | Taryfa na 2026, pkt 2.2.5-2.2.6 i 7.5 |

Różnice między nimi są większe, niż się wydaje, i nie sprowadzają się do cen:

- **PGE jako jedyne przesuwa blok popołudniowy z sezonem** - 13-15 zimą, 15-17 latem.
  Sezon wyznaczają daty (lato 1.04 - 30.09), a nie zmiana czasu.
- **Stoen w G12w nie ma doliny popołudniowej** - strefa szczytowa to 6-22 w dni robocze.
- **ENEA w G12w zaczyna tanią strefę o 21:00**, też bez doliny.
- **ENEA nie podaje w taryfie godzin G12** (ustala je indywidualnie), więc kalkulator
  tej grupy przy niej nie pokazuje, zamiast liczyć na zgadniętych godzinach.
- **E.ON pobiera opłatę handlową** (13,23 zł netto miesięcznie), której sprzedawcy
  z urzędu na taryfie URE nie mają.
- Ceny RCE: API PSE (`api.raporty.pse.pl`)
- **Nasłonecznienie dla dziesięciu miast**: PVGIS 5.3, baza SARAH3, lata 2014-2023,
  pobrane skryptem `tools/pobierz-pvgis.mjs`. PVGIS © European Union. Dane są bezpłatne
  i bez ograniczeń użycia. Dla każdego miasta bierzemy **rok medianowy**, a nie średnią
  z dziesięciu lat: uśrednianie godzina po godzinie wygładziłoby zachmurzenie i zawyżyło
  autokonsumpcję. Czasy PVGIS są w UTC i zostały przeliczone na czas polski razem ze
  zmianą czasu - bez tego cała doba byłaby przesunięta o godzinę.
- **Ceny sprzętu**: sklep producenta (sofar-sklep.pl), stan na 14.08.2026. Falownik
  Sofar HYD8KTL 5 799 zł, jednostka sterująca magazynu 1 299 zł, moduł 5,12 kWh
  5 299 zł (czyli 1 035 zł/kWh), rozdzielnica AC HydBOX 32A 4 299 zł - wszystko brutto.
  Do tego narzut na montaż, konstrukcję, zabezpieczenia i zgłoszenie do operatora.
- **Widełki rynkowe 2026**: Akademia Fotowoltaiki - ceny instalacji z montażem (kwiecień
  2026: 10 kW za 24 000 - 33 100 zł) i ceny magazynów (wrzesień 2026: od 663 zł/kWh
  FelicityEss do 2 355 zł/kWh SolarEdge, średnia 1 514 zł/kWh, montaż osobno 2 500 - 6 000 zł).
  Pasek pod kwotą skaluje się z wybraną konfiguracją, więc pokazuje widełki dla **Twojej**
  instalacji, a nie sztywny zakres z jednej wielkości.
- **Widełki ofert**: sześć ofert zebranych na tym osiedlu w 2025 r. Służą już tylko jako
  odniesienie historyczne - dzisiejsza wycena wypada poniżej, bo sprzęt przez rok staniał.

## Uruchomienie lokalnie

```bash
python -m http.server 8899
```

Testy:

```bash
node --test "test/*.test.mjs"
```
