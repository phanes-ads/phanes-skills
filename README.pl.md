<p align="center">
  <a href="https://getphanes.com/?utm_source=github&utm_medium=readme&utm_campaign=phanes-skills">
    <img src="assets/phanes-logo-horizontal.png" alt="Phanes" width="420">
  </a>
</p>

# Phanes Ads Skills

> **Tworząc Phanesa, nie robimy tylko rzeczy komercyjnych - dzielimy się też tym, co może przydać się innym.** Dziś publikujemy darmowe skille do Google Ads i Meta Ads, bo wierzymy, że mogą pomóc każdemu, kto prowadzi lub audytuje kampanie reklamowe z pomocą AI. Jak będziesz mieć chwilę, zajrzyj na [getphanes.com](https://getphanes.com/?utm_source=github&utm_medium=readme&utm_campaign=phanes-skills). A jeśli to repo Ci się przyda, zostaw proszę gwiazdkę.

Darmowe, otwarte skille dla agentów AI (programistycznych i czatowych), które pomagają audytować i poprawiać konta **Google Ads** i **Meta Ads**. Tworzy je [Phanes](https://getphanes.com/?utm_source=github&utm_medium=readme&utm_campaign=phanes-skills).

**Język:** [English](README.md) | Polski

Skille zamieniają ogólnego agenta AI w ostrożnego analityka kont reklamowych. Pracuje na Twoich prawdziwych danych, mówi, co działa, a co nie, wyjaśnia dlaczego i proponuje bezpieczne następne kroki. Bez zmyślonych liczb i bez żadnej zmiany na koncie bez Twojej wyraźnej zgody.

> Skille prowadzą model AI, więc odpowiedzi mogą się różnić między uruchomieniami i modelami. Każdą rekomendację sprawdź, zanim ją zastosujesz. Nie zastępują deterministycznego silnika Phanesa (patrz koniec pliku).

## Co stoi za tymi skillami

To nie są ogólne porady. Skille zawierają **wybraną część wiedzy, na której zbudowany jest Phanes**: ekspercką bazę wiedzy Phanesa o Google Ads i Meta Ads, czyli praktyczne reguły o tym, co dowozi konwersje, co marnuje budżet i jakie taktyki podnoszą jakość. Połączyliśmy ją z oficjalną dokumentacją platform, którą sprawdziliśmy 21 grudnia 2026.

Metodę dostajesz za darmo. W pełnym produkcie jest cała baza wiedzy, deterministyczny silnik reguł, który stosuje ją na Twoim działającym koncie, oraz wykonywanie zmian po Twojej zgodzie. Zobacz [Phanes](https://getphanes.com/?utm_source=github&utm_medium=readme&utm_campaign=phanes-skills).

## Co jest w środku

| Skill | Do czego służy |
|---|---|
| `phanes-start-here` | Punkt wejścia: który skill wybrać, jakie raporty wyeksportować, standard odpowiedzi |
| `phanes-google-ads-audit` | Audyt konta Google Ads z Twoich eksportów: ustalenia, dowody, JEDEN następny krok |
| `phanes-meta-ads-audit` | Audyt konta Meta Ads: dostarczanie, faza nauki, struktura, kreacje, częstotliwość |
| `phanes-measurement-health` | Sprawdza, czy liczby konwersji (Google i Meta) można uznać za wiarygodne |
| `phanes-google-ads-playbook` | Pytasz, co działa, co marnuje budżet, jak budować strukturę, licytować, testować i naprawiać |
| `phanes-meta-ads-playbook` | Pytasz, co dowozi konwersje, jak radzić sobie z fazą nauki, wypaleniem kreacji i grupami odbiorców |
| `phanes-google-ads-lever-order` | Co naprawiać najpierw w Google Ads: drabina, zmiany których nie łączyć, kiedy przestać |
| `phanes-meta-ads-troubleshooter` | Diagnoza od objawu w Meta: rosnący koszt, spadający CTR, brak emisji, ograniczone uczenie |
| `phanes-ad-scenarios` | Plany krok po kroku dla sytuacji: wyprzedaż, przejęcie konta, słabe leady, nowy sklep, awaria śledzenia, skalowanie |
| `phanes-cross-platform-budget` | Podział budżetu między Google i Meta, jedno źródło prawdy, bez podwójnego liczenia |
| `phanes-safe-account-changes` | Ścisła procedura zmieniania czegokolwiek na działającym koncie |

Każdy skill to folder z plikiem `SKILL.md` i, gdy trzeba, z folderem `references/` ze szczegółami. Skille odpowiadają w języku, w którym piszesz (także po polsku).

Jakość odpowiedzi sprawdzamy na syntetycznych kontach z celowo wstawionymi błędami; zobacz [evals](evals/README.md).

## Instalacja

Skill to po prostu folder. Skopiuj foldery z `skills/` do katalogu skilli swojego narzędzia. Uruchom narzędzie ponownie (albo zacznij nową sesję), żeby je wykryło.

Najpierw pobierz pliki:

```bash
git clone https://github.com/phanes-ads/phanes-skills.git
```

### Claude Code

Osobiście (wszystkie projekty):

```bash
mkdir -p ~/.claude/skills
cp -r phanes-skills/skills/* ~/.claude/skills/
```

Jeden projekt: skopiuj do `<twoj-projekt>/.claude/skills/`.

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force .\phanes-skills\skills\* "$HOME\.claude\skills\"
```

### Cursor

Osobiście: `~/.cursor/skills/`. Jeden projekt: `<twoj-projekt>/.cursor/skills/`.

```bash
mkdir -p ~/.cursor/skills
cp -r phanes-skills/skills/* ~/.cursor/skills/
```

```powershell
New-Item -ItemType Directory -Force "$HOME\.cursor\skills" | Out-Null
Copy-Item -Recurse -Force .\phanes-skills\skills\* "$HOME\.cursor\skills\"
```

Cursor czyta też foldery skilli Claude'a i Codeksa, więc instalacja dla jednego z nich działa również w Cursorze. Obsługa Agent Skills pojawiała się etapami. Jeśli skille się nie pokazują, zaktualizuj Cursora i sprawdź jego aktualną dokumentację.

### OpenAI Codex

Codex czyta skille z `.agents/skills/` w repozytorium (i folderach nadrzędnych aż do korzenia repo) oraz z `~/.agents/skills/` dla skilli osobistych.

```bash
mkdir -p ~/.agents/skills
cp -r phanes-skills/skills/* ~/.agents/skills/
```

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse -Force .\phanes-skills\skills\* "$HOME\.agents\skills\"
```

Niektóre wersje Codeksa i poradniki używają zamiast tego `~/.codex/skills/`. Jeśli skille się nie pojawiają, sprawdź dokumentację swojej wersji i użyj folderu, który ona podaje.

### Jedna komenda dla wielu agentów

Społecznościowe narzędzie `skills` potrafi zainstalować folder skilli z repozytorium GitHub w kilku agentach naraz:

```bash
npx skills add phanes-ads/phanes-skills
```

To narzędzie zewnętrzne, nie jest częścią Phanesa. Przed użyciem sprawdź jego README, żeby zobaczyć obsługiwanych agentów i opcje.

### Narzędzia bez obsługi skilli

Otwórz `SKILL.md`, skopiuj tekst pod nagłówkiem (front matter) do pliku reguł lub instrukcji swojego narzędzia (np. `AGENTS.md`, reguły projektu albo własne instrukcje) i w razie potrzeby dołącz pliki z `references/`.

## Użycie na własnych kontach

Skille nie mają dostępu do Twoich kont. To Ty decydujesz, ile im dasz:

1. **Eksporty i zrzuty ekranu (najbezpieczniej).** Wyeksportuj raporty kampanii, wyszukiwanych haseł i konwersji z Google Ads lub Menedżera reklam albo zrób zrzuty ekranu i daj je agentowi. Nic nie wychodzi spod Twojej kontroli.
2. **Konektor, który sam skonfigurujesz.** Jeśli korzystasz z serwera MCP lub klienta API dla platformy reklamowej, najpierw nadaj mu dostęp tylko do odczytu. Zapis włącz dopiero, gdy zaufasz temu procesowi.

Nigdy nie wklejaj do czatu haseł, tokenów dostępu ani kluczy API. Skille o nie nie poproszą.

Przykłady na start:

- "Zrób audyt tego eksportu Google Ads. Czy mogę ufać liczbom konwersji? Co naprawić w pierwszej kolejności?" (`phanes-google-ads-audit`)
- "Dlaczego ten zestaw reklam w Meta wydaje budżet bez wyników?" (`phanes-meta-ads-audit`)
- "Google Ads pokazuje 120 konwersji, a GA4 80. Które są prawdziwe?" (`phanes-measurement-health`)
- "Jaka strategia licytacji pasuje do tego konta i co testować dalej?" (`phanes-google-ads-playbook`)
- "Częstotliwość rośnie, a wyniki spadają. Kreacja czy odbiorcy?" (`phanes-meta-ads-playbook`)

## Zasady wbudowane w każdy skill

- **Tylko dane.** Twierdzenie bez liczby z Twoich danych jest oznaczone jako "nie podano", nigdy zgadywane.
- **Brak danych to nie werdykt.** Zero wyników przy wątpliwym pomiarze nic nie dowodzi.
- **Najpierw pomiar.** Gdy śledzenie jest wątpliwe, koszt konwersji i ROAS nie są traktowane jako wiarygodne.
- **Uczciwa pewność.** Każda rada jest opisana jako udokumentowana przez platformę, powszechna praktyka albo teza do przetestowania.
- **Jeden następny krok.** Dostajesz najcenniejsze działanie, a nie listę dwudziestu.
- **Bezpiecznie domyślnie.** Tylko porady. Zmiany idą według `phanes-safe-account-changes`: plan, Twoja wyraźna zgoda, jedna zmiana naraz, nowe rzeczy wstrzymane, nic nie jest usuwane.

## Ograniczenia

- Platformy często zmieniają zasady i interfejsy. Skille łączą własną praktykę i wiedzę Phanesa z oficjalną dokumentacją platform. Fakty specyficzne dla platform (limity, minima, definicje) sprawdzono z oficjalnymi stronami pomocy Google Ads i Meta 21 grudnia 2026. Tam, gdzie reguła jest praktyką Phanesa, a nie udokumentowanym zachowaniem platformy, skille to zaznaczają. To, co decyduje o pieniądzach, zweryfikuj w aktualnej pomocy.
- Skille nie widzą Twojego konta same z siebie i nie monitorują go w czasie.
- Dają porady wygenerowane przez model AI. To nie jest porada prawna, podatkowa ani finansowa.

## Od skilli do Phanesa

Skille dają Ci metodę. [Phanes](https://getphanes.com/?utm_source=github&utm_medium=readme&utm_campaign=phanes-skills) to produkt, który za nią stoi: deterministyczny silnik reguł (nie czarna skrzynka), który stale audytuje Twoje konta Google Ads i Meta Ads, uzasadnia każdą rekomendację dowodami i wykonuje zmiany przez API platform dopiero po Twojej zgodzie, z walidacją przed każdym przyciskiem i dziennikiem każdej zmiany.

## Jeśli skille Ci pomagają, zostaw gwiazdkę

Skille są darmowe i takie zostaną. Prosimy tylko o jedno: gwiazdkę na GitHubie. To sekunda, a pomaga innym reklamodawcom je znaleźć. Dziękujemy!

Chcesz pójść dalej? Napisz w zgłoszeniu (issue), co zadziałało, a co nie, albo wypróbuj [Phanesa](https://getphanes.com/?utm_source=github&utm_medium=readme&utm_campaign=phanes-skills).

## Współpraca i uwagi

Zgłoszenia i pull requesty są mile widziane: poprawki faktów o platformach, jaśniejsze sformułowania, tłumaczenia. Przy poprawce faktu dołącz link do aktualnej oficjalnej dokumentacji.

## Licencja

MIT. Zobacz [LICENSE](LICENSE).
