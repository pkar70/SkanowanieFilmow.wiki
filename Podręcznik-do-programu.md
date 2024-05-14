# Wstęp

Zadaniem programu jest wspomóc użytkownika w tworzeniu domowego archiwum zdjęć, zarówno robionych współczesnymi środkami (np. aparat cyfrowy, telefon) jak i skanowanych starych fotografii. Program przetwarza zdjęcia metodą potokową (ang. pipeline), tzn. zdjęcie przechodzi przez wiele etapów, począwszy od zabrania zdjęcia z urządzenia, opisania, sortowania, archiwizacji lokalnej (dbając by zdjęcie było na więcej niż jednym nośniku – jako zabezpieczenie przed uszkodzeniem nośnika) oraz udostępniania w sieci, czy też wyszukiwania zdjęć. Najważniejszym celem działania programu jest wspomaganie archiwizacji, pozostałe funkcjonalności są tylko pomocnicze bądź poboczne. Archiwizacji nie należy rozumieć jako „wrzuć na dysk i zapomnij”, tylko tak jak mówi o tym słownik języka polskiego: «zbieranie i porządkowanie dokumentów, materiałów archiwalnych».
Dzięki mechanizmom ułatwiającym opisywanie zdjęć (częściowo wręcz automatycznie zdjęcia opisującym) program pozwoli wyszukiwać zdjęcia według kryteriów, które moglibyśmy zapisać jako „pokaż zdjęcia, na których jestem ja i babcia Z, nie ma babci S; zdjęcie jest zrobione na zewnątrz, jest jakaś woda (typu jezioro, rzeka), widać samochód, ale nie ma roweru, i jest dużo żółtego (kwiaty); wykonane między 2010 a 2015 rokiem, latem, i w Suchej Beskidzkiej, gdy temperatura nie przekraczała 18 °C, między godziną 10:15 a 12:30, wiał dość silny wiatr północny, blisko pełni Księżyca”. Albo: „znajdź zdjęcia z parady samochodów zabytkowych, na których to paradach byłem z A, ale bez B”. Gdy pominiemy krok ręcznego znakowania występującymi na zdjęciu osobami, a skorzystamy w pełni z automatycznego znakowania, pierwsze pytanie musielibyśmy zamienić na „pokaż zdjęcia, na których są przynajmniej dwie osoby; zdjęcie jest zrobione na zewnątrz, jest jakaś woda (typu jezioro, rzeka), widać samochód, ale nie ma roweru, i jest dużo żółtego (kwiaty); wykonane między 2010 a 2015 rokiem, latem, i w Suchej Beskidzkiej”.

Pełne wykorzystanie funkcjonalności programu może być skomplikowane, gdyż jest to bardzo rozbudowany program posiadający bardzo wiele funkcjonalności. Aby ułatwić oswojenie programu, niniejszy Podręcznik najpierw opisuje program tylko jako prosty mechanizm pobierania zdjęć, umieszczania ich w podkatalogach oraz pokazywanie zdjęć z wybranego podkatalogu. Następnie opisany jest mechanizm pobierania zdjęć bezpośrednio ze źródeł takich jak telefony czy aparaty. W kolejnym kroku znajdziemy opis jak wysłać zdjęcia do archiwum w chmurze, jak je opublikować w mediach społecznościowych oraz jak skorzystać z aplikacji na telefon do przeglądania tych zdjęć. Dopiero na koniec opisane są mechanizmy kategoryzacji/opisywania zdjęć, oraz zaawansowanego wyszukiwania (którego przykłady były podane wyżej). Chociaż właśnie te funkcjonalności stanowią główny cel stworzenia programu, jednak mogą się na początku one wydać właściwie niepotrzebne, zwłaszcza jak nigdy nie zabierało się za porządkowanie zdjęć. Większość z funkcjonalności została wprowadzona do programu jako automatyzacja (bądź wspomaganie) tego co i tak robiłem porządkując domowe archiwum (ponad 20 tysięcy zdjęć cyfrowych i ponad 20 tysięcy zdjęć cyfrowych) – po stworzeniu programu mogę to robić znacznie szybciej, a także robić to co wymagało zbyt dużego nakładu sił/czasu bez programu PicSort.

Program podczas pracy pozwala otworzyć bardzo dużo okien. Aby wyłączyć program, można albo zamykać wszystkie okna po kolei, albo zamknąć główne okno programu – wtedy program zapyta czy chodzi nam o wyłączenie programu czy tylko o zamknięcie głównego okna:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/bc535068-8e3b-4ccc-a3a8-daddfdd7c84a)

Po potwierdzeniu że chodzi o zamknięcie programu, wszystkie otwarte okna zostaną zamknięte.

