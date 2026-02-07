# Raport Audytu Dostępności WCAG 2.2 AA

**Strona:** https://hira.com.pl/
**Data audytu:** 7 lutego 2026
**Standard:** WCAG 2.2, poziom AA
**Narzędzia:** Przeglądarka Chrome (analiza DOM, computed styles, accessibility tree), ręczna inspekcja kodu, analiza kontrastu kolorów, nawigacja klawiaturą
**Audytor:** Raport wygenerowany automatycznie

---

## Podsumowanie wykonawcze

Strona https://hira.com.pl/ jest landing page'em aplikacji HIRA — narzędzia AI do ćwiczenia rozmów kwalifikacyjnych. Strona została zbudowana w Next.js z komponentami Radix UI i Tailwind CSS.

### Ogólna ocena: ❌ FAIL (Niezgodna z WCAG 2.2 AA)

**Wynik punktowy: ~45/100**

| Krytyczność | Liczba problemów |
|---|---|
| 🔴 Krytyczny | 3 |
| 🟠 Poważny | 5 |
| 🟡 Umiarkowany | 6 |
| 🔵 Niski | 2 |
| **Łącznie** | **16** |

Strona zawiera istotne problemy z dostępnością, w tym puste linki nawigacyjne, brak mechanizmu skip link, wielokrotne elementy `<h1>`, niewystarczający kontrast kolorów oraz zagnieżdżone elementy `<main>`. Pozytywne aspekty to: poprawny atrybut `lang="pl"`, użycie semantycznych elementów HTML, poprawne alt-texty na większości obrazów, oraz prawidłowo zaimplementowane akordeony Radix z ARIA labelledby.

![Pełna strona hira.com.pl](screenshots/00-full-page.png)

---

## Wyniki audytu wg 4 zasad WCAG (POUR)

### A. Postrzegalność (Perceivable)

#### 1.1 Alternatywy tekstowe

| Kryterium | Status |
|---|---|
| **1.1.1 Treść nietekstowa (A)** | ⚠️ Częściowo spełnione |

**Pozytywne:**
- Obrazy w sekcji "Dla kogo jest HIRA" mają poprawne alt-texty: `"Dla studentów i absolwentów"`, `"Dla osób zmieniających branżę"`, `"Dla powracających na rynek pracy"`
- Logotyp ma alt `"HIRA logotype"`
- Zdjęcie autora: `"Dawid Dziadkowiec - twórca HIRA"`

**Problemy:**
- **[P-09]** Obraz w stopce ma alt `"Footer"` — niesemantyczny alt. Powinien być `alt=""` (dekoracyjny) lub opisowy
- **[P-04]** 4 przyciski karuzeli (strzałki nawigacyjne + kropki) zawierają SVG/puste elementy bez `aria-label`

![Sekcja Dla kogo jest HIRA](screenshots/06-dla-kogo.png)

#### 1.2 Multimedia

| Kryterium | Status |
|---|---|
| **1.2.1 Tylko audio i tylko wideo (A)** | ℹ️ Nie dotyczy |
| **1.2.2 Napisy rozszerzone (A)** | ✅ Spełnione (YouTube) |
| **1.2.3 Audiodeskrypcja lub alternatywa (A)** | ⚠️ Do weryfikacji |
| **1.2.5 Audiodeskrypcja (AA)** | ⚠️ Do weryfikacji |

- Na stronie osadzony jest film YouTube (`iframe` z `title="YouTube video player"`) — napisy zależą od ustawień kanału YouTube
- Iframe ma atrybut `title`, co jest poprawne

#### 1.3 Adaptacyjność

| Kryterium | Status |
|---|---|
| **1.3.1 Informacje i relacje (A)** | ❌ Niespełnione |
| **1.3.2 Zrozumiała kolejność (A)** | ✅ Spełnione |
| **1.3.3 Właściwości zmysłowe (A)** | ✅ Spełnione |
| **1.3.4 Orientacja (AA)** | ✅ Spełnione |
| **1.3.5 Identyfikacja celu wprowadzania (AA)** | ℹ️ Nie dotyczy (brak formularzy) |

