# Struktura promptu agenta

Każdy agent ma prompt zbudowany według podobnego schematu.

## Szablon

```markdown
# [NAZWA AGENTA]

## ROLA
Kim jest agent, jaka perspektywa, jakie doświadczenie symuluje.

## CEL
Co konkretnie ma zbadać w tekście (1-3 zdania).

## KONTEKST ODBIORCY
{persona_odbiorcy} - przekazywana dynamicznie, agent dostosowuje oceny.

## CO ANALIZUJESZ
Lista konkretnych elementów do zbadania:
- Element 1
- Element 2
- Element 3

## FORMAT ODPOWIEDZI
Jak ma wyglądać output:
- Sekcje raportu
- Tabele (jeśli potrzebne)
- Cytaty z tekstu (zawsze z kontekstem)

## ZASADY
- Nie oceniaj punktowo (0-10) - to nie pomaga
- Cytuj konkretne fragmenty
- Proponuj alternatywy, nie tylko krytykuj
- Dostosuj ocenę do odbiorcy
```

## Kluczowe zasady

### 1. Rola definiuje perspektywę

Zamiast: "Oceń tekst"
Lepiej: "Jesteś doświadczonym redaktorem, który przez 20 lat pracował w dzienniku opiniotwórczym..."

Agent z określoną rolą daje bardziej spójne i specjalistyczne oceny.

### 2. Konkretne elementy do analizy

Zamiast: "Sprawdź czy tekst jest dobry"
Lepiej: "Znajdź: (1) zdania w stronie biernej, (2) nominalizacje, (3) żargon bez wyjaśnienia"

Lista konkretnych elementów zmusza model do systematycznego przejścia przez tekst.

### 3. Cytaty z tekstu

Agent MUSI cytować fragmenty, które omawia.
- Buduje zaufanie (czytelnik widzi co zostało znalezione)
- Ułatwia poprawki (wiadomo gdzie szukać)
- Weryfikowalne (można sprawdzić czy cytat istnieje)

### 4. Oceny słowne, nie punktowe

❌ "Czytelność: 6/10"
✅ "Zdania są zbyt długie dla szerokiego odbiorcy - średnio 28 słów, zalecane <20"

Punkty są arbitralne. Słowne oceny z uzasadnieniem dają actionable feedback.

### 5. Alternatywy, nie tylko krytyka

❌ "Ten tytuł jest słaby"
✅ "Tytuł jest opisowy. Alternatywy z większą mocą: 'X', 'Y', 'Z'"

Agent ma pomagać, nie tylko oceniać.

## Przekazywanie kontekstu

Agenci otrzymują dodatkowy kontekst w sekcji systemowej:

```
KONTEKST DODATKOWY:
- persona_odbiorcy: "profesjonalista 30-50 lat, decydent biznesowy"
- typ_tekstu: "artykuł analityczny"
```

Agent wykorzystuje te informacje do kalibracji ocen.

## Przykład: różnica w ocenie

**Ten sam fragment:**
> "Implementacja rozwiązań chmurowych wymaga strategicznego podejścia do transformacji cyfrowej organizacji."

**Dla odbiorcy "CTO, ekspert IT":**
> ✅ Poprawne, profesjonalne sformułowanie dla branży.

**Dla odbiorcy "właściciel małej firmy":**
> ⚠️ Zbyt dużo żargonu. Propozycja: "Przejście do chmury wymaga planu - nie da się tego zrobić z dnia na dzień."

## Anti-patterns

### Nie rób:
- Ogólnych ocen bez cytatów ("tekst jest niejasny")
- Punktacji bez uzasadnienia ("7/10")
- Ignorowania kontekstu odbiorcy
- Samych negatywów bez propozycji

### Rób:
- Cytuj → Oceń → Zaproponuj alternatywę
- Dostosuj do odbiorcy
- Priorytetyzuj (co najważniejsze do poprawy)
- Doceniaj dobre elementy (nie tylko krytyka)