Program dedykowany jest do zarządzania zdjęciami (.jpg, .tif, .png, .gif), w ograniczonym (podstawowym) zakresie umie obsługiwać także filmy (.avi, .mp4, .mov), a także pliki .nar (tworzone przez telefon, zawierające kilka zdjęć). 

# 1.	Opis podstawowej funkcjonalności programu
W ramach podstawowej funkcjonalności, przetwarzanie zdjęć będzie polegało na:
•	Zaimportowaniu zdjęć;
•	przeglądnięciu zdjęć, z usuwaniem niepotrzebne / zepsute; 
•	wyznaczeniu katalogu docelowego (np. zdjęcia z każdego dnia do innego katalogu);
•	przesłaniu zdjęć do archiwów (lokalnych oraz podłączanych),
•	a także późniejszym przeglądaniu zdjęć korzystając z listy użytych katalogów.
 

Można to przedstawić w postaci diagramu:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/a68ced5d-b40e-4d9e-b92e-221388fb1daa)

Przygotujmy parę zdjęć na dysku, np. ściągając je z telefonu, i uruchommy program.

## 1.1.	Ustawienia początkowe
Po uruchomieniu programu pojawia się jego główne okno, wraz z komunikatem o konieczności wprowadzenia podstawowych ustawień:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/b14efd26-c988-4515-b0aa-3a373dd3f9ab)

Po naciśnięciu OK. pojawia się kolejne okno aplikacji – okno ustawień. Okno otwiera się na stronie ustawień ogólnych:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/646751bf-239b-4c8d-9de0-49feeb11f307)

Należy tu podać katalog, znajdujący się na dysku wewnętrznym (a więc nie na np. dysku sieciowym czy USB). Katalog ten będzie wykorzystywany jako bufor plików zabieranych z różnych urządzeń (domyślnie: dysk na którym jest  najwięcej wolnego miejsca). Z tego katalogu pliki będą kasowane po zakończeniu obróbki (czyli np. po wysłaniu ich do archiwum oraz do wskazanych serwisów WWW). Wskażmy teraz praktycznie dowolny katalog, jako że zaimportowane zdjęcia i tak niedługo skasujemy przechodząc do bardziej zaawansowanej funkcjonalności (opisanej w kolejnym rozdziale).


Jeżeli chcemy korzystać z aplikacji na telefonie (o czym będzie mowa w rozdziale ‎2), to powinniśmy tutaj, po uprzednim uruchomieniu aplikacji telefonicznej, zaznaczyć kopiowanie do OneDrive . Dzięki temu ustawienia archiwów chmurowych oraz listy katalogów ze zdjęciami będą widoczne dla tej aplikacji, a przez to będzie ona w stanie pokazywać zdjęcia. Kopia pliku jest zapisywana do OneDrive po [OK] w Settings.

Po kliknięciu na […] pojawia się tradycyjny browser

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/d33f4b3c-ec66-4bc6-b03b-f3e243d5764a)

strzałki [←] spowoduje powrót do poprzedniej strony i anulowanie wprowadzonych zmian. 

Informacja techniczna:
Te ustawienia będą zapisane w pliku AppSetting.json w katalogu %LOCALAPPDATA%\PicSorter (tym samym co domyślny katalog na dane).


Możemy wrócić do ustawień, czyli do okna

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/476cfc3c-8445-4c6e-af5e-8ba817f5112d)

Zauważmy tutaj, iż jest możliwe stworzenie archiwum ustawień (i indeksów) w postaci pliku ZIP. Po naciśnięciu [Backup as ZIP] program zapyta nas gdzie zapisać archiwum ZIP, proponując katalog danych oraz nazwę picsorter.DATA.zip (gdzie data jest w formacie yyyyMMdd). Do archiwum trafią wszystkie pliki *txt oraz *json (i tylko takie pliki).

## 1.2.	Importowanie zdjęć
W rozdziale 3 omówione zostaną dokładnie źródła zdjęć, na tym etapie jednak nie będzie to potrzebne – skorzystamy z automatycznie zdefiniowanego źródła typu AdHoc. Gdybyśmy zajrzeli teraz do Settings:Źródła zdjęć, zobaczylibyśmy właśnie taki wpis; jednak na razie po prostu przejdźmy do głównego okna i wybierzmy [Retrieve]. Otworzy się nam następujące okienko:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/1e39ec36-f1bc-4f7d-a235-9ffa47036996)

