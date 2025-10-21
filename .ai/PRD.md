# Dokument wymagań produktu (PRD) – OSINT Agent With Memory

## 1. Przegląd produktu

**OSINT Agent With Memory** to webowa aplikacja analityczna do gromadzenia, kategoryzacji i analizy treści OSINT ze świata cyberbezpieczeństwa. System automatycznie przetwarza strumienie wpisów (na start: Twitter w języku angielskim), zapisuje je w bazie wektorowej, nadaje kategorie zgodnie z dostarczoną taksonomią, wykrywa trendy w ujęciu rolling 24h oraz udostępnia dwa kluczowe widoki analityczne: **Trends** oraz **What’s new in X**. Produkt wspiera pętlę jakości: analitycy mogą akceptować/odrzucać raporty AI i korygować kategorie, co zasila tygodniową kalibrację progów i retrenowanie.

**Architektura docelowa:**
UI w Astro, API w TypeScript, baza wektorowa Qdrant. Przetwarzanie wsadowe na żadanie użytkownika, partycjonowanie po dacie.

**Docelowi użytkownicy:**

* **Importerzy danych OSINT** (odpowiedzialni za batch ingest i jakość danych wejściowych).
* **Analitycy cyberbezpieczeństwa** (konsumpcja trendów, weryfikacja raportów AI, korekty klasyfikacji).

---

## 2. Problem użytkownika

Agregowanie i ręczna kategoryzacja dużych wolumenów danych OSINT (około 100 -1 000 wpisów z twittera importowanych na żądanie użytkownika) jest czasochłonne i podatne na błędy. Brakuje narzędzia, które:

* Zautomatyzuje ingest, twardo zweryfikuje schemat i zadba o deduplikację.
* Skategoryzuje wpisy multi-label według 15-pozycyjnej taksonomii i oznaczy wpisy wymagające uwagi.
* Szybko wykryje i uporządkuje trendy, uwzględniając unikalność autorów oraz sygnały wiarygodności/misinfo.
* Umożliwi audytowalny feedback analityków (accept/reject + reason), by stale poprawiać jakość.

---

## 3. Wymagania funkcjonalne

### 3.1 Ingest i walidacja danych

a) Obsługa wsadowego importu CSV (schemat v1, twarde walidacje, brak pustych pól):

```
timestamp (ISO8601), keywords (lista), tweet (oryginał), clean_tweet (oczyszczony), relevant (bool), entities (lista)
```

b) Walidacja struktury i typów, raport błędów z liniami i przyczyną.
c) Wersjonowanie batchy, statusy: `uploaded → validated → published → failed`.
d) Deduplikacja po `tweet_id` i `hash(clean_tweet)`; deduplikacja RT/quote.
e) Batch digest (metryki, liczba odrzuconych, duplikaty, rozkład kategorii po klasyfikacji).
f) Harmonogram przetwarzania wsadowego co 15 min.

### 3.2 Przechowywanie i edycja wpisów

a) Zapis do Qdrant z embeddingami `clean_tweet`; partycjonowanie po dacie.
b) Manualne tworzenie/edycja/usuwanie wpisów z audytem i wersjonowaniem.
c) Przeglądanie wpisów, filtrowanie po czasie, kategorii, słowach kluczowych i entity.

### 3.3 Klasyfikacja i feedback jakości

a) Multi-label klasyfikacja z progami per kategoria (0.45–0.6).
b) `needs_review` gdy `max-conf < 0.45`.
c) `misinfo_unverified` obniża ranking trendów o ~25%.
d) Interfejs ręcznej korekty kategorii na poziomie wpisu/klastra.
e) Workflow accept/reject raportów AI z reason; telemetryka do raportów tygodniowych.
f) Cotygodniowa kalibracja progów i retrenowanie modelu.

### 3.4 Podobieństwo, klastrowanie i trendy

