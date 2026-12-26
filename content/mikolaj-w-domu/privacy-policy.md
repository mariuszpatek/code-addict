+++
title = 'Polityka Prywatności - Mikołaj w domu'
date = '2026-11-25'
draft = false
noComment = true
+++

_Aplikacja „Mikołaj w domu” - Ostatnia aktualizacja: 26.12.2026_

[English version](https://mariuszpatek.github.io/code-addict/mikolaj-w-domu/privacy-policy-en/)

---

## Administrator
Administratorem danych osobowych jest Patek (Mariusz Patek), wydawca aplikacji w Google Play. Kontakt: patek.android@gmail.com

## W skrócie
- Aplikacja działa w całości w Twoim telefonie. Zdjęcia i filmy nie opuszczają telefonu.
- Nie zakładamy kont i nie mamy serwera, który zbierałby Twoje dane.
- Aplikacja jest darmowa i wyświetla reklamy Google AdMob. Google zbiera przy tym identyfikator reklamowy i informacje o urządzeniu, w EOG po zapytaniu o zgodę.
- Wysyłamy raporty awarii (Sentry) i proste statystyki użycia (Aptabase), bez zdjęć, bez Twojego imienia i bez identyfikatora reklamowego. Wyłączysz je przyciskiem „Statystyki i raporty błędów” w ustawieniach ekranu startowego (w starszych wersjach aplikacji „Anonimowe statystyki”).

## Zdjęcia i filmy
Zdjęcia robione aparatem, wybrane z galerii i nagrane w trybie AR są przetwarzane wyłącznie w telefonie (np. ustawienie Mikołaja na zdjęciu). Zapisują się tylko w galerii Twojego telefonu. Nie wysyłamy ich na żaden serwer, nie przekazujemy reklamodawcom i nie mamy do nich dostępu. Zdjęcie albo film trafia do kogoś innego tylko wtedy, gdy sam naciśniesz „Udostępnij” i wybierzesz aplikację, przez którą chcesz go wysłać. Kopię zdjęcia wybranego z galerii i zdjęcie z aparatu w pamięci podręcznej aplikacja usuwa zaraz po wczytaniu, a pozostałe pliki tymczasowe po zapisaniu albo zamknięciu podglądu. Kopię przygotowaną dla aplikacji, przez którą wysyłasz plik, i pliki, które zostały po nagłym zamknięciu, usuwa przy pierwszym uruchomieniu po upływie doby.

Uprawnienia: aparat (podgląd na żywo i zdjęcie), zapis do galerii, dostęp do internetu (reklamy i usługi Google Play dla AR) oraz identyfikator reklamowy (uprawnienie AD_ID dodawane przez pakiet reklam Google). Aplikacja nie używa mikrofonu ani lokalizacji GPS.

## Tryb AR (rozszerzona rzeczywistość)
Na telefonach, które to obsługują, Mikołaj i inne postacie stają na podłodze w podglądzie na żywo z aparatu. Obraz z aparatu jest analizowany w telefonie, nasza aplikacja nie wysyła go na żaden serwer. Ta aplikacja działa w oparciu o usługi Google Play dla AR (ARCore), dostarczane przez Google LLC i podlegające Polityce prywatności Google. W oryginale: "This application runs on Google Play Services for AR (ARCore), which is provided by Google LLC and governed by the Google Privacy Policy." Polityka prywatności Google: https://policies.google.com/privacy

Gdy przed aparatem stoi osoba, aplikacja wyznacza jej sylwetkę, żeby mogła być widoczna przed Mikołajem, a nie za nim. Służy do tego Google ML Kit (segmentacja sylwetki), który działa w telefonie: obraz z aparatu nie jest nigdzie wysyłany. Sam ML Kit przesyła do Google dane diagnostyczne i dane o użyciu, które nie zawierają obrazów: informacje o urządzeniu (np. model i wersja Androida), informacje o aplikacji, identyfikator instalacji, metryki wydajności i kody błędów. Szczegóły: https://developers.google.com/ml-kit/android-data-disclosure

## Reklamy (Google AdMob)
Aplikacja jest bezpłatna dzięki reklamom Google AdMob (Google Ireland Limited i Google LLC). Pokazujemy: baner na dole ekranu startowego i podglądu zdjęcia lub filmu, reklamę pełnoekranową przy wyjściu z podglądu lub edycji zdjęcia albo filmu (najwyżej raz na minutę), reklamę przy powrocie do aplikacji po dłuższej przerwie oraz reklamę nagradzaną, gdy sam zechcesz odblokować dodatkowe postacie i odsłony na 24 godziny. Podczas podglądu AR reklam nie ma. Reklamy są ograniczone do treści odpowiednich dla wszystkich (kategoria G).

Żeby wyświetlać reklamy, mierzyć ich skuteczność i zapobiegać oszustwom, pakiet AdMob w telefonie zbiera i przesyła do Google m.in.:
- identyfikator reklamowy urządzenia (Android Advertising ID),
- adres IP i przybliżoną lokalizację wynikającą z adresu IP,
- informacje o urządzeniu i systemie (model, wersja systemu, język, ustawienia),
- informacje o wyświetleniach reklam i interakcjach z nimi oraz dane diagnostyczne (np. awarie, wydajność).

Google jest niezależnym administratorem tych danych i przetwarza je na zasadach własnej polityki prywatności. Jak Google używa danych z aplikacji partnerów: https://policies.google.com/technologies/partner-sites . Polityka prywatności Google: https://policies.google.com/privacy

**Zgoda w EOG, Wielkiej Brytanii i Szwajcarii.** Przy pierwszym uruchomieniu aplikacja pokazuje formularz zgody Google (User Messaging Platform). Możesz zgodzić się na reklamy spersonalizowane albo odmówić; wtedy Google wyświetla reklamy niespersonalizowane albo ograniczone, zgodnie z Twoimi wyborami. Wybór zmienisz w każdej chwili przyciskiem „Ustawienia prywatności reklam” w ustawieniach ekranu startowego. Identyfikator reklamowy możesz też zresetować lub usunąć w ustawieniach Androida (Prywatność, Reklamy).

My sami nie otrzymujemy od Google danych, które pozwalałyby Cię zidentyfikować. Widzimy tylko zbiorcze statystyki reklam (np. liczbę wyświetleń).

## Raporty awarii i statystyki (Sentry, Aptabase)
Żeby szybko naprawiać błędy, aplikacja wysyła:
- **raport awarii** (Sentry, Functional Software, Inc.; dane przechowywane w UE, w Niemczech), gdy aplikacja zawiesi się albo zamknie z błędem: miejsce błędu w kodzie, wersję aplikacji, model telefonu i wersję Androida, stan telefonu w chwili błędu (np. wolna pamięć, poziom baterii, język, strefa czasowa, rodzaj połączenia), kilka ostatnich kroków w aplikacji przed błędem. Raport ma też losowy identyfikator instalacji aplikacji (dzięki niemu wiemy, ilu instalacji dotyczy błąd; po ponownej instalacji powstaje nowy) i przybliżoną lokalizację: kraj, region i miasto, które Sentry wyznacza z adresu IP. Z tym samym identyfikatorem Sentry dostaje przy uruchomieniu aplikacji krótką informację o sesji (żeby policzyć, jaka część uruchomień kończy się bez awarii), a w ok. 10% uruchomień także czas uruchamiania aplikacji;
- **statystyki użycia** (Aptabase, serwery w UE, w Niemczech): proste zdarzenia, np. „rozpoczęto zdjęcie”, „zapisano film”, „odblokowano odsłonę”, z wersją aplikacji, językiem, wersją systemu i krajem, który Aptabase ustala z adresu IP.

Nie wysyłamy zdjęć, filmów, obrazu z aparatu ani identyfikatora reklamowego. Sentry i Aptabase nie przechowują adresu IP, używają go tylko do ustalenia przybliżonej lokalizacji. Aptabase nie tworzy profili użytkowników, a jego identyfikator sesji zmienia się co najmniej co godzinę. Obie usługi są domyślnie włączone; wyłączysz je w każdej chwili przyciskiem „Statystyki i raporty błędów” w ustawieniach ekranu startowego (w starszych wersjach aplikacji „Anonimowe statystyki”), wtedy aplikacja nic do nich nie wysyła. Raporty awarii przechowujemy do 30 dni, statystyki w postaci zbiorczej.

## Prośba o ocenę
Po zapisaniu zdjęcia albo filmu może się czasem pojawić okno oceny Google Play. Pokazuje i obsługuje je Google na zasadach własnej polityki prywatności. Aplikacja nie dowiaduje się, czy ocena została wystawiona ani jaka.

## Dane zapisywane w telefonie
Aplikacja zapisuje w pamięci telefonu datę wygaśnięcia odblokowania dodatkowych odsłon (24 godziny po obejrzeniu reklamy nagradzanej), informację, że coś już w niej zapisano, datę ostatniej prośby o ocenę i wersję, w której się pojawiła, swoje ustawienia (dźwięk, śnieg i inne efekty, wybrane dodatki, przycisk „Statystyki i raporty błędów”) oraz napis z bileciku prezentu i z listy. Te informacje nie opuszczają telefonu i znikają po odinstalowaniu aplikacji.

## Podstawa prawna i cel
- Twoja zgoda (art. 6 ust. 1 lit. a RODO) na przechowywanie informacji i dostęp do nich w telefonie oraz na reklamy spersonalizowane, zbierana w formularzu Google.
- Nasz uzasadniony interes (art. 6 ust. 1 lit. f RODO), czyli utrzymanie darmowej aplikacji z reklam, w zakresie reklam niespersonalizowanych, pomiaru i zapobiegania oszustwom, zgodnie z Twoimi wyborami w formularzu zgody.
- Nasz uzasadniony interes (art. 6 ust. 1 lit. f RODO), czyli wykrywanie i naprawianie błędów oraz poprawianie aplikacji, w zakresie raportów awarii i statystyk. Możesz się sprzeciwić, wyłączając je przyciskiem „Statystyki i raporty błędów”.

## Przekazanie danych poza EOG
Google może przetwarzać dane reklamowe także w Stanach Zjednoczonych i innych krajach. Google opiera takie przekazania na mechanizmach przewidzianych w RODO (m.in. EU-US Data Privacy Framework i standardowe klauzule umowne).

## Jak długo przechowujemy dane
- Zdjęcia i filmy: nie przechowujemy ich, zostają tylko w Twoim telefonie.
- Dane reklamowe: przechowuje je Google przez okresy opisane w swojej polityce prywatności.

## Twoje prawa
Masz prawo dostępu do danych, ich sprostowania, usunięcia, ograniczenia przetwarzania, sprzeciwu, przenoszenia danych oraz cofnięcia zgody w dowolnym momencie (bez wpływu na zgodność z prawem wcześniejszego przetwarzania). Zgodę na reklamy cofniesz przyciskiem „Ustawienia prywatności reklam”. Możesz też złożyć skargę do Prezesa Urzędu Ochrony Danych Osobowych (uodo.gov.pl).

## Dzieci
Aplikacja jest przeznaczona dla dorosłych (rodziców), którzy robią zdjęcia i filmy dla swoich dzieci. Nie jest skierowana do dzieci. Zdjęcia, także te z dziećmi, zostają w telefonie.

## Usunięcie danych
Odinstalowanie aplikacji usuwa z telefonu wszystkie jej dane. Zdjęcia i filmy zapisane w galerii zostają, dopóki sam ich nie usuniesz.

## Kontakt
patek.android@gmail.com