Mamy tu dwa guziki: [Get] pobiera dane ze źródła o nazwie AdHoc, a drugi, [Get all], pobiera dane ze wszystkich źródeł które mają zaznaczony checkbox. Naciśnijmy [Get] – zobaczymy standardowy browser katalogu, wskażmy katalog z którego chcemy pobrać przygotowane wcześniej zdjęcia.
Pojawi się kolejny ekran, który na tym etapie możemy pominąć – jego opis będzie w kolejnym rozdziale.
Następnie program spróbuje skopiować wszystkie pliki. Proces kopiowania rozpoczyna się od policzenia plików, następnie pojawi się pasek postępu, by widać było że program pracuje:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/583cc476-9d0e-458e-ab68-8dae8c70dedb)

Po wczytaniu zdjęć program pokaże nam informację o liczbie wczytanych plików.

Otwierając to okno program sprawdza czy na dysku jest przynajmniej 100 MB wolnego miejsca, i wyświetla odpowiedni komunikat gdy miejsca nie ma. Ponowne sprawdzenie dokonywane jest po naciśnięciu [Get] oraz [Get all] – i jeśli jest wolne mniej niż 100 MB, to program wyświetli komunikat a ściąganie zostanie anulowane.

Informacja techniczna:
Dane wszystkich plików znajdujących się w buforze zapisywane są do pliku buffer.json (najczęściej w katalogu C:\Users\*\AppData\Local\PicSort). Dla 800 zdjęć plik ten ma ~1 MiB. Im więcej zdjęć znajduje się w buforze, tym dłużej trwa wczytywanie pliku indeksowego i tym więcej pamięci program używa.
Plik indeksu zapisywany jest na dysk po zakończeniu wczytywania zdjęć z każdego kolejnego źródła.

Wybiegając nieco w przyszłość, do opisywania zdjęć - już na tym etapie każdy plik w buforze zostanie opisany kilkoma zestawami znaczników:
•	SOURCE_DEFAULT, czyli znaczniki ustawione dla źródła, czyli z okienka które pominęliśmy;
•	SOURCE_FILEATTR, czyli znaczniki ustawione na podstawie pliku (są to głównie daty stworzenia pliku i jego zapisu, ale także słowa kluczowe które były zdefiniowane w nazwie pliku (o ile występują na liście słów kluczowych programu)
•	SOURCE_DESCRIPT.ION, opis pliku z danych programu AcdSee (z pliku descript.ion znajdującego się w katalogu ze zdjęciem)

## 1.3.	Przeglądanie zdjęć 
Po wczytaniu zdjęć warto je pokrótce przeglądnąć. Wracamy więc do głównego okna, na którym widać ile zdjęć znajduje się w buforze:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/8a262699-569e-45cd-8d64-fe933c55a1b2)

Przechodzimy do okna przetwarzania:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/ff124724-a978-4eb6-8360-47558b37367f)

Oraz do przeglądarki zdjęć ([Buffer]). Tu będziemy musieli trochę poczekać – program wczytuje zdjęcia, zmniejszając je w locie.

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/a5bd375f-2ef4-495e-8ad6-3dd87d7769c8)

Informacja techniczna:
Jedno zdjęcie zajmie około pół megabajta pamięci RAM. Im mniej pamięci ma komputer, tym większy problem możemy mieć z tą funkcjonalnością. Program stara się „oszczędzać” pamięć, i domyślnie ogranicza liczbę miniaturek pokazywanych na ekranie do 1000. Można to zmienić w Settings:Misc.
Do pokazania 1000 miniaturek program potrzebuje około 2 GB RAM pamięci RAM.


Po wczytaniu pokażą się nam miniaturki zdjęć. Program będzie się starał pokazać je wszystkie razem na ekranie:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/7a9e9075-cfba-4cf4-8d85-0a06f0c2a987)

Możemy (i w takim wypadku nawet powinniśmy) zmienić rozdzielczość pokazywanych zdjęć wykorzystując menu dostępne na środku strony na górze:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/94fe5da9-c82c-413e-bc08-2f575f83b0f8)

Po wybraniu rozmiaru 100 pikseli będziemy mogli już coś zobaczyć:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/aa14749f-f9b0-495a-93d4-d0c2e2dbf7bc)

Prawy guzik myszy na zdjęciu przywołuje menu operacji na tym zdjęciu:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/74af3775-6846-41e0-8abd-5c56626d235e)