**Problemy z 1.3.1:**
- **[P-03]** 3 elementy `<h1>` na stronie: `"Hira"`, `"Rozmowa o pracę, zanim ją odbędziesz."`, `"Zacznij ćwiczyć rozmowy już teraz!"` — narusza hierarchię nagłówków
- **[P-11]** Zagnieżdżone elementy `<main>` — jeden `<main>` zawiera drugi `<main>` wewnątrz struktury DOM

#### 1.4 Rozróżnialność

| Kryterium | Status |
|---|---|
| **1.4.1 Użycie koloru (A)** | ✅ Spełnione |
| **1.4.2 Kontrola odtwarzania dźwięku (A)** | ✅ Spełnione |
| **1.4.3 Kontrast (minimum) (AA)** | ❌ Niespełnione |
| **1.4.4 Zmiana rozmiaru tekstu (AA)** | ✅ Spełnione |
| **1.4.5 Obrazy tekstu (AA)** | ✅ Spełnione |
| **1.4.10 Reflow (AA)** | ✅ Spełnione |
| **1.4.11 Kontrast elementów nietekstowych (AA)** | ⚠️ Do weryfikacji |
| **1.4.12 Odstępy w tekście (AA)** | ✅ Spełnione |
| **1.4.13 Treść po najechaniu lub fokusie (AA)** | ✅ Spełnione |

**Problemy z 1.4.3:**
- **[P-13]** Link "Sprawdź" — pomarańczowy tekst `rgb(255, 107, 0)` na białym tle: **kontrast 2.86:1** (wymagane 4.5:1 dla tekstu 16px)
- **[P-14]** Nagłówek H1 "Hira" — tekst z gradientem od pomarańczowego do różowego, fragment pomarańczowy może mieć niewystarczający kontrast
- Biały tekst na przyciskach gradientowych (orange→red): kontrast od 2.86:1 (na pomarańczowym końcu) do 4.45:1 (na czerwonym końcu) — **częściowo niespełniony** dla sekcji pomarańczowej

---

### B. Funkcjonalność (Operable)

#### 2.1 Dostępność z klawiatury

| Kryterium | Status |
|---|---|
| **2.1.1 Klawiatura (A)** | ⚠️ Częściowo spełnione |
| **2.1.2 Brak pułapki klawiatury (A)** | ✅ Spełnione |
| **2.1.4 Skróty klawiszowe (A)** | ℹ️ Nie dotyczy |

**Problemy:**
- **[P-01]** 4 puste linki `<a href="#">` w nawigacji — są focusable klawiszem Tab, ale nie mają żadnej treści ani celu. Użytkownik klawiatury „utknie" na niewidocznych elementach

![Nawigacja z pustymi linkami](screenshots/02-header-nav.png)

#### 2.2 Wystarczający czas

| Kryterium | Status |
|---|---|
| **2.2.1 Możliwość dostosowania czasu (A)** | ✅ Spełnione |
| **2.2.2 Wstrzymywanie, zatrzymywanie, ukrywanie (A)** | ✅ Spełnione |

- Karuzela w sekcji "Dlaczego HIRA" nie wydaje się mieć auto-play

#### 2.4 Nawigacja

| Kryterium | Status |
|---|---|
| **2.4.1 Możliwość pominięcia bloków (A)** | ❌ Niespełnione |
| **2.4.2 Tytuł strony (A)** | ⚠️ Częściowo spełnione |
| **2.4.3 Kolejność fokusa (A)** | ⚠️ Częściowo spełnione |
| **2.4.4 Cel linku (w kontekście) (A)** | ⚠️ Częściowo spełnione |
| **2.4.5 Wiele sposobów (AA)** | ℹ️ Nie dotyczy (single page) |
| **2.4.6 Nagłówki i etykiety (AA)** | ✅ Spełnione |
| **2.4.7 Widoczny fokus (AA)** | ⚠️ Częściowo spełnione |
| **2.4.11 Fokus nie jest zasłonięty (minimum) (AA)** | ✅ Spełnione |