a) Hybryda podobieństwa: `0.7 * cosine(embedding(clean_tweet)) + 0.2 * overlap(entities/keywords) + 0.1 * Jaccard(shingles)`.
b) Próg klastrów ~0.82; rolling 24h; definicja trendu: ≥5 podobnych wpisów, ≥3 unikalne konta, max. 40% z jednego autora.
c) Ranking trendów: rozmiar klastra, growth, uniqueness, credibility, kara za `misinfo_unverified`.
d) Czas do wykrycia TTD docelowo < 45 min.

### 3.5 Widoki i UX

a) **Trends:** tabela rankingowa trendów z metrykami, rozkładem kategorii, flagami misinfo/credibility; drill-down do przykładowych wpisów i timeline’u.
b) **What’s new in X:** porównanie 24h/7d dla wybranej kategorii, burstiness, top entities/IOC, TL;DR AI.
c) Globalne filtry czasu, kategorii, atrybutów wiarygodności i reputacji autorów.
d) Widoki odświeżane co ≤10 min.

### 3.6 Konta, role i bezpieczeństwo

a) Prosty system kont: rejestracja, logowanie, reset hasła.
b) RBAC: Importer (upload/zarządzanie batchami), Analityk (przegląd/korekta/akceptacja raportów).
c) Audyt: kto/co/kiedy, wersjonowanie wpisów, log zmian i operacji.
d) Podstawowe polityki bezpieczeństwa danych w tranzycie i spoczynku; logowanie operacyjne.
e) MFA/SSO rozważane poza MVP; MFA może być dodane jako opcjonalne.

### 3.7 Metryki, monitoring i BCP

a) SLI/SLO: ingest+walidacja ≤100 min; embedding+klastry ≤300 min; klasyfikacja ≤100 min; odświeżenie widoków ≤100 min; SLA: 3h klasyfikacja + 3h trendy.
b) Monitorowanie: latency pipeline, rozmiary klastrów, % needs_review, duplikaty, burst ratio, udział kont low-reputation.
c) Alerty na anomalie; BCP: snapshoty dzienne, odtwarzanie i reprocessing batchy.
d) Raport jakości tygodniowy: precision/recall i acceptance rate per kategoria/raport.

---

## 4. Granice produktu

### 4.1 W zakresie MVP

a) Import CSV z walidacją, deduplikacją i wersjonowaniem batchy.
b) Manualne tworzenie/przegląd/edycja/usuwanie wpisów.
c) Multi-label klasyfikacja, `needs_review`, korekty ręczne.
d) Wykrywanie trendów rolling 24h z warunkami unikalności autorów.
e) Dwa widoki: **Trends** i **What’s new in X**.
f) RBAC: Importer, Analityk; audyt, wersjonowanie, batch digest.
g) Metryki operacyjne, alerting

### 4.2 Poza zakresem MVP

a) Import wielu formatów (PDF, DOCX itd.).
b) Współdzielenie zestawów między użytkownikami.
c) Integracje z innymi platformami OSINT.
d) Aplikacje mobilne (na start tylko web).
e) Pełny SSO, wymuszone MFA, zaawansowane polityki IAM.
f) Zaawansowany eksport/automatyczne publikacje raportów (szablony do doprecyzowania).

### 4.3 Założenia i ryzyka

a) Źródło danych: Twitter EN, aktualizacje dzienne, 100-1000 wpisów n ażądanie użytkownika.
b) Brak dodatkowych ograniczeń prawnych po stronie integracji z Twitterem – założenie użytkownika.
c) Nierozstrzygnięte: definicja credibility score i źródła danych, progi trendów dla kategorii wysokiego ryzyka, szablon raportu AI, polityka bezpieczeństwa (RPO/RTO, rotacja kluczy), procesy kont (MFA/SSO), dataset ground truth na start, parametry infrastruktury i budżet kosztowy.

---

## 5. Historyjki użytkowników

