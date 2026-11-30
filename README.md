https://github.com/stpf99/super-pilka-98/blob/386c21c85e48e09268cda4de3337c9f6fcc77969/super-pilka-98-10.html

https://github.com/stpf99/super-pilka-98/blob/386c21c85e48e09268cda4de3337c9f6fcc77969/super-pilka-98-zrodla-10.zip

# Super Piłka ’98

Samodzielna gra piłkarska 3D na komputer. Otwórz `super-pilka-98.html` w przeglądarce z obsługą WebGL. Gra działa z dysku, także offline. Przed meczem możesz ustawić tryb solo, dwóch graczy lokalnie lub mecz dwóch drużyn komputerowych.

## Szkółka i prowadzenie

W menu głównym wybierz **Szkółka**, wskaż klawiaturę albo podłączony pad i wybierz ćwiczenie. Dziesięć lekcji obejmuje przyjęcie, sprint, slalom, podanie, grę z klepki, podanie prostopadłe, dośrodkowanie, strzał, strzał techniczny i pressing z odbiorem. Traf do bramki albo doprowadź akcję do opisanego celu. Po udanej próbie możesz przejść dalej, a po nieudanej powtórzyć ćwiczenie. Ukończone lekcje zapisują się na tym urządzeniu osobno dla pada i klawiatury.

Prowadzenie pochodzi z wersji **9.9.9.9**. Piłkarz dotyka piłki na zmianę obiema stopami. Między kontaktami piłka toczy się własnym pędem. W miarę biegu w jednym kierunku stopniowo wydłużają się dotknięcia. Po zmianie kierunku piłkarz może dobrać wolno toczącą się piłkę z boku. Podanie lub strzał zlecone poza zasięgiem stopy zawodnik wykona przy następnym kontakcie, o ile nadal ma piłkę. Przytrzymaj **E** lub **LT/L2**, żeby prowadzić ją krócej.

W **Sterowanie → Przypisz klawisze i przyciski** wybierasz osobno urządzenia P1 i P2, przyciski, czułość i martwą strefę. Wciśnij przycisk na padzie, aby przeglądarka mogła go wykryć. Przypisania zapisują się lokalnie. Po zalogowaniu w LAN przycisk zapisu ustawień konta obejmuje również kamerę, grafikę i język.

## Gra przez LAN

Gospodarz potrzebuje Pythona 3.10 lub nowszego oraz Node.js 18 lub nowszego. Na Linuksie uruchom z rozpakowanego katalogu:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python serve.py --port 8906
```

Na Windows odpowiednikiem interpretera w środowisku jest `.venv\Scripts\python.exe`. Gospodarz otwiera `http://localhost:8906`. Pozostałe komputery podają adres gospodarza, np. `http://192.168.1.20:8906`. Zwykły `python3 -m http.server 8906` udostępnia lokalną wersję HTML. Logowanie, pokoje, wznowienia i gra wieloosobowa wymagają `serve.py`.

1. Wybierz reprezentacje, pogodę i długość połowy. Ustawienie **45 min** uruchamia dwie pełne połowy w czasie rzeczywistym z doliczeniem przerw. Utwórz profil w **LAN Party**, załóż mecz i skopiuj zaproszenie do pokoju.
2. Wybierz **Gram**, pozycję i **Dołącz**. Druga osoba przy tym samym komputerze może wejść ze swoim kontem i urządzeniem P2. Gra obsługuje 22 osoby. Komputer prowadzi wolne pozycje. Przy jednym lub dwóch ludziach w drużynie sterowanie przechodzi do odbierającego albo najbliższego dostępnego zawodnika. Przy trzech i więcej osobach pozycje są stałe. Wybrany bramkarz zachowuje swoją pozycję.
3. Naciśnij **Jestem gotowy**. Gdy gotowi są wszyscy obecni gracze, rusza trzysekundowe odliczanie. Organizator może rozpocząć wcześniej, a kapitan przejmuje tę możliwość podczas jego nieobecności. W otwartej drużynie kapitanem jest obecny gracz z najniższym numerem miejsca.
4. Mecz ma czat obu drużyn, kanał jednej drużyny, szybkie komunikaty i osobny czat kibiców. Lobby pokazuje dostępność znajomych i klanu. Wiadomości można wyciszać i zgłaszać. Pauzę zgłasza kapitan i potwierdza przeciwnik. Organizator może wstrzymać lub wznowić grę bez głosowania. Przy zerwaniu połączenia gracza mecz zostaje wstrzymany. Miejsce jest zarezerwowane przez 45 s od ostatniego kontaktu. Po utracie aktywności pozycję obejmuje AI po wznowieniu gry.
5. Widz może wejść bez konta, wybrać kamerę **Mecz** lub dowolne miejsce na trybunie, obrócić widok myszą i zmienić zoom kółkiem. Przycisk powtórki odtwarza do sześciu sekund ostatniej akcji na tym komputerze. **Reżyserka** pokazuje 22, 11 lub jednego wybranego piłkarza. Układ kafelków jest regulowany. Każda przeglądarka renderuje własną scenę.

