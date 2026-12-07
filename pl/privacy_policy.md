## Polityka prywatności aplikacji Velo Sudoku

*Ostatnia aktualizacja: 07.12.2026*

> **Podsumowanie zmian (07.12.2026):**
> - Sekcja 1: Dodano, kto jest administratorem danych.
> - Sekcja 2: Dopisano listę uprawnień Aplikacji. Doprecyzowano, że formularz zgód na reklamy i analitykę dotyczy Użytkowników z EOG i Wielkiej Brytanii, a w pozostałych krajach reklamy i analityka działają domyślnie.
> - Sekcje 3A i 3B: Opisano rolę Google, reklamy wyświetlane bez zgody oraz to, co dzieje się ze zdarzeniami analitycznymi przed decyzją Użytkownika. Do przykładów danych analitycznych dopisano wybrane ustawienia gry.
> - Sekcja 3D: Kopia w chmurze obejmuje także motywy, „Dzień bez reklam”, osiągnięcia i nazwę modelu urządzenia. Sprostowano opis zakupów: pakiety narzędzi nie są już sprzedawane za pieniądze, narzędzia kupuje się za monety.
> - Sekcja 6: Formularz zgód na reklamy i analitykę pojawia się po krótkim wprowadzeniu do gry, nie przy pierwszym uruchomieniu. Sprostowano opis zależności między zgodami: analityka i reklamy zależą od tej samej zgody na przechowywanie informacji na urządzeniu.
> - Nowe sekcje 7–11: podstawy prawne i okresy przechowywania, przekazywanie danych poza EOG, prawa Użytkownika i skarga do organu nadzorczego, dzieci, informacje dla Użytkowników z USA. Kontakt to teraz sekcja 12.

> **Podsumowanie zmian (10.10.2026):**
> - Sekcja 3D: Kopia w chmurze obejmuje teraz monety (liczniki monet zdobytych, kupionych i wydanych), identyfikatory transakcji zakupów Google Play wraz z liczbą monet z każdego zakupu oraz medale plansz dnia (przyznawane co tydzień). Sprostowano zdanie o zakupach: zawartość zakupów zużywalnych (worki monet, pakiety narzędzi) odtwarza kopia w chmurze, a sklep Google Play przywraca tylko zakupy jednorazowe, takie jak „Usuń reklamy”.
> - Sekcja 2: Dopisano, że na urządzeniu zapisywane są także monety i identyfikatory transakcji zakupów.
> - Sekcja 3B: Dopisano przykłady zdarzeń, które trafiają do Firebase Analytics po wyrażeniu zgody, w tym zdobywanie i wydawanie monet oraz zakupy.
> - Sekcje 4 i 5: Uzupełniono cel (ochrona zakupów) i skutki usunięcia danych dla monet. Pozostałe zmiany są redakcyjne i nie zmieniają treści.

> **Podsumowanie zmian (10.09.2026):**
> - Sekcja 2: Dodano opis przypomnień w grze — powstają wyłącznie na urządzeniu, wymagają zgody (uprawnienie systemowe i przełącznik w Aplikacji), można je wyłączyć w Ustawieniach; nie zawierają treści reklamowych.
> - Sekcja 4: Uzupełniono cele o przypomnienia o rozgrywce.

> **Podsumowanie zmian (25.08.2026):**
> - Sekcja 3D: Rozszerzono zakres danych kopiowanych do zapisu w chmurze Play Games — poza statystykami i zasobami kopia obejmuje teraz ustawienia gry i preferencje powiadomień, zgodę na raporty błędów, informację o zaakceptowanej wersji dokumentów oraz postęp w wyzwaniach (plansze dnia, tygodnia i miesiąca wraz z nadrabianiem pominiętych dni). Doprecyzowano, że zgody reklamowe (CMP/TCF) **nie** są kopiowane i pozostają na urządzeniu.
> - Sekcja 2: Doprecyzowano, że automatyczna kopia zapasowa Androida obejmuje również ustawienia aplikacji — z wyłączeniem zgód reklamowych.