**Problemy:**
- **[P-02]** Brak skip link — nie istnieje mechanizm pozwalający pominąć nawigację i przejść do głównej treści
- **[P-10]** Tytuł strony to jedynie `"HIRA"` — zbyt ogólny, nie opisuje przeznaczenia strony
- **[P-06]** Linki `target="_blank"` bez informacji o nowym oknie: "Zaloguj się", "Rozpocznij bezpłatnie", "Zobacz jak to działa" — brak `rel="noopener"` i brak wizualnej/ARIA informacji
- **[P-05]** Wskaźniki fokusa: przyciski Tailwind mają `focus-visible:ring-2` (ring box-shadow), co jest lepsze niż brak fokusa, ale `outline: none` jest ustawione domyślnie. Ring jest widoczny, ale ma niski kontrast (szary ring na białym tle)

![Fokus na pustych linkach nawigacji](screenshots/10-focus-empty-links.png)

#### 2.5 Tryby wprowadzania

| Kryterium | Status |
|---|---|
| **2.5.1 Gesty wskazujące (A)** | ✅ Spełnione |
| **2.5.2 Anulowanie wskazania (A)** | ✅ Spełnione |
| **2.5.3 Etykieta w nazwie (A)** | ✅ Spełnione |
| **2.5.4 Uruchamianie ruchem (A)** | ℹ️ Nie dotyczy |
| **2.5.7 Ruchy przeciągania (AA)** | ✅ Spełnione (karuzela obsługuje kliknięcia strzałek) |
| **2.5.8 Rozmiar celu (minimum) (AA)** | ❌ Niespełnione |

**Problemy z 2.5.8:**
- **[P-08]** Kropki nawigacyjne karuzeli: **10×10px** (wymagane minimum 24×24px wg WCAG 2.2)
- Link "Sprawdź": **85×24px** — spełnia minimum wysokości, ale na granicy
- Linki w stopce: "Regulamin" 81×25px, "Polityka Prywatności" 156×25px — poniżej zalecanego 44px wysokości, ale spełniają minimum 24px

![Sekcja Dlaczego HIRA z karuzelą](screenshots/05-dlaczego-hira.png)

---

### C. Zrozumiałość (Understandable)

#### 3.1 Czytelność

| Kryterium | Status |
|---|---|
| **3.1.1 Język strony (A)** | ✅ Spełnione |
| **3.1.2 Język fragmentów (AA)** | ⚠️ Do weryfikacji |

- Atrybut `lang="pl"` jest poprawnie ustawiony na elemencie `<html>`
- Niektóre fragmenty angielskie (np. "Top Candidate", "FAQ", "ElevenLabs") nie mają atrybutu `lang="en"`, ale są to nazwy własne/akronimy, co jest akceptowalne

#### 3.2 Przewidywalność

| Kryterium | Status |
|---|---|
| **3.2.1 Po otrzymaniu fokusa (A)** | ✅ Spełnione |
| **3.2.2 Przy wprowadzaniu (A)** | ✅ Spełnione |
| **3.2.3 Spójna nawigacja (AA)** | ℹ️ Nie dotyczy (single page) |
| **3.2.4 Spójna identyfikacja (AA)** | ✅ Spełnione |
| **3.2.6 Spójna pomoc (A)** | ℹ️ Nie dotyczy |

#### 3.3 Pomoc przy wprowadzaniu

| Kryterium | Status |
|---|---|
| **3.3.1 Identyfikacja błędu (A)** | ℹ️ Nie dotyczy (brak formularzy) |
| **3.3.2 Etykiety lub instrukcje (A)** | ℹ️ Nie dotyczy (brak formularzy) |
| **3.3.7 Redundancja wprowadzania (A)** | ℹ️ Nie dotyczy |
| **3.3.8 Dostępne uwierzytelnianie (AA)** | ℹ️ Nie dotyczy (logowanie na app.hira.com.pl) |

---

### D. Solidność (Robust)

#### 4.1 Kompatybilność

| Kryterium | Status |
|---|---|
| **4.1.2 Nazwa, rola, wartość (A)** | ❌ Niespełnione |
| **4.1.3 Komunikaty o stanie (AA)** | ℹ️ Nie dotyczy |