## Klany, turnieje i zapis

Klany mają właścicieli i kapitanów. Można przekazać własność, opuścić klan, zarządzać składem i rezerwować pozycje. Turniej klasowy albo światowy może mieć formę ligi każdy z każdym (2–16 klanów), pucharu (2, 4, 8 lub 16) albo dwóch grup z półfinałami i finałem (4, 8 lub 16). W ustawieniach spotkania organizator podaje termin, walkower lub korektę wyniku. Przy remisie w fazie pucharowej wpisuje rozstrzygnięcie w panelu wyników. Następna runda powstaje po zakończeniu wszystkich spotkań poprzedniej. Historia obejmuje mecze, tabele, gole, asysty, kartki, statystyki kont i ELO klanów. Ranking kont jest dostępny także w CSV.

Dane zapisują się obok serwera w `conf/liga.sqlite3`. Mecz jest utrwalany co dwie sekundy, przy zmianach fazy i przy zamykaniu gospodarza. Po ponownym uruchomieniu z tym samym `--data` mecze wracają do zapisanego stanu. Kopię katalogu `conf` wykonaj po zatrzymaniu serwera. Klucz z `conf/admin.key` administrator podaje w osobnym panelu po zalogowaniu. Hasło można zmienić, a pozostałe sesje konta unieważnić.

## Serwer internetowy i testy

Obraz kontenera korzysta z tego samego serwera HTTP/1.1 i WebSocket. Poniższy przykład uruchamia grę na serwerze z Linuksem i Caddy.

```bash
docker build -t super-pilka-98 .
docker run -d --name super-pilka --restart unless-stopped --network host -v super-pilka-conf:/opt/game/conf super-pilka-98 /opt/football-venv/bin/python serve.py --bind 127.0.0.1 --trusted-proxy 127.0.0.1 --port 8906
MATCH_DOMAIN=mecz.twoja-domena.pl caddy run --config ./Caddyfile --adapter caddyfile
```

Wstaw swoją domenę z DNS skierowanym na serwer i udostępnij publiczne porty 80 oraz 443 dla Caddy. Otwórz stronę pod docelowym adresem HTTPS, a potem skopiuj link zaproszeniowy. Caddy zachowuje nagłówek Host i przekazuje połączenia WSS. Opcja `--trusted-proxy` pozwala uwzględniać adres klienta w limitach logowania i połączeń, gdy żądanie przychodzi z podanego adresu proxy. Konto systemowe kontenera zapisuje bazę w wolumenie.

```bash
node tests/controls.cjs
node tests/dribbling.cjs
.venv/bin/python tests/lan.py --rtt-ms 80 --loss 0.12
```

Test sterowania przechodzi wszystkie lekcje szkółki. Test dryblingu odtwarza 15 sytuacji przy czterech rodzajach pogody i trzech częstotliwościach symulacji. Aby porównać każdy krok bezpośrednio z oryginałem, podaj ścieżkę do HTML wersji 9.9.9.9 jako argument polecenia `node tests/dribbling.cjs`.