> **Podsumowanie zmian (11.08.2026):**
> - Sekcja 2: Sprostowano opis przechowywania danych — poza pamięcią urządzenia dane mogą być kopiowane na konto Google Użytkownika (automatyczna kopia zapasowa Androida, a po połączeniu gry — zapis w chmurze Play Games). Deweloper nadal nie posiada serwera ani dostępu do tych kopii.
> - Sekcja 3D: Dodano Google Play Games Services (zapis w chmurze) — zakres kopiowanych danych, dobrowolność połączenia, wyłączanie i usuwanie kopii.
> - Sekcja 5: Dodano zarządzanie kopiami w chmurze (usuwanie kopii Play Games, automatyczna kopia zapasowa Androida).

> **Podsumowanie zmian (20.03.2026):**
> - Sekcja 2: Doprecyzowano, że dane partnerów są przesyłane wyłącznie po wyrażeniu zgody (nie automatycznie).
> - Sekcja 3B: Rozdzielono Firebase Analytics (Consent Mode v2 / TCF) od Crashlytics i Performance (osobna zgoda). Dodano informację o cookieless pings.
> - Sekcja 3C: Dodano Google Play Services (płatności).
> - Sekcja 5: Dodano możliwość usuwania pojedynczych wpisów w statystykach oraz zarządzanie zgodami w ustawieniach aplikacji.
> - Sekcja 6: Rozbudowano opis mechanizmów zgody: CMP (IAB TCF v2.2) dla reklam i analityki, osobny formularz dla raportów błędów i wydajności.

### 1. Wstęp
Niniejsza polityka prywatności określa zasady przetwarzania i ochrony danych w aplikacji mobilnej **Velo Sudoku** (dalej „Aplikacja”). Opisuje, jakie dane przetwarza Aplikacja, dokąd trafiają i jak je usunąć.

Administratorem danych osobowych w rozumieniu RODO jest **Dariusz Grebowiec Software Development** (dalej „Deweloper”). Kontakt w sprawach danych osobowych: **minigamesforeveryone@gmail.com**.
<!-- TODO przed publikacją: dopisać adres siedziby administratora -->


### 2. Dane, uprawnienia i brak backendu
Aplikacja nie posiada własnego serwera (backendu) i nie przesyła danych osobowych użytkownika do Dewelopera. Nie wymagamy zakładania konta, logowania się ani podawania imienia czy adresu e-mail.

Aplikacja przetwarza dane w następujący sposób:
* **Przetwarzanie lokalne:** Postępy w grze, ustawienia, czasy rozwiązywania łamigłówek, statystyki, monety oraz identyfikatory transakcji zakupów w Aplikacji są zapisywane w pamięci wewnętrznej urządzenia Użytkownika. Identyfikatory transakcji chronią przed podwójnym naliczeniem tego samego zakupu. Dane karty i płatności nie trafiają do Aplikacji.
* **Kopie na koncie Google Użytkownika:** Dodatkowo dwa mechanizmy mogą kopiować te dane **na własne konto Google Użytkownika** — nigdy do Dewelopera, który nie posiada serwera (backendu) ani dostępu do tych kopii: **automatyczna kopia zapasowa Androida** (systemowa funkcja „Auto Backup”, kopiująca dane i ustawienia aplikacji na Dysk Google Użytkownika — z wyłączeniem zgód reklamowych, które zostają na urządzeniu; funkcja niezwiązana z Android Auto) oraz — po połączeniu gry z **Google Play Games** — **zapis w chmurze** (zob. sekcja 3D).
* **Przetwarzanie przez partnerów:** Aplikacja korzysta z bibliotek zewnętrznych (SDK) firmy Google, które mogą gromadzić identyfikatory urządzenia oraz dane diagnostyczne. U Użytkowników z Europejskiego Obszaru Gospodarczego (EOG) i Wielkiej Brytanii dzieje się to wyłącznie po uzyskaniu wyraźnej zgody Użytkownika. Przed nią Aplikacja nie pobiera reklam, a żadne dane osobowe ani identyfikatory urządzenia nie są przesyłane do partnerów. W pozostałych krajach formularz zgód na reklamy i analitykę nie jest wyświetlany, chyba że wymaga tego lokalne prawo — reklamy i analityka działają tam domyślnie (zob. sekcja 6). Jedynym wyjątkiem są zanonimizowane, pozbawione identyfikatorów dane pomiarowe (tzw. cookieless pings), które Google Firebase może wysyłać w ramach mechanizmu Consent Mode v2 — szczegóły w sekcji 3B.
* **Powiadomienia (przypomnienia w grze):** Aplikacja może wyświetlać przypomnienia o serii dni, o planszy dnia oraz przypomnienia o powrocie po dłuższej przerwie w grze. Powiadomienia są tworzone **wyłącznie na urządzeniu Użytkownika** — ich treść nie jest wysyłana ani do Dewelopera, ani do żadnego podmiotu trzeciego, a Aplikacja nie korzysta w tym celu z serwera. Wysyłka wymaga zgody Użytkownika: uprawnienia systemowego (Android 13 i nowsze) oraz przełącznika w Aplikacji. Zgodę można wycofać w każdej chwili — w ustawieniach systemu albo w **Ustawieniach → Powiadomienia**. Przypomnienia nie zawierają treści reklamowych ani ofert handlowych.
* **Uprawnienia Aplikacji:** dostęp do internetu i informacja o stanie sieci (reklamy, zakupy, kopia w chmurze, analityka), zakupy w Google Play, identyfikator reklamowy (reklamy), wibracje (reakcja na dotyk) oraz powiadomienia (przypomnienia). Aplikacja nie prosi o dostęp do lokalizacji, kontaktów, aparatu, mikrofonu ani plików Użytkownika.