> Uwaga: Każda historia jest testowalna; zawiera kryteria akceptacji odnoszące się do mierzalnych efektów w UI/API i logach audytu.

#### US-001 — Upload pliku CSV przez Importera

**Opis:** Jako Importer chcę wgrać plik CSV w schemacie v1, aby rozpocząć przetwarzanie batcha.
**Kryteria akceptacji:**

* System przyjmuje tylko pliki zgodne ze schematem v1.
* Po wgraniu tworzony jest rekord batcha ze statusem `uploaded`.
* Widoczny jest postęp i rozmiar pliku; błędy transportu są komunikowane.

#### US-002 — Walidacja schematu i raport błędów

**Opis:** Jako Importer chcę zobaczyć raport walidacji z liniami i przyczynami, aby poprawić dane.
**Kryteria akceptacji:**

* Walidacja uruchamia się automatycznie; status batcha → `validated/failed`.
* Raport zawiera numer wiersza, pole, oczekiwany typ i znalezioną wartość.
* Brak pustych pól; naruszenia blokują publikację.

#### US-003 — Publikacja batcha po walidacji

**Opis:** Jako Importer chcę opublikować zwalidowany batch, aby zasilił klasyfikację i trendy.
**Kryteria akceptacji:**

* Publikacja dostępna tylko dla statusu `validated`.
* Po publikacji status → `published`, generuje się digest (duplikaty, odrzucone, rozkład kategorii).
* Operacja jest audytowana z kontekstem użytkownika i timestampem.

#### US-004 — Obsługa duplikatów i RT/quote

**Opis:** Jako Importer chcę, aby RT/quote i duplikaty były eliminowane, aby nie zaburzać trendów.
**Kryteria akceptacji:**

* Deduplikacja po `tweet_id` i `hash(clean_tweet)` usuwa duplikaty z batcha.
* Raport digest zawiera liczbę usuniętych duplikatów.
* RT/quote nie tworzą oddzielnych wpisów w klastrach.

#### US-005 — Podgląd i edycja wpisu

**Opis:** Jako Analityk chcę podejrzeć i edytować pojedynczy wpis (treść, kategorie), aby poprawić jakość danych.
**Kryteria akceptacji:**

* Edycje są wersjonowane; historia zmian zawiera diff i autora.
* Zmiany odświeżają powiązane klastry w ≤10 min.
* Cofnięcie do poprzedniej wersji jest możliwe.

#### US-006 — Manualne dodanie wpisu

**Opis:** Jako Analityk chcę ręcznie dodać wpis, aby uzupełnić kontekst.
**Kryteria akceptacji:**

* Formularz wymusza wszystkie pola schematu v1.
* Nowy wpis przechodzi klasyfikację i klastrowanie w standardowym pipeline.
* Wpis pojawia się w widokach po odświeżeniu ≤10 min.

#### US-007 — Klasyfikacja multi-label z needs_review

**Opis:** Jako Analityk chcę widzieć kategorie, confidence i flagę `needs_review`, aby decydować o interwencji.
**Kryteria akceptacji:**

* `needs_review` ustawiany gdy `max-conf < 0.45`.
* Progi per kategoria są konfigurowalne w przedziale 0.45–0.6.
* Zmiana klasyfikacji ręcznie aktualizuje telemetrykę.

#### US-008 — Trends – ranking i drill-down

**Opis:** Jako Analityk chcę ranking trendów z metrykami (cluster size, growth, uniqueness, credibility, misinfo), aby priorytetyzować analizę.
**Kryteria akceptacji:**

* Definicja trendu: rolling 24h, ≥5 wpisów, ≥3 unikalne konta, ≤40% z jednego autora.
* `misinfo_unverified` obniża ranking trendu o ok. 25%.
* Drill-down pokazuje timeline, reprezentatywne wpisy i rozkład kategorii.

#### US-009 — What’s new in X – porównanie 24h/7d

