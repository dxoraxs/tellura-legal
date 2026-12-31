---
title: Polityka prywatności Tellura
---

[In English](privacy)

# Polityka prywatności Tellura

*To jest tłumaczenie. Jeśli różni się od [wersji angielskiej](privacy), obowiązuje wersja angielska.*

Ostatnia aktualizacja: 31 grudnia 2026 r.

## Kim jesteśmy

Tellura to aplikacja z audioprzewodnikiem do spacerów po mieście. Tworzy ją niezależny deweloper z siedzibą w Gruzji, który odpowiada za twoje dane. Jeśli masz pytanie dotyczące swoich danych, napisz na vlntn.nzrnko@gmail.com.

## Jakie dane zbieramy

### Twoje konto

Przy pierwszym otwarciu Tellura aplikacja tworzy dla ciebie konto gościa. To losowy identyfikator, niepowiązany z twoim imieniem i nazwiskiem, adresem e-mail ani numerem telefonu. Używamy go, aby przechowywać na naszym serwerze twoje ustawienia, zapisane miejsca, oceny i odsłuchane miejsca. Po zalogowaniu zapisane miejsca, oceny i odsłuchane miejsca wracają, gdy ponownie zainstalujesz aplikację lub zalogujesz się na nowym telefonie; to, co udało ci się zrobić na tym telefonie jako gość, zostaje dodane do twojego konta. W przypadku wcześniejszego jednorazowego odblokowania Tbilisi: logowanie przez Google zachowuje ten zakup na twoim koncie mimo ponownych instalacji i zmiany telefonu; na koncie gościa „Przywróć zakup” z tym samym kontem Google Play przywraca zakup, a gdy zakup należy już do zalogowanego konta, zaloguj się na to konto, aby korzystać z niego na innym telefonie. Otwarte przez ciebie pełne opowieści, liczba pełnych opowieści, które ci zostały, kupione miasto i kupione wcześniej spacery są przechowywane na twoim koncie Tellura. Jeśli korzystasz z konta gościa i zainstalujesz aplikację ponownie bez logowania, stracisz je. Bez tego konta nie można korzystać z aplikacji.

### Logowanie

Jeśli wybierzesz logowanie przez Google (na iPhonie logowanie przez Apple zostanie dodane później), Google przekazuje nam twój adres e-mail oraz imię i nazwisko, a my łączymy je z twoim kontem. Jeśli zamiast tego wybierzesz logowanie adresem e-mail, wyślemy na ten adres jednorazowy kod logowania i zachowamy adres na twoim koncie; używamy go tylko do logowania. Logowanie jest dobrowolne: wszystko w aplikacji działa także na koncie gościa.

### Twoje ustawienia i aktywność

Przechowujemy to, co robisz w aplikacji i co spodziewasz się znaleźć ponownie: język interfejsu i narracji, twoje zainteresowania, zapisane miejsca, odsłuchane miejsca i to, do którego momentu zostały odsłuchane, twoje oceny miejsc i spacerów. Te dane są powiązane z twoim kontem.

### Opinie, które wysyłasz

Jeśli wysyłasz opinię z aplikacji, przechowujemy twoją wiadomość, wybrane tematy, wersję aplikacji, platformę (Android lub iPhone), język aplikacji i liczbę ukończonych spacerów. Opinia jest powiązana z twoim kontem, żebyśmy mogli rozpoznać powtarzające się zgłoszenia. Wysyłanie opinii jest dobrowolne.

### Lokalizacja

Tellura prosi o dostęp do twojej lokalizacji, aby pokazać, gdzie jesteś na mapie i jakie miejsca są w pobliżu. Dzieje się to na twoim telefonie.

Twoja lokalizacja opuszcza telefon w dwóch przypadkach:

- **Trasa piesza**: do miejsca, przez przystanki spaceru lub w nawigatorze. Aplikacja wysyła twoją aktualną pozycję i punkty trasy na nasz serwer, który pyta Mapbox o trasę pieszą i ją odsyła.
- **Przewodnik**: gdy o coś go pytasz. Aplikacja wysyła na nasz serwer twój punkt startowy oraz metę, jeśli została wybrana, a serwer wybiera miejsca w okolicy. Co trafia dalej, opisujemy niżej w części „Przewodnik”.

Podczas spaceru, gdy opowieści włączają się same, Tellura używa twojej lokalizacji także przy wygaszonym ekranie, aby włączyć opowieść, gdy dojdziesz do przystanku. Jeśli zezwolisz na powiadomienia, przez cały ten czas widać powiadomienie. Dzieje się to na twoim telefonie i kończy się, gdy opuścisz spacer, zakończysz go lub wyłączysz tę funkcję na karcie spaceru.