### 3. Partnerzy zewnętrzni i udostępnianie danych
Aplikacja korzysta z opisanych niżej usług podmiotów trzecich. Deweloper nie ma bezpośredniego dostępu do danych, które zbierają te usługi.

**A. Google AdMob (Reklamy)**
Dostawca reklam. Może wykorzystywać identyfikatory urządzenia do personalizacji reklam. W zakresie reklam Google działa jako odrębny administrator danych.
* **Zgoda (EOG i Wielka Brytania):** Reklamy spersonalizowane są wyświetlane tylko po wyrażeniu zgody w oknie CMP (Consent Management Platform) zgodnym ze standardem IAB TCF. Gdy Użytkownik zgodzi się wyłącznie na przechowywanie informacji na urządzeniu (cel 1 TCF), reklamy są niespersonalizowane. Bez tej zgody mogą być wyświetlane tylko reklamy ograniczone, bez personalizacji.
* Polityka prywatności Google: https://policies.google.com/privacy

**B. Google Firebase (Analityka, Stabilność i Wydajność)**
Aplikacja korzysta z trzech usług Firebase, które podlegają **oddzielnym mechanizmom zgody**. W tych usługach Google przetwarza dane w imieniu Dewelopera (jako podmiot przetwarzający).

1. **Firebase Analytics (statystyki użytkowania):**
   * Zgoda na analitykę (`analytics_storage`) jest zarządzana przez CMP zgodny ze standardem IAB TCF i mapowana na **TCF Purpose 1** („Przechowywanie informacji na urządzeniu lub dostęp do nich”).
   * Przy starcie aplikacji wszystkie sygnały Consent Mode v2 (analytics_storage, ad_storage, ad_user_data, ad_personalization) są domyślnie ustawiane na **DENIED**.
   * Do czasu odpowiedzi Użytkownika w CMP zbieranie danych analitycznych jest wyłączone, a zdarzenia czekają na urządzeniu. Po zgodzie zostają wysłane, po odmowie — skasowane.
   * **Cookieless pings:** Nawet bez zgody użytkownika Google Firebase może wysyłać zanonimizowane dane pomiarowe pozbawione identyfikatorów urządzenia (tzw. cookieless pings) w ramach mechanizmu Consent Mode v2. Dane te nie zawierają informacji umożliwiających identyfikację użytkownika i służą wyłącznie do modelowania statystycznego.
   * Po wyrażeniu zgody w CMP sygnały są aktualizowane na GRANTED, co umożliwia pełne zbieranie danych analitycznych.
   * **Przykłady zdarzeń:** rozpoczęcie i ukończenie planszy wraz z wynikiem, korzystanie z narzędzi, zdobywanie i wydawanie monet, saldo monet, zakupy w Aplikacji (identyfikator produktu; Google Play może dołączyć cenę i walutę), aktualizacja Aplikacji, a także wybrane ustawienia gry (np. wariant gry i motyw), zapisywane raz dziennie. Zdarzenia nie zawierają imienia, adresu e-mail ani danych karty.

