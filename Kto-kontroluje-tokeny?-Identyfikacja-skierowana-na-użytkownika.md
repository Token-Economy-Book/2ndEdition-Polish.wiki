> _Sieci Blockchain i podobne księgi rozproszone wykorzystują kryptografię klucza publicznego do identyfikacji wszystkich uczestników sieci. Te systemy tożsamości są jednak niewystarczające dla całego wachlarza możliwych zastosowań Web3. Zdecentralizowane Identyfikatory (DID) w połączeniu ze współdzielonymi księgami mogą zapewnić "zorientowane na użytkownika" rozwiązania tożsamości, które są odpowiednie dla Web3, pozwalając na większą prywatność i kontrolę nad swoimi cyfrowymi aktywami i cyfrowym śladem niż “serwer-centryczne" rozwiązania stosowane w Web2._

_Oßwiadczenie: intencją tego rozdziału jest przedstawienie ogólnego zarysu i rzucenie światła na pilność i znaczenie odpowiednich rozwiązań w zakresie tożsamości cyfrowej jako kluczowego elementu składowego dla Web3. Jednakże temat tożsamości cyfrowej jest znacznie bardziej złożony niż zarysowany w tym rozdziale i nie może być omówiony bardziej szczegółowo, gdyż wykraczałoby to poza zakres tej książki._

Zarządzanie tożsamością odnosi się do procesu, dzięki któremu organizacje, osoby i obiekty mogą być w sposób wiarygodny identyfikowane, uwierzytelniane i certyfikowane. Zaufane usługi tożsamościowe stanowią podstawę zarządzania prawami dostępu w Internecie oraz niezbędny warunek wstępny dla wielu działań społeczno-gospodarczych w ogóle - zarówno w trybie offline, jak i online. Przypadki użycia związane z tożsamością można znaleźć w administracji rządowej (akty urodzenia, krajowe dowody tożsamości, paszporty lub prawa jazdy), edukacji (certyfikaty i licencje), opiece zdrowotnej (osobiste zapisy danych dotyczących zdrowia), handlu elektronicznym, bankowości lub finansach (dane klientów, B2B i pracowników). 

W Internecie Rzeczy (ang. Internet-of-Things) coraz większa liczba obiektów podłączonych do Internetu wymaga również odpowiednich systemów identyfikacji (np. numerów seryjnych). Z punktu widzenia informatyki termin "tożsamość" można sprowadzić do elementów danych związanych z procesem zarządzania tożsamością: "identyfikatora", "uwierzytelnienia" i "poświadczeń". 

**<span style="text-decoration:underline;">Identyfikatory są potrzebne do jednoznacznej identyfikacji osoby</span>**, instytucji lub obiektu. Numer telefonu lub adres e-mail jest z natury unikalny i kwalifikuje się jako identyfikator. Imię i nazwisko osoby niekoniecznie jest niepowtarzalne i nie zawsze kwalifikuje się jako identyfikator. Z drugiej strony, chociaż adres zamieszkania i numer telefonu danej osoby są z natury niepowtarzalne, mogą się zmieniać z upływem czasu. W idealnej sytuacji identyfikator musi być niepowtarzalny i trwały w czasie. Numer ubezpieczenia społecznego, numer paszportu lub numer prawa jazdy mógłby być niepowtarzalnym identyfikatorem osoby, jeżeli nie zmienia się z upływem czasu. To, czy takie identyfikatory są trwałe w czasie, zależy od danego kraju i od tego, czy numery dokumentów wygasają, czy nie. Niepowtarzalne identyfikatory istnieją również w przypadku przedmiotów i firm: numer seryjny jest unikalnym identyfikatorem przedmiotu. Numer rejestracyjny firmy jest unikalnym identyfikatorem organizacji zarobkowej, dzięki czemu władze publiczne wiedzą, jak identyfikować firmy w celu pobierania podatków lub przyznawania dotacji.

**<span style="text-decoration:underline;">Uwierzytelnienie to proces</span>**, dzięki któremu osoba, instytucja lub obiekt mogą udowodnić, że są tym, za kogo się podają. Osoba może uwierzytelnić się poprzez udowodnienie własności przedmiotu (dowód osobisty, portfel sprzętowy, portfel programowy), wiedzy (hasło lub PIN) lub własności osobistej (dane biometryczne, podpis). Często stosuje się kombinację tych systemów. Do uwierzytelnienia osoby, instytucji lub obiektu musi istnieć przynajmniej jedna silna i niezawodna metoda. Biometria jest najsilniejszą formą uwierzytelniania osób. Dowód osobisty jest analogową formą uwierzytelniania, ponieważ zdjęcie i odręczny podpis na dowodzie osobistym są metodami uwierzytelniania. Hasła są cyfrowym odpowiednikiem podpisu odręcznego w obecnym Internecie. Jednak nazwy użytkowników i hasła oraz wszystkie inne dane osobowe są kontrolowane przez w większości prywatne instytucje, takie jak bank, uniwersytet czy Facebook, Twitter i Google. Sieci blockchain i inne rozproszone księgi spopularyzowały bardziej skoncentrowane na użytkowniku systemy tożsamości, stosujące kryptografię z kluczem publicznym jako metodę uwierzytelniania.

**<span style="text-decoration:underline;">Roszczenia i referencje</span>**: tożsamość jest bezużyteczna bez powiązania z identyfikatorem istotnych informacji dotyczących osoby (dane osobowe), instytucji (dane instytucjonalne) lub obiektu (dane obiektowe). Dane osobowe, na przykład, obejmują roszczenia wysuwane przez samą osobę (roszczenie) lub przez inne osoby lub instytucje (dane uwierzytelniające). Takie roszczenia mogą obejmować informacje o tym, kim jestem, gdzie mieszkam, gdzie się urodziłem lub jakie stopnie naukowe ukończyłem z powodzeniem i muszą być poświadczone przez zaufane organy. Dane osobowe mogą również zawierać dodatkowe dane, takie jak historia przeglądania stron internetowych, aktywność w mediach społecznościowych lub geolokalizacja, które są automatycznie uwierzytelniane przez maszyny i również powiązane z identyfikatorem osobistym.

Historycznie, procesy tożsamości, takie jak paszporty, prawa jazdy, karty ubezpieczenia społecznego, czy numery seryjne towarów, były wydawane przez scentralizowane instytucje, takie jak rządy lokalne i krajowe oraz inne zaufane instytucje. Pojawienie się Internetu stworzyło potrzebę stworzenia cyfrowych systemów identyfikacji. Jednakże, obecny Internet nie zapewnia natywnej warstwy tożsamości dla osób, instytucji lub obiektów innych niż węzły operacyjne w sieci komputerów. Problemy takie jak "Czy mogę zaufać mojemu klientowi, że zapłaci swoje rachunki?" lub "Czy mogę zaufać dostawcy usług, że dostarczy mi towar?" nie mogły być rozwiązane przez protokół internetowy. Firmy i instytucje publiczne zaczęły wdrażać rozwiązania obejściowe w warstwie aplikacyjnej Internetu - często z wykorzystaniem wewnętrznych baz danych i kombinacji nazwa użytkownika-hasło - czyli tego typu systemów identyfikacji, które były w użyciu od czasów komputerów mainframe, a przed pojawieniem się Internetu. 


## Tożsamość skoncentrowana na serwerze