Aplikacja zapamiętuje na twoim telefonie ostatnie z naszych miast, w którym cię wykryła, i czas pobytu. Zapisuje tylko miasto, a nie twoją pozycję, i nigdzie tego nie wysyła. Jeśli włączysz przypomnienia o spacerach, na tej podstawie aplikacja decyduje, czy przypomnieć ci o oglądanym spacerze: tylko wtedy, gdy w ciągu ostatnich 36 godzin twój telefon był w tym mieście. Przypomnienia możesz wyłączyć w ustawieniach aplikacji lub przyciskiem w samym przypomnieniu.

Nie przechowujemy twojej pozycji. Lokalizacja jest dobrowolna: jeśli na nią nie pozwolisz, aplikacja nadal działa, tylko bez punktu „jesteś tutaj” i bez wskazówek dojścia z miejsca, w którym stoisz.

Jeśli korzystasz z funkcji Moje miejsca, Tellura przechowuje zapisane nazwy, ikony i współrzędne na tym urządzeniu do czasu zalogowania. Przy logowaniu aplikacja dodaje te miejsca do twojego profilu, aby można było otwierać je na innych urządzeniach. Pojedyncze miejsca można usuwać w aplikacji. Usunięcie konta usuwa też jego miejsca z naszego serwera.

### Przewodnik

Przewodnik jest dobrowolny i działa po zalogowaniu. Możesz do niego mówić albo stukać w proponowane przez niego odpowiedzi; mowa jest zamieniana na tekst na twoim telefonie, jak opisano w części „Polecenia głosowe”.

Gdy pytasz przewodnika, aplikacja wysyła na nasz serwer twoje słowa, twoje wcześniejsze odpowiedzi w tej rozmowie, język aplikacji, czas lokalny, punkt startowy i metę oraz nazwy, ikony i współrzędne twoich miejsc z sekcji Moje miejsca. Serwer dodaje twoje zainteresowania i miejsca w mieście wokół ciebie, a następnie prosi o odpowiedź **Google Gemini**, model sztucznej inteligencji. Google otrzymuje:

- twoje słowa i dotychczasową rozmowę;
- twoje zainteresowania, język aplikacji i czas lokalny;
- nazwy i ikony twoich miejsc z sekcji Moje miejsca, bez ich współrzędnych;
- listę miejsc w mieście wokół ciebie wraz z odległością i kierunkiem od ciebie. Twoje dokładne współrzędne nie są wysyłane, ale ta lista pokazuje w przybliżeniu, gdzie jesteś;
- prognozę pogody.

Google nie otrzymuje od nas twojego imienia i nazwiska, adresu e-mail ani identyfikatora konta. Google nie wykorzystuje tych zapytań do ulepszania swoich produktów i przechowuje je przez ograniczony czas, aby wykrywać nadużycia. Nie mów przewodnikowi i nie wpisuj w nazwie miejsca niczego, co chcesz zachować dla siebie.

Aby odpowiedź uwzględniała pogodę, nasz serwer pyta **WeatherAPI.com** o prognozę. Wysyła tylko stały punkt w centrum Tbilisi, bez współrzędnych twojego urządzenia, i nic o tobie.

Nie przechowujemy rozmowy. Aby pilnować dziennego limitu, liczymy zapytania według identyfikatora twojego konta i jednokierunkowego skrótu (hash) twojego adresu IP; te liczniki są usuwane w ciągu kilku dni.

### Polecenia głosowe

Polecenia głosowe są dobrowolne. Gdy z nich korzystasz, rozpoznawanie mowy wbudowane w twój telefon zamienia mowę na tekst. Na Androidzie jest to zwykle usługa Google, na iPhonie usługa Apple. Nagranie twojego głosu nigdy nie trafia na nasz serwer.

Następnie aplikacja wysyła na nasz serwer rozpoznany tekst, język i poziom pewności rozpoznawania, a serwer ustala polecenie (na przykład „co dalej” albo „coś w pobliżu”) i je odsyła. Nie przechowujemy tekstu.

### Statystyki użytkowania

Aplikacja zapisuje, co się w niej dzieje, żebyśmy widzieli, co działa: na przykład że otwarto aplikację, otwarto miejsce, odtworzono opowieść i ile jej wysłuchano, rozpoczęto lub ukończono spacer. Każde zdarzenie zawiera identyfikator twojego konta, losowy identyfikator bieżącej sesji aplikacji, wersję aplikacji, język interfejsu i narracji oraz kod kraju z ustawień regionu twojego telefonu (na przykład „GE”). Kod kraju pochodzi z ustawień telefonu, a nie z twojej lokalizacji ani adresu IP.