2. **Firebase Crashlytics (raporty o błędach) i Firebase Performance (dane o wydajności):**
   * Są zarządzane **osobnym mechanizmem zgody**, niezależnym od CMP i TCF.
   * Przy pierwszym uruchomieniu aplikacji wyświetlany jest formularz powitalny, w którym Użytkownik decyduje o włączeniu raportowania błędów i wydajności.
   * Bez wyrażenia tej zgody Crashlytics i Performance są całkowicie wyłączone — żadne raporty nie są wysyłane.
   * Użytkownik może zmienić tę decyzję w dowolnym momencie w Ustawieniach Aplikacji (sekcja „Prywatność”).

* Polityka prywatności Firebase: https://firebase.google.com/support/privacy

**C. Google Play Services (Płatności)**
Aplikacja korzysta z usług Google Play do obsługi zakupów w aplikacji. Deweloper nie ma dostępu do danych finansowych Użytkownika.

**D. Google Play Games Services (Zapis w chmurze)**
Po połączeniu gry z Google Play Games postęp Użytkownika jest dodatkowo zapisywany w jego profilu Play Games („Zapisane gry”), w infrastrukturze Google i powiązany z jego kontem Google. Dzięki temu postęp zostaje zachowany przy zmianie telefonu lub ponownej instalacji gry.

* **Dobrowolność połączenia:** Aplikacja nigdy nie wymusza logowania. Ciche logowanie następuje wyłącznie wtedy, gdy Użytkownik wcześniej włączył automatyczne logowanie w grach w ustawieniach Google Play Games. W przeciwnym razie żadne dane nie są wysyłane, dopóki Użytkownik nie wybierze „Połącz” w Ustawieniach Aplikacji.
* **Zakres kopiowanych danych:** statystyki gier, najdłuższa seria, zamrożenia serii, zasoby w grze (zapasy narzędzi oraz liczniki monet: zdobytych, kupionych i wydanych), medale plansz dnia (przyznawane co tydzień), osiągnięcia, postęp w wyzwaniach (ukończone plansze dnia, tygodnia i miesiąca oraz stan nadrabiania pominiętych dni), odblokowane motywy, aktywny „Dzień bez reklam”, a także ustawienia gry i preferencje powiadomień, zgoda na raporty o błędach i wydajności oraz informacja o zaakceptowanej wersji dokumentów prawnych. Kopia zawiera też nazwę modelu urządzenia, z którego została zapisana, oraz numer wersji Aplikacji.
* **Zakupy w kopii:** Kopia zawiera identyfikatory transakcji zakupów Google Play (tokeny zakupów) i liczbę monet z każdego zakupu. Dzięki nim ten sam zakup nie zostanie naliczony dwa razy ani zgubiony przy scalaniu kopii z kilku urządzeń. Zawartość zakupów zużywalnych (worki monet, a w starszych wersjach Aplikacji także pakiety narzędzi) oraz to, co Użytkownik kupił za monety, odtwarza właśnie ta kopia. Zakupy jednorazowe, takie jak „Usuń reklamy”, przywraca sklep Google Play. Dane karty i płatności nie trafiają do kopii.
* **Zgody reklamowe (CMP/TCF) nie są kopiowane.** Pozostają na urządzeniu, więc na nowym telefonie Użytkownik podejmuje tę decyzję od nowa.
* **Dane otrzymywane z Play Games:** identyfikator gracza oraz nazwa wyświetlana Play Games. Służą wyłącznie do pokazania, z jakim profilem gra jest połączona. Deweloper nadal nie posiada serwera (backendu), nie ma dostępu do konta Google Użytkownika ani możliwości odczytania tych kopii poza urządzeniem.
* **Wyłączenie:** *Ustawienia Aplikacji -> Kopia w chmurze -> przełącznik „Zapisuj postęp”*. Nowy postęp przestaje być zapisywany natychmiast.
* **Usunięcie:** *Ustawienia Aplikacji -> „Usuń kopię z chmury”*. Dane Play Games dla tej gry — albo cały profil Play Games — można też usunąć bezpośrednio u Google: https://support.google.com/googleplay/answer/9130646
* Wyłączenie zapisu **nie** usuwa kopii, która już istnieje — to dwie osobne czynności. Aplikacja pyta o usunięcie kopii przy wyłączaniu zapisu.