Test LAN uruchamia właściwy serwer w tymczasowym katalogu, loguje 22 graczy, dołącza trzech widzów i sprawdza m.in. utratę wejść, potwierdzenia, pauzę, wznowienie po zerwaniu połączenia i odtworzenie turnieju po restarcie. Parametr `--rtt-ms` dodaje po połowie podanego opóźnienia na wysyłce wejść i odbiorze migawek. Skrypt CI w osobnym przebiegu dodaje także opóźnienie i utratę pakietów przez Linux `tc netem`. `/api/health` udostępnia czas kroku symulacji, liczbę połączeń i rozmiar migawek gry przed kompresją WebSocket.

## Piłka, kamera i oprawa meczowa

Wysoka jakość włącza FXAA. **Ultra** dodaje wyższą rozdzielczość cieni i opcjonalną poświatę, winietę oraz korektę kolorów. Skala renderowania jest niezależna od poziomu jakości. Na starszej karcie graficznej można pozostać przy domyślnej jakości średniej. Lokalny mecz liczy fizykę w 60 krokach na sekundę. Kamera trybun łagodnie podąża za akcją. Sieć przesyła kwantyzowane różnice migawek, a klient wygładza ruch z buforem około 100 ms. Podczas prowadzenia klient rysuje piłkę i obie stopy zawodnika według tego samego czasu serwera. Ruch własnego piłkarza bez piłki podlega predykcji.

Adresat podania biegnie do przewidywanego miejsca spotkania z toczącą się lub opadającą piłką. Naciśnij **K** tuż przed kontaktem, aby podać z pierwszej piłki, albo **L**, aby uderzyć. Kierunek oraz wysokość decydują o uderzeniu z półobrotu, woleju bądź główce. Kolega może ponownie odegrać głową, zanim piłka dotknie murawy.

Domyślna **Kamera inteligentna** uwzględnia tor piłki i kontrolowanych zawodników. W menu wybierzesz trzy stadiony, stroje podstawowe i wyjazdowe oraz trzy wersje piłki. Deszcz zmienia toczenie i odbicie, śnieg przykrywa murawę i spowalnia piłkę, a mgła ogranicza widoczność. Przed pierwszym gwizdkiem drużyny ustawiają się do prezentacji. Słychać krótkie fragmenty hymnów ze śpiewem syntetycznym. Po zwycięstwie kapitan odbiera puchar i ponownie rozbrzmiewa hymn zwycięzców. Klawisz **C** pomija ceremonię.

## Kadry i głosy PL / EN

Polska, Anglia, Francja i Niemcy mają kadry turniejowe z EURO 2024 wraz z rezerwowymi. W grze są też dwa własne kluby. W **Drużyny → Kadra i sztab** kliknij nazwisko, aby posłuchać jego wymowy w języku gry. Dane zawodników, trenerów i obsady sędziowskiej znajdują się w `source/data/teams.json`.

Oba banki komentarza w `source/audio` mają po 169 pozycji. Indeks określa początek i długość każdej frazy lub nazwiska. Osobne pliki 14 głównych komunikatów dla każdego języka znajdziesz w `source/audio/cues/pl` i `source/audio/cues/en`. Serwer syntetyzuje nicki również lokalnie i przechowuje WAV w `conf/voices`. Do gry wystarczają dołączone nagrania.

```bash
python3 tools/voice.py --lang pl -o moj-nick.wav "Tomek 98"
python3 tools/build_audio.py
python3 build.py
```

Pierwsze polecenie tworzy pojedynczy WAV. Drugie przebudowuje nagrania PL/EN i hymny przy użyciu FFmpeg. Generator wykorzystuje lokalny eSpeak NG lub eSpeak, jeśli jest zainstalowany. Ma również własny syntezator formantowy. Dla angielskiego potrafi skorzystać z głosu Flite w FFmpeg. Synteza działa bez pobierania modeli.

## Transmisja TV 2000

Kamera **TV 2000** prowadzi akcję wzdłuż linii bocznej. Przy rozpoczęciu obejmuje koło środkowe. Przy rzucie rożnym, karnym i wykopie ustawia się za wykonawcą. Klawiszami w lewo i prawo lub lewą gałką obracasz strzałkę. Przytrzymaj i puść strzał, żeby posłać piłkę we wskazanym kierunku. Przed uderzeniem zawodnik robi rozbieg. Krótkie rozegranie dobiera partnera po tej stronie.