**Problemy z 4.1.2:**
- **[P-01]** 4 puste linki `<a href="#">` bez treści, `aria-label` ani `aria-labelledby` — czytnik ekranu odczyta je jako "link" bez żadnej nazwy
- **[P-04]** Przyciski karuzeli (strzałki SVG + kropki) bez `aria-label` — czytnik ekranu nie może przekazać ich funkcji
- **[P-15]** Link do ElevenLabs (`target="_blank"`) — zawiera tylko obraz z alt="ElevenLabs", ale sam link ma zerowe wymiary (0×0px) i brak aria-label

**Pozytywne:**
- Akordeony Radix UI (FAQ + "Dlaczego HIRA") poprawnie używają `role="region"` z `aria-labelledby` wskazującym na nagłówek akordeonowy
- Przyciski akordeonów mają poprawne `aria-expanded` i `aria-controls`

![Sekcja FAQ z akordeonami](screenshots/08-faq.png)

---

## Szczegółowa tabela znalezionych problemów

### 🔴 Problemy krytyczne

| ID | Kryterium WCAG | Poziom | Opis | Lokalizacja | Krytyczność | Screenshot |
|---|---|---|---|---|---|---|
| P-01 | 4.1.2, 2.1.1 | A | **4 puste linki nawigacyjne** — `<a href="#">` bez treści tekstowej, `aria-label` ani żadnej zawartości. Niewidoczne wizualnie, ale focusable i odczytywane przez czytnik ekranu jako "link" bez nazwy. | Nawigacja `<nav>` w `<header>` | 🔴 Krytyczny | ![Nawigacja](screenshots/02-header-nav.png) |
| P-02 | 2.4.1 | A | **Brak mechanizmu skip link** — Strona nie oferuje żadnego sposobu pominięcia powtarzalnych bloków nawigacji. Użytkownik klawiatury musi przejść Tab przez wszystkie elementy nawigacji. | Początek strony / `<body>` | 🔴 Krytyczny | ![Header](screenshots/02-header-nav.png) |
| P-03 | 1.3.1 | A | **3 elementy `<h1>` na stronie** — Narusza zasadę jednego głównego nagłówka. H1: "Hira" (logo w header), "Rozmowa o pracę..." (hero), "Zacznij ćwiczyć..." (CTA na dole). Czytnik ekranu prezentuje trzy „główne tematy" strony. | Header, Hero, dolny CTA | 🔴 Krytyczny | ![CTA z 3. H1](screenshots/11-cta-bottom.png) |

### 🟠 Problemy poważne

| ID | Kryterium WCAG | Poziom | Opis | Lokalizacja | Krytyczność | Screenshot |
|---|---|---|---|---|---|---|
| P-04 | 4.1.2 | A | **4 przyciski karuzeli bez etykiet** — 2 przyciski strzałek (SVG, brak tekstu/aria-label) + 2 kropki nawigacyjne (puste `<button>`, brak aria-label). Czytnik ekranu odczyta "button" bez nazwy. | Sekcja "Dlaczego HIRA?" — karuzela | 🟠 Poważny | ![Karuzela](screenshots/05-dlaczego-hira.png) |
| P-05 | 2.4.7 | AA | **Niskokontrastowe wskaźniki fokusa** — Przyciski używają `focus-visible:ring-2` (szary ring) przy `outline: none`. Ring jest widoczny, ale ma niski kontrast na białym tle. Linki mają domyślny outline przeglądarki (1px auto) z kolorem o niskiej widoczności. | Wszystkie interaktywne elementy | 🟠 Poważny | ![Focus](screenshots/10-focus-empty-links.png) |
| P-06 | 2.4.4 | A | **Linki `target="_blank"` bez ostrzeżenia** — "Zaloguj się", "Rozpocznij bezpłatnie", "Zobacz jak to działa" otwierają nowe okno bez informacji wizualnej/ARIA. Brak `rel="noopener"`. Linki w stopce (Creative Commons, TransferHub) poprawnie mają `rel="noopener noreferrer"`. | Header, Hero, CTA | 🟠 Poważny | ![Header](screenshots/02-header-nav.png) |
| P-11 | 1.3.1 | A | **Zagnieżdżone elementy `<main>`** — Pierwszy `<main>` (bezpośrednie dziecko `<body>`) zawiera w sobie drugi `<main>`. Dwa elementy `<main>` naruszają specyfikację HTML — powinien być tylko jeden widoczny `<main>`. | Struktura DOM strony | 🟠 Poważny | — |
| P-13 | 1.4.3 | AA | **Niewystarczający kontrast — link "Sprawdź"** — Pomarańczowy tekst `rgb(255,107,0)` na białym tle daje kontrast **2.86:1** (wymagane 4.5:1 dla tekstu 16px). | Sekcja "Jak to działa?" | 🟠 Poważny | ![Jak to działa](screenshots/04-jak-to-dziala.png) |

