<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/header-light.svg">
  <img alt="Safe AI — Lokalna konsola bezpieczeństwa danych i obsługi incydentów" src="docs/assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://sites.google.com/student.pwr.edu.pl/safeai"><strong>Strona projektu (Google Sites)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://sites.google.com/student.pwr.edu.pl/safeai/safe-ai"><strong>Uruchom wersję demonstracyjną online</strong></a>
  <br />
  <a href="#2-architektura-systemu-i-granica-air-gap">Architektura</a>
  &nbsp;&middot;&nbsp;
  <a href="#3-silnik-anonimizacji-i-analizy-ryzyk">Anonimizacja</a>
  &nbsp;&middot;&nbsp;
  <a href="#4-silnik-klasyfikacji-incydentów-triage">Incident Triage</a>
  &nbsp;&middot;&nbsp;
  <a href="#5-kryptograficzny-rejestr-audytu-zero-pii">Audyt Zero-PII</a>
  &nbsp;&middot;&nbsp;
  <a href="#6-model-zagrożeń-i-weryfikacja-audytowa">Model zagrożeń</a>
  &nbsp;&middot;&nbsp;
  <a href="#8-demonstracja-online-i-wdrożenie-air-gap">Demo i Air-Gap</a>
  &nbsp;&middot;&nbsp;
  <a href="#10-licencja-i-prawa-autorskie">Licencja</a>
</p>

---

**Safe AI** to własnościowa, samowystarczalna, jednoplikowa konsola przeglądarkowa (*single-file HTML, zero dependencies*) zaprojektowana do pracy w środowiskach o wysokich wymaganiach prywatności, poufności i zgodności regulacyjnej. Całość przetwarzania — od binarnej ekstrakcji dokumentów PDF/Office, przez deterministyczną anonimizację przed użyciem zewnętrznych modeli językowych (LLM) oraz wieloreżimową klasyfikację incydentów cyberbezpieczeństwa, po kryptograficzne rejestrowanie operacji i generowanie raportów PDF 1.4 — zachodzi wyłącznie w ulotnej pamięci operacyjnej RAM urządzenia użytkownika.

> [!IMPORTANT]
> **Gwarancja techniczna, nie deklaracja:** aplikacja wymusza na poziomie silnika przeglądarki restrykcyjną politykę `Content-Security-Policy: default-src 'none'; connect-src 'none'; object-src 'none'; form-action 'none'` oraz nie wykonuje żadnych zapisów w `localStorage`, `sessionStorage`, `IndexedDB` ani plikach cookie. W wariancie licencjonowanym działa w pełnym trybie offline (`file://`), bez backendu, bez zewnętrznych bibliotek i bez tworzenia nowego procesora danych w rozumieniu RODO.