Protokół internetowy nie posiada natywnego formatu do zarządzania tożsamością osób, organizacji i obiektów. Rozwiązania zastępcze zostały zbudowane w warstwie aplikacji, wykorzystując wewnętrzne bazy danych (prywatną infrastrukturę) do zarządzania wszystkimi danymi związanymi z procesami zarządzania cyfrową tożsamością. Ze względu na strukturę klient-serwer w Internecie, każdy serwis internetowy - od stron uniwersyteckich po bankowość internetową, media społecznościowe i serwisy e-commerce - udostępnia własną usługę zarządzania tożsamością, co oznacza, że wszystkie dane związane z użytkownikiem są zarządzane przez dostawcę usługi, w jego prywatnej infrastrukturze komputerowej. Wszystkie elementy związane z procesem zarządzania tożsamością - takie jak wydawanie identyfikatora, zapewnienie metody uwierzytelniania, dostarczanie danych uwierzytelniających oraz zarządzanie danymi użytkownika - są scentralizowane. Wynikiem tego jest seria niekompatybilnych zbiorów danych z zastrzeżonymi - i często niekompatybilnymi - usługami zarządzania tożsamością, które spowodowały znaczne koszty i kompromisy, zarówno dla firm, jak i użytkowników, takie jak:

**<span style="text-decoration:underline;">Chaos haseł</span>**: w ciągu dziesięcioleci, wraz ze wzrostem liczby usług internetowych, zarządzanie hasłami stało się chaotycznym zadaniem. Użytkownicy muszą zarządzać setkami nazw i haseł dla każdej aplikacji lub nowej usługi online, w której się rejestrują. Fragmenty ich danych osobowych są rozproszone po całej sieci. W początkach Internetu, każda usługa online wymagała od użytkowników zarejestrowania się za pomocą nazwy użytkownika i hasła w swoich serwisach, podając w razie potrzeby więcej danych. Dziś użytkownicy mogą korzystać z rozwiązań typu "single sign-on" dostarczanych przez firmy takie jak Google, Facebook czy Twitter, z tą różnicą, że te tożsamości mogą być obserwowane i cofane jednostronnie przez danego dostawcę usług w dowolnym momencie, co może mieć kaskadowy efekt blokady wszystkich innych usług, z których korzysta się przy użyciu tego loginu. 

**<span style="text-decoration:underline;">Ochrona przed złymi użytkownikami</span>**: w handlu elektronicznym firmy muszą identyfikować złych użytkowników, którzy mogą zamawiać towary, za które nigdy nie zapłacą, aby zapobiec potencjalnym stratom biznesowym. Ze względu na fragmentaryczny charakter obecnych systemów tożsamości cyfrowej, proces identyfikacji złych użytkowników w celu ochrony przed oszustwami jest kosztownym kosztem ogólnym. "82% firm boryka się z problemem fałszywych użytkowników, a średnio 10% bazy użytkowników organizacji obsługującej strony internetowe będzie fałszywe. Średni koszt detalisty za każdy skradziony rekord zawierający wrażliwe i poufne informacje wynosi 165 dolarów. 15 miliardów dolarów strat od 13.1 miliona konsumentów w 2015 roku to liczba ba same Stany Zjednoczone.”[^1] 

**<span style="text-decoration:underline;">Ochrona danych i koszty opieki</span>**: użytkownicy muszą ufać dostawcom usług, że zachowają integralność i prywatność ich danych. Rosnąca liczba danych osobowych znajduje się pod opieką często prywatnych instytucji, które zarządzają coraz większą ilością danych klientów na swoich prywatnych serwerach, co skutkuje tym, co wielu działaczy na rzecz ochrony prywatności określa mianem "Kapitalizmu Nadzoru" [^2]. Kombinacje nazwa użytkownika-hasło są często narażone na szwank przez wewnętrzne lub zewnętrzne naruszenia danych. Aby złagodzić ten problem, wprowadzono rozwiązania takie jak metody wieloczynnikowego uwierzytelniania. Jednak zarządzanie bezpieczeństwem danych związanych z tożsamością przed kradzieżą lub utratą nadal pozostaje kosztownym i niejednolitym zadaniem. Wraz z pojawieniem się coraz większej liczby przepisów dotyczących ochrony danych, a także w świetle potencjalnych pozwów sądowych i kar rządowych, gromadzenie wrażliwych informacji o użytkownikach i przechowywanie tych danych na serwerach staje się coraz większym ryzykiem biznesowym dla firm.

**<span style="text-decoration:underline;">Możliwość przenoszenia danych</span>**: w zastosowaniach typu Business-to-Business przenoszenie danych jest szczególnie istotne w łańcuchu dostaw towarów i usług w celu przetwarzania pochodzenia towarów i usług oraz zmniejszenia kosztów obsługi dokumentów. W zastosowaniach Business-to-Consumer nowe przepisy, takie jak art. 20 ogólnego rozporządzenia Unii Europejskiej o ochronie danych, przyznają użytkownikom prawo do przenoszenia danych osobowych z jednej firmy do drugiej i zobowiązują firmy do zapewnienia takiej przenośności danych. Jednak w konfiguracji klient-serwer przenoszenie danych do innych instytucji wiąże się z wysokimi kosztami operacyjnymi.

**<span style="text-decoration:underline;">Brak kontroli i suwerenności</span>**: użytkownicy nie mają bezpośredniej kontroli nad tym, co dzieje się z ich danymi i nie wiedzą, czy i komu zostały one przekazane. W zależności od przepisów obowiązujących w danym kraju, użytkownicy usług opartych na Internecie mogą w każdej chwili zostać pozbawieni możliwości korzystania z tych usług (i swoich danych). Ochrona danych zależy od stosowanej etyki biznesowej firmy świadczącej usługi tożsamości, a także podlega jurysdykcji kraju, któremu podlega dana firma. 

**<span style="text-decoration:underline;">Ponowna centralizacja Internetu</span>**: efekty sieci mają tendencję do blokowania klientów i partnerów biznesowych w celu korzystania tylko z jednego dostawcy usług. Weźmy za przykład Amazon lub eBay. Gdy użytkownicy przejdą proces uwierzytelniania w Amazon lub eBay, mają tendencję do pozostania w Amazon lub Ebay, zamiast kupować produkty u innych w sieci. Kupno produktu na stronie internetowej sąsiedniego sklepu wymagałoby przeprowadzenia osobnego procesu uwierzytelniania na stronie internetowej tego sklepu i stworzenia nowej tożsamości (nazwa użytkownika i hasło) wraz z informacjami dotyczącymi płatności, czego wiele osób unika ze względu na czasochłonność tego procesu. Z drugiej strony, im więcej użytkowników mają Amazon i eBay, tym bardziej usługi te stają się atrakcyjne dla sprzedawców i odwrotnie. W wyniku takich ‘efektów sieciowych', wokół tych sieci zaczęła gromadzić się władza. Doprowadziło to do ponownej centralizacji Internetu wokół dostawców platform internetowych, którzy nie tylko zarządzają tożsamością swoich użytkowników, ale także kontrolują wszystkie inne dane związane z użytkownikami. “Cyfrowy ślad" wszystkich użytkowników jest często przechowywany w postaci jawnego tekstu (nie zaszyfrowanego) na serwerach firm i wykorzystywany do eksploracji danych, która tworzy algorytmy rekomendacji, algorytmy reklamowe i inne formy profilowania użytkowników, które generują większe dochody dla tych platform internetowych.

## Historia Cyfrowego Zarządzania Tożsamością