•	copy path, czyli skopiowanie do clipboard ścieżki do zdjęcia w buforze (możemy ją następnie wykorzystać np. do otwarcia pliku w dowolnym programie);
•	pokazanie opisów, metadanych oraz zawartości EXIF dla wybranego zdjęcia;
•	zdjęcie może zostać pokazane w pełnym rozmiarze (w oddzielnym oknie; takich okien możemy otworzyć dowolnie dużo) – tą samą akcję wywołuje double click na miniaturce zdjęcia;
•	poniekąd jako ciekawostka: można otworzyć przeglądarkę na stronie Wikipedii dla miesiąca na który zdjęcie jest datowane (Wikipedia ma takie strony tylko po angielsku). Trochę większą przydatność ma ta funkcjonalność przy starych (archiwalnych) zdjęciach.
•	shellExec, czyli otwarcie pliku w domyślnym (dla tego typu plików) programie;
•	usunięcie zdjęcia – na razie to tylko usunięcie zdjęcia z bufora; w kolejnym rozdziale wykorzystane będzie również przekazywanie informacji do źródła zdjęć, że można je usunąć (po upływie karencji) ze źródła (np. telefonu);

Tuż przy miniaturce może pojawić się symbol oznaczający typ pliku:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/c446f971-d9a6-4421-9742-eb4885e34d3b)

Gwiazdka oznacza plik typu NAR, zaś trójkącik – filmik. 

Przy bardziej skomplikowanych formatach (albo błędzie w pliku zdjęcia) program może nie być w stanie pokazać miniaturki – wtedy pojawi się „miniaturka zastępcza” z rozszerzeniem nazwy zdjęcia:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/705a068f-930d-4ffd-9873-954516c542ca)

Informacja techniczna:
Podczas usuwania najpierw podejmowana jest próba usunięcia pliku z katalogu bufora. Jeśli się to nie uda (np. plik jest otwarty w innym programie), dalsze kroki zostaną anulowane – np. nie zostanie plik zapisany jako do usunięcia ze źródła.
Program może używać dużo pamięci – można szacować mniej więcej megabajt dla jednego zdjęcia w Browser (czyli dla 1500 zdjęć będzie to około 1.5 GiB).
Podczas wczytywania miniaturek, z plików NAR („paczki” ujęć tego samego zdjęcia z różnymi parametrami) wyciągane jest jedno ujęcie i zapisywane jako zwykły plik JPG (i to ono będzie pokazywane jako miniaturka). Z plików filmowych (.mov, .avi, .mp4) wyciągana jest pierwsza klatka (do pliku .png).
Gdy w Settings:Misc włączymy zapisywanie cache miniaturek, zostaną utworzone pliki *.PicSortThumb.jpg, czyli zmniejszone wersje zdjęć – przyspiesza to operację wczytywania miniaturek, co jest szczególnie istotne gdy w buforze jest dużo zdjęć.
Gdyby program się „pogubił” (miniaturka przestałaby odpowiadać zdjęciu) można wykorzystać menu Action:usuń miniaturkę; zostanie ona wtedy odtworzona.

### 1.3.1.	Pokazanie metadanych
Na tym etapie przydatność tego okienka jest niewielka, gdyż na razie właściwie nie wykorzystujemy metadanych zdjęć.
Domyślnie program pokazuje listę zapisanych metadanych (jako dump danych w formacie JSON).

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/d83fe7c1-4555-4ba8-858f-7be64004696e)

Po przełączeniu w ustawieniach na pokazywanie pełnych danych (nie zapomnijmy o naciśnięciu [OK])…

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/56be2190-7676-4cc2-b7da-6c5dddf83ebb)

… w oknie z metadanymi program pokaże także wartości puste:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/3bb4f6da-eb44-4bf7-9b8f-08a167c2bcd9)

Można też filtrować informacje pokazywane w okienku, wpisując fragment który mamy zobaczyć:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/889d8ebd-39ca-443f-9dba-8cdc973e2e99)

Jest to szczególnie przydatne wtedy, gdy okienko metadanych wywołamy z Browser i zostawimy otwarte, a będziemy klikać na kolejnych zdjęciach. Wtedy informacje w okienku (pierwszym otwartym tego typu – może ich być otwartych więcej) będą aktualizowane za każdym kliknięciem, a my szybko będziemy w stanie sprawdzić konkretną informację.

### 1.3.2.	Pokazanie zawartości EXIF
Program potrafi też pokazać, dla plików JPG, kompletną informację zawartą w EXIF. Pokazuje ją dokładnie w tym samym oknie, więc posiada tą samą funkcjonalność. Różni się tylko zawartością:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/0d68c6ed-6984-443e-ae71-40997388ceaa)

Program tych informacji nie pamięta, za każdym razem są one pobierane z pliku zdjęcia; dlatego np. po usunięciu danych EXIF z pliku – informacje te znikną.

## 1.4.	Zdjęcie w pełnym rozmiarze