### 4. Cel działań
Działania podejmowane przez Aplikację mają na celu:
1. **Funkcjonalność gry:** Zapisywanie stanu gry (Save/Load) – dane lokalne oraz, opcjonalnie, kopia na koncie Google Użytkownika. Ochrona zakupów przed podwójnym naliczeniem lub utratą.
2. **Utrzymanie i rozwój:** Monitorowanie błędów i statystyk – tylko za zgodą Użytkownika.
3. **Monetyzacja:** Wyświetlanie reklam – spersonalizowane tylko za zgodą Użytkownika.
4. **Przypomnienia:** Wyświetlanie lokalnych przypomnień o rozgrywce – wyłącznie za zgodą Użytkownika i wyłącznie na urządzeniu.

### 5. Usuwanie danych
Użytkownik może usunąć swoje dane na kilka sposobów.

**Zarządzanie postępem gry (dane lokalne):**
* **Usuwanie pojedynczych wpisów:** Użytkownik ma możliwość ręcznego usunięcia wybranych wyników w sekcji Statystyk.
* **Całkowite usunięcie danych:** Aby trwale usunąć wszystkie postępy, należy odinstalować aplikację lub wyczyścić jej dane (*Ustawienia Androida -> Aplikacje -> Velo Sudoku -> Pamięć -> Wyczyść dane*). Usuwa to również zapisane na urządzeniu monety oraz kupione za nie narzędzia, motywy i dni bez reklam. Deweloper nie może ich odtworzyć; można je przywrócić tylko z kopii na koncie Google Użytkownika, jeśli taka istnieje.

**Zarządzanie kopiami na koncie Google:**
* **Kopia w chmurze (Play Games):** *Ustawienia Aplikacji -> „Usuń kopię z chmury”*. Usunięcie kopii nie narusza postępu zapisanego na urządzeniu. Dane Play Games dla tej gry można też usunąć bezpośrednio u Google: https://support.google.com/googleplay/answer/9130646
* **Automatyczna kopia zapasowa Androida:** zarządzana w ustawieniach systemowych urządzenia (*Ustawienia Androida -> Google -> Kopia zapasowa*) oraz na Dysku Google Użytkownika.

**Zarządzanie zgodami (dane zewnętrzne):**
Użytkownik może w każdej chwili cofnąć lub zmienić swoje zgody w Ustawieniach Aplikacji (sekcja „Prywatność”):
* **Zgoda na reklamy i analitykę** — poprzez ponowne otwarcie formularza CMP.
* **Zgoda na raporty błędów i wydajności** — poprzez przełącznik w ustawieniach.
Cofnięcie zgody natychmiast zatrzyma przesyłanie odpowiednich danych do partnerów.

**Dane reklamowe (Google):**
Użytkownik może dodatkowo zresetować swój identyfikator reklamowy w ustawieniach urządzenia:
* *Ustawienia Androida -> Google -> Reklamy -> Zresetuj identyfikator reklamowy* lub *Usuń identyfikator reklamowy*.
* Aby zarządzać danymi powiązanymi z kontem Google, odwiedź: https://myactivity.google.com/

### 6. RODO / GDPR (zgoda Użytkownika)
Zgodnie z RODO, użytkownicy z Europejskiego Obszaru Gospodarczego (EOG) i Wielkiej Brytanii mają pełne prawo decydowania o swoich danych.

Aplikacja stosuje **dwa oddzielne mechanizmy zbierania zgody:**

