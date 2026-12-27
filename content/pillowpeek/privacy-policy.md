+++
title = 'Polityka prywatności - PillowPeek: Wróżka Zębuszka'
date = '2026-12-27'
draft = false
noComment = true
+++

_Aplikacja „PillowPeek: Wróżka Zębuszka” (angielska nazwa: „PillowPeek: Tooth Fairy Cam”, pakiet pl.patek.nightguest) - Ostatnia aktualizacja: 27.12.2026_

[English version](https://mariuszpatek.github.io/code-addict/pillowpeek/privacy-policy-en/)

---

## Administrator
Administratorem danych osobowych jest Patek (Mariusz Patek), wydawca aplikacji w Google Play. Kontakt: patek.android@gmail.com

## W skrócie
- Aplikacja działa w całości w Twoim telefonie. Filmy i listy nie opuszczają telefonu, chyba że sam je udostępnisz.
- Nie zakładamy kont i nie mamy serwera, który zbierałby Twoje dane.
- Aplikacja jest darmowa i wyświetla reklamy Google AdMob. Google zbiera przy tym identyfikator reklamowy i informacje o urządzeniu, w EOG po zapytaniu o zgodę.
- Wysyłamy raporty awarii (Sentry) i proste statystyki użycia (Aptabase), bez filmów, bez imienia dziecka z listu i bez identyfikatora reklamowego. Wyłączysz je przełącznikiem „Wysyłaj raporty i statystyki” w ustawieniach na ekranie startowym.

## Filmy
Film z gościem powstaje wyłącznie w telefonie. Zapisuje się sam w galerii, w albumie „PillowPeek”. Nie wysyłamy go na żaden serwer, nie przekazujemy reklamodawcom i nie mamy do niego dostępu. Film trafia do kogoś innego tylko wtedy, gdy naciśniesz „Udostępnij” i wybierzesz aplikację, przez którą chcesz go wysłać, albo gdy Twoja galeria sama robi kopie w chmurze. Film, którego nie udało się zapisać, czeka w pamięci aplikacji i trafia do galerii przy następnej okazji.

Uprawnienia: aparat (podgląd na żywo i film), zapis do galerii (na Androidzie 10 i starszym aplikacja prosi o to o dostęp do pamięci), dostęp do internetu i stanu sieci (reklamy, statystyki, raporty awarii i usługi Google Play dla AR) oraz identyfikator reklamowy z innymi uprawnieniami dodawanymi przez pakiet reklam Google (w tym AD_ID). Aplikacja nie używa mikrofonu ani lokalizacji GPS; dźwięk w filmach to dźwięk aplikacji.

## List od gościa i imię dziecka
Imię, które wpiszesz w liście, jest tylko na kartce rysowanej w telefonie. Aplikacja go nie zapamiętuje, nie wysyła na żaden serwer i nie dodaje do raportów błędów ani statystyk. Gotowa kartka zapisuje się w galerii, gdy naciśniesz „Zapisz w Galerii”. Kopię przygotowaną do udostępnienia albo druku aplikacja usuwa przy następnym uruchomieniu. Ktoś inny zobaczy kartkę tylko wtedy, gdy sam ją udostępnisz lub wydrukujesz.

## Tryb AR (rozszerzona rzeczywistość)
Na telefonach, które to obsługują, gość pojawia się nad poduszką w podglądzie na żywo z tylnego aparatu. Obraz z aparatu jest analizowany w telefonie, nasza aplikacja nie wysyła go na żaden serwer. Ta aplikacja działa w oparciu o usługi Google Play dla AR (ARCore), dostarczane przez Google LLC i podlegające Polityce prywatności Google. W oryginale: "This application runs on Google Play Services for AR (ARCore), which is provided by Google LLC and governed by the Google Privacy Policy." Polityka prywatności Google: https://policies.google.com/privacy

Na telefonach bez AR aplikacja używa zwykłego podglądu z aparatu i też nigdzie go nie wysyła.

Aplikacja zawiera bibliotekę Google ML Kit. Nie dostaje ona od nas obrazu z aparatu, ale może przesłać do Google dane diagnostyczne: informacje o urządzeniu i aplikacji, identyfikator instalacji, metryki wydajności i kody błędów. Szczegóły: https://developers.google.com/ml-kit/android-data-disclosure

## Reklamy (Google AdMob)
Aplikacja jest bezpłatna dzięki reklamom Google AdMob (Google Ireland Limited i Google LLC). Pokazujemy tylko reklamę nagradzaną, i tylko wtedy, gdy zechcesz odblokować na 24 godziny Smoka i Kosmonautę. Nie ma banerów ani reklam, które włączają się same. Reklamy są ograniczone do treści odpowiednich dla wszystkich (kategoria G).

Żeby wyświetlać reklamy, mierzyć ich skuteczność i zapobiegać oszustwom, pakiet AdMob w telefonie zbiera i przesyła do Google m.in.:
- identyfikator reklamowy urządzenia (Android Advertising ID),
- adres IP i przybliżoną lokalizację wynikającą z adresu IP,
- informacje o urządzeniu i systemie (model, wersja systemu, język, ustawienia),
- informacje o wyświetleniach reklam i interakcjach z nimi oraz dane diagnostyczne (np. awarie, wydajność).

Google jest niezależnym administratorem tych danych i przetwarza je na zasadach własnej polityki prywatności. Jak Google używa danych z aplikacji partnerów: https://policies.google.com/technologies/partner-sites . Polityka prywatności Google: https://policies.google.com/privacy

**Zgoda w EOG, Wielkiej Brytanii i Szwajcarii.** Przy pierwszym uruchomieniu aplikacja pokazuje formularz zgody Google (User Messaging Platform). Możesz zgodzić się na reklamy spersonalizowane albo odmówić; wtedy Google wyświetla reklamy niespersonalizowane albo ograniczone, zgodnie z Twoimi wyborami. Wybór zmienisz w każdej chwili przyciskiem „Ustawienia prywatności reklam” w ustawieniach na ekranie startowym. Identyfikator reklamowy możesz też zresetować lub usunąć w ustawieniach Androida (Prywatność, Reklamy).

My sami nie otrzymujemy od Google danych, które pozwalałyby Cię zidentyfikować. Widzimy tylko zbiorcze statystyki reklam (np. liczbę wyświetleń).

## Raporty awarii i statystyki (Sentry, Aptabase)
Żeby szybko naprawiać błędy, aplikacja wysyła:
- **raport awarii** (Sentry, Functional Software, Inc.; dane przechowywane w UE, w Niemczech), gdy aplikacja zawiesi się albo zamknie z błędem: miejsce błędu w kodzie, wersję aplikacji, model telefonu i wersję Androida, stan telefonu w chwili błędu (np. wolna pamięć, poziom baterii, język, strefa czasowa, rodzaj połączenia), kilka ostatnich kroków w aplikacji przed błędem. Raport ma też losowy identyfikator instalacji aplikacji (dzięki niemu wiemy, ilu instalacji dotyczy błąd; po ponownej instalacji powstaje nowy) i przybliżoną lokalizację: kraj, region i miasto, które Sentry wyznacza z adresu IP. Z tym samym identyfikatorem Sentry dostaje przy uruchomieniu aplikacji krótką informację o sesji (żeby policzyć, jaka część uruchomień kończy się bez awarii), a w ok. 10% uruchomień także czas uruchamiania aplikacji;
- **statystyki użycia** (Aptabase, serwery w UE, w Niemczech). To proste zdarzenia: film zapisano, udostępniono albo się nie udał (który gość, która historia i który wygląd); jak skończyła się próba odblokowania gości reklamą; list zapisano albo udostępniono (od którego gościa). Do każdego zdarzenia dołączone są: wersja aplikacji, ustawienie języka i regionu, wersja systemu, identyfikator sesji i kraj, który Aptabase ustala z adresu IP.

W raportach i statystykach nie ma filmów, obrazu z aparatu, listów, imienia dziecka ani identyfikatora reklamowego. Sentry i Aptabase nie przechowują adresu IP, używają go tylko do ustalenia przybliżonej lokalizacji. Aptabase nie tworzy profili użytkowników, a jego identyfikator sesji jest losowy: nowy powstaje po ponownym uruchomieniu aplikacji albo po godzinie bez zdarzeń. Gdy telefon nie ma sieci, raporty i zdarzenia czekają w telefonie, aż da się je wysłać. Obie usługi są domyślnie włączone; wyłączysz je w każdej chwili przełącznikiem „Wysyłaj raporty i statystyki” w ustawieniach na ekranie startowym, wtedy aplikacja nie tworzy nowych raportów ani zdarzeń. Raporty awarii przechowujemy do 30 dni, statystyki w postaci zbiorczej.

## Dane zapisywane w telefonie
Aplikacja zapisuje w pamięci telefonu: datę wygaśnięcia odblokowania (24 godziny po obejrzeniu reklamy nagradzanej), ostatnio wybranego gościa oraz stan przełącznika „Wysyłaj raporty i statystyki”. Nie otrzymujemy tych informacji, a odinstalowanie aplikacji usuwa je z telefonu. Jeśli masz włączoną kopię zapasową Androida, Android może skopiować te dane na Twoje konto Google albo na nowy telefon.

## Podstawa prawna i cel
- Twoja zgoda (art. 6 ust. 1 lit. a RODO) na przechowywanie informacji i dostęp do nich w telefonie oraz na reklamy spersonalizowane, zbierana w formularzu Google.
- Nasz uzasadniony interes (art. 6 ust. 1 lit. f RODO), czyli utrzymanie darmowej aplikacji z reklam, w zakresie reklam niespersonalizowanych, pomiaru i zapobiegania oszustwom, zgodnie z Twoimi wyborami w formularzu zgody.
- Nasz uzasadniony interes (art. 6 ust. 1 lit. f RODO), czyli wykrywanie i naprawianie błędów oraz poprawianie aplikacji, w zakresie raportów awarii i statystyk. Możesz się sprzeciwić, wyłączając je przełącznikiem „Wysyłaj raporty i statystyki”.

## Przekazanie danych poza EOG
Google może przetwarzać dane reklamowe także w Stanach Zjednoczonych i innych krajach. Google opiera takie przekazania na mechanizmach przewidzianych w RODO (m.in. EU-US Data Privacy Framework i standardowe klauzule umowne).

## Jak długo przechowujemy dane
- Filmy i listy: nie przechowujemy ich, zostają tylko w Twoim telefonie.
- Dane reklamowe: przechowuje je Google przez okresy opisane w swojej polityce prywatności.

## Twoje prawa
Masz prawo dostępu do danych, ich sprostowania, usunięcia, ograniczenia przetwarzania, sprzeciwu, przenoszenia danych oraz cofnięcia zgody w dowolnym momencie (bez wpływu na zgodność z prawem wcześniejszego przetwarzania). Zgodę na reklamy cofniesz przyciskiem „Ustawienia prywatności reklam”. Możesz też złożyć skargę do Prezesa Urzędu Ochrony Danych Osobowych (uodo.gov.pl).

## Wybór dotyczący prywatności w USA
W stanach USA, które mają własne przepisy o prywatności (na przykład Kalifornia, Kolorado, Teksas i Wirginia), przekazywanie Google identyfikatora reklamowego i podobnych danych na potrzeby reklam spersonalizowanych może być uznane za „sprzedaż” lub „udostępnianie” danych albo za reklamę ukierunkowaną. Za same dane nigdy nie dostajemy pieniędzy. Możesz w każdej chwili zrezygnować: dotknij „Ustawienia prywatności reklam” w ustawieniach na ekranie startowym i wybierz opcję „Don't sell or share my data”. Google nie użyje wtedy tych danych do reklam spersonalizowanych w aplikacji. Masz też prawo wiedzieć, jakie dane są zbierane, poprawić je lub usunąć i nie być gorzej traktowanym za korzystanie z tych praw. Napisz na patek.android@gmail.com. Świadomie nie sprzedajemy ani nie udostępniamy danych osób poniżej 16 lat.

## Dzieci
Aplikacja jest przeznaczona dla rodziców i innych dorosłych. Nie jest skierowana do dzieci. Film z pokoju dziecka i imię na kartce zostają w telefonie.

## Usunięcie danych
Odinstalowanie aplikacji usuwa z telefonu wszystkie jej dane. Filmy i listy zapisane w galerii zostają, dopóki ich nie usuniesz. Kopia zapasowa Androida zostaje zgodnie z ustawieniami Twojego konta Google.

## Kontakt
patek.android@gmail.com