Po golu strzelec biegnie przed kamerę, a najbliżsi koledzy ruszają za nim. Podczas napomnienia sędzia podnosi kartkę przed ukaranym zawodnikiem. Belka podaje numer, nazwisko, drużynę i minutę. **C** lub **Select** pomija aktualne ujęcie. Przy odpowiednio długiej akcji po golu następuje powtórka.

## Podgląd zawodników

W zakładce **Drużyny** kliknij **Obejrzyj model 3D**. Przeciągaj myszą, by obracać postać. Wybierz ruch i kadr. Parada bramkarza pokazuje zawodnika w rękawicach. Podczas meczu klawisz **C** przełącza pięć kamer, w tym kamerę zza zawodnika. Kółko i klawisze **+** oraz **−** zmieniają zbliżenie.

Wybierz **Mimika**, aby obejrzeć z bliska powieki i ruch ust. Przeciągnij model w bok, żeby obejrzeć skronie, uszy i kark. Wśród ruchów są także cztery przyjęcia z piłką. W meczu zawodnik dobiera kontakt głową, klatką, udem lub stopą do wysokości podania. Aby zgasić dośrodkowanie w polu karnym, przytrzymaj bliską kontrolę (**E** dla pierwszego gracza, **B** dla drugiego, **LT / L2** na padzie).

## Przeciwnik i ustawienie do piłki

W ustawieniach meczu wybierz **Początkujący**, **Łatwy**, **Normalny** lub **Trudny**. Nowa instalacja zaczyna na poziomie początkującym. Przy aktualizacji gra odczytuje wcześniejszy wybór. W grze solo poziom reguluje szybkość przeciwnika, czas na opanowanie podania przed pressingiem, rozrzut podań i strzałów oraz interwencje bramkarza. Na początkującym obrona czeka około 1,55 sekundy od przejęcia piłki przed aktywnym doskokiem. Na łatwym około 0,95 sekundy. Obrońca może w tym czasie zająć pozycję i przeciąć podanie. Zawodnik oczekujący na piłkę i bramkarz śledzą ją tułowiem i głową. Obrońca może biec bokiem lub cofać się twarzą do akcji.

## Decyzje sędziego

**L** wykonuje odbiór na stojąco, **J** wślizg. W grze na padzie są to **B / ◯** oraz **X / □**. Sędzia sprawdza kolejność kontaktu stopy z piłką i przeciwnikiem, prędkość wejścia, kierunek i możliwość zagrania piłki. Rozróżnia m.in. podstawienie nogi, spóźniony atak, wślizg w nogi, niedozwolone szarżowanie i atak na bramkarza trzymającego piłkę. Te reguły obejmują obie drużyny.