1. **Formularz CMP (Consent Management Platform):**
   * Wyświetlany Użytkownikom z EOG i Wielkiej Brytanii po krótkim wprowadzeniu do gry (samouczku), zawsze przed pierwszą reklamą. Jest zgodny ze standardem **IAB TCF**.
   * Użytkownik decyduje w nim o zgodzie na **przechowywanie informacji na urządzeniu** (TCF Purpose 1), od której zależą **analityka** i reklamy, oraz o **personalizacji reklam**.
   * Analityka (`analytics_storage`) wymaga zgody na cel 1. Sygnały reklamowe wymagają zgody dla Google jako dostawcy oraz: `ad_storage` — celu 1, `ad_user_data` — celów 1 i 7, `ad_personalization` — celów 3 i 4. Użytkownik może więc zgodzić się na analitykę i odmówić personalizacji reklam.
   * Brak odpowiedzi, błąd odczytu albo brak połączenia Aplikacja traktuje jak odmowę.
   * Formularz CMP można ponownie otworzyć w Ustawieniach Aplikacji (sekcja „Prywatność”).

2. **Formularz powitalny (raporty błędów i wydajności):**
   * Wyświetlany przy pierwszym uruchomieniu, osobno od CMP.
   * Użytkownik decyduje o włączeniu **Firebase Crashlytics** (raporty o błędach) i **Firebase Performance** (dane o wydajności).
   * Decyzję można zmienić w dowolnym momencie w Ustawieniach Aplikacji.

Jeśli Użytkownik z EOG lub Wielkiej Brytanii nie wyrazi zgody:
* Żadne dane osobowe ani identyfikatory urządzenia nie zostaną wysłane do Google Firebase ani AdMob.
* Google Firebase może jedynie wysyłać zanonimizowane cookieless pings w ramach Consent Mode v2, które nie zawierają danych umożliwiających identyfikację użytkownika.

**Poza EOG i Wielką Brytanią** formularz CMP nie jest wyświetlany, chyba że wymaga tego lokalne prawo. Analityka i reklamy, także spersonalizowane, działają wtedy domyślnie. Personalizację reklam można ograniczyć w ustawieniach Androida (sekcja 5). Raporty błędów i wydajności w każdym kraju pozostają wyłączone, dopóki Użytkownik nie włączy ich w formularzu powitalnym lub w Ustawieniach.

### 7. Podstawy prawne i okresy przechowywania
Tabela pokazuje, w jakim celu, na jakiej podstawie i jak długo przetwarzane są dane.

| Cel | Dane | Podstawa prawna (RODO) | Okres przechowywania |
|---|---|---|---|
| Działanie gry, zapis postępu, obsługa zakupów | postęp, ustawienia, monety, identyfikatory transakcji — na urządzeniu i w kopiach na koncie Google Użytkownika | art. 6 ust. 1 lit. b — wykonanie umowy (Regulamin) | do usunięcia przez Użytkownika (sekcja 5) |
| Reklamy spersonalizowane i niespersonalizowane (Google AdMob) | identyfikator reklamowy, dane o urządzeniu, adres IP | art. 6 ust. 1 lit. a — zgoda z formularza CMP | według zasad Google, który jest odrębnym administratorem |
| Reklamy ograniczone, wyświetlane bez zgody | dane techniczne żądania reklamy, adres IP | art. 6 ust. 1 lit. f — uzasadniony interes: finansowanie bezpłatnej gry | według zasad Google |
| Analityka (Firebase Analytics) | identyfikator instalacji Aplikacji, zdarzenia w grze, przybliżona lokalizacja ustalana z adresu IP | art. 6 ust. 1 lit. a — zgoda z formularza CMP | dane powiązane z identyfikatorem: do 14 miesięcy; zbiorcze statystyki bez identyfikatorów — bez ograniczenia |
| Pomiar bez identyfikatorów (cookieless pings) | zdarzenia bez identyfikatorów urządzenia | art. 6 ust. 1 lit. f — uzasadniony interes: zbiorcza wiedza o liczbie uruchomień | tylko zbiorcze statystyki |
| Raporty błędów i wydajności (Crashlytics, Performance) | identyfikator instalacji, ślad awarii, model urządzenia, wersja systemu | art. 6 ust. 1 lit. a — zgoda z formularza powitalnego | do 90 dni |
| Odpowiedzi na wiadomości e-mail i żądania Użytkowników | adres e-mail, treść wiadomości | art. 6 ust. 1 lit. f — obsługa zgłoszenia; lit. c przy żądaniach z RODO | do załatwienia sprawy i upływu terminu przedawnienia roszczeń |

