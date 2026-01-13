# Multi-Agent Text Analysis - Koncept

System wieloagentowej analizy tekstów, gdzie każdy agent specjalizuje się w innym aspekcie oceny.

## Filozofia

**Modele językowe nie rozumieją świata** - nie wiedzą co wydarzyło się wczoraj, nie znają kontekstu lokalnego. Dlatego nie mogą samodzielnie pisać jakościowych tekstów o rzeczywistości.

**Modele natomiast "rozumieją" język** - wiedzą co to aktywny czasownik, zbyt długie zdanie, słaby początek akapitu, niespójny ton. Dlatego mogą precyzyjnie analizować i opisywać jakość tekstów.

**Wniosek:** AI jako analityk i konsultant, nie jako autor.

## Podejście multi-agentowe

Zamiast jednego promptu "oceń ten tekst", system uruchamia zespół wyspecjalizowanych agentów. Każdy patrzy na tekst z innej perspektywy - jak konsylium ekspertów.

### Zalety:
- **Głębsza analiza** - każdy agent skupia się na swoim obszarze
- **Mniej pominięć** - różne perspektywy wyłapują różne problemy
- **Modularność** - można włączać/wyłączać agentów zależnie od typu tekstu
- **Specjalizacja** - agenci dla wywiadów różnią się od agentów dla artykułów

### Architektura:

```
                    ┌─────────────┐
                    │   TEKST     │
                    └──────┬──────┘
                           │
           ┌───────────────┼───────────────┐
           │               │               │
           ▼               ▼               ▼
    ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
    │  Agent A    │ │  Agent B    │ │  Agent C    │
    │  (język)    │ │  (treść)    │ │  (argument) │
    └──────┬──────┘ └──────┬──────┘ └──────┬──────┘
           │               │               │
           └───────────────┼───────────────┘
                           │
                    ┌──────▼──────┐
                    │   RAPORT    │
                    │  ZBIORCZY   │
                    └─────────────┘
```

## Kategorie agentów

System grupuje agentów według tego, CO analizują:

| Kategoria | Fokus | Przykłady |
|-----------|-------|-----------|
| **Język i styl** | JAK napisane | Żywość, czytelność, obrazowość |
| **Treść i struktura** | CO napisane | Tytuły, kluczowe info, perspektywa |
| **Argumentacja** | CZY przekonuje | Luki logiczne, wiarygodność, etyka |
| **Specjalistyczne** | Typ tekstu | Wywiady, treści komercyjne |

## Kontekst odbiorcy

Kluczowy element: agenci otrzymują informację o docelowym odbiorcy tekstu.

Ten sam tekst może być:
- **Świetny** dla specjalistów (żargon branżowy OK)
- **Słaby** dla szerokiego odbiorcy (żargon to bariera)

Agenci dostosowują oceny do kontekstu:
- Czytelność: inne progi dla "prawnika" vs "czytelnika portalu"
- Żywość: inne oczekiwania dla "raportu rocznego" vs "felietonu"
- Tytuły: inne słowa "z mocą" dla B2B vs lifestyle

## Struktura promptu agenta

Zobacz: [PROMPT_STRUCTURE.md](./PROMPT_STRUCTURE.md)

## Agenci (7 przykładów)

1. [Żywość języka](./agents/01-liveliness.md) - wykrywa martwy język
2. [Czytelność](./agents/02-readability.md) - struktura i przystępność
3. [Kluczowe info](./agents/03-key-insights.md) - wydobywa esencję
4. [Adwokat diabła](./agents/04-devils-advocate.md) - szuka luk
5. [Wiarygodność](./agents/05-credibility.md) - sprawdza dowody
6. [Perspektywa](./agents/06-perspective.md) - dopasowanie do odbiorcy
7. [Etyka](./agents/07-ethics.md) - uczciwość przekazu

## Licencja

Ten koncept udostępniony jest do celów edukacyjnych i inspiracji.
Proszę o kontakt przed wykorzystaniem komercyjnym.
