# Pojęcia

**Vault (Magazyn)** - to po prostu folder na dysku lokalnym, w którym Obsidian przechowuje wszystkie notatki. **Vault** - folder z plikami tekstowymi. Można stworzyć jeden **vault** ze wszystkimi notatkami, bądź utworzyć kilka **vaultów** dla różnych projektów.

**Notatka** - plik tekstowy w formacie Markdown z rozszerzeniem .md. Każda notatka jest zapisywana jako osobny plik, który można otworzyć w Obsidian, lub w dowolnym innym edytorze tekstu.

**Markdown** - język znaczników do formatowania tekstu.

**Linki wewnętrzne** - połączenia między notatkami tworzone przez umieszczenie nazwy notatki w podwójnych `[[nawiasach kwadratowych]]`. Sztandarowa funkcja Obsidiana, pozwalająca tworzyć sieć połączonych ze sobą informacji w stylu sieci neuronowej. Można linkować do konkretnych nagłówków używając `[[Notatka#Nagłówek]]` lub zmieniać wyświetlany tekst linku `[[Notatka|Tekst do wyświetlenia]]` 

**Backlinki (linki zwrotne)** - automatycznie generowana lista notatek, które linkują do aktualnie otwartej notatki.

**Canvas** - nowa funkcja w Obsidian - nieskończona przestrzeń 2D, gdzie można wizualnie organizować notatki, tworzyć diagramy, mapy myśli, układać swoje pomysły, przeciągać notatki, obrazy, PDF i łączyć je liniami.

**Wtyczki (Plugins)** - dodatki rozszerzające funkcjonalność Obsidian. Są dwa typy: *wtyczki podstawowe (core plugins)* stworzone przez Obsidian oraz *wtyczki społecznościowe (community plugins)* tworzone przez użytkowników. 

---

# Tworzenie

**Tworzenie vaultu** - stwórz nowy vault, nadaj mu nazwę, wybierz dogodną lokalizację na dysku, gdzie będą przechowywane twoje notatki, zaakceptuj i stwórz. Można również otworzyć istniejący już folder jako vault, o ile w środku są notatki w formacie Markdown. Obsidian automatycznie utworzy ukryty folder .obsidian w głównym katalogu vaultu, który zawiera wszystkie ustawienia specyficzne dla tego vaultu.

**Tworzenie notatki** - najszybszy sposób to użycie skrótu klawiszowego `Ctrl/CMD+N`, można też kliknąć ikonę nowej notatki.

## Formatowanie tekstu

### Nagłówki

`# Nagłówek 1 - największy`
`## Nagłówek 2`
`### Nagłówek 3` 
`#### Nagłówek 4`
`##### Nagłówek 5`
`###### Nagłówek 6 - najmniejszy` 

**Pogrubienie** - podwójne gwiazdki `**test pogrubiony**`

*Kursywa* - pojedyncze gwiazdki `*tekst kursywą*`

~~Przekreślenie~~ - podwójna tylda `~~przekreślony tekst~~`

==Wyróżnienie== - podwójny znak równości `==wyróżniony tekst==`

`Kod` - pojedynczy backtick  (ten znak na przycisku pod Esc)

Można używać też skrótów klawiszowych dla najczęstszych formatowań: `Ctrl/Cmd + B` dla **pogrubienia** oraz `Ctrl/Cmd + I` dla *kursywy*

### Tworzenie list

**Lista punktowana**

`- Pierwszy element`
	`- Drugi element`

**Lista punktowana** 

`1. Pierwszy element`
`2. Drugi element`

**Checkboxy**

`[x] Zadanie wykonane`
`[ ] Zadanie do wykonania`
Można klikać, by odznaczyć
- [x]  zrobić instrukcję do Obsidian

**Linki i osadzenia**

Linki wewnętrzne (do innych notatek)

`[[Nazwa notatki]]`
`[[Nazwa notatki|Tekst do wyświetlania]]`
`[[Notatka#Nagłówek]]` - link do konkretnego nagłówka