**Opis:** Jako Analityk chcę porównywać ostatnie 24h do 7 dni w wybranej kategorii, aby wychwycić zmiany i burstiness.
**Kryteria akceptacji:**

* Widok zawiera różnice w liczbie klastrów, top entities/IOC i TL;DR AI.
* Filtry czasu i kategorii działają łącznie.
* Czas odświeżenia widoku ≤10 min.

#### US-010 — Korekta kategorii na poziomie klastra

**Opis:** Jako Analityk chcę zmienić kategorie całego klastra, aby przyspieszyć porządki.
**Kryteria akceptacji:**

* Zmiana propaguje się do wpisów w klastrze i jest audytowana.
* Wpływ na ranking trendu widoczny po odświeżeniu ≤10 min.
* Konflikty etykiet sygnalizowane badge’ami.

#### US-011 — Accept/Reject raportu AI

**Opis:** Jako Analityk chcę akceptować lub odrzucać raporty AI z podaniem powodu, aby uczyć system.
**Kryteria akceptacji:**

* Każda decyzja wymaga reason (lista + pole tekstowe).
* Decyzje zliczane do acceptance rate per kategoria/raport.
* Dane trafiają do tygodniowego raportu jakości.

#### US-012 — Wyszukiwanie i filtrowanie wpisów

**Opis:** Jako Analityk chcę wyszukiwać po słowach kluczowych, entity, przedziale czasu i kategoriach, aby szybko znaleźć kontekst.
**Kryteria akceptacji:**

* Wyszukiwanie semantyczne (embedding) + filtry słownikowe łączone logicznie.
* Wyniki posortowane po mieszanym score podobieństwa.
* Paginacja i licznik wyników działają deterministycznie.

#### US-013 — Audyt operacji i wersjonowanie

**Opis:** Jako Użytkownik chcę mieć pełny audyt kto/co/kiedy dla wpisów, klastrów i batchy.
**Kryteria akceptacji:**

* Log zawiera użytkownika, akcję, timestamp, poprzednią i nową wartość.
* Eksport logu do CSV dostępny z UI.
* Wyszukiwanie w audycie po zakresie czasu i typie akcji.

#### US-014 — Alarmy na anomalie pipeline

**Opis:** Jako Operator chcę otrzymywać alerty na anomalie (latency, burst ratio, % needs_review), aby reagować.
**Kryteria akceptacji:**

* Progi alertów konfigurowalne per metryka.
* Alert zawiera link do dashboardu i kontekstu batcha.
* Test E2E: sztucznie opóźniony etap wyzwala alert w ≤5 min.

#### US-015 — Retencja i snapshoty

**Opis:** Jako Operator chcę mieć snapshoty dzienne i retencję CSV 30–90 dni, by odtworzyć system.
**Kryteria akceptacji:**

* Snapshot tworzy się automatycznie raz dziennie; reprocessing batchy działa.
* Usunięte CSV po przekroczeniu retencji są raportowane.
* Test BCP: odtworzenie na świeżym środowisku kończy się sukcesem.

#### US-016 — Logowanie i rejestracja

**Opis:** Jako Użytkownik chcę zarejestrować konto, zalogować się i wylogować, aby korzystać z systemu.
**Kryteria akceptacji:**

* Rejestracja wymaga unikalnego e-maila i silnego hasła.
* Logowanie tworzy sesję z rozsądną ważnością; wylogowanie natychmiast ją unieważnia.
* Blokada konta po N nieudanych próbach logowania (N konfigurowalne).

#### US-017 — Reset hasła

**Opis:** Jako Użytkownik chcę zresetować hasło przez e-mail, aby odzyskać dostęp.
**Kryteria akceptacji:**

* Link resetu jest jednorazowy i ograniczony czasowo.
* Hasło spełnia politykę złożoności.
* Zdarzenie resetu jest audytowane.

#### US-018 — RBAC – Importer

