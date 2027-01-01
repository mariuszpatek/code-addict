+++
title = 'Polityka prywatności - Hopki: gry ruchowe dla dzieci'
date = '2027-01-01'
draft = false
noComment = true
noTracking = true
pageLang = 'pl'
+++

Wersja 1.0.1 • 1 stycznia 2027 r.

Aplikacja w Google Play: „Hopki: gry ruchowe dla dzieci”, po angielsku „Hopki: Motion Games for Kids” (pakiet pl.patek.hopki).

## Administrator
Administratorem danych osobowych jest Patek (Mariusz Patek), wydawca aplikacji w Google Play. Kontakt: patek.android@gmail.com

## W skrócie
- Obraz z kamery jest analizowany w telefonie. Aplikacja go nie nagrywa, nie zapisuje i nie wysyła.
- Nie ma kont. Wysyłamy anonimowe raporty błędów (Sentry) i proste statystyki gry (Aptabase), bez obrazu, imion i identyfikatora dziecka, telefonu ani instalacji. Rodzic może je wyłączyć przyciskiem „Statystyki i raporty błędów” na dole karty Graj.
- Nie używamy mikrofonu ani lokalizacji GPS.
- Wyniki, marchewki i imiona postaci zostają w telefonie. Kopia zapasowa Androida może zapisać wyniki na Twoim koncie Google.
- Aplikacja jest bezpłatna. Wysyłając żądanie reklamy Google AdMob, oznaczamy je jako przeznaczone dla dziecka, prosimy o brak personalizacji i ograniczamy kategorię treści do G. Aplikacja nie ma uprawnienia do identyfikatora reklamowego.
- Biblioteki Google, które rozpoznają ruch, mogą wysyłać do Google dane techniczne o swoim działaniu, bez obrazu.

## Kamera

Podczas serii gier kamera działa także w pięciosekundowych przerwach między rundami. Jeśli przed startem włączysz opcję „Gesty po grze”, po zakończeniu gry, wyprawy lub serii kamera może pozostać włączona przez maksymalnie 20 sekund na ekranie wyboru. Możesz ją tam wyłączyć od razu. Opcja gestów jest domyślnie wyłączona.

Gry potrzebują przedniej kamery, żeby wiedzieć, gdzie są dłonie, barki, biodra, a w Owocowym wykopie także kolana i stopy. Dwie biblioteki Google (ML Kit i MediaPipe) analizują obraz w telefonie, klatka po klatce, po czym jest on usuwany z pamięci. Aplikacja nie robi zdjęć ani filmów, nie rozpoznaje twarzy, nie ustala tożsamości i nie zapisuje pozycji ciała. Zgodę na kamerę można w każdej chwili cofnąć w ustawieniach Androida. Menu i garderoba działają dalej bez niej.

## Dane z bibliotek rozpoznających ruch
ML Kit i MediaPipe przetwarzają obraz tylko w telefonie, ale mogą wysyłać do Google dane techniczne o swoim działaniu: informacje o urządzeniu i aplikacji, identyfikator instalacji, pomiary wydajności i kody błędów. Google używa ich do pomiaru, utrzymania i ulepszania bibliotek. Szczegóły: https://developers.google.com/ml-kit/android-data-disclosure i https://developers.google.com/edge/mediapipe/solutions/privacy

## Raporty błędów i statystyki (Sentry, Aptabase)
Od wersji 1.0.1 aplikacja wysyła nam dwa rodzaje informacji. Dzięki nim wiemy, co się psuje i które gry są za trudne:
- **raport błędu** (Sentry, Functional Software, Inc.; dane przechowywane w UE, w Niemczech), tylko gdy w grze wystąpi błąd: rodzaj błędu i miejsce w kodzie, czas błędu, wersja gry, model urządzenia i wersja Androida. W raporcie nie ma treści komunikatu błędu, ostatnich czynności w grze, lokalizacji ani identyfikatora osoby, urządzenia lub instalacji;
- **statystyki** (Aptabase, serwery w UE, w Niemczech): uruchomienie gry, zakończenie lub przerwanie rundy, kłopot z kamerą i obejrzenie reklamy z nagrodą. Razem z nimi wysyłamy nazwę i poziom gry, tryb i trudność, przedział wyniku i zdobytych gwiazdek, przybliżony czas ustawiania się przed kamerą, informację, czy kamera gubiła gracza, rodzaj ekranu (telefon lub tablet), język, wersję gry i wersję Androida.

Nie wysyłamy obrazu z kamery, pozycji ciała, imion postaci ani identyfikatora reklamowego. Przy każdym połączeniu z internetem usługa widzi adres IP. Nie jest on zapisywany w raporcie ani w statystykach, a Aptabase ustala na jego podstawie tylko kraj. Aptabase nadaje losowy numer sesji, który istnieje tylko w pamięci i zmienia się przy każdym uruchomieniu gry oraz po godzinie przerwy. Nie łączymy tych informacji z reklamami i nie tworzymy profili.

Obie usługi są włączone od początku. Wyłączysz je w każdej chwili przyciskiem „Statystyki i raporty błędów” na dole karty Graj. Od tego momentu aplikacja nic do nich nie wysyła.