W oknie pełnego podglądu zdjęcia („show big”) podwójne kliknięcie zmienia rozmiar zdjęcia ze zmniejszonego tak by całe się zmieściło w oknie na pełny rozmiar (w którym można zdjęcie przewijać). W tytule okna widać nazwę pliku oraz jego rozmiar w pikselach. Mamy tu do dyspozycji także prawie takie samo menu jak w oknie z miniaturkami; z dodatkową listą znaczników które możemy dla zdjęcia utworzyć (o znacznikach będzie więcej napisane w kolejnym rozdziale). 

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/0141c7e6-3105-4f16-b433-87e2e2794462)

Okno z dużym zdjęciem możemy zamknąć naciskając [Esc]; można też zdjęcie skasować klawiszem [Del]. W zależności od ustawień, program poprosi o potwierdzenie (domyślnie) lub uzna że na pewno wiemy co robimy.

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/75df101d-86a7-49f3-b494-26f42ab2fb45)

Pozostałe operacje dostępne z klawiatury to przewinięcie do następnego ([Space],[PgDwn]) lub poprzedniego zdjęcia ([Pup]). Gdy naciśnięty jest klawisz Shift, to nowe zdjęcie pojawi się w nowym oknie, i będziemy mogli je wygodne porównać.
Jeśli w oknie Browse zaznaczone są jakieś zdjęcia, to wtedy PgUp/PgDwn będzie przechodziło tylko w ramach zaznaczonych zdjęć. Gdy zaznaczone jest tylko jedno, bądź żadne, to wtedy możemy tak przejść przez wszystkie zdjęcia. Co więcej, gdy dojdziemy do końca zestawu zdjęć, i będziemy próbowali przejść dalej, program „bipnie”; zaś przy przechodzeniu przez wszystkie zdjęcia – okienko ShowBig zostanie automatycznie zamknięte.
Program domyślnie zmniejszy okno ze zdjęciem, tak by zostało zajęte nie więcej niż 90 % szerokości oraz wysokości ekranu. W Ustawieniach programu (Ustawienia:Misc) można zmienić tą wartość, w zakresie od 50 do 90 %.

### 1.4.1.	Prezentacja filmików
Gdy mamy do czynienia z filmikiem, po prawej stronie na dole pokazany zostanie trójkącik. Klikając na nim uruchomimy filmik, wtedy trójkącik zamieni się na kwadracik (czyli zatrzymanie odtwarzania):

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/cd0f7f42-1ec4-4b0b-941f-ee68d2bde2a2)

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/4146d7b1-7392-4c9e-826e-8603dfb1fb5d)

### 1.4.2.	Pliki NAR
Telefony Lumia do zapisu zdjęć HDR używają formatu NAR – jest to tak naprawdę plik zip, w którym zapisane jest kilka zdjęć (np. bez lampy błyskowej, z lampą, oraz obraz wyliczony „pomiędzy” nimi). Jest on zwykle traktowany przez PicSort jako plik zdjęcia (pierwsze zdjęcie z wnętrza NAR); gdybyśmy jednak chcieli to PicSort umożliwia podstawowe operacje na pliku NAR.
Widoczną w rogu okna BigPic ikonkę „*” (oznaczenie pliku NAR) można kliknąć, spowoduje to zamknięcie aktualnego okna zdjęcia a zamiast niego pojawi się tyle okien, ile jest plików wewnątrz NAR. Każde z nich będzie oznaczone ikonką „✋”.  Pozwala to wybrać najbardziej nam pasujące zdjęcie – po kliknięciu ikony „✋” jako plik JPG zostanie zapisane wybrane zdjęcie, po czym program zapyta czy skasować plik NAR.

### 1.4.3.	Podstawowa edycja zdjęć
Z poziomu dużego zdjęcia możemy także dokonać podstawowych edycji zdjęcia. Są to: przycięcie zdjęcia, zmiana jego rozmiaru, oraz obrót. Zdjęcie nie jest podmieniane na nowe, ale aktualna wersja jest zapisywana do pliku z rozszerzeniem .bak, zaś w buforze pojawia się nowy plik, z przekopiowanymi metadanymi z pliku pierwotnego. Pliki .bak kasowane są po upływie czasu zdefiniowanego w Settings:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/c3646b55-7fd0-45e7-9533-523890a32dea)

Ściśle rzecz biorąc, gdy otwierane jest okno Browser, program sprawdza czy są jakieś pliki .bak kwalifikujące się do skasowania, i jeśli tak, to pyta czy je skasować.

Menu edycji zdjęć wygląda następująco (dostępne jedynie dla plików JPG):

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/a469fe60-8826-43d2-84cb-88d60a6e15f1)