**Opis:** Jako Importer chcę mieć uprawnienia do uploadu i zarządzania batchami, ale bez dostępu do akceptacji raportów.
**Kryteria akceptacji:**

* Uprawnienia ograniczają dostęp do funkcji publikacji/rollback batcha.
* Próba niedozwolona zwraca czytelny komunikat i jest logowana.
* Testy roli potwierdzają izolację dostępu.

#### US-019 — RBAC – Analityk

**Opis:** Jako Analityk chcę przeglądać trendy, akceptować/odrzucać raporty i korygować kategorie, ale bez uploadu batchy.
**Kryteria akceptacji:**

* Brak dostępu do widoków uploadu i publikacji batchy.
* Korekty kategorii wymagają autoryzacji roli.
* Wszystkie akcje są audytowane.

#### US-020 — Harmonogram przetwarzania

**Opis:** Jako Importer chcę, aby batch był automatycznie przetworzony co 15 min od publikacji.
**Kryteria akceptacji:**

* Każdy opublikowany batch trafia do kolejki co ≤15 min.
* Widoczne są znaczniki czasowe etapów pipeline.
* Opóźnienia >SLO generują alert.

#### US-021 — Widoczność latency pipeline

**Opis:** Jako Analityk chcę widzieć, kiedy wpis przechodzi etapy pipeline, aby ocenić aktualność danych.
**Kryteria akceptacji:**

* Timeline etapu: ingest, walidacja, embedding+klastry, klasyfikacja, odświeżenie widoków.
* Aktualizacja timeline w czasie zbliżonym do rzeczywistego.
* Eksport timeline do CSV/JSON.

#### US-022 — Filtry wiarygodności i reputacji

**Opis:** Jako Analityk chcę filtrować trendy po wstępnych sygnałach credibility i reputacji autorów.
**Kryteria akceptacji:**

* Filtr działa niezależnie od kategorii i czasu.
* Brak zewnętrznych źródeł w MVP – sygnały wstępne (np. staż konta) są oznaczone jako eksperymentalne.
* Użycie filtrów wpływa na ranking widocznie i deterministycznie.

#### US-023 — Edge case – dominacja jednego autora

**Opis:** Jako Analityk chcę, aby trend nie był oparty głównie na jednym autorze.
**Kryteria akceptacji:**

* Jeśli udział jednego autora >40%, trend traci status lub spada w rankingu.
* UI wskazuje powód degradacji.
* Zmiana progu jest konfigurowalna i audytowana.

#### US-024 — Edge case – burst i szum

**Opis:** Jako Analityk chcę odróżnić krótkotrwałe bursty od trwałych trendów.
**Kryteria akceptacji:**

* Metryka growth uwzględnia tempo napływu w rolling 24h.
* Trendy o niskiej stabilności są oznaczone badge’em.
* Wyłączenie burstów z raportu jest możliwe z uzasadnieniem.

#### US-025 — Edge case – masowe needs_review

**Opis:** Jako Operator chcę alert gdy % `needs_review` przekroczy próg, aby zdiagnozować model.
**Kryteria akceptacji:**

* Próg konfigurowalny; alert zawiera top kategorie i przykładowe wpisy.
* Log korelacji z ostatnimi deployami modeli.
* Widok porównawczy przed/po kalibracji.

#### US-026 — Re-class feedback loop

**Opis:** Jako Analityk chcę, aby manualne korekty zasilały retrenowanie i kalibrację tygodniową.
**Kryteria akceptacji:**

* Każda korekta trafia do zbioru feedbackowego z metadanymi.
* Raport tygodniowy pokazuje wpływ korekt na precision/recall.
* Po kalibracji progi są zapisywane z wersją i notatką.

#### US-027 — Wydajność i SLA/SLO

**Opis:** Jako Użytkownik chcę, aby dane i trendy były dostępne w ramach SLA 1h + 1h.
**Kryteria akceptacji:**