Przy pierwszym uruchomieniu po instalacji z Google Play aplikacja odczytuje też raz link instalacyjny i zapisuje zawarte w nim znaczniki kampanii, jeśli takie są: źródło (`utm_source`), kampanię (`utm_campaign`) i miasto, dla którego przygotowano link. Dzięki nim wiemy, który link lub film sprowadził ludzi do aplikacji. Nic więcej z linku nie jest przechowywane.

Te zdarzenia nigdy nie zawierają twojego adresu e-mail, imienia i nazwiska, lokalizacji, niczego, co zostało przez ciebie powiedziane lub wpisane. Na serwerze przechowujemy zdarzenia z bieżącego dnia i 90 poprzednich pełnych dni według czasu UTC. Raz dziennie podsumowujemy wcześniejsze zdarzenia i usuwamy poszczególne wpisy. Podsumowania nie zawierają identyfikatorów kont ani sesji.

Gdy uwzględnimy w statystykach pierwsze uruchomienie aplikacji, zaznaczamy to na twoim koncie, żeby ponownie nie zaliczyć cię do nowych użytkowników. Dopóki choć część sesji przypada na ostatnie 90 dni, tymczasowo zaznaczamy, które działania w tej sesji już uwzględniliśmy. Kiedy usuwasz konto, usuwamy te oznaczenia i pozostałe wpisy o zdarzeniach. Zachowujemy zbiorcze podsumowania.

### Raporty o awariach

Gdy aplikacja ulega awarii lub napotyka błąd, wysyła raport do Sentry, żebyśmy mogli go naprawić. Raport zawiera błąd, model telefonu i wersję systemu, wersję aplikacji, identyfikator sesji aplikacji, język interfejsu i narracji oraz informację, czy korzystasz z konta gościa, czy z konta po zalogowaniu. Nie zawiera identyfikatora konta, adresu e-mail, imienia i nazwiska ani lokalizacji, a aplikacja nigdy nie wysyła zrzutów ani nagrań ekranu.

### Zakupy

Tellura sprzedaje jednorazowe zakupy w aplikacji: zakup miasta, który otwiera wszystkie pełne opowieści jednego miasta, oraz pakiet 12 pełnych opowieści, które otwierasz pojedynczo albo od razu dla całego spaceru, w dowolnym mieście. Poprzednia wersja Tellura nadal oferuje karnety na jeden i na trzy spacery. Kupione wcześniej spacery i miasta pozostają otwarte. Miejsca z otwartą przez ciebie pełną opowieścią, liczba pełnych opowieści, które ci zostały, oraz kupione miasta i spacery są przechowywane na twoim koncie Tellura; jeśli za zakup zostaną zwrócone pieniądze, to, co otworzył, zostaje ponownie zamknięte. Płatność obsługuje Google Play, a my nigdy nie widzimy danych twojej karty. Otrzymujemy i przechowujemy token zakupu, identyfikator zamówienia, produkt i czas zakupu i używamy ich tylko do odblokowania treści na twoim koncie. Przy zakupie aplikacja wysyła też do Google Play jednokierunkowy skrót (hash) identyfikatora twojego konta Tellura, aby zakup pozostał przypisany do tego konta. Gdy zakup zostaje zwrócony lub obciążenie cofnięte, przechowujemy zapis o tym, bez żadnego powiązania z twoim kontem, aby nie można było ponownie użyć tego zakupu. Zapis ten zawiera token zakupu, identyfikator zamówienia, czas zwrotu i kody zwrotu przekazane przez Google i pozostaje po usunięciu twojego konta. Wszystko inne z tej części jest usuwane razem z twoim kontem.

### Mapa

Aby narysować mapę, aplikacja pobiera obrazy map z Mapbox. Jak każda strona internetowa, Mapbox widzi twój adres IP i to, którą część mapy oglądasz.

### Tylko na twoim telefonie

Pobrane spacery i nagrania audio, tematy oznaczone przez ciebie jako nieciekawe oraz niektóre ustawienia aplikacji są przechowywane na twoim telefonie i nigdzie nie są wysyłane.

## Czego nie robimy

- Nie sprzedajemy twoich danych.
- Nie wyświetlamy reklam i nie udostępniamy twoich danych reklamodawcom.
- Nie śledzimy cię w innych aplikacjach ani na stronach internetowych.
- Nie nagrywamy ani nie przechowujemy twojego głosu.
- Nie przechowujemy twojej bieżącej lokalizacji. Statystyki użytkowania nigdy nie zawierają lokalizacji ani danych o zapisanych miejscach.