[Revert] przywraca wersję sprzed edycji (pierwotną, sprzed jakiejkolwiek edycji – o ile nie została usunięta po upływie wyznaczonego czasu), zaś [Save] zapisuje zmienioną wersję, dodając do historii zmian pliku dane o dokonanej edycji zdjęcia. Podczas zapisywania pliku zdjęcia program przekopiuje wszystkie metadane z poprzedniej wersji zdjęcia, w tym np. informacje o użytej przesłonie, itp. dane których PicSorter nie używa i nie pokazuje.

Po włączeniu przycinania (crop) zdjęcia pojawią się dodatkowe paski lider, którymi można ustawiać jak bardzo zdjęcie ma być przycięte:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/75f5f486-155d-4302-a414-ef412d901be4)

Uwaga: zdjęcie zostanie podczas tej operacji obrócone zgodnie ze znacznikiem EXIF (czyli zgodnie z informacją z telefonu/aparatu cyfrowego): na dysku zostanie zapisane zdjęcie tak obrócone jak widać je w oknie „showbig”.


Zdjęcia możemy obracać na dwa sposoby. Można wybrać z menu obrót (strzałki wskazują górę zdjęcia), albo włączając tryb obracania (rotate UI),co spowoduje pokazanie czterech RadioButton, po czterech stronach zdjęcia. Należy zaznaczyć górę zdjęcia (zdjęcie zostanie automatycznie zapisane):

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/897e8c9a-0110-4096-bd44-99e54c5a3ab5)

Zdjęcia możemy też „lustrować”, co może być przydatne dla zdjęć z przednich aparatów telefonów, albo gdy źle włożymy film do skanera.

## 1.5.	Slideshow
Program umożliwia zrobienie pokazu zdjęć; wywołać ten pokaz możemy albo z menu kontekstowego okna dużego zdjęcia, albo z okna miniaturek – zarówno w menu kontekstowym miniaturek jak i [Action]. W ustawieniach możemy określić dwa podstawowe parametry:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/5b4d35ae-a79d-4171-9ffa-49d9ede04f8e)

Jest to przede wszystkim czas pokazywania jednego zdjęcia (domyślnie 5 sekund), a także zgoda na pokazywanie zdjęć oznakowanych jako ADULT (zob. opis Azure).


## 1.6.	Wyznaczanie katalogu docelowego
Po przygotowaniu zdjęć do archiwizacji (w późniejszych rozdziałach będzie to oznaczało także ich opisanie) należy przydzielić im katalogi do których mają trafić w archiwum.

### 1.6.1.	Przydzielanie zdjęciom katalogu
Wykorzystuje się do tego to samo menu operacji grupowych, czyli guzik [Action] – należy zaznaczyć zdjęcia którym chcemy przydzielić katalog, a następnie wywołać Set target dir:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/8f9177cc-3e82-4b62-9a53-f0b97a02dab6)

Pojawi się okienko:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/24fb43d9-7f2f-408f-bc15-de4709f75e4b)

Zdjęciom możemy przypisać już istniejący katalog, np. jeden ze zdefiniowanych dla słów kluczowych, albo gdy otrzymaliśmy zdjęcia od innego uczestnika wyprawy i dodajemy je do wcześniej zarchiwizowanych swoich zdjęć. W liście katalogów do wyboru program pokaże nam katalogi ze zdjęciami, od 5 dni przed pierwszym zaznaczonym zdjęciem do 5 dni po ostatnim zaznaczonym zdjęciu, a także (co będzie ważne w kolejnych rozdziałach) wszystkie katalogi przypisane słowom kluczowym oraz zdefiniowane w Settings:DirTree (zob. niżej). 
 
W zależności od tego czy zaznaczyliśmy jedno, czy więcej zdjęć, zachowanie programu będzie się delikatnie różnić. Dla jednego zdjęcia, katalog wpisany w powyższym oknie zastąpi ewentualnie wcześniej zdefiniowany katalog. Dla serii zdjęć, program przypisując katalogi pominie te zdjęcia, które już mają zdefiniowany katalog (np. wynikający z przypisanego słowa kluczowego).

Z nazw katalogów zostaną „ścięte ogonki” itp. znaki, tak więc np. z „Łódź” zrobi się „Lodz”, z „München” zaś – „Munchen”.

Jeśli wpiszemy nowy katalog, to zostanie on automatycznie dopisany do listy katalogów, a nowa lista zostanie zapisana na dysk. Jeśli potem zmienimy katalog docelowy, na liście mogą nam zostać katalogi puste, w których nie ma żadnego zdjęcia.

Jako pomoc przy podawaniu katalogu na najniższym poziomie, można wykorzystać dostępny kalendarz. Pokazuje on daty od tygodnia przed najstarszym zaznaczonym zdjęciem do tygodnia po najnowszym.

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/f76b67e3-1720-490c-84a9-2bf21f43462f)