* Klasyfikacja w ≤60 min od publikacji batcha w 95 percentylu.
* Odświeżenie trendów w ≤60 min w 95 percentylu.
* Dashboard SLO prezentuje 7-dniowy rolling percentyl.

#### US-028 — Bezpieczny dostęp – wymogi minimalne

**Opis:** Jako Użytkownik chcę, aby sesje były zabezpieczone i dane szyfrowane w tranzycie/spoczynku.
**Kryteria akceptacji:**

* TLS w tranzycie; szyfrowanie danych w spoczynku na warstwie magazynu.
* Sesja posiada rozsądny timeout bezczynności.
* Logowania bezpieczeństwa są dostępne dla audytu.

#### US-029 — Zarządzanie kontem i profil

**Opis:** Jako Użytkownik chcę zmienić hasło i podstawowe dane profilu.
**Kryteria akceptacji:**

* Zmiana hasła wymaga hasła bieżącego lub linku resetu.
* Potwierdzenie zmian profilu e-mailem.
* Audyt zmian konta.

#### US-030 — Przegląd batch digest i rollback

**Opis:** Jako Importer chcę przeglądać digest batcha i móc wykonać rollback publikacji, gdy wykryję błąd.
**Kryteria akceptacji:**

* Digest prezentuje m.in. liczbę duplikatów, % `needs_review`, rozkład kategorii.
* Rollback dostępny tylko dla najnowszej publikacji; operacja audytowana.
* Rollback uruchamia reprocessing w kolejce i aktualizuje widoki.

#### US-031 — Ograniczenie rozmiaru i chunking uploadu

**Opis:** Jako Importer chcę wgrywać duże pliki z chunkingiem i wznawianiem.
**Kryteria akceptacji:**

* Upload chunked z wznawianiem po przerwie.
* Limit rozmiaru konfigurowalny; UI pokazuje postęp.
* Po scaleniu wykonywana jest integralność (checksum).

#### US-032 — Kompatybilność wersji schematu

**Opis:** Jako Importer chcę jasny komunikat, gdy wersja CSV ≠ v1.
**Kryteria akceptacji:**

* Wersja schematu w metadanych pliku jest wymagana.
* Niekompatybilny plik blokuje walidację z precyzyjnymi wskazówkami.
* Zdarzenie jest audytowane.

#### US-033 — Eksport wyników wyszukiwania

**Opis:** Jako Analityk chcę wyeksportować wyniki wyszukiwania do CSV.
**Kryteria akceptacji:**

* Eksport respektuje aktywne filtry.
* Plik zawiera identyfikatory wpisów i klastrów.
* Operacja jest audytowana.

#### US-034 — Wskaźniki reputacji autorów

**Opis:** Jako Analityk chcę widzieć uproszczone wskaźniki reputacji (np. staż konta) jako kontekst.
**Kryteria akceptacji:**

* Oznaczenie jako eksperymentalne; brak zależności od zewnętrznych integracji w MVP.
* Widoczne w tooltipie i filtrach.
* Brak wpływu na dopuszczalność trendu, jedynie na ranking.

#### US-035 — Odporność na skoki wolumenu

**Opis:** Jako Operator chcę, aby system stabilnie działał przy burstach wejściowych.
**Kryteria akceptacji:**

* Kolejki autoskalują się w bezpiecznych granicach; brak utraconych zadań.
* Monitorowana metryka burst ratio; alert powyżej progu.
* TTD pozostaje <45 min w 95 percentylu przy skoku 2× mediany.

#### US-036 — Widok timeline klastra

**Opis:** Jako Analityk chcę zobaczyć ewolucję klastra w czasie.
**Kryteria akceptacji:**

* Wykres liczby wpisów w klastrze w rolling 24h.
* Zaznaczenia zdarzeń: publikacje batchy, korekty etykiet.
* Eksport wykresu do PNG.