Nieostrożny kontakt zwykle kończy się rzutem wolnym lub karnym. Nierozważne wejście grozi żółtą kartką, a poważny, rażący faul bezpośrednią czerwoną. Przy ocenie pozbawienia realnej szansy na bramkę gra uwzględnia kierunek ataku, kontrolę piłki, odległość od bramki i asekurację. W polu karnym rozróżnia spóźnioną próbę zagrania piłki od szarży bez takiej próby. Przy drugiej żółtej sędzia najpierw pokazuje napomnienie, opuszcza rękę i podnosi czerwoną. Belka podaje nazwisko, minutę i powód. [Przepis 12 IFAB](https://www.theifab.com/laws/latest/fouls-and-misconduct/)

### Porównanie z rzeczywistym meczem

| Sytuacja | Stan w tej wersji |
|---|---|
| Faule kontaktowe, kartki i karne | Sędzia ocenia zarejestrowany kontakt. Zespół ukaranego czerwoną gra w osłabieniu. |
| Spalony | Gra wykrywa dotknięcie piłki przez gracza na spalonym i przyznaje wolny pośredni. Sędzia sygnalizuje go uniesioną ręką. Nie rozpoznaje zasłonięcia bramkarzowi widoku przez zawodnika bez kontaktu z piłką. |
| Korzyść | Sędzia może pozwolić na kontynuowanie ataku. Gdy korzyść znika, wraca do miejsca przewinienia. Odłożoną kartkę pokazuje przy przerwie w grze. |
| Ręka i gra bramkarza | Sędzia ocenia kontakt z ręką i jej ustawienie. Bramka zdobyta bezpośrednio ręką podlega anulowaniu. Bramkarz może łapać piłkę we własnym polu karnym. |
| Zmiany | W pauzie wybierasz schodzącego i rezerwowego. Sędzia dopuszcza zgłoszoną zmianę przy najbliższej przerwie w grze. Każda drużyna może wykonać do pięciu zmian. |
| Czas meczu | Zegar biegnie również podczas przerw w grze. Pod koniec każdej połowy pojawia się należny czas doliczony. Przyznany rzut karny może przedłużyć połowę do zakończenia strzału. |

Punktem odniesienia są przepisy IFAB dotyczące sędziego, spalonego, liczby zawodników i czasu gry. [Sędzia](https://www.theifab.com/laws/latest/the-referee/) · [Spalony](https://www.theifab.com/laws/latest/offside/) · [Zawodnicy](https://www.theifab.com/laws/latest/the-players/) · [Czas gry](https://www.theifab.com/laws/latest/the-duration-of-the-match/)

## Stadion i doping

W menu głównym lub podczas pauzy wybierz **Zwiedź stadion**. Widoki **Gospodarze** i **Goście** prowadzą do sektorów obu klubów. **Bęben** i **Trąbka** przybliżają muzyków wybranego sektora. **Z murawy** pokazuje zadaszenie oraz galerię nad trybuną główną z perspektywy boiska. Wybieraj ujęcia przyciskami albo strzałkami w lewo i w prawo. **Esc** przywraca poprzedni widok. Nazwy drużyn z menu pojawiają się na szalikach, transparentach i bandach LED. Doping korzysta z ustawienia głośności gry.

## Sterowanie

| Akcja | Gracz 1 | Gracz 2 | Pad Xbox / PlayStation |
|---|---|---|---|
| Ruch i celowanie | WASD | Strzałki | Lewa gałka lub krzyżak |
| Podanie / pressing | K | Przecinek | A / ✕ |
| Strzał / odbiór na stojąco | L | Kropka | B / ◯ |
| Dośrodkowanie / wślizg | J | Ukośnik | X / □ |
| Podanie prostopadłe | I | M | Y / △ |
| Sprint | Lewy Shift lub spacja | Prawy Shift | RT / R2 |
| Bliski drybling / obrona bokiem | E | B | LT / L2 |
| Strzał techniczny | Q + L | H + kropka | RB + B / R1 + ◯ |
| Podaj i wyjdź na pozycję | O + K | N + przecinek | LB + A / L1 + ✕ |
| Zmiana obrońcy | O | N | LB / L1 |
| Pauza | Esc | Enter | Start / Options |

Przytrzymaj podanie albo strzał, aby ustalić siłę, i puść przycisk. Przy kombinacjach trzymaj modyfikator podczas ładowania. Po zagraniu bez ruchu gałką lub klawiaturą adresat sam wybiega do podania. Przy wznowieniu od środka użyj podania.

## Zbudowanie pełnej gry ze źródeł

W rozpakowanym katalogu uruchom poniższe polecenie.

```bash
python3 build.py
```

Powstanie `super-pilka-98.html`. Skrypt korzysta ze standardowej biblioteki Pythona. Silnik Three.js jest dołączony w katalogu `source`.

Osiem twarzy jest zapisanych w teksturze `source/art/twarze.webp`. Podczas budowania obraz trafia do pliku HTML. Atlas zawiera skórę od kołnierza po czubek głowy oraz warianty powiek i ust. Siatkę głowy i materiał obsługuje `source/js/05-face.js`, a przyjęcia piłki `source/js/06-reception.js`. Po edycji ośmiu portretów w `tools/portrety.webp` można odtworzyć atlas poleceniem `python3 tools/bake_faces.py` (Pillow i NumPy). Modele i materiały znajdują się w `source/js/05-athletes.js`, animacje stawów w `source/js/05-motion.js`, a podgląd postaci w `source/js/10-showroom.js`.

Bryła stadionu i sektory są w `source/js/05-stadium.js`, modele i animacje kibiców w `source/js/05-supporters.js`, a murawa, piłka i siatki bramek w `source/js/05-pitch.js`.