### 1.6.2.	Definiowanie struktury katalogów
Być może na tym etapie możemy pominąć uprzednie tworzenie struktury katalogów, jednak gdy mamy zamiar porządkować większe ilości zdjęć, warto przemyśleć wcześniej strukturę katalogów gdzie zdjęcia mają trafiać.
Zarządzanie strukturą katalogów możliwe jest w Settings:DirTree. Pokaże się nam następujące okno:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/51485a84-fac5-482e-9793-8647620756b4)

Katalog określony jest przez trzy parametry:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/998d26e7-a6b1-4e8d-bf3c-e6ee828005f7)

Są to: nazwa katalogu (której nie możemy zmienić), notatka (dowolny tekst) oraz blokada publikacji zdjęć z danego podkatalogu. O samej publikacji będzie mowa później (‎3.1).
Program pozwala też wczytać już istniejącą strukturę katalogów, i wykorzystać ją jako podstawę tworzonego przez nas drzewa katalogów.

## 1.7.	Przesłanie zdjęć do archiwów

### 1.7.1.	Definiowanie archiwów
Nadszedł czas na przerzucanie zdjęć do archiwum, miejsca w którym nie powinny już one ulegać zmianie. Program pozwala zdefiniować wiele archiwów, nie tylko na dyskach wewnętrznych komputera, ale i na dyskach zewnętrznych a nawet sieciowych – wymogiem jest tylko to, by dysk był (bywał) podpięty z własną literą (która jednak może się zmieniać przy każdym podłączeniu) i własną Volume Label.
Aby dodać archiwum, należy przejść do ustawień i użyć guzika [local arch]. Etykieta guzika podkreśla fakt że chodzi o archiwum pamiętane na dysku (bądź czymś podobnym do niego), w odróżnieniu od Cloud storage (o którym w kolejnych rozdziałach).

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/641ef808-bd12-40a4-9b6c-9e0a460c28d0)

Aby dodać archiwum, należy nacisnąć [+]. Być może trzeba będzie chwilę poczekać, gdy mamy jakieś litery dysków wykorzystane na dyski sieciowe które aktualnie nie są widoczne. Pojawi się możliwość konfiguracji archiwum:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/24c677e1-1ef1-4597-b60d-c70e1affa244)

Dwa pola musimy wypełnić. Są to:
•	nazwa dysku gdzie ma być archiwum (może to być dysk podpinany po USB, dysk sieciowy, itd.), oraz
•	główny katalog archiwum.
Bez zmian możemy pozostawić pozostałe pola:
•	maska określająca jakie pliki mogą trafić do archiwum (np. zeskanowane oryginały TIFF możemy trzymać tylko w jednym archiwum, a przetworzone do formatu JPG w kilku archiwach);
•	maskę określającą jakie pliki chcemy pomijać (np. IMG_ nie, ale DSCF_ tak);

Gdy będziemy z tego okna wychodzić przez [OK], a będzie zdefiniowane mniej  niż 2 archiwa, program pokaże sugestię by zdefiniować ich więcej. Zignorujmy ją na razie.


### 1.7.2.	Archiwizowanie zdjęć
Aby uruchomić przesyłanie zdjęć do archiwów, należy przejść z okna głównego do [Process], a następnie [Local arch]. Liczba wyświetlona na tym guziku to liczba plików, znajdujących się w buforze, które już mają przydzielony katalog gdzie mają trafić (np. przydzielony z automatu), a które nie trafiły do wszystkich odblokowanych archiwów (nie wystarczy by trafiły do jednego archiwum).
Na górze okna mamy Progress-bar, pokazujący ile zdjęć ma już przydzielony katalog docelowy – tylko takie zdjęcia mogą trafić do archiwum (po / podana jest liczba zdjęć w buforze). Paski postępu przy kolejnych archiwach nie mogą być dłuższe niż górny Progress-bar. Warto tu zwrócić uwagę, że jeśli archiwum ma zdefiniowane maski plików, to pasek dla tego archiwum może nigdy nie osiągnąć 100 %.

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/49ae3ef4-249d-4f9a-b755-a515664c3647)