#### US-037 — Znakowanie `misinfo_unverified`

**Opis:** Jako Analityk chcę jasno widzieć, które wpisy/klastry są oznaczone `misinfo_unverified`.
**Kryteria akceptacji:**

* Badge na poziomie wpisu/klastra.
* Ranking trendu obniżony o ~25% punktów.
* Filtr pozwala wykluczyć lub tylko przeglądać te elementy.

#### US-038 — Raport jakości tygodniowy

**Opis:** Jako Zespół chcemy tygodniowy raport z precision/recall, acceptance rate i % `needs_review`.
**Kryteria akceptacji:**

* Raport generowany automatycznie co tydzień.
* Sekcje per kategoria i per raport AI.
* Dostępny w UI i jako pobranie CSV.

#### US-039 — Widok szczegółów wpisu z embeddingiem

**Opis:** Jako Analityk chcę podejrzeć embedding i najbliższych sąsiadów (k-NN).
**Kryteria akceptacji:**

* Lista top-k podobnych wpisów z metryką podobieństwa.
* Linki do klastrów, do których należą sąsiedzi.
* Czas odpowiedzi zapytania k-NN ≤1 s w 95 percentylu (dla k≤20).

#### US-040 — Logi operacyjne i zdrowie usług

**Opis:** Jako Operator chcę widok zdrowia usług (API, kolejki, Qdrant).
**Kryteria akceptacji:**

* Zielony/żółty/czerwony status per komponent.
* Link do ostatnich błędów i retry rate.
* Test awarii komponentu aktualizuje status w ≤1 min.

---

## 6. Metryki sukcesu

### 6.1 Jakość analityczna

a) ≥75% raportów AI akceptowanych przez użytkowników w ujęciu tygodniowym.
b) Każdy wpis skategoryzowany lub odrzucony: 0% nieprzypisanych; alert przy odchyleniu.
c) Precision/recall per kategoria: utrzymanie lub trend wzrostowy w raportach tygodniowych.
d) Efektywność trendów: TTD <45 min w 95 percentylu; stabilność rankingów (niska fluktuacja bez zmian w danych).

### 6.2 Wydajność i niezawodność

a) SLO etapów: ingest+walidacja ≤100 min; embedding+klastry ≤300 min; klasyfikacja ≤100 min; odświeżenie widoków ≤100 min.
b) SLA: klasyfikacja ≤600 min i trendy ≤600 min.
c) Uptime UI/API ≥99.5% miesięcznie.
d) Skuteczność deduplikacji: redukcja duplikatów ≥95% w batchach.
e) Burst handling: brak backlogu >2× okno 15-minutowe dłużej niż 30 min.

### 6.3 Użyteczność i adopcja

a) Czas do pierwszego insightu: <10 min od publikacji batcha do widoczności w **Trends**.
b) Udział manualnych korekt maleje o ≥10% m/m po 6 tygodniach.
c) Aktywność użytkowników: co najmniej 2 sesje/tydzień na analityka, 1 upload/tydzień na importera.

### 6.4 Operacyjność i bezpieczeństwo

a) Pokrycie audytem 100% operacji mutujących.
b) Odzyskanie z dziennego snapshotu w testach BCP ≤2 h; RPO ≤24 h.
c) 0 incydentów związanych z brakiem szyfrowania w tranzycie/spoczynku.

---

## Checklist po PRD

* Każdą historię można przetestować – każda ma mierzalne kryteria akceptacji.
* Kryteria akceptacji są jasne i konkretne – odnoszą się do UI/API, logów i metryk.
* Zestaw historyjek pokrywa funkcjonalne MVP aplikacji: ingest, walidacja, klasyfikacja, trendy, UX, RBAC, audyt, monitoring i BCP.
* Wymagania dot. uwierzytelniania i autoryzacji są uwzględnione: **US-016, US-017, US-018, US-019, US-028, US-029**.