Podanie danych jest dobrowolne. Z gry można korzystać bez żadnej z opisanych zgód — odmowa nie ogranicza funkcji gry.

Deweloper nie podejmuje wobec Użytkowników decyzji opartych wyłącznie na zautomatyzowanym przetwarzaniu. Reklamy spersonalizowane, jeśli Użytkownik się na nie zgodził, opierają się na profilowaniu prowadzonym przez Google. Aplikacja nie przetwarza danych szczególnych kategorii (np. o zdrowiu) ani dokładnej lokalizacji.

### 8. Przekazywanie danych poza EOG
Dostawcą opisanych usług jest Google (Google Ireland Limited i Google LLC). Dane mogą trafiać do Stanów Zjednoczonych i innych krajów, w których Google ma serwery. Podstawą przekazania jest decyzja Komisji Europejskiej o odpowiednim poziomie ochrony dla firm uczestniczących w programie EU–U.S. Data Privacy Framework, a dodatkowo standardowe klauzule umowne zawarte w warunkach Google.

### 9. Prawa Użytkownika
Użytkownik ma prawo: dostępu do swoich danych, ich sprostowania, usunięcia, ograniczenia przetwarzania, przeniesienia, sprzeciwu wobec przetwarzania opartego na uzasadnionym interesie oraz cofnięcia zgody w dowolnej chwili (cofnięcie nie wpływa na zgodność z prawem wcześniejszego przetwarzania).

* **Jak skorzystać:** większość praw Użytkownik wykonuje samodzielnie w Aplikacji i na swoim koncie Google (sekcja 5). W pozostałych sprawach wystarczy wiadomość na adres z sekcji 12. Odpowiedź przychodzi w ciągu miesiąca.
* **Ograniczenie wynikające z braku serwera:** Deweloper nie zna tożsamości Użytkowników i nie potrafi sam powiązać danych w usługach Google z konkretną osobą. Dane analityczne są przypisane do losowego identyfikatora instalacji. Odinstalowanie Aplikacji lub wyczyszczenie jej danych usuwa ten identyfikator z urządzenia, a dane zebrane wcześniej wygasają po okresie wskazanym w sekcji 7.
* **Skarga:** Użytkownik może wnieść skargę do organu nadzorczego w swoim kraju. W Polsce jest nim Prezes Urzędu Ochrony Danych Osobowych (ul. Stawki 2, 00-193 Warszawa, https://uodo.gov.pl).

### 10. Dzieci
Aplikacja jest przeznaczona dla ogółu odbiorców i nie jest kierowana do dzieci poniżej 13 lat. Deweloper nie zbiera świadomie danych dzieci. Jeżeli w kraju Użytkownika zgodę na przetwarzanie danych może wyrazić dopiero osoba starsza (w Polsce — 16 lat), o zgodach opisanych w tej polityce powinien decydować rodzic lub opiekun. Rodzic lub opiekun, który uważa, że dziecko korzysta z Aplikacji bez jego wiedzy, może napisać na adres z sekcji 12.

### 11. Informacje dla Użytkowników z USA
* Deweloper nie sprzedaje danych osobowych za pieniądze.
* Wyświetlanie reklam spersonalizowanych przez Google AdMob może być w niektórych stanach uznawane za „udostępnianie” danych lub reklamę ukierunkowaną. Aby z niej zrezygnować, wystarczy usunąć identyfikator reklamowy: *Ustawienia Androida -> Google -> Reklamy -> Usuń identyfikator reklamowy*.
* Aplikacja nie jest przeglądarką i nie reaguje na sygnały „Do Not Track”.
* Żądania dostępu do danych lub ich usunięcia można kierować na adres z sekcji 12. Skorzystanie z tych praw nie wpływa na sposób, w jaki Aplikacja traktuje Użytkownika.

### 12. Kontakt
W sprawach dotyczących polityki prywatności prosimy o kontakt pod adresem e-mail:
**minigamesforeveryone@gmail.com**

*Wskazówka: słowo „Prywatność” lub „RODO” w temacie wiadomości przyspieszy odpowiedź.*