Podobnie jak przy importowaniu zdjęć ze źródeł, możemy uruchomić archiwizację niezależnie dla każdego archiwum, oraz dla wszystkich jednocześnie.
Podczas procesu archiwizacji program dokonuje następujących operacji: skopiowanie pliku do archiwum (z zachowaniem daty utworzenia pliku oraz jego modyfikacji); odnotowanie dokonania kopii w opisie pliku (będzie widoczna w polu Archived w okienku podglądu metadanych zdjęcia); oraz – o ile jest zaznaczona odpowiednia opcja w definicji archiwum – zaktualizowany zostanie plik picsort.arch.json znajdujący się w archiwum w katalogu ze zdjęciem. Będzie to odpowiednik pliku buffer.json, zawierający opis wszystkich zdjęć, jednak bez kończącego plik ‘]’.
Informacja o zarchiwizowaniu zdjęć zapisywana jest na dysk po zakończeniu archiwizacji do każdego archiwum (a nie np. po archiwizacji każdego zdjęcia). W tym samym momencie jest też zapisywana zaktualizowana lista katalogów docelowych (używanych później np. w oknie wybierania katalogu dla zdjęcia).
Po archiwizacji zdjęć, podczas otwierania okna Process:Browser program zapyta czy należy usunąć z buforu zdjęcia już w pełni zarchiwizowane (tzn. takie, które trafiły do wszystkich włączonych archiwów). Gdy jednak wszystkie zdjęcia z bufora zostały zarchiwizowane, program zapyta się już na wcześniejszym etapie (przy otwieraniu okna): „Wszystkie pliki są w pełni zarchiwizowane, wyczyścić bufor?”. Kasowanie takie będzie szybsze (no i nie trzeba będzie wczytywać miniaturek).
Zanim program zacznie proces archiwizacji, sprawdzi czy wszystkie zdjęcia mają przydzielony identyfikator. Jeśli nie, to program zapyta czy archiwizować pomimo braku tego identyfikatora.

## 1.8.	Przeglądanie zdjęć w archiwum
Po przesłaniu zdjęć do wszystkich archiwów zostaną one skasowane z bufora. Nie znaczy to jednak że znikają z pola widzenia programu PicSort – program ma wszak ułatwiać wyszukiwanie zdjęć w archiwum, zdjęć które są w znacznie większej liczbie niż można byłoby pokazać w postaci miniaturek.
Program przewiduje dwa sposoby przeglądania zdjęć: proste przeglądanie katalogów oraz zaawansowane wyszukiwania (kwerendy). Na tym etapie, czyli bez opisu zdjęcia, będzie możliwe tylko przeglądanie katalogami.

Mechanizm ten jest bardziej rozbudowanym mechanizmem który umożliwia choćby zwykły File Explorer – wskazujemy katalog i widzimy zdjęcia które w nim są zapisane. Oba te etapy, wskazanie katalogu oraz pokazanie zdjęć, są jednak rozbudowane względem standardowo dostępnych.
Po wybraniu [Browse] z głównego menu, zobaczymy okno które widzieliśmy przy edycji listy katalogów:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/d3c04fdd-25b1-4ca1-b975-f78e200a9276)

Od razu możemy zauważyć dwie rzeczy: pole do wyszukiwania oraz skrócone menu kontekstowe. Możemy rozwijać podkatalogi, aż znajdziemy ten którego szukamy. Możemy też skorzystać z wyszukiwania: gdy wpiszemy tekst dłuższy niż 2 znaki, program poszuka katalogów które w nazwie lub w opisie zawierają podany ciąg znaków (wielkość liter jest ignorowana). Na przykład, możemy wyszukać katalogi z pierwszych miesięcy roku:

![image](https://github.com/pkar70/SkanowanieFilmow/assets/23451507/7f10d64c-7ea5-4d9a-8a6e-451a9e70d5ec)

Na liście pojawią się katalogi posortowane według identyfikatora (który zwykle rozpoczyna się od daty).
Obojętnie czy z poziomu drzewka czy listy, mamy możliwość edycji katalogu (jego opisu). A przede wszystkim – otwarcie znanego już okna miniaturek. Jako że pokazywane są zdjęcia z archiwum, nie wszystkie operacje będą dostępne – od momentu zarchiwizowania stan metadanych zostaje „zamrożony”. Na przykład otwierane okienka z opisem (description) będą miały zablokowany przycisk [Apply]; publikowanie zdjęć jest dalej dostępne, jednak już ich publikacja nie będzie śledzona przez program. W tytule okna miniaturek pojawi się informacja o nazwie katalogu.

Informacja techniczna:
Ten tryb przeglądania archiwum wymaga aby przynajmniej jedno archiwum było dostępne (tzn. np. podłączony dysk zewnętrzny). Drugim warunkiem jest znalezienie pliku picsort.arch.json w katalogu – plik ten jest tworzony automatycznie dla archiwów w których konfiguracji zaznaczono opcję "JSON w katalogu". Należy pamiętać iż archiwa mogą mieć zdefiniowane maski, i w katalogu nie będą dostępne wszystkie pliki (nie będą one wtedy również w pliku picsort.arch.json).