> [!CAUTION]
> **Oprogramowanie własnościowe (*All Rights Reserved*):** Niniejsze repozytorium pełni wyłącznie rolę publicznej dokumentacji technicznej i wizytówki projektu. Kod źródłowy aplikacji utrzymywany jest w prywatnym repozytorium. Zabrania się kopiowania, modyfikowania, rozpowszechniania i wdrażania oprogramowania lub jego dokumentacji bez uprzedniej pisemnej zgody autora. Szczegóły znajdują się w pliku [`LICENSE`](./LICENSE) oraz w sekcji [10. Licencja i prawa autorskie](#10-licencja-i-prawa-autorskie).

---

## 1. Kontekst rynkowy i regulacyjny (2025–2026)

Projekt odpowiada na jednoczesne zderzenie trzech zjawisk w Polsce i Unii Europejskiej: niekontrolowanej adopcji narzędzi generatywnej AI (*Shadow AI*), skokowego wzrostu liczby ataków ransomware oraz kumulacji czterech nakładających się reżimów prawnych (**RODO, DORA, NIS2/KSC, EU AI Act**).

| Obszar | Zweryfikowany wskaźnik (2025–2026) | Implikacja operacyjna | Źródło |
| :--- | :--- | :--- | :--- |
| **Koszt naruszeń i Shadow AI** | **4,99 mln USD** (+12% r/r); **43%** incydentów z udziałem Shadow AI; **68%** firm bez polityk zarządzania AI | Samo zakazywanie AI wypycha pracowników na prywatne konta bez DPA | *IBM Cost of a Data Breach 2026* |
| **Wycieki w promptach** | **39,7%** transferów danych do narzędzi AI zawiera informacje wrażliwe | Konieczność lokalnej redakcji *przed* wklejeniem tekstu do LLM | *Cyberhaven AI Risk Report 2026* |
| **Skala cyberataków w Polsce** | **260 783** unikalne incydenty (+152% r/r); **179** ataków ransomware | Presja czasu w pierwszych godzinach ataku w szpitalach, JST i MŚP | *Raport Roczny CERT Polska 2025* |
| **Egzekucja RODO w Polsce** | **64,4 mln zł** kar (+363% r/r); **22 435** zgłoszonych naruszeń (+51% r/r) | Wysokie ryzyko kar za spóźnione lub niespójne zgłoszenia (Art. 33–34) | *Podsumowanie UODO 2025* |
| **Luka kadrowa i budżetowa** | **72%** polskich szkół bez dedykowanego informatyka; komercyjne DLP: **42–60 USD/os./mies.** | Potrzeba narzędzia klasy *zero-infrastructure, zero-IT, BYOD-ready* | *Raport „Cyfrowa Szkoła 2026”* |

### Zidentyfikowane problemy operacyjne, które adresuje Safe AI
1. **Brak bezpiecznego pomostu między dokumentem a LLM:** pracownicy wklejają umowy, dokumentację medyczną, dane kadrowe i konfiguracje IT bezpośrednio do chmurowych czatów AI, nie mając narzędzia pozwalającego odwracalnie zanonimizować dane po swojej stronie.
2. **Paraliż decyzyjny w pierwszych godzinach po incydencie:** zespoły bez dedykowanego działu GRC/SOC nie potrafią szybko rozstrzygnąć kolizji regulacyjnych (np. *lex specialis* DORA względem NIS2, różnica między zegarem technicznym $T_0$ a zegarem $T_{0,\text{RODO}}$) ani wiarygodnie udokumentować oceny ryzyka ENISA.
3. **Ryzyko łańcucha dostaw (*supply-chain*) i procesorów danych:** wdrożenie klasycznych narzędzi SaaS DLP wymaga wielomiesięcznych audytów dostawcy, umów powierzenia (DPA), agentów MDM oraz stałych opłat subskrypcyjnych za stanowisko.

---

## 2. Architektura systemu i granica Air-Gap

Zamiast klasycznego modelu klient–serwer, cały system (parsery formatów binarnych, deterministyczny silnik redakcji, reguły kolizyjne prawa, kryptografia RFC 6234 oraz generator PDF 1.4) został zaimplementowany bez zewnętrznych zależności i kompilowany jest do pojedynczego artefaktu HTML. Taka architektura:
- całkowicie eliminuje wektor ataków na zewnętrzne pakiety (*supply-chain / CDN compromise*),
- pozwala audytorowi zweryfikować integralność całego oprogramowania pojedynczą sumą kontrolną **SHA-256**,
- nie wymaga serwera aplikacyjnego, bazy danych, instalatora ani uprawnień administratora systemu,
- umożliwia uruchomienie na odizolowanych stacjach roboczych (*Air-Gap*) bez dostępu do sieci.

```mermaid
flowchart TB
    subgraph HOST ["Urządzenie użytkownika — Środowisko odizolowane (CSP connect-src 'none')"]
        direction TB
        IN["Dokument źródłowy<br/>PDF · DOCX · XLSX · PPTX · ODT · RTF · EML · CSV · ZIP"]
        
        subgraph RAM ["Ulotna pamięć operacyjna RAM (0 zapisów na dysk / Storage)"]
            direction TB
            MAGIC["Detektor Magic Bytes + Dekoder UTF-8 / UTF-16 / Win-1250 / ISO-8859-2<br/>Własne parsery w czystym JS (limity anty-PDF-bomb i anty-ZIP-bomb)"]
            
            subgraph M1 ["Moduł 1 — Anonimizacja i Analiza Ryzyk"]
                GUARD["Silnik deterministyczny O(N)<br/>Mapa bitowa zajętości · ~40 kategorii · 13 walidatorów"]
                RISK["Klasyfikator poufności + Analizator EU AI Act / RODO<br/>Detekcja negacji kontekstowej (okno 80 znaków wstecz)"]
                VAULT["Skarbiec Tokenów + Korekta HIL<br/>Mapowanie 1:1 (ukryte w @media print)"]
            end

            subgraph M2 ["Moduł 2 — Incident Triage"]
                TRIAGE["Silnik wieloreżimowy (6 jurysdykcji · 5 profili)<br/>Zegary T0 / T0_RODO · Lex specialis DORA · ENISA"]
                DRAFTS["Generator 6 szkiców Zero-PII<br/>CSIRT 24h/72h · DORA/KNF · UODO · Art. 34 (mObywatel) · RCA"]
            end

            subgraph M3 ["Moduł 3 — Kryptograficzny Rejestr Audytu Zero-PII"]
                LEDGER["Kolejka audytowa (auditQueue) + Kanoniczny JSON<br/>Łańcuch SHA-256 / opcjonalny podpis HMAC-SHA256"]
                EXPORT["Eksporter: JSON · CSV (anty-Formula Injection) · Native PDF 1.4"]
            end

            REID["Lokalny moduł Re-ID<br/>Odtwarzanie oryginałów wyłącznie w RAM"]
        end

        PURGE["purgeAllVolatileRam()<br/>Dwuetapowe zerowanie struktur + nowe ziarno CSPRNG"]
    end

    LLM["Zewnętrzny model LLM<br/>(ChatGPT · Claude · Gemini)"]

    IN --> MAGIC --> GUARD
    GUARD --> RISK
    GUARD --> VAULT
    GUARD -. "wyłącznie metadane i prefiksy SHA-256" .-> LEDGER
    M1 -- "eskalacja bez PII" --> TRIAGE
    TRIAGE --> DRAFTS
    TRIAGE -. "wyłącznie metadane i wynik ENISA" .-> LEDGER
    LEDGER --> EXPORT

    GUARD == "Zanonimizowany prompt<br/>[OSOBA_1], [PESEL_1]" ==> LLM
    LLM == "Odpowiedź z tokenami" ==> REID
    VAULT -. "lokalna mapa" .-> REID
    PURGE -. "nieodwracalne czyszczenie" .-> RAM
```

### Rozdział wersji demonstracyjnej i artefaktu licencyjnego
- **Wersja demonstracyjna online (Google Sites):** przeznaczona do zapoznania się z możliwościami konsoli, uruchomienia 20 wbudowanych scenariuszy szkoleniowych oraz weryfikacji braku ruchu sieciowego w `DevTools`. Ze względu na ochronę własności intelektualnej kod osadzony online jest zminifikowany i zobfuskowany.
- **Wersja produkcyjna Air-Gap (licencjonowana):** pojedynczy, samowystarczalny artefakt `SafeAI.html` dostarczany uprawnionym podmiotom wraz z sumą kontrolną SHA-256; możliwość niezależnego audytu pełnego kodu źródłowego na podstawie odrębnej umowy licencyjnej / NDA.

---

## 3. Silnik anonimizacji i analizy ryzyk

### Przykład działania w pamięci RAM (z ekstrakcją ukrytych danych)

Poniższy blok `diff` ilustruje deterministyczną transformację dokumentu wejściowego przed przekazaniem go do zewnętrznego modelu językowego — z uwzględnieniem odmiany polskich imion i nazwisk przez przypadki, walidacji sumy kontrolnej PESEL oraz odczytu ukrytych hiperłączy z warstwy adnotacji PDF (`/URI`):

```diff
- Pacjent: Jan Kowalski (karta Jana Kowalskiego), PESEL 85041201234
- Rozpoznanie: ICD-10: F32.1 | Konto zwrotu: PL61109010140000071219812874
- Kontakt: +48 601 222 333 | Link ukryty w adnotacji PDF (/URI): mailto:jan.kowalski@firma.pl
+ Pacjent: [OSOBA_1] (karta [OSOBA_1]), PESEL [PESEL_1]
+ Rozpoznanie: [ZDROWIE_ART9_1] | Konto zwrotu: [IBAN_1]
+ Kontakt: [TELEFON_1] | Link ukryty w adnotacji PDF (/URI): [EMAIL_1]
```

Po wygenerowaniu odpowiedzi przez zewnętrzny model językowy użytkownik wkleja ją do lokalnej zakładki **Odtwarzanie (Re-ID)**. Tokeny (`[OSOBA_1]`, `[IBAN_1]` itd.) są zamieniane z powrotem na pierwotne wartości ze Skarbca Tokenów wyłącznie w pamięci RAM przeglądarki, bez ponownego kontaktu z zewnętrznym serwisem.

### Kluczowe mechanizmy inżynierskie Modułu 1

- **Rozwiązywanie kolizji dopasowań w czasie liniowym $O(N)$:** nakładające się wykrycia (np. ciąg cyfr wewnątrz dłuższego identyfikatora lub numer telefonu mylony z numerem konta) są rozstrzygane deterministycznie za pomocą mapy bitowej zajętości znaków według hierarchii priorytetów kategorii oraz długości dopasowania.
- **Konfiguracja branżowa i pętla Human-in-the-Loop (HIL):**
  - **4 presety operacyjne:** *Standardowy*, *Maksymalny*, *HR i Medycyna*, *IT/DevOps*.
  - **3 tryby redakcji:** odwracalne tokeny mapowane 1:1 (do pracy z LLM i Re-ID), trwała cenzura blokowa oraz maskowanie częściowe.
  - **Inspektor Kolumn CSV/TSV:** strukturalne rozpoznawanie arkuszy tekstowych pozwalające zanonimizować wybrane kolumny jednym kliknięciem.
  - **Korekta ręczna w Skarbcu:** operator może ręcznie dodać pominiętą frazę lub wykluczyć fałszywy alarm; zmiana generuje zbiorczy wpis korekty HIL w kryptograficznym rejestrze audytu (bez zapisywania treści danych).
- **Klasyfikator poufności i analizator EU AI Act / RODO z detekcją negacji kontekstowej:**
  - Automatycznie flaguje przesłanki zakazanych praktyk z **Art. 5 EU AI Act**, systemów wysokiego ryzyka z **Załącznika III** oraz danych szczególnych kategorii i wyroków z **Art. 8–10 RODO**.
  - Analizuje okno do **80 znaków wstecz** w obrębie klauzuli pod kątem wyrażeń przeczących (np. *„nie stosujemy”*, *„zakazujemy”*, *„wykluczamy”*, *„prohibit”*), ograniczając fałszywe alarmy przy skanowaniu polityk zgodności, regulaminów i umów.
- **Reguły niestandardowe z ochroną anty-ReDoS:** organizacja może zdefiniować do **50 własnych fraz lub wyrażeń regularnych** (`/regex/`) oraz do **80 wyjątków na białej liście**. Każde wyrażenie przechodzi statyczną analizę bezpieczeństwa (`isSafeUserRegex` — wykrywanie zagnieżdżonych kwantyfikatorów i katastrofalnego nawrotu) oraz podlega twardemu limitowi wykonania **80 ms na regułę**.

<details>
<summary><strong>Specyfikacja techniczna: 13 walidatorów matematycznych i ~40 kategorii danych</strong></summary>

<br/>

| Grupa | Wykrywane byty i mechanizm weryfikacji |
| :--- | :--- |
| **Identyfikatory z sumą kontrolną (13 walidatorów)** | PESEL (wagi + walidacja zakodowanej daty urodzenia 1800–2299), NIP / VAT (Mod-11), REGON (9 i 14 cyfr), polskie dowody osobiste, IBAN / 26-cyfrowy NRB (Mod-97), karty płatnicze (algorytm Luhna 13–19 cyfr), IPv4 / IPv6 (z odrzucaniem znaczników czasu `HH:MM:SS` i numerów wersji oprogramowania), VIN (ISO 3779), US SSN, IMEI (Luhn), polskie księgi wieczyste (KW), współrzędne GPS. |
| **Dane medyczne (Art. 9 RODO)** | Kody ICD-10 / ICD-11, numery e-recept, e-skierowań i e-ZLA, identyfikatory NFZ, EKUZ, PWZ, MRN, oznaczenia grup krwi. |
| **Sekrety IT i DevOps** | Bloki kluczy prywatnych PEM / PGP / SSH, ciągi połączeń baz danych (`postgres://`, `mongodb+srv://`, `mysql://`, `redis://` itp.), tokeny JWT, klucze API (OpenAI, Anthropic, Stripe, AWS, GitHub, Slack i in.), nagłówki `Authorization`, wpisy `.env`, hasła, kody PIN / CVV / OTP. |
| **Dane osobowe i organizacyjne** | Słowniki imion polskich, ukraińskich i międzynarodowych z automatycznym generowaniem polskich odmian przez przypadki, obsługą tytułów zawodowych/naukowych, wersalików, szyku odwróconego i rozbudowanych list *stopwords*; adresy (PL/US/UK/DE/FR), podmioty z formą prawną, sygnatury akt i umów, kody SWIFT/BIC, adresy portfeli kryptowalutowych. |

</details>

<details>
<summary><strong>Specyfikacja techniczna: Własne parsery binarne w czystym JS (Zero Dependencies)</strong></summary>

<br/>

Wszystkie pliki (limit wejściowy: **15 MB / 250 000 znaków**) są identyfikowane nie tylko po rozszerzeniu, lecz także po binarnych sygnaturach (*magic bytes*, m.in. `%PDF`, `PK`, `{\rtf`, `OLE2`), z automatyczną detekcją kodowania (BOM UTF-8/UTF-16, ścisły UTF-8, Windows-1250, ISO-8859-2).

- **Parser PDF 1.5+ (czysty JS):** obsługa obiektów pośrednich i strumieni `/ObjStm`, łańcuchów filtrów (`FlateDecode` z własną implementacją RFC 1951 Inflate, `ASCIIHex`, `ASCII85`, `RunLength`, `LZW`, predyktory PNG/TIFF), map znaków `/ToUnicode` (CMap), pełnej tablicy Adobe Glyph List (polskie znaki diakrytyczne i ligatury) oraz macierzy transformacji 2D tekstu (`ctm`, `tm`, `tlm`, zagnieżdżone Form XObjects — usuwanie artefaktów *faux-bold* i sklejania wyrazów).
  - **Ekstrakcja ukrytych danych:** odczytuje warstwę adnotacji `/URI` (np. ukryte adresy `mailto:`, profile LinkedIn lub linki osadzone pod ikonami w CV).
  - **Ochrona zasobów:** twarde limity anty-PDF-bomb (maks. **25 000 obiektów**, **500 stron**, **32 MB bufora dekompresji**) oraz jawna diagnostyka plików zaszyfrowanych (`/Encrypt`) i skanów obrazkowych bez warstwy tekstowej.
- **Parsery pakietów biurowych i archiwów (własny czytnik ZIP):** limity anty-ZIP-bomb (maks. **2 000 wpisów**, **20 MB/plik**, **30 MB łącznie**). Obsługuje `DOCX` (treść, tabele, nagłówki, stopki, przypisy, komentarze oraz zewnętrzne relacje z `.rels`), `XLSX` (arkusze, `sharedStrings`, serializacja TSV), `PPTX` (slajdy + notatki prezentera), `ODT`/`ODS`/`ODP`, `EPUB` i archiwa `ZIP`.
- **Poczta, formaty tekstowe i starsze binaria:** `EML` (nagłówki RFC 2047, MIME Base64 / Quoted-Printable), `RTF` (polskie znaki `windows-1250`), `HTML`/`XHTML` (usuwanie `<script>`, `<style>`, `<svg>`), `CSV`, `TSV`, `JSON`, `XML`, `YAML`, `MD`, `LOG`, `INI`/`CFG`, `SQL`, `ICS`, `VCF` oraz awaryjna ekstrakcja UTF-16LE ze starszych binarnych `DOC`/`XLS` z jawnym ostrzeżeniem diagnostycznym.

</details>

---

## 4. Silnik klasyfikacji incydentów (Triage)

Moduł 2 porządkuje ścieżkę decyzyjną i terminy ustawowe w pierwszych godzinach po wykryciu incydentu bezpieczeństwa lub naruszenia ochrony danych osobowych. Obsługuje **6 jurysdykcji** (Polska, UE ogólny, Niemcy, Francja, Irlandia, Holandia) oraz **5 profili podmiotów** (podmiot kluczowy NIS2/KSC, podmiot ważny NIS2/KSC, sektor finansowy DORA, administracja publiczna, podmiot komercyjny RODO).

### Graf decyzyjny kolizji regulacyjnych i zegarów SLA

```mermaid
flowchart LR
    INC["Wykrycie incydentu<br/>Dwa niezależne zegary:<br/>T0 (techniczny) vs T0_RODO (dane)"] --> SEC{"Profil podmiotu"}

    SEC -- "Sektor finansowy" --> DORA["DORA (od 17.01.2025)<br/>Lex specialis wyłącza NIS2<br/>KNF: 4h → +72h → +1 mies."]
    SEC -- "Kluczowy / Ważny<br/>(szpital, JST, wodociągi)" --> NIS2["NIS2 / KSC (w PL od 3.04.2026)<br/>CSIRT NASK/GOV/MON (S46)<br/>24h → 72h → +1 mies."]
    SEC -- "Każdy administrator" --> GDPR{"Naruszenie danych<br/>osobowych?"}

    GDPR -- "Tak" --> ENISA["Kalkulator ENISA (2013)<br/>+ test szyfrowania Art. 34(3)(a)<br/>+ test utraty dostępności"]
    ENISA -- "Ryzyko > niskie" --> UODO["PUODO (Art. 33): 72h od T0_RODO<br/>+ wpis do rejestru Art. 33(5)"]
    ENISA -- "Wysokie ryzyko" --> SUBJ["Osoby poszkodowane (Art. 34)<br/>Szkic PL + instrukcja PESEL mObywatel"]

    INC --> AI{"System AI wysokiego<br/>ryzyka (Zał. III)?"}
    AI -- "Tak (Art. 73)" --> AIA["EU AI Act / KRiBŚI<br/>2 dni (IK) · 10 dni (zgon) · 15 dni"]
    AI -- "Nie (Shadow AI)" --> GDPR
```

### Metodologia oceny wagi naruszeń ENISA (2013)

Moduł implementuje oficjalny model ilościowy Europejskiej Agencji ds. Cyberbezpieczeństwa (ENISA) w skali **0,25 – 6,00**, rozszerzony o weryfikację przesłanki zwolnienia z Art. 34(3)(a) RODO (potwierdzone silne szyfrowanie przy braku dostępu sprawcy do klucza) z zastrzeżeniem, że szyfrowanie nie zwalnia z oceny ryzyka w przypadku trwałej utraty dostępności danych bez sprawnej kopii zapasowej:

$$SE = (DPC \times EI) + CB$$

- **$DPC$** (*Data Processing Context*) — kontekst przetwarzania i kategoria naruszonych danych (dane podstawowe, finansowe, behawioralne, szczególne kategorie Art. 9 RODO).
- **$EI$** (*Ease of Identification*) — łatwość jednoznacznej identyfikacji osoby fizycznej na podstawie ujawnionego zestawu atrybutów.
- **$CB$** (*Circumstances of Breach*) — okoliczności naruszenia: utrata poufności, integralności, dostępności oraz działanie w złej wierze (*double extortion* / ransomware).

### Generowane artefakty zgłoszeniowe (6 szkiców Zero-PII)

| Szkic dokumentu | Podstawa prawna / Reżim | Domyślny termin SLA | Zakres i specyfika |
| :--- | :--- | :--- | :--- |
| **Wczesne ostrzeżenie CSIRT** | NIS2 / KSC (S46) | **24 godziny** od $T_0$ | Wstępna ocena bezprawnego działania i wpływu transgranicznego |
| **Zgłoszenie incydentu CSIRT** | NIS2 / KSC (CSIRT NASK/GOV/MON) | **72 godziny** od $T_0$ | Aktualizacja wstępnej oceny, wskaźniki kompromitacji, dotkliwość |
| **Zgłoszenie DORA / KNF** | Rozp. DORA Art. 19 / RTS 2025/301 | **4h → +72h → +1 mies.** | Z uwzględnieniem zasady *lex specialis* wyłączającej dublowanie NIS2 |
| **Zgłoszenie do organu nadzorczego** | RODO Art. 33 (PUODO / właściwy DPA) | **72 godziny** od $T_{0,\text{RODO}}$ | Wynik kalkulacji ENISA, kategorie danych, środki zaradcze + baza pod rejestr Art. 33(5) |
| **Zawiadomienie osób fizycznych** | RODO Art. 34 | **Bez zbędnej zwłoki** | Jasny język; w wariancie PL gotowa instrukcja zastrzeżenia numeru PESEL w **mObywatel** i alertów **BIK** |
| **Raport końcowy (RCA)** | NIS2 / KSC / DORA | **+1 miesiąc** | Analiza przyczyn źródłowych (*Root Cause Analysis*), środki korygujące i wnioski |

---

## 5. Kryptograficzny rejestr audytu Zero-PII

Każda operacja anonimizacji, zbiorcza korekta HIL oraz kalkulacja triage dopisywana jest do kolejkowanego rejestru (`auditQueue`), tworząc **odporny na manipulację (*tamper-evident*) łańcuch dowodowy** pozbawiony jakichkolwiek danych osobowych:

```mermaid
flowchart LR
    G["BLOK GENEZY<br/>CSPRNG 256-bit<br/>(nowy na sesję)"] --> E1["WPIS #1 (Moduł 1)<br/>prevHash = H(Genesis)<br/>SHA-256 / HMAC-SHA256"]
    E1 --> E2["WPIS #2 (Korekta HIL)<br/>prevHash = H(Wpis #1)<br/>SHA-256 / HMAC-SHA256"]
    E2 --> E3["WPIS #3 (Triage ENISA)<br/>prevHash = H(Wpis #2)<br/>SHA-256 / HMAC-SHA256"]
    E3 -. "verifyAuditChain()" .-> OK["Weryfikacja spójności<br/>Zmiana 1 znaku przerywa łańcuch"]
```

Przykładowa struktura pojedynczego rekordu po kanonicznej serializacji JSON (`canonicalStringify`):

```json
{
  "schema": "safe-ai-audit-ledger/v1.0",
  "seq": 3,
  "timestampUtc": "2026-12-13T21:40:12.000Z",
  "module": "MODULE_1_ANONYMIZE",
  "piiStored": false,
  "docSha256Prefix": "a94f81c0e2b7d310",
  "classification": "STRICTLY_CONFIDENTIAL",
  "countsByCategory": { "PERSON": 2, "PESEL": 1, "HEALTH_ART9": 1, "IBAN": 1 },
  "hmacKeyFingerprint": "7c2e9a41b0",
  "prevHash": "9f3c4e18b7a2...6d01",
  "entryHash": "4b8e21a0c9f5...e73a"
}
```

- **Hybrydowa kryptografia offline (RFC 6234):** natywne `WebCrypto SubtleCrypto` z pełną zapasową implementacją SHA-256 i HMAC-SHA256 w czystym JavaScript — dzięki czemu podpis i weryfikacja łańcucha działają identycznie także w nieuprzywilejowanym kontekście `file://`, gdzie przeglądarki ograniczają dostęp do części API `SubtleCrypto`.
- **Własny generator wielostronicowych raportów PDF 1.4:** tworzy lokalnie dokumenty A4 z pełną obsługą polskich znaków (kodowanie Windows-1250) bez bibliotek zewnętrznych (`buildZeroPiiPdfBytes`), bezwarunkowo wykluczając zawartość Skarbca Tokenów, podglądu zmian (Diff), zakładki Re-ID oraz surowego klucza HMAC.
- **Bezpieczny eksport arkuszy CSV:** eksport z BOM UTF-8 oraz aktywną neutralizacją podatności *CSV Formula Injection* (prefiksowanie apostrofem komórek zaczynających się od `=`, `+`, `-`, `@`, `\t`, `\r`).
- **Kontrolowane czyszczenie sesji (`purgeAllVolatileRam()`):** dwuetapowe zerowanie struktur w pamięci operacyjnej aplikacji oraz wygenerowanie nowego 256-bitowego ziarna CSPRNG dla kolejnej sesji.

---

## 6. Model zagrożeń i weryfikacja audytowa

Zestawienie wektorów ryzyka adresowanych bezpośrednio w architekturze aplikacji wraz z procedurą niezależnej weryfikacji przez audytora, dział bezpieczeństwa lub Inspektora Ochrony Danych (IOD). Pełny opis granic zaufania i procedury zgłaszania podatności znajduje się w pliku [`SECURITY.md`](./SECURITY.md).

| Wektor zagrożenia | Zaimplementowany mechanizm obronny | Jak zweryfikować samodzielnie |
| :--- | :--- | :--- |
| **Wyciek dokumentu do sieci / telemetria** | Nagłówek `CSP: default-src 'none'; connect-src 'none'; form-action 'none'` + brak zewnętrznych fontów, analityki i skryptów | Otwórz `DevTools → Network` podczas przetwarzania pliku; liczba żądań wychodzących z aplikacji wynosi **0** |
| **Pozostawienie śladów na stacji współdzielonej** | Wyłącznie ulotny RAM; zero wywołań `localStorage`, `sessionStorage`, `IndexedDB` i `cookie` + procedura `purgeAllVolatileRam()` | Sprawdź `DevTools → Application → Storage`; wszystkie magazyny przeglądarki pozostają puste |
| **Przypadkowe ujawnienie PII na wydruku (Ctrl+P)** | Reguły `@media print` bezwarunkowo ukrywają Skarbiec Tokenów, zakładkę Re-ID, widok Diff i pole klucza HMAC | Wywołaj podgląd wydruku po wykonaniu anonimizacji dokumentu |
| **Wyciek PII do metadanych rejestru audytu** | Wbudowany Strażnik PII skanuje i oczyszcza pola *„ID sprawy”* i *„Operator”* (nazwiska, e-mail, PESEL, IBAN, tel., IP) przed zapisem | Wpisz syntetyczny numer PESEL lub e-mail w pole *Operator* i sprawdź reakcję walidatora |
| **Atak złośliwym plikiem (PDF/ZIP bomb, ReDoS)** | Limity obiektów, stron i buforów dekompresji w parserach + walidator `isSafeUserRegex` z twardym limitem 80 ms/regułę | Uruchom wbudowany pakiet autodiagnostyki `runEngineSelfTest` |
| **Manipulacja logiem audytowym po fakcie** | Kanoniczny łańcuch skrótów `prevHash` (SHA-256 / HMAC-SHA256) weryfikowany wektorami RFC 6234 | Zmodyfikuj dowolny znak w wyeksportowanym pliku JSON i uruchom weryfikację łańcucha |

---

## 7. Safe AI na tle alternatyw rynkowych

| Kryterium oceny | **Safe AI** | Enterprise DLP (np. Microsoft Purview) | Płatne plany LLM (Business / Team / Ent.) | Darmowe anonimizatory SaaS |
| :--- | :---: | :---: | :---: | :---: |
| **Model licencyjny i infrastruktura** | **Własnościowy (*All Rights Reserved*)** — 0 kosztów serwerów/chmury; licencja na zapytanie | 42–60 USD/os./mies. + MDM | 20–60+ USD/os./mies. | 0 zł (koszt prywatności danych) |
| **Miejsce przetwarzania** | **100% lokalnie (RAM + CSP)** | Chmura dostawcy / agenty | Serwery dostawcy (wymaga DPA) | Wysyłka PII na obce serwery |
| **Polska specyfika (PESEL, odmiany PL)** | **Pełna (13 walidatorów + odmiany PL)** | Wymaga ręcznych reguł SIT | Brak lokalnej anonimizacji | Zwykle rynek EN/US |
| **Lokalne odtwarzanie LLM (Re-ID)** | **Tak (wyłącznie w RAM)** | Brak | Nie dotyczy (model widzi oryginał) | Rzadko (mapa po stronie serwera) |
| **Triage RODO / DORA / NIS2 / AI Act** | **Tak (ENISA + 6 szkiców)** | Brak (wymaga GRC/SOAR) | Brak | Brak |
| **Kryptograficzny audyt Zero-PII** | **Tak (SHA-256 / HMAC + PDF)** | Logi chmurowe | Podstawowe logi (Enterprise) | Brak |
| **Praca Air-Gap i BYOD bez działu IT** | **Natychmiastowa (`file://` w wersji licencjonowanej)** | Niemożliwa bez Intune/Jamf | Wymaga zarządzania kontami | Wymaga stałego dostępu do sieci |

---

## 8. Demonstracja online i wdrożenie Air-Gap

### Podgląd demonstracyjny online (Google Sites)
- **Strona informacyjna projektu:** https://sites.google.com/student.pwr.edu.pl/safeai
- **Uruchomienie wersji demonstracyjnej:** https://sites.google.com/student.pwr.edu.pl/safeai/safe-ai

Wersja demonstracyjna udostępnia **20 wbudowanych scenariuszy szkoleniowych** (10 dla Modułu 1 + 10 dla Modułu 2 — obejmujących ochronę zdrowia, szkoły, jednostki samorządu terytorialnego, sektor finansowy, kancelarie prawne i zespoły DevOps), interaktywny samouczek (*Tour*) oraz pełny pakiet autodiagnostyczny silnika (`runEngineSelfTest`).

> [!TIP]
> Do testowania wersji demonstracyjnej online zaleca się korzystanie z wbudowanych scenariuszy szkoleniowych lub danych syntetycznych. W przypadku środowisk produkcyjnych i rzeczywistych dokumentów wrażliwych rekomendowanym wariantem jest licencjonowany, odizolowany artefakt Air-Gap uruchamiany lokalnie z dysku (`file://`).

### Wdrożenie w trybie pełnego Air-Gap (wyłącznie na podstawie licencji)
Uprawnione organizacje otrzymują pojedynczy, samowystarczalny plik `SafeAI.html` wraz z oficjalną sumą kontrolną SHA-256 umożliwiającą niezależną weryfikację integralności artefaktu przed uruchomieniem na stacji odłączonej od sieci:

```bash
# Weryfikacja integralności przekazanego artefaktu (Linux / macOS)
shasum -a 256 SafeAI.html

# Weryfikacja integralności przekazanego artefaktu (Windows PowerShell)
Get-FileHash .\SafeAI.html -Algorithm SHA256
```

---

## 9. Struktura publicznego repozytorium

Kod źródłowy silnika, parsery binarne oraz kod strony internetowej utrzymywane są w odrębnym repozytorium prywatnym. Niniejsze repozytorium publiczne zawiera wyłącznie dokumentację, politykę bezpieczeństwa, warunki licencyjne oraz zasoby graficzne:

```text
SafeAI/
├── docs/
│   └── assets/
│       ├── header-dark.svg     # Grafika nagłówkowa dla motywu ciemnego GitHub
│       └── header-light.svg    # Grafika nagłówkowa dla motywu jasnego GitHub
├── LICENSE                     # Warunki licencyjne (Proprietary — All Rights Reserved)
├── SECURITY.md                 # Architektura bezpieczeństwa, granice zaufania i polityka CVD
└── README.md                   # Dokumentacja główna i specyfikacja funkcjonalna
```

---

## 10. Licencja i prawa autorskie

Copyright © 2026 **Jakub Hordyński**. Wszelkie prawa zastrzeżone (*All Rights Reserved*).

Całość projektu **Safe AI** — obejmująca kod źródłowy, skompilowane artefakty HTML (w tym wersję demonstracyjną osadzoną na Google Sites), własne parsery, reguły anonimizacji, logikę klasyfikacji incydentów, implementacje kryptograficzne, dokumentację, diagramy oraz zasoby graficzne — stanowi wyłączną własność intelektualną autora (*proprietary software*).

- Publiczne udostępnienie niniejszego repozytorium oraz wersji demonstracyjnej online **nie udziela żadnej licencji** (ani komercyjnej, ani niekomercyjnej, ani open source).
- Kopiowanie, reprodukcja, deobfuskacja, inżynieria wsteczna, modyfikacja, redystrybucja, wdrażanie w środowiskach organizacyjnych oraz wykorzystywanie jakichkolwiek elementów projektu do trenowania modeli AI/ML bez uprzedniej pisemnej zgody autora jest zabronione.
- Pełne warunki prawne określa plik [`LICENSE`](./LICENSE).

**Kontakt w sprawach licencji komercyjnych, wdrożeń Air-Gap oraz audytu kodu źródłowego (NDA):** `[tu wpisz swój adres e-mail]`

---

> [!NOTE]
> **Zastrzeżenie prawne:** Safe AI jest technicznym narzędziem wspomagającym prewencję wycieków danych oraz wstępną klasyfikację incydentów cyberbezpieczeństwa. Wygenerowane klasyfikacje, oceny ryzyka, kalkulacje ENISA oraz szkice zawiadomień nie stanowią wiążącej porady prawnej. Ostateczną kwalifikację prawną i oficjalne zgłoszenie incydentu do właściwych organów (PUODO, CSIRT, KNF, KRiBŚI) powinien zatwierdzić administrator danych, Inspektor Ochrony Danych lub radca prawny.

**Autor:** Jakub Hordyński