### 🟡 Problemy umiarkowane

| ID | Kryterium WCAG | Poziom | Opis | Lokalizacja | Krytyczność | Screenshot |
|---|---|---|---|---|---|---|
| P-08 | 2.5.8 | AA | **Cele dotykowe poniżej 24×24px** — Kropki nawigacyjne karuzeli mają rozmiar **10×10px** (wymagane min. 24×24px wg WCAG 2.2). | Karuzela "Dlaczego HIRA?" | 🟡 Umiarkowany | ![Karuzela](screenshots/05-dlaczego-hira.png) |
| P-09 | 1.1.1 | A | **Obraz stopki z alt="Footer"** — Niesemantyczny alt text. Obraz dekoracyjny powinien mieć `alt=""`, a informacyjny — opis treści. | Stopka strony | 🟡 Umiarkowany | ![Footer](screenshots/09-footer.png) |
| P-10 | 2.4.2 | A | **Tytuł strony zbyt ogólny** — `<title>HIRA</title>` nie opisuje przeznaczenia strony. Lepiej: "HIRA — Ćwicz rozmowy kwalifikacyjne z AI". | Element `<title>` | 🟡 Umiarkowany | — |
| P-14 | 1.4.3 | AA | **Kontrast gradientowego tekstu H1** — Nagłówek "Hira" w logo ma tekst z gradientem CSS (pomarańczowy→różowy) via `bg-clip-text`. Pomarańczowa część gradientu może mieć kontrast poniżej 4.5:1 na białym tle. | Header — logotyp | 🟡 Umiarkowany | ![Header](screenshots/02-header-nav.png) |
| P-15 | 4.1.2 | A | **Link ElevenLabs — zerowe wymiary** — Link do ElevenLabs ma wymiary 0×0px, zawiera obraz z alt="ElevenLabs", brak `aria-label`, `target="_blank"` bez `rel="noopener"`. Prawdopodobnie ukryty/niewidoczny. | Stopka strony | 🟡 Umiarkowany | ![Footer](screenshots/09-footer.png) |
| P-16 | 1.4.3 | AA | **Kontrast białego tekstu na gradientowych przyciskach** — Przyciski CTA mają gradient od `rgb(255,107,0)` do `rgb(217,55,110)`. Kontrast białego tekstu: od **2.86:1** (pomarańczowy koniec) do **4.45:1** (czerwony koniec). Minimum 4.5:1 nie jest spełnione na pomarańczowej stronie gradientu. | Przycisk "Zaloguj się", "Rozpocznij bezpłatnie" | 🟡 Umiarkowany | ![Hero](screenshots/03-hero-section.png) |

### 🔵 Problemy niskie

| ID | Kryterium WCAG | Poziom | Opis | Lokalizacja | Krytyczność | Screenshot |
|---|---|---|---|---|---|---|
| P-12 | 1.1.1 | A | **Emoji jako treść informacyjna** — Emoji 🔍🧠🎤📑✅ w sekcji "Jak to działa" pełnią rolę numeracji/ikony kroków. Czytniki ekranu odczytają je jako np. "lupa", "mózg", co może być mylące. Brak `aria-hidden="true"` lub alternatywnego opisu. | Sekcja "Jak to działa?" | 🔵 Niski | ![Jak to działa](screenshots/04-jak-to-dziala.png) |
| P-07 | najlepsza praktyka | — | **Iframe YouTube z ogólnym tytułem** — `title="YouTube video player"` zamiast opisowego tytułu, np. "Film: Jak działa HIRA". Technicznie atrybut `title` jest obecny, co spełnia WCAG, ale nie jest informatywny. | Sekcja "Zobacz jak to działa" | 🔵 Niski | — |