Wszystkie dane przesyłane między aplikacją a naszymi serwerami są szyfrowane (HTTPS).

## Usługi, z których korzystamy

- **Supabase** przechowuje twoje konto i dane oraz uruchamia funkcje naszego serwera. [Polityka prywatności](https://supabase.com/privacy)
- **Resend** dostarcza e-mail z kodem logowania, jeśli logujesz się adresem e-mail. [Polityka prywatności](https://resend.com/legal/privacy-policy)
- **Mapbox** dostarcza obrazy map i trasy piesze. [Polityka prywatności](https://www.mapbox.com/legal/privacy)
- **Google Gemini** odpowiada na zapytania do przewodnika. [Polityka prywatności](https://policies.google.com/privacy), [warunki](https://ai.google.dev/gemini-api/terms)
- **WeatherAPI.com** dostarcza przewodnikowi prognozę pogody. [Polityka prywatności](https://www.weatherapi.com/privacy.aspx)
- **Sentry** otrzymuje raporty o awariach. [Polityka prywatności](https://sentry.io/privacy/)
- **Rozpoznawanie mowy w twoim telefonie** (na większości telefonów z Androidem od Google, na iPhonie od Apple) zamienia mowę na tekst na potrzeby poleceń głosowych. [Polityka prywatności Google](https://policies.google.com/privacy), [polityka prywatności Apple](https://www.apple.com/legal/privacy/)
- **Google** loguje cię, jeśli wybierzesz logowanie przez Google, i wyświetla w aplikacji prośbę o ocenę z Google Play. [Polityka prywatności](https://policies.google.com/privacy)

## Gdzie twoje dane są przechowywane i dokąd są wysyłane

Nasz serwer (Supabase) i wszystko, co przechowuje, znajdują się w Unii Europejskiej, we Frankfurcie w Niemczech.

Cztery usługi, z których korzystamy, działają w USA, gdzie dane osobowe są słabiej chronione niż w Gruzji i UE:

- **Sentry** otrzymuje raporty o awariach.
- **Resend** wysyła e-mail z kodem logowania, jeśli logujesz się adresem e-mail.
- **Mapbox** rysuje mapę i wyznacza trasy piesze: otrzymuje twoją pozycję, gdy prosisz o trasę, i widzi twój adres IP, gdy ładuje się mapa.
- **Google Gemini** udziela odpowiedzi w przewodniku: otrzymuje to, co wymieniono w części „Przewodnik”, i tylko wtedy, gdy pytasz przewodnika.

Serwis pogodowy WeatherAPI.com działa w Wielkiej Brytanii i nie otrzymuje żadnych danych o tobie.

Informuje o tym pierwszy ekran aplikacji, a stuknięcie **Dalej** po wybraniu języka oznacza twoją zgodę na to przekazywanie danych. Aplikacja nie może bez niego działać, więc aby wycofać zgodę, usuń konto i aplikację. Google, które loguje cię przez Google i obsługuje zakupy w Google Play, działa zgodnie z własną polityką prywatności.

## Jak długo przechowujemy dane

Przechowujemy dane twojego konta, dopóki go nie usuniesz. Okres przechowywania zdarzeń opisaliśmy w sekcji „Statystyki użytkowania”. Sentry przechowuje raporty o awariach do 90 dni. Liczniki dziennego limitu przewodnika są przechowywane przez kilka dni. Zapis o zwróconym zakupie jest przechowywany tak długo, jak to potrzebne, aby nie można było ponownie użyć tego zakupu.

## Usuwanie konta

Konto i wszystkie powiązane z nim dane możesz w każdej chwili usunąć w aplikacji. Zobacz, [jak usunąć konto](delete-account.pl).

## Twoje prawa

Możesz zapytać, jakie dane o tobie przechowujemy, poprosić nas o ich poprawienie lub usunięcie. Usunięcie konta w aplikacji usuwa te dane; w każdej innej sprawie napisz na vlntn.nzrnko@gmail.com, a odpowiemy w ciągu 30 dni. Możesz też złożyć skargę do organu ochrony danych osobowych w swoim kraju; w Gruzji jest to Państwowy Urząd Audytu (State Audit Office).

Jeśli twoje dane wyciekną w sposób, który może ci zaszkodzić, powiadomimy organ i ciebie w terminie określonym przez prawo.

## Dzieci

Tellura jest przeznaczona dla dorosłych, czyli osób, które ukończyły 18 lat. Nie zbieramy świadomie danych od dzieci. Jeśli dowiemy się, że konto należy do dziecka, usuniemy je.

## Zmiany

Jeśli ta polityka się zmieni, zaktualizujemy tę stronę i datę na górze.