Na przestrzeni dekad, kilka inicjatyw próbowało znaleźć alternatywne rozwiązania dla scentralizowanego zarządzania tożsamością. W 1999 roku "Microsoft Passport" zapoczątkował inicjatywę mającą na celu dostarczenie "federacyjnego rozwiązania tożsamościowego", z którego ludzie mogliby korzystać w różnych usługach internetowych. Głównym założeniem było dostarczenie usługi tożsamości online, która łagodziłaby chaos haseł wśród użytkowników. Jednak rozwiązanie to stawiało Microsoft w centrum federacji. Sun Microsoft zainicjował w 2001 roku "Liberty Alliance" jako rozwiązanie bardziej rozproszone, w którym kontrola nad cyfrowymi tożsamościami została podzielona pomiędzy kilka instytucji, ale dane osobowe nadal pozostawały w gestii poszczególnych serwisów. W 2001 r. organizacja "Identity Commons" zaczęła konsolidować wszystkie prace nad cyfrową tożsamością, skupiając się na decentralizacji, co ostatecznie doprowadziło do powstania "Internet Identity Workshop" w 2005 r. Społeczność programistów open-source zaczęła pracować nad alternatywnymi koncepcjami, takimi jak "OpenID", które przeciwstawiały model “serwer-centryczny” modelowi “użytkownik-centryczny", w którym osoby fizyczne mogły kontrolować swoją tożsamość za pomocą własnej nazwy domeny i wypełniać własny magazyn danych danymi osobowymi, które mogły być udostępniane innym organizacjom za zgodą danej osoby. Rozwiązania te nie były jednak zbyt przyjazne dla użytkownika i wymagały pewnej wiedzy technicznej. 

W międzyczasie, firmy takie jak Facebook zaadoptowały ideę "OpenID", ale zapewniły lepszą użyteczność, co było jednym z powodów, dla których "Facebook Connect" odniósł większy sukces niż "OpenID" około 2008 roku. Każdy mógł użyć swojej tożsamości na Facebooku, aby zapisać się do innych usług internetowych, które mogły teraz korzystać z API Facebooka zamiast zarządzać własnymi tożsamościami. Było to bardzo przydatne dla mniejszych startupów internetowych, które mogły zaoszczędzić na kosztach zarządzania tożsamością, a także dla użytkowników, którzy mogli zaoszczędzić czas i ból głowy związany z zarządzaniem hasłami. Wkrótce Google, Amazon, Apple i Twitter zaczęły dostarczać podobne “serwer-centryczne" rozwiązania tożsamości - wszystkie te firmy kontrolują dziś większość rynku tożsamości online. Obejmuje to również historię przeglądania stron internetowych, zachowania w mediach społecznościowych i lokalizacje geograficzne ich użytkowników. 

W międzyczasie coraz więcej inicjatyw kontynuowało pracę nad ideą bardziej "zorientowanych na użytkownika" rozwiązań tożsamościowych, takich jak inicjatywa Web-of-Trust, która miała swoje korzenie w ruchu Pretty Good Privacy (PGP). Zaproponowali oni wykorzystanie kryptografii asymetrycznej, w której każdy mógłby być weryfikatorem tożsamości. Niestety, obie inicjatywy koncentrowały się na adresach e-mail jako identyfikatorach, co oznaczało, że nadal były zależne od instytucji takich jak ICANN [^3], które wydawały nazwy domen, na których opierają się te adresy e-mail. Z wielu powodów, PGP nigdy nie zostało szeroko przyjęte.  

Lata później, osoby takie jak Christopher Allen i inicjatywy takie jak Rebooting-the-Web-of-Trust podchwyciły te wysiłki, szczególnie po pojawieniu się sieci blockchain i umożliwieniu wykorzystania kryptografii klucza publicznego do pseudoanonimowej identyfikacji bez łączenia tożsamości z adresem e-mail. Pojawienie się sieci blockchain i innych współdzielonych ksiąg zapisu stanowiło naturalną kontynuację wcześniejszych wysiłków decentralizacyjnych. Christopher Allen i inne osoby podniosły dyskusję na temat zarządzania tożsamością na poziom polityczny i zaproponowały koncepcję "Self-Sovereign Identity", rodzaj systemu zarządzania tożsamością zorientowanego na użytkownika, który musi spełniać szereg zasad przewodnich:

**<span style="text-decoration:underline;">Dostęp i kontrola</span>**: bezpośrednia kontrola nad swoimi danymi osobowymi, gdzie użytkownicy są ostatecznym zarządzającym i mają kontrolę nad poziomem anonimowości swoich danych. 

**<span style="text-decoration:underline;">Przejrzystość i interoperacyjność</span>**: algorytmy zarządzające danymi związanymi z tożsamością powinny być przejrzyste, otwarte i niezależne od jakiejkolwiek konkretnej infrastruktury. Dane związane z tożsamością muszą mieć długi okres przechowywania i najlepiej, żeby “żyły” wiecznie lub przynajmniej tak długo, jak życzy sobie tego użytkownik. 

**<span style="text-decoration:underline;">Możliwość przenoszenia</span>**: dane związane z tożsamością muszą być przenośne do innych usług, w przeciwnym razie podlegają cenzurze lub kontroli. Przenośne tożsamości gwarantują, że użytkownicy zachowują kontrolę nad swoją tożsamością niezależnie od usług, z których korzystają. 

**<span style="text-decoration:underline;">Zgoda i minimalizacja</span>**: użytkownicy muszą w każdym momencie wyrazić zgodę na dostęp osób trzecich do swoich danych osobowych. Ponadto, w przypadku ujawnienia danych osobowych, ujawnienie to powinno dotyczyć jedynie minimalnej ilości niezbędnych danych.

W swoim manifeście Allen podkreślił delikatną równowagę między prawem do prywatności a koniecznością ujawnienia pewnych informacji dla bezpieczeństwa całej sieci ludzi. Ostrzegł, że zasady te mogą być mieczem obosiecznym, wykorzystywanym zarówno do korzystnych, jak i złych celów, i stwierdził, że system tożsamości musi równoważyć przejrzystość, sprawiedliwość i wspieranie wspólnych interesów grupy, a jednocześnie gwarantować ochronę jednostki. Takie dyskusje nie są jednak nowe i były przedmiotem nauk politycznych, jak również wielowiekowych debat, które były rozwiązywane w różnym stopniu w zależności od reżimu politycznego i praw rządzących w danym państwie narodowym. Równowaga między prywatnością jednostki a interesem publicznym była - i nadal jest - tematem prawa konstytucyjnego w wielu krajach demokratycznych, podlegającym regulacji wokół "tajemnicy korespondencji" lub "świętości domu" (czytaj więcej: Część 3 - Żetony prywatności).

Wyżej wymienione zasady zostały uwzględnione w szeregu inicjatyw i grupach roboczych zajmujących się tożsamością zorientowaną na użytkownika, takich jak "Social Linked Data", "Rebooting the Web of Trust", "WebIDs", a ostatnio "W3C Working Group on Decentralized Identifiers (DIDs)". 

Celem wszystkich tych inicjatyw było zapewnienie międzynarodowych otwartych standardów, które oddzielają proces wydawania poświadczenia i oznaczania roszczenia od weryfikacji tych roszczeń w zbiorze podmiotów, co usuwa wiele problemów, z którymi boryka się rozwiązanie skoncentrowane na serwerze. 