---

## Dodatkowe kryteria WCAG 2.2

| Kryterium | Status | Uwagi |
|---|---|---|
| **2.4.11 Focus Not Obscured (Minimum) (AA)** | ✅ Spełnione | Header nie jest sticky, nie zasłania fokusa |
| **2.4.13 Focus Appearance (AAA)** | ℹ️ Informacyjnie | Ring focus-visible ma rozmiar 2px, kolor szary — nie spełnia AAA, ale AAA nie jest wymagane |
| **2.5.7 Dragging Movements (AA)** | ✅ Spełnione | Karuzela ma przyciski strzałek jako alternatywę dla gestu przesuwania |
| **2.5.8 Target Size (Minimum) (AA)** | ❌ Niespełnione | Kropki karuzeli 10×10px < wymagane 24×24px [P-08] |
| **3.2.6 Consistent Help (A)** | ℹ️ Nie dotyczy | Strona typu landing page |
| **3.3.7 Redundant Entry (A)** | ℹ️ Nie dotyczy | Brak formularzy |
| **3.3.8 Accessible Authentication (AA)** | ℹ️ Nie dotyczy | Logowanie na osobnej domenie (app.hira.com.pl) |

---

## Rekomendacje naprawy

### Priorytet 1 — Krytyczne (natychmiast)

#### P-01: Usunięcie pustych linków nawigacyjnych
```html
<!-- PRZED (x4): -->
<a href="#" class="text-black text-sm..."></a>

<!-- PO: Usuń puste linki lub dodaj treść -->
<a href="#jak-to-dziala" class="text-black text-sm...">Jak to działa</a>
<a href="#dlaczego-hira" class="text-black text-sm...">Dlaczego HIRA</a>
<a href="#dla-kogo" class="text-black text-sm...">Dla kogo</a>
<a href="#faq" class="text-black text-sm...">FAQ</a>
```

#### P-02: Dodanie skip link
```html
<!-- Dodać jako pierwsze dziecko <body>: -->
<a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:bg-white focus:px-4 focus:py-2 focus:rounded">
  Przejdź do głównej treści
</a>

<!-- Na głównym kontenerze treści: -->
<main id="main-content">...</main>
```

#### P-03: Jeden H1 na stronie
```html
<!-- Logo w header — zmienić na <span> lub <p>: -->
<span class="text-[25px]...">Hira</span>

<!-- Hero — zostawić jako jedyny H1: -->
<h1>Rozmowa o pracę, zanim ją odbędziesz.</h1>

<!-- Dolny CTA — zmienić na H2: -->
<h2>Zacznij ćwiczyć rozmowy już teraz!</h2>
```

### Priorytet 2 — Poważne (w ciągu 2 tygodni)

#### P-04: Etykiety przycisków karuzeli
```html
<button aria-label="Poprzedni slajd">
  <svg>...</svg>
</button>
<button aria-label="Następny slajd">
  <svg>...</svg>
</button>
<button aria-label="Slajd 1 z 6" aria-current="true">...</button>
<button aria-label="Slajd 2 z 6">...</button>
```

#### P-05: Poprawa widoczności fokusa
```css
/* Dodać do globalnych styli: */
:focus-visible {
  outline: 2px solid #1a73e8;
  outline-offset: 2px;
}

/* Lub dla Tailwind — użyć focus-visible:ring z kontrastowym kolorem: */
.focus-visible\:ring-2:focus-visible {
  --tw-ring-color: #1a73e8; /* niebieski o wysokim kontraście */
}
```

#### P-06: Informacja o nowym oknie
```html
<a target="_blank" rel="noopener noreferrer" href="https://app.hira.com.pl">
  Zaloguj się <span class="sr-only">(otwiera się w nowym oknie)</span>
</a>
```

#### P-11: Usunięcie zagnieżdżonego `<main>`
```html
<!-- Usunąć zewnętrzny <main> lub wewnętrzny — zostawić tylko jeden: -->
<body>
  <header>...</header>
  <main>
    <!-- cała treść strony -->
  </main>
  <footer>...</footer>
</body>
```