Linki zewnętrzne (do stron internetowych)

`[Tekst linku](https://adres-strony.pl)`

Osadzanie treści 

Dodaj wykrzyknik przed linkiem, aby osadzić treść bezpośrednio w notatce
`![[Inna notatka]]` - osadza całą notatkę
`![[obraz.png]]` - osadza obraz
`![[Notatka#Nagłówek]]` - osadza konkretną sekcję

### Inne przydatne elementy

**Separator**

`---` - Trzy myślniki tworzą poziomą linię - separator

**Cytat** 

`> To jest cytat` - znak większości

**Blok kodu**

```
Tutaj jest kod
```

3x backtick

**Tabele**

PPM -> Wstaw -> Tabela

### Skróty klawiszowe

- Ctrl/Cmd + N - stwórz nową notatkę
- Ctrl/Cmd + O - Quick Switcher, szybkie przełączanie między notatkami
- Ctrl/Cmd + P - paleta poleceń, dostęp do wszystkich funkcji Obsidian
- Ctrl/Cmd + E - przełączanie między trybem edycji, a trybem czytania
- Ctrl/Cmd + F - wyszukiwanie w aktualnej notatce
- Ctrl/Cmd + Shift + F - wyszukiwanie we wszystkich notatkach w vaulcie
- Ctrl/Cmd + B - pogrubienie zaznaczonego tekstu
- Ctrl/Cmd + I - kursywa zaznaczonego tekstu
- Ctrl/Cmd + K - wstawianie linku zewnętrznego
- Ctrl/Cmd + Z - cofnięcie ostatniej akcję
- Ctrl/Cmd + Shift + Z lub Ctrl/Cmd + Y - ponowienie cofniętej akcji
- Ctrl/Cmd + Shift + K - usuwanie całej linii
- Ctrl/Cmd + A - zaznaczenie całości

Skróty klawiszowe można dowolnie zmieniać w Ustawieniach

### Funkcje i możliwości Obsidian

**File Explorer (Eksplorator plików)** - Podstawowa przeglądarka plików i folderów w Twoim vaulcie. Pozwala na tworzenie, przenoszenie i usuwanie notatek oraz folderów.

**Search (Wyszukiwanie)** - Narzędzie do przeszukiwania wszystkich notatek w vaulcie. Obsługuje zaawansowane operatory wyszukiwania i filtry

**Quick Switcher** - Pozwala szybko przeskakiwać między notatkami bez używania myszy​. Naciśnij `Ctrl/Cmd + O` i zacznij wpisywać nazwę notatki.

**Graph View (Widok grafu)** - Wizualizacja połączeń między notatkami. Każda notatka jest reprezentowana jako węzeł (kółko), a linki między nimi jako linie

**Backlinks** - pokazuje wszystkie notatki, które linkują do aktualnie otwartej notatki.

**Tagi** - Panel pokazujący wszystkie tagi używane w vaulcie.

**Dzienne notatki** - automatycznie tworzy notatkę dla dzisiejszego dnia.

**Szablony** - pozwala tworzyć i używać szablonów notatek.

**Canvas** - wizualna przestrzeń do organizacji notatek w formacie 2D

**Paleta komend** - szybki dostęp do wszystkich komend (`Ctrl/Cmd + P) 

**Zakładki** - zapisywanie zakładek do często używanych notatek

**Konspekt** - pokazuje strukturę aktualnej notatki (nagłówki) 

**Widok grafu** - wizualizacja połączeń

### Organizacja notatek

**Foldery** - tradycyjna hierarchiczna struktura katalogów. 

**Tagi** - etykiety dodawane do notatek za pomocą #

**Linki** - podwójny nawias kwadratowy służy tworzeniu sieci połączeń między notatkami.

### Synchronizacja

[Poradniki do synchronizacji na różnych urządzeniach](https://help.obsidian.md/sync-notes)