***
![History of Identities](https://github.com/sherminvo/TokenEconomyBook/blob/main/imgs/30_HistoryOfIdentities.png) 
***

##  Tożsamość skoncentrowana na użytkowniku przy użyciu DID

Sieci blockchain oferują obecnie jedynie minimalny zestaw atrybutów tożsamości, które nie są wystarczające dla wielu społeczno-ekonomicznych interakcji w sieci. Jednakże, jeśli księga jest prawidłowo skonfigurowana, może oferować najważniejsze elementy dla systemu zarządzania tożsamością skoncentrowanego na użytkowniku i zachowującego prywatność, zapewniając mniejsze ‘tarcia’ i niższe koszty dla wszystkich zaangażowanych. Zdecentralizowane Identyfikatory (DID) w połączeniu z księgami współzarządzanymi pozwalają na bardziej zaawansowane systemy zarządzania tożsamością.

Zdecentralizowany Identyfikator (DID) jest publicznym i pseudo anonimowym unikalnym cyfrowym identyfikatorem osoby, firmy lub obiektu, który zapewnia osobistą kontrolę nad tożsamością cyfrową bez potrzeby korzystania ze scentralizowanych instytucji zarządzających tymi identyfikatorami. Aby zagwarantować niezależność od scentralizowanych rejestrów, identyfikatory DID muszą posiadać pewne właściwości. Muszą być stałe, aby nie mogły być przypisane do innych podmiotów przez osobę sprawującą nad nimi kontrolę. Muszą być zrozumiałe, aby każdy wiedział, jak współdziałać z podmiotem identyfikowanym przez DID, i muszą być weryfikowalne kryptograficznie.

Infrastruktura klucza publicznego, nieodłącznie związana z księgami współdzielonymi, pozwala na rejestrację DID wszystkich zaangażowanych podmiotów w sposób publicznie weryfikowalny. Każdy użytkownik może utworzyć i zarejestrować DID podczas aktywacji nowego portfela blockchain, który tworzy parę kluczy: prywatny i publiczny. Każdy DID powinien być powiązany z potwierdzeniami, które są wydawane przez inne osoby i instytucje poświadczające określone cechy dla właściciela tożsamości (oświadczenia, które składają o sobie), takie jak imię i nazwisko, adres, e-mail, wiek, istniejące dyplomy lub inne poświadczenia, prawo jazdy. 

Portfel jest cyfrowym odpowiednikiem fizycznego portfela, który - poza przechowywaniem gotówki - pełni również funkcję pojemnika na dokumenty tożsamości, takie jak prawo jazdy, karta bankowa, karnet na siłownię, krajowy dowód osobisty, karta ubezpieczenia społecznego czy karty lojalnościowe. Portfel Web3 może być używany do zarządzania wszystkimi kryptograficznie zabezpieczonymi cyfrowymi danymi uwierzytelniającymi, które inni wydali na twój temat, tokenowymi danymi uwierzytelniającymi, które reprezentują cyfrową wersję twojego prawa jazdy, karty bankowej, członkostwa w siłowni, krajowego dowodu tożsamości, karty ubezpieczenia społecznego, kart lojalnościowych, itp. Tak jak otwierasz swój portfel, aby pokazać dowód osobisty, tak i musisz aktywować swój portfel w Web3, aby ujawnić swoje cyfrowe dane uwierzytelniające osobom trzecim (używając hasła). Nikt nie może zobaczyć zawartości twojego portfela Web3 bez Twojej zgody. Zawartość portfela pozostaje ukryta, dopóki nie zdecydujesz się czegoś ujawnić.  Uczestnicy  w takiej konfiguracji to:

**<span style="text-decoration:underline;">Wystawcy tożsamości</span>**: zaufane instytucje, takie jak samorządy lokalne, uniwersytety oraz inne instytucje publiczne i prywatne, a w niektórych przypadkach nawet osoby prywatne. Ci wystawcy tożsamości mogą dostarczyć dane uwierzytelniające właściciela tożsamości (takie jak imię i nazwisko, wiek i data urodzenia) oraz poświadczyć ważność danych osobowych. 

**<span style="text-decoration:underline;">Właściciele tożsamości</span>**: zarządzają zaświadczeniami, które zostały wydane przez wyżej wymienione strony trzecie, w swoim własnym portfelu Web3 i mogą ich używać w dowolnym momencie w celu potwierdzenia oświadczeń dotyczących ich tożsamości wobec innej strony trzeciej. 

**<span style="text-decoration:underline;">Weryfikatorzy tożsamości</span>**: to strony trzecie, które świadczą usługi po zweryfikowaniu pewnych atrybutów związanych z tożsamością. Na przykład, jeśli istnieje ograniczenie wiekowe na zakup alkoholu lub oglądanie filmu, weryfikator tożsamości (sklep lub kino) może potwierdzić podpis rządu, który wydał i poświadczył to poświadczenie. 

***
![User-Centric Identities](https://github.com/sherminvo/TokenEconomyBook/blob/main/imgs/29_UserCentricIdentities.png) 
***

Zaświadczenia są podpisywane przez ich wystawców przy użyciu kryptografii klucza publicznego. Po podpisaniu przez wystawcę, dane uwierzytelniające mogą być zarządzane przez właściciela tożsamości do składania oświadczeń/żądań, po prostu za pomocą portfela. 

Właściciele tożsamości używają swojego portfela, aby ujawnić, które dane chcą udostępnić światu zewnętrznemu. To oni decydują i kontrolują nie tylko to, komu chcą udostępnić swoje dane, ale także kiedy te dane udostępnić. Aby to zrobić, muszą poświadczyć w sieci zgodę na udostępnianie wybranych danych uprawnionym instytucjom. 

Zarówno wystawcy, jak i właściciele tożsamości muszą być zarejestrowani w księdze publicznej wraz ze swoimi numerami DID. W takim układzie księgi współdzielone mogą być wykorzystywane do poświadczania autentyczności danych i poświadczeń, rejestrując jedynie pośrednie "wskaźniki" na potrzeby weryfikacji. Współdzielone księgi mogą być wykorzystywane jako publiczna infrastruktura ułatwiająca weryfikację danych związanych z tożsamością. Każda osoba w sieci blockchain może teraz sprawdzić, czy roszczenie złożone przez właściciela tożsamości jest ważne i które instytucje poświadczyły ważność roszczenia, bez konieczności ujawniania samych danych.

Parowanie klucza prywatnego z identyfikatorem DID pozwala właścicielowi tożsamości stworzyć na przykład kod QR, który reprezentuje ten zweryfikowany identyfikator. Skanując kod QR, usługodawca może teraz przepuścić dane przez sieć blockchain lub podobną księgę rozproszoną i sprawdzić, czy poświadczenie jest powiązane z DID danej osoby. Klucz publiczny jest używany do poświadczania autentyczności podpisu organu wydającego związanego z poświadczeniem. Jeśli poświadczenie i DID się zgadzają, dostęp jest przyznawany, a osoba może się kwalifikować do zakupu alkoholu, wypożyczenia samochodu itp. Oprócz takich poświadczeń, wszelkie inne dane mogą być również powiązane z DID i bezpośrednio kontrolowane przez właściciela tożsamości poprzez oprogramowanie portfela. Przykładami takich "niepotwierdzonych" danych są historie przeglądania stron internetowych lub wpisy w mediach społecznościowych. W takim układzie nie można by już polegać na zewnętrznych dostawcach tożsamości cyfrowej, takich jak Google czy Facebook. Przeglądarka “Brave" jest praktycznym przykładem na to, jak portfel Web3 pozwala na bezpośrednią kontrolę nad swoim cyfrowym śladem (czytaj więcej: Część 4 - Podstawowy Token Uwagi). 

Rejestry cofnięć dają wydawcom tożsamości możliwość cofnięcia roszczenia, ponieważ niektóre dane związane z tożsamością mogą się zmieniać z upływem czasu. Dane osobowe, takie jak adres, stan cywilny i liczba dzieci, mogą z czasem ulegać zmianie i dlatego muszą być aktualizowane.

Oddzielenie procesu (i) wydawania poświadczenia, (ii) składania wniosku oraz (iii) uwierzytelniania tych wniosków względem poświadczeń jest kluczowe dla konfiguracji zorientowanej na użytkownika. Można to postrzegać jako system kontroli i równowagi w gospodarce opartej na danych, który gwarantuje poziom autonomii i prywatności w odniesieniu do naszego cyfrowego śladu i jest bardzo przeciwstawny do tego, jak obecnie skonstruowany jest Internet.

KERI (Key Event Receipt Infrastructure) to nowatorska technologia - rodzaj sieci konsensusu - która pozwala na przeniesienie pewnych funkcji zdecentralizowanych systemów zarządzania tożsamością poza łańcuch na inną warstwę i zminimalizowanie roli współdzielonej księgi. Celem jest zapewnienie prostego, wymierzalnego, bardziej modułowego systemu zarządzania tożsamością, który jest bardziej inter-operacyjny w różnych sieciach blockchain i innych współdzielonych księgach. Jest on obecnie przyjmowany przez wielu uczestników w przestrzeni tożsamości zorientowanej na użytkownika i wykazuje duży potencjał do działania jako katalizator dla tożsamości użytkownik-centrycznej

## Perspektywy

Rozwiązania tożsamości użytkownik-centryczne, oparte na współdzielonych księgach i DID, mogą zmienić oblicze branży tożsamości. Mogą one zwiększyć wydajność operacyjną dzięki audytowi “od ręki” i bezpośredniemu dostępowi do danych w czasie rzeczywistym, jednocześnie redukując koszty. Jeśli są prawidłowo skonfigurowane, zapewniają większe bezpieczeństwo danych i ochronę przed osobami podszywającymi się pod inne osoby, a także zapewniają bardziej efektywną zgodność z przepisami, dając większą kontrolę właścicielom danych. Rozwiązania tożsamościowe zorientowane na użytkownika mogą zapewnić możliwość przenoszenia danych, dzięki czemu osoby fizyczne i instytucje mogą łatwo ponownie wykorzystać dane uwierzytelniające w celu ponownego zweryfikowania się na potrzeby nowych usług. Dla firm może to oznaczać redukcję kosztów i czasu związanego z przyjmowaniem i rezygnacją klientów, a także ogólnych kosztów alternatywnych związanych z pełnym procesem identyfikacji klienta (Know-Your-Customer).

Do przechowywania danych osobowych, rozwiązania tożsamości zorientowane na użytkownika mogą wykorzystywać albo osobiste magazyny danych albo współdzielone sieci przechowywania plików. Dane uwierzytelniające mogą być przechowywane bezpośrednio na urządzeniu użytkownika lub bezpiecznie w prywatnym magazynie tożsamości lub centrum tożsamości, takim jak "TrustGraph" lub "3Box". Mniej wrażliwe na prywatność dane mogą być zbiorczo zarządzane przez współdzielone sieci przechowywania plików, takie jak "InterPlanetary File System" (IPFS) lub "OrbitDB", aby zredukować przechowywanie niepotrzebnych już danych i zredukować proces pośredniczenia w zarządzaniu tożsamością. W obu systemach dane są projektowane na użytkownika, dzięki czemu są bardziej interoperacyjne w ramach wielu dostawców usług, którzy mogą wykorzystywać ten sam zestaw informacji do różnych celów. Dane użytkownika nie są przypisane do jednej platformy.

Podczas gdy niektóre formy kryptografii opartej na dowodzie zerowej wiedzy (ang. “Zero-Knowledge Proofs”) są już stosowane w rozwiązaniach tożsamości zorientowanych na użytkownika, istnieje więcej miejsca na udoskonalenie jeszcze silniejszych narzędzi kryptograficznych chroniących prywatność. Szereg sieci Web3 już pracuje nad włączeniem do rozproszonych ksiąg mechanizmów kryptograficznych bardziej chroniących prywatność, takich jak "Zero-Knowledge Proofs", wdrożonych przez "Zcash" lub "Ring Signatures", wdrożonych przez "Monero", lub do wykonywania obliczeń na zaszyfrowanych informacjach przy użyciu "Secure-Multi-Party-Computation" (czytaj więcej: Część 3 - Privacy Tokens). 

KERI może być także w tym aspekcie “game-changerem” czyli tym, który zmieni tor całej rozgrywki.

Jednym z najciekawszych przyszłych przypadków użycia będzie cyfrowa identyfikacja obiektów. Obecnie większość urządzeń Internetu Rzeczy (IoT) nie ma możliwości bezpiecznego zarządzania cyfrową tożsamością i dostępem. Numer seryjny zasilany przez DID może sprawić, że każdy obiekt w sieci Web3 będzie mógł mieć swój adresowany. Gdy zaczniemy znakować obiekty za pomocą minikomputerów (akceleratorów kryptograficznych), które są dostarczane z numerem seryjnym zasilanym przez DID i komunikują się z siecią księgi współdzielonej, każdy obiekt w łańcuchu dostaw może udowodnić własność i zaświadczenia innym w sieci za pomocą dowodów kryptograficznych. Obiekty, które posiadają własną, unikalną tożsamość Web3 i portfel Web3 mogą stać się autonomicznymi i godnymi zaufania podmiotami gospodarczymi. Takie "cyber-fizyczne połączenie" pomiędzy obiektami i DID pozwala na efektywne śledzenie produktów i wymianę danych na temat pochodzenia towarów i usług pomiędzy producentami i konsumentami. 

Wybrane rozwiązania tożsamościowe oparte na Web3 to: “[Ageify](https://age-ify.com/),” “[Civic](https://www.civic.com/),” “[Edge](https://edge.app/),” “[Hu-manity.co](http://hu-manity.co/),”  “[Jolocom](https://jolocom.io/),” “[Keyp](https://keyp.io/),” “[Madana](https://www.madana.io/),” “[Metadium](https://www.metadium.com/),” “[NewBanking Identity](https://newbanking.com/),”“[ObjectTech](https://www.objecttechgroup.com/),” “[THEKEY](https://www.thekey.vip/#/homePage),” “[Trusti,”](https://trusti.com/) “[PeerMountain](https://www.peermountain.com/),” “[REMME](https://remme.io/),” “[Riddle & Code](https://www.riddleandcode.com/),” “[Spherity](https://spherity.com/),” “[uPort](https://www.uport.me/),”“[UniquID](https://uniquid.com/),” “[ValidatedID](https://www.validatedid.com/),” i “[WoTT](https://www.wott.io/).” 



### Podsumowanie rozdziału

> Historycznie, procesy tożsamości, takie jak paszporty, prawa jazdy, karty ubezpieczenia społecznego, czy numery seryjne towarów, były wydawane przez scentralizowane instytucje, takie jak rządy lokalne i krajowe oraz inne zaufane instytucje. Pojawienie się Internetu stworzyło potrzebę stworzenia cyfrowych systemów identyfikacji.

> Z punktu widzenia informatyki, termin "tożsamość" można sprowadzić do elementów danych związanych z procesem zarządzania tożsamością: "identyfikatora", "uwierzytelnienia" i "zaświadczeń".

> Identyfikatory są potrzebne do jednoznacznego zidentyfikowania osoby, instytucji lub obiektu. Identyfikator musi być unikalny i trwały w czasie.

> Uwierzytelnienie to proces, dzięki któremu osoba, instytucja lub obiekt może udowodnić, że jest tym, za kogo się podaje. Osoba może uwierzytelnić się poprzez udowodnienie własności obiektu (dowód osobisty, portfel sprzętowy, portfel programowy), wiedzy (hasło lub PIN) lub własności osobistej (dane biometryczne, podpis). Często stosuje się kombinację tych systemów. 

> Tożsamość jest bezużyteczna bez powiązania z identyfikatorem danych związanych z osobą (dane osobowe), instytucją (dane instytucjonalne) lub obiektem (dane obiektowe).

> Obecny Internet został zbudowany wokół łączenia urządzeń, a nie ludzi. Internet nie zapewnia natywnej warstwy tożsamości dla osób, instytucji lub obiektów innych niż węzły operacyjne w sieci komputerów. Rozwiązania zastępcze zostały zbudowane na warstwie aplikacji, wykorzystując wewnętrzne bazy danych (prywatną infrastrukturę) do zarządzania wszystkimi danymi związanymi z procesami zarządzania cyfrową tożsamością. Wszystkie dane związane z użytkownikiem są zarządzane przez dostawcę usługi, na jego prywatnej infrastrukturze serwerowej, dzięki czemu wszystkie elementy związane z procesem zarządzania tożsamością są scentralizowane.

> Te zbiory danych i własnościowe rozwiązania w zakresie tożsamości spowodowały znaczne koszty i kompromisy, zarówno dla firm, jak i użytkowników, takie jak (i) chaos haseł, (ii) ochrona przed złymi aktorami, (iii) ochrona danych i koszty przechowywania, (iv) możliwość przenoszenia danych, (v) brak kontroli i suwerenności nad danymi oraz (vi) ponowna centralizacja Internetu.

> Sieci blockchain i podobne księgi rozproszone wykorzystują kryptografię klucza publicznego do identyfikacji wszystkich uczestników sieci, ale są one niewystarczające dla dobrze prosperującej gospodarki opartej na tokenach. Jednakże, w połączeniu z DID, mogą one zaoferować krytyczne komponenty dla bardziej "skoncentrowanych na użytkowniku" rozwiązań tożsamościowych, które są odpowiednie dla Web3 i zapewniają więcej prywatności i kontroli niż "skoncentrowane na serwerze" rozwiązania stosowane w Web2.  \

> Proces tożsamości skoncentrowany na użytkowniku wymaga udziału trzech podmiotów: (i) wystawców tożsamości, (ii) właścicieli tożsamości oraz (iii) weryfikatorów tożsamości. W przypadku prawidłowej konfiguracji, każdy w sieci blockchain może sprawdzić, czy dana informacja (zaświadczenie) jest ważna i jakie instytucje poświadczyły ważność danych, bez ujawniania samych danych.  \

> Podczas gdy zwykłe dane tekstowe nigdy nie powinny być przechowywane w publicznej księdze, chroniący prywatność system zarządzania tożsamością może wykorzystać współdzielone księgi, aby umożliwić osobie udowodnienie, że jej dane związane z tożsamością osobistą spełniają określone wymagania bez ujawniania rzeczywistych danych. W takim układzie, współdzielone księgi mogą być używane do poświadczania autentyczności danych i poświadczeń, rejestrując jedynie pośrednie "wskaźniki" do celów weryfikacji.

> Użytkownik może utworzyć i zarejestrować DID podczas aktywacji portfela blockchain, który tworzy parę kluczy: prywatnego i publicznego. Kryptografia klucza publicznego jest używana do uwierzytelniania i szyfrowania. Tylko klucz prywatny może potwierdzić tożsamość użytkownika. Klucz prywatny działa jako twój osobisty szyfr na portfelu.

> Każdy DID może być powiązany z poświadczeniami (weryfikowalnymi referencjami), które są wydawane przez inne osoby i instytucje poświadczające określone cechy właściciela tożsamości, takie jak imię i nazwisko, adres, e-mail, wiek, istniejące dyplomy lub inne certyfikaty, takie jak prawo jazdy. Dane uwierzytelniające są podpisywane przez ich wystawców przy użyciu kryptografii klucza publicznego. Po podpisaniu przez wystawcę, dane uwierzytelniające mogą być zarządzane za pomocą portfela właściciela tożsamości bezpośrednio.

> Oddzielenie "identyfikatora", "uwierzytelnienia" i "danych" jest kluczowe dla konfiguracji użytkownik-centrycznej. Można to postrzegać jako system kontroli i równowagi w gospodarce opartej na danych, który gwarantuje poziom autonomii i prywatności w odniesieniu do naszego cyfrowego śladu i jest bardzo przeciwstawny w stosunku do tego, jak Internet jest skonfigurowany dzisiaj. Wykorzystanie publicznej infrastruktury, takiej jak zbiorowo utrzymywana księga, jako unikalnego źródła prawdy, przy jednoczesnym podziale ról w procesie zarządzania identyfikacją, sprawia, że systemy zarządzania tożsamością skoncentrowane na użytkowniku są "zdecentralizowane."

> Portfel działa jako osobista przechowalnia, który pozwala użytkownikowi kontrolować swoją cyfrową tożsamość. Portfel jest cyfrowym odpowiednikiem fizycznego portfela, który zazwyczaj działa jako przechowalnia na wszystkie Twoje dokumenty tożsamości, takie jak prawo jazdy, karta bankowa, członkostwo w siłowni, krajowy dowód osobisty, karta ubezpieczenia społecznego lub karty lojalnościowe, itp.

> Tak jak otwierasz swój portfel, aby pokazać swój dowód osobisty, to musisz aktywować swój portfel Web3, aby ujawnić swoje cyfrowe dane uwierzytelniające osobom trzecim (używając hasła). Nikt nie może zobaczyć zawartości twojego portfela Web3 bez twojej zgody. To Ty decydujesz, komu chcesz udostępnić swoje dane uwierzytelniające. Zawartość portfela pozostaje ukryta, dopóki nie zdecydujesz się czegoś ujawnić. Cyfrowy portfel jest przenośny, jako dedykowane urządzenie sprzętowe, lub aplikacja w telefonie komórkowym lub notebooku. 



### Referencja Rozdziału i Dalsze Czytanie
_* Allan, Christoper: “The Path to Self-Sovereign Identity,” March 1 2017, [https://github.com/ChristopherA/self-sovereign-identity/blob/master/ThePathToSelf-SovereignIdentity.md](https://github.com/ChristopherA/self-sovereign-identity/blob/master/ThePathToSelf-SovereignIdentity.md)_

_* Ellison,[ ](http://irl.cs.ucla.edu/index.html)Carl: “Establishing Identity without Certification Authority,” 1996, [https://irl.cs.ucla.edu/index.html](https://irl.cs.ucla.edu/index.html) _

_* Feisthammel, Patrick: “[Pretty good Privacy, PGP](https://www.rubin.ch/pgp/weboftrust.en.html), Web of Trust,” Oct 7 2004, [https://www.rubin.ch/pgp/weboftrust.en.html](https://www.rubin.ch/pgp/weboftrust.en.html)_

_* Jordan, Ken; Hauser, Jan; Foster, Steven: “The Augmented Social Network,” White paper, 2000, [https://firstmonday.org/ojs/index.php/fm/article/view/1068/988](https://firstmonday.org/ojs/index.php/fm/article/view/1068/988) _

_* Kameron, Kim: “The Laws of Identity,” March 2007, [https://docs.microsoft.com/en-us/previous-versions/dotnet/articles/ms996456(v=msdn.10)?redirectedfrom=MSDN](https://docs.microsoft.com/en-us/previous-versions/dotnet/articles/ms996456(v=msdn.10)?redirectedfrom=MSDN)_

_* Kütt, Andres: "MyData Webinar #5: Identity in the Digital Era," Mydata Global, Youtube Video, retrieved from: [https://www.youtube.com/watch?v=XjzJeys7PvM&fbclid=IwAR0qMDGYuZVk0c6aDHOX46AdFQMGdsI24SSZ6-lMfj7XZY-TrbkbT5LFlqk](https://www.youtube.com/watch?v=XjzJeys7PvM&fbclid=IwAR0qMDGYuZVk0c6aDHOX46AdFQMGdsI24SSZ6-lMfj7XZY-TrbkbT5LFlqk)_

_* Many authors: “[Rebooting the Web of Trust](http://www.weboftrust.info/papers.html),” Papers and Specs, [http://www.weboftrust.info/papers.html](http://www.weboftrust.info/papers.html)_

_* Many authors: “Charta for Digital Human Rights,” Version: 01.12.2016 Unofficial English translation of the German original text, published by ZEIT-Stiftung Ebelin und Gerd Bucerius [https://digitalcharta.eu/wp-content/uploads/2016/12/Digital-Charta-EN.pdf](https://digitalcharta.eu/wp-content/uploads/2016/12/Digital-Charta-EN.pdf)_

_* Many authors: “Self-sovereign Identity A position paper on blockchain enabled identity and the road ahead,”  October 23 2018, Identity Working Group of the German Blockchain Association, [https://www.bundesblock.de/wp-content/uploads/2019/01/ssi-paper.pdf](https://www.bundesblock.de/wp-content/uploads/2019/01/ssi-paper.pdf)_

_* Many authors: “The Respect Trust Framework, “ Version 2.1,  Feb 2016,  [https://oixnet.org/wp-content/uploads/2016/02/respect-trust-framework-v2-1.pdf](https://oixnet.org/wp-content/uploads/2016/02/respect-trust-framework-v2-1.pdf)_

_* Marlinspike, Moxie: “Sovereign Source Authority,” Moxytongue, Feb 2012, [https://www.moxytongue.com/2012/02/what-is-sovereign-source-authority.html](https://www.moxytongue.com/2012/02/what-is-sovereign-source-authority.html)_

_* Miller, Ron: "[The Promise of managing identities on the blockchain](https://techcrunch.com/2017/09/10/the-promise-of-managing-identity-on-the-blockchain/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_recent_activity_details_all%3BknkLT7NkR5Cex9bx3zogKg%3D%3D),” Sep 10, 2017, [https://techcrunch.com/2017/09/10/the-promise-of-managing-identity-on-the-blockchain/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_recent_activity_details_all%3BknkLT7NkR5Cex9bx3zogKg%3D%3D&guccounter=1](https://techcrunch.com/2017/09/10/the-promise-of-managing-identity-on-the-blockchain/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_recent_activity_details_all%3BknkLT7NkR5Cex9bx3zogKg%3D%3D&guccounter=1)_

_* Mire, Sam: “Blockchain Research Technologies Blockchain For Identity Management: 7 Possible Use Cases” Dec 5 2018, [https://www.disruptordaily.com/blockchain-use-cases-identity-management/](https://www.disruptordaily.com/blockchain-use-cases-identity-management/)_

_* N.N.: “Enterprise Ethereum Blockchain in Digital Identity,” Consensys website, [https://consensys.net/blockchain-use-cases/digital-identity/#usecases](https://consensys.net/blockchain-use-cases/digital-identity/#usecases)_

_* N.N.: “Identity Management with Blockchain: The Definitive Guide (2020 Update),”  TYKN website: [https://tykn.tech/identity-management-blockchain/](https://tykn.tech/identity-management-blockchain/)_

_* Preukschat, Alex; Reed , Drummond: "Self-Sovereign Identity Decentralized Digital Identity and Verifiable Credentials" MEAP began December 2019  Publication in January 2021 (estimated) ISBN 9781617296598  300 pages (estimated), electronically retrieved from:[https://www.manning.com/books/self-sovereign-identity](https://www.manning.com/books/self-sovereign-identity)_

_* Reed, Drummond; Tobin, Andrew: “[Sovereign White Paper](https://sovrin.org/wp-content/uploads/2017/07/The-Inevitable-Rise-of-Self-Sovereign-Identity.pdf),” Sept 29 2016, [https://sovrin.org/wp-content/uploads/2017/07/The-Inevitable-Rise-of-Self-Sovereign-Identity.pdf](https://sovrin.org/wp-content/uploads/2017/07/The-Inevitable-Rise-of-Self-Sovereign-Identity.pdf)_

_* Reed, Drummond; Sabadello, Markus: "Chapter 8 Decentralized identifiers" in Self Sovereign Identity, retrieved from on October 27, 2020: in [https://livebook.manning.com/book/self-sovereign-identity/chapter-8](https://livebook.manning.com/book/self-sovereign-identity/chapter-8)_
_* Ruff, Timothy: "When Explaining SSI, Start with the Wallet," Apr 21 2020, [https://medium.com/@rufftimo/when-explaining-ssi-start-with-the-wallet-bee5d2af6696](https://medium.com/@rufftimo/when-explaining-ssi-start-with-the-wallet-bee5d2af6696)_

_* Sabadello, Markus: “Human Rights in the Information Society,” 2011, [https://danubetech.com/download/Human-Rights-in-the-Information-Society.pdf](https://danubetech.com/download/Human-Rights-in-the-Information-Society.pdf)_

_* Shea, Michael;Smith, Samuel M.; Stöcker,Carsten, Caballero, Juan; Condon, Matt G.: “Decentralized Identity as a Meta-platform: How Cooperation Beats Aggregation a white paper from Rebooting the Web of Trust IX, [https://nbviewer.jupyter.org/github/WebOfTrustInfo/rwot9-prague/blob/master/final-documents/CooperationBeatsAggregation.pdf](https://github.com/SmithSamuelM/rwot9-prague.githttps://nbviewer.jupyter.org/github/WebOfTrustInfo/rwot9-prague/blob/master/final-documents/CooperationBeatsAggregation.pdf)_

_* Spike, Marlin: “Self Sovereign Identity, how the term has evolved,” Feb 2016, [https://www.moxytongue.com/2016/02/self-sovereign-identity.html](https://www.moxytongue.com/2016/02/self-sovereign-identity.html)_

_* Smith, Samuel M.: "Key Event Receipt Infrastructure (KERI)", Cornell University, retrieved from: [https://arxiv.org/abs/1907.02143](https://arxiv.org/abs/1907.02143)_

_* Smolenski, Natalie: ”The EU General Data Protection Regulation and the Blockchain,” Aug 2 2017, [https://medium.com/learning-machine-blog/the-eu-general-data-protection-regulation-and-the-blockchain-1f1d20d24951](https://medium.com/learning-machine-blog/the-eu-general-data-protection-regulation-and-the-blockchain-1f1d20d24951)_

_* Stöcker, Carsten: “The Economic Value of Decentralized Identity — Part 2 Reimagining the economics of trust and reputation,” Mar 11 2020, [https://medium.com/spherity/the-economic-value-of-decentralized-identity-part-2-733aa977eaf8](https://medium.com/spherity/the-economic-value-of-decentralized-identity-part-2-733aa977eaf8)_

_* Stöcker, Carsten: “Spherity’s Identity Tech Predictions for the decade of the 2020’s — Part 1,” Jan 16 2020 [https://medium.com/spherity/spheritys-identity-tech-predictions-for-the-decade-of-the-2020-s-part-1-410bc9b48be4](https://medium.com/spherity/spheritys-identity-tech-predictions-for-the-decade-of-the-2020-s-part-1-410bc9b48be4)_

_* Stöcker, Carsten: “Spherity’s Identity Tech Predictions for the decade of the 2020’s — Part 2,” Feb 13 2020 [https://medium.com/spherity/spheritys-identity-tech-predictions-for-the-decade-of-the-2020-s-part-2-6e480d2a57ea](https://medium.com/spherity/spheritys-identity-tech-predictions-for-the-decade-of-the-2020-s-part-2-6e480d2a57ea)_

_* Stöcker, Carsten: “SSI201: Upgrading products with intelligent serial numbers and DIDs How smart can an object’s identifier be? How can it enable cradle-to-grave traceability and other innovative capabilities?” Nov 26, 2019 ·, [https://medium.com/spherity/ssi201-upgrading-products-with-intelligent-serial-numbers-and-dids-78da623b91dd](https://medium.com/spherity/ssi201-upgrading-products-with-intelligent-serial-numbers-and-dids-78da623b91dd)_

_* Stöcker, Karsten: "KERI: A more Performant Ledger for Trusted Identities Securing the control of decentralized identifiers at the root with ambient verifiability", Medium, Sperity Blog, July 2 2020, [https://medium.com/@cstoecker](https://medium.com/@cstoecker)_

_* Voshmgir, Shermin: “Identity as a Bottleneck for Blockchain,” Oct 17, 2017, [https://stories.jolocom.com/identity-blockchain-the-road-to-self-sovereign-identity-f9f4439c52cb](https://stories.jolocom.com/identity-blockchain-the-road-to-self-sovereign-identity-f9f4439c52cb)_

_* Voshmgir, Shermin: “Self Sovereign — Identity vs Data?” Feb 27 2018, [https://stories.jolocom.com/self-sovereign-identity-vs-data-5abe5947a62](https://stories.jolocom.com/self-sovereign-identity-vs-data-5abe5947a62)_

_* Wikipedia contributors: "Pretty Good Privacy," Wikipedia, The Free Encyclopedia, https://en.wikipedia.org/w/index.php?title=Pretty_Good_Privacy&oldid=959437666 (accessed May 31, 2020)._

_* Zuboff, Shoshana: “ The Age of Surveillance Capitalism: The Fight for a Human Future at the New Frontier of Power.” New York: PublicAffairs, 2019._

_* Ageif: [https://age-ify.com/](https://age-ify.com/)_

_* Civic: [https://www.civic.com/wallet/](https://www.civic.com/wallet/)_

_* Edge: https://edge.app/_

_* General Data Protection Regulation (GDPR): [https://gdpr-info.eu/](https://gdpr-info.eu/)_

_* Hu-manity.co: [https://hu-manity.co/](https://hu-manity.co/)_

_* Jolocom: [https://jolocom.io/](https://jolocom.io/)_

_* Keyp: [https://keyp.io/](https://keyp.io/)_

_* List of Blockchain & Identity Solutions: [https://github.com/peacekeeper/blockchain-identity](https://github.com/peacekeeper/blockchain-identity)_

_* Madana: [https://www.madana.io/](https://www.madana.io/)_

_* Metadium: [https://www.metadium.com/](https://www.metadium.com/)_

_* NewBanking Identity: [https://newbanking.com/#/](https://newbanking.com/#/)_

_* ObjectTech: [https://www.objectivetgg.com/](https://www.objectivetgg.com/)_

_* THEKEY: [https://www.thekey.vip/#/homePage](https://www.thekey.vip/#/homePage)_

_* Trusti: [https://trusti.com/](https://trusti.com/)_

_* PeerMountain: [https://www.peermountain.com/](https://www.peermountain.com/)_

_* PGP WOT: [https://www.linux.com/training-tutorials/pgp-web-trust-core-concepts-behind-trusted-communication/](https://www.linux.com/training-tutorials/pgp-web-trust-core-concepts-behind-trusted-communication/)_

_* Rebooting the Web of Trust:[http://www.weboftrust.info/papers.html](http://www.weboftrust.info/papers.html)_

_* REMME: [https://remme.io/](https://remme.io/)_

_* Riddle & Code: [https://www.riddleandcode.com/](https://www.riddleandcode.com/)_

_* Spherity: [https://spherity.com/](https://spherity.com/)_

_* SPKI/SDSI project: [http://world.std.com/~cme/html/spki.html](http://world.std.com/~cme/html/spki.html)_

_* SoLid (Social Linked Data: [https://github.com/solid/solid-spec](https://github.com/solid/solid-spec)_

_* uPort: [https://www.uport.me/](https://www.uport.me/)_

_* UniquID: [https://uniquid.com/](https://uniquid.com/)_

_* ValidatedID: [https://www.validatedid.com](https://www.validatedid.com/)_

_* WebIDs: [https://www.w3.org/2005/Incubator/webid/spec/tls/](https://www.w3.org/2005/Incubator/webid/spec/tls/)_

_* WoTT: [https://wott.io/](https://wott.io/)_

_* W3C working group on verifiable claims: [https://www.w3.org/2017/vc/WG/](https://www.w3.org/2017/vc/WG/)_

_* W3C Verifiable Claims Task Force FAQ: [https://w3c.github.io/webpayments-ig/VCTF/charter/faq.html](https://w3c.github.io/webpayments-ig/VCTF/charter/faq.html)_

_* W3C initiative of Decentralized Identifiers (DIDs): [https://w3c.github.io/did-core](https://w3c.github.io/did-core/)_


### Footnotes

[^1]: [https://sovrin.org/wp-content/uploads/2017/07/The-Inevitable-Rise-of-Self-Sovereign-Identity.pdf](https://sovrin.org/wp-content/uploads/2017/07/The-Inevitable-Rise-of-Self-Sovereign-Identity.pdf)

[^2]: Takich jak Zuboff, Shoshana w "The Age of Surveillance Capitalism: The Fight for a Human Future at the New Frontier of Power". New York: PublicAffairs, 2019. Zuboff opisuje utowarowienie informacji osobistych. Opisuje tendencję do akumulacji danych, krytykując, że wiele firm i instytucji zbiera i kapitalizuje dane osobowe bez mechanizmów zgody. Porównuje "kapitalizm przemysłowy" i "kapitalizm nadzoru", tłumacząc "kapitalizm przemysłowy" jako eksploatację natury, a "kapitalizm nadzoru" jako eksploatację natury ludzkiej.

[^3]: ICANN (Internet Corporation for Assigned Names and Numbers) jest organizacją non-profit, która koordynuje utrzymanie i procedury kilku baz danych związanych z przestrzeniami nazw i przestrzeniami numerycznymi Internetu, zapewniając stabilne i bezpieczne działanie sieci. Jest to grupa wielopodmiotowa z siedzibą w Stanach Zjednoczonych.