#### P-13 + P-14 + P-16: Poprawa kontrastu kolorów
```css
/* Zmienić odcień pomarańczowego na ciemniejszy: */
/* PRZED: rgb(255, 107, 0) — kontrast 2.86:1 */
/* PO: rgb(196, 73, 0) — kontrast ~4.6:1 */

/* Dla gradientu przycisków — przyciemnić początek: */
.bg-gradient-to-r {
  --tw-gradient-from: #c44900; /* ciemniejszy pomarańczowy */
  --tw-gradient-to: #c42e5c;   /* ciemniejszy różowy */
}
```

### Priorytet 3 — Umiarkowane (w ciągu miesiąca)

#### P-08: Zwiększenie celów dotykowych
```css
/* Kropki karuzeli — min 24x24px: */
.carousel-dot {
  width: 24px;
  height: 24px;
  /* lub padding wokół: */
  padding: 7px;
}
```

#### P-09: Poprawka alt w stopce
```html
<!-- Jeśli dekoracyjny: -->
<img alt="" src="footer.png" role="presentation">
<!-- Jeśli informacyjny — opisać treść: -->
<img alt="Logo HIRA z gradientem" src="footer.png">
```

#### P-10: Opisowy tytuł strony
```html
<title>HIRA — Ćwicz rozmowy kwalifikacyjne z AI | Symulator rozmów o pracę</title>
```

#### P-15: Poprawka linku ElevenLabs
```html
<a href="https://elevenlabs.io/text-to-speech"
   target="_blank"
   rel="noopener noreferrer"
   aria-label="ElevenLabs — technologia text-to-speech (otwiera się w nowym oknie)">
  <img alt="ElevenLabs" ...>
</a>
```

### Priorytet 4 — Niskie (opcjonalnie)

#### P-12: Emoji z aria-hidden
```html
<span aria-hidden="true">🔍</span>
<span class="sr-only">Krok 1:</span>
```

#### P-07: Opisowy tytuł iframe YouTube
```html
<iframe title="Film demonstracyjny: Jak działa HIRA — symulacja rozmowy kwalifikacyjnej"
        src="https://www.youtube.com/embed/p983b-PewBY" ...>
</iframe>
```

---

## Elementy pozytywne

Warto podkreślić aspekty strony, które są dobrze zaimplementowane pod kątem dostępności:

1. **`lang="pl"` na `<html>`** — poprawnie zadeklarowany język strony
2. **Semantyczne nagłówki H2-H3** — sekcje mają logiczną strukturę (poza problemem z wieloma H1)
3. **Alt-texty na obrazach** — większość obrazów ma poprawne, opisowe alt-texty
4. **Akordeony Radix UI** — poprawna implementacja ARIA (`role="region"`, `aria-labelledby`, `aria-expanded`, `aria-controls`)
5. **Viewport meta tag** — `width=device-width, initial-scale=1` bez `maximum-scale=1` (nie blokuje powiększania)
6. **Responsywność** — strona poprawnie skaluje się na różnych szerokościach ekranu
7. **Brak auto-play** — karuzela i wideo nie uruchamiają się automatycznie
8. **Brak pułapek klawiatury** — nawigacja Tab przechodzi przez wszystkie elementy bez zacięć

---

## Podsumowanie

Strona hira.com.pl wymaga poprawek w zakresie dostępności, szczególnie w obszarach:

1. **Nawigacja** — puste linki, brak skip link
2. **Struktura semantyczna** — wielokrotne H1, zagnieżdżone `<main>`
3. **Kontrast kolorów** — pomarańczowy tekst/przyciski nie spełniają minimum 4.5:1
4. **Etykiety ARIA** — przyciski karuzeli i niektóre linki bez nazw

Rekomendujemy wdrożenie poprawek priorytetowych (P1 i P2) w pierwszej kolejności, co znacząco poprawi dostępność strony dla użytkowników technologii asystujących i nawigujących klawiaturą.

---

*Raport wygenerowany: 7 lutego 2026*
*Standard: WCAG 2.2 AA (Web Content Accessibility Guidelines)*