## Reklamy (Google AdMob)
Reklamy dostarczają Google Ireland Limited i Google LLC. Na karcie Graj może pojawić się baner. Rodzic może odblokować kolejny poziom, wybierając opcjonalną reklamę z nagrodą po rozwiązaniu zadania matematycznego. Tak samo może odblokować wybrany kolorowy ślad ruchu w grach z owocami. Poziomy i ślady można też zdobyć samą grą. W trakcie gry reklam nie ma.

Aplikacja prosi Google, żeby każde żądanie reklamy traktować jak pochodzące od dziecka: tylko reklamy niepersonalizowane, z treścią dla wszystkich (kategoria G). Aplikacja nie ma uprawnienia do identyfikatora reklamowego. Żeby wyświetlać reklamy, ograniczać ich powtarzanie, mierzyć je i zapobiegać oszustwom, biblioteka AdMob może zbierać i wysyłać do Google:
- adres IP i ustaloną na jego podstawie przybliżoną lokalizację,
- informacje o urządzeniu i systemie (model, wersja systemu, język, ustawienia) oraz identyfikatory ograniczone do tej aplikacji,
- informacje o wyświetleniach i kliknięciach reklam oraz dane diagnostyczne (na przykład awarie i wydajność).

Dostępność reklam zależy od odpowiedzi systemu Google do zarządzania zgodami. Jeśli Google wymaga dostępu do opcji prywatności, na dole karty Graj pojawia się przycisk „Prywatność reklam”.

Polityka prywatności Google: https://policies.google.com/privacy . Jak Google używa informacji z aplikacji partnerów: https://policies.google.com/technologies/partner-sites

Nie dostajemy od Google danych, które pozwalają Cię rozpoznać. Widzimy tylko zbiorcze statystyki reklam.

## Dane zapisane w telefonie
Aplikacja zapisuje w telefonie wyniki, gwiazdki, odblokowane poziomy, marchewki, rzeczy z garderoby, zdobytą planetę, daty i postęp misji, naklejki, otwarte skrzynki, wybraną postać i jej strój, ślady ruchu, poziom rozwoju, wygląd pokoju, wybrany tryb trudności i ostatnie wyniki na każdym poziomie. Zapamiętuje też język, ustawienie dźwięku, ustawienie statystyk oraz imiona postaci, jeśli je wpiszesz. Nie dostajemy tych informacji, poza tym, co opisuje część „Raporty błędów i statystyki”. Gdy kopia zapasowa Androida jest włączona, Android może skopiować postępy na Twoje konto Google. Imiona postaci są wyłączone z kopii w chmurze, ale Android może je przenieść, gdy kopiujesz dane bezpośrednio na nowy telefon. Odinstalowanie aplikacji usuwa wszystko z telefonu.

## Dzieci
Hopki są dla dzieci i rodzin. Nie zbieramy świadomie imienia, wizerunku, głosu ani danych kontaktowych dziecka. W aplikacji nie ma czatu, profili, udostępniania ani zakupów. Jeśli jesteś rodzicem i masz pytanie o dane dziecka, napisz: patek.android@gmail.com.

## Podstawa prawna
Opieramy się na prawnie uzasadnionym interesie w zakresie obsługi zgłoszeń, wykrywania i naprawiania błędów, poprawiania gry na podstawie statystyk i zapobiegania nadużyciom (art. 6 ust. 1 lit. f RODO). Gdy do przetwarzania wymagana jest zgoda, podstawą jest zgoda uprawnionej osoby (art. 6 ust. 1 lit. a RODO). Można ją wycofać w dowolnym momencie bez wpływu na zgodność z prawem wcześniejszego przetwarzania.
Masz prawo wnieść sprzeciw wobec takiego przetwarzania. W przypadku raportów błędów i statystyk wystarczy je wyłączyć na dole karty Graj.

## Przekazywanie poza EOG
Raporty błędów i statystyki są przechowywane w Unii Europejskiej. Wydawca Sentry ma siedzibę w Stanach Zjednoczonych. Google może przetwarzać swoje dane w Stanach Zjednoczonych i innych krajach. Korzysta z mechanizmów przewidzianych w RODO (między innymi z Ram Ochrony Danych UE–USA i standardowych klauzul umownych).

## Jak długo przechowywane są dane
Postępy są przechowywane w pamięci aplikacji do czasu wyczyszczenia jej danych lub odinstalowania. Nie otrzymujemy kopii obrazu z kamery. Raporty błędów przechowujemy do 30 dni, a statystyki bez danych, które wskazują osobę. Jeśli napiszesz do nas, użyjemy adresu i treści wiadomości do obsługi zgłoszenia i zachowamy je do czasu jego wyjaśnienia, a gdy jest to wymagane, także przez okres przewidziany przepisami. Zasady przechowywania danych przez Google są opisane na https://policies.google.com/technologies/retention .

## Twoje prawa
Masz prawo dostępu do danych, ich sprostowania, usunięcia, ograniczenia przetwarzania, sprzeciwu i przenoszenia. Możesz też złożyć skargę do Prezesa Urzędu Ochrony Danych Osobowych (uodo.gov.pl). Nie sprzedajemy danych osobowych i nie udostępniamy ich do reklam personalizowanych.

## Usuwanie danych
Odinstalowanie aplikacji usuwa jej dane z telefonu. Kopię zapasową Androida można usunąć na swoim koncie Google.

## Kontakt
patek.android@gmail.com
