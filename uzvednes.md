# Uzvedņu veidnes

Trīs atkārtoti izmantojamas uzvednes darbam ar svešu kodu un MI.
Laukus `<…>` aizstāj ar konkrēto kodu, prasību vai kļūdas tekstu.

---

## 1. Koda skaidrošana trīs līmeņos

**Kad lietot:** pirmo reizi redzot svešu kodu, pirms tajā kaut ko maina.

```text
Paskaidro šo <VALODA> kodu trīs līmeņos:
1) viens teikums: ko dara visa programma;
2) katrai funkcijai: ievade, izvade, viens piemērs ar konkrētām vērtībām;
3) rindas, kuras iesācējs visdrīzāk saprastu nepareizi, un kāpēc.
NEMAINI kodu.

Kods:
<IELĪMĒT KODU>
```

**Papildjautājums tajā pašā čatā (salīdzināšana ar prasībām):**

```text
Šīs ir prasības / noteikumi:
<IELĪMĒT NOTEIKUMUS, piem., N1–N7>

Kuras funkcijas tos neizpilda? Katram gadījumam dod:
noteikuma numuru, konkrētu ievadi, ko kods atgriež
un kas būtu pareizi pēc noteikuma.
```

**Pēc atbildes:** katru MI norādīto gadījumu pārbaudi terminālī, piemēram,
`node -e "console.log(require('./<FAILS>.js').<FUNKCIJA>(<IEVADE>))"`.

### Piemērs no PD4 (U1)

Lauki: `<VALODA>` = JavaScript, `<IELĪMĒT KODU>` = viss `kavejumi.js`,
`<IELĪMĒT NOTEIKUMUS>` = bibliotēkas noteikumi N1–N7.

Rezultāts: atrastas 5 neatbilstības, katra pārbaudīta terminālī.

| Noteikums | Ievade | Kods atgrieza | Jābūt |
|---|---|---|---|
| N3 | `maksaCenti(3, true)` | `23` | `22` |
| N4 | `nedelasDiena(0, 0)` | `-1` | `6` |
| N5 | `topKavetaji([45, 500, 120, 9])` | `[9, 500, 45]` | `[500, 120, 45]` |
| N6/N7 | `kopsavilkums([])` | `"0 kavējumi, kopā 0,00 €"` | `"Nav kavējumu"` |
| N5 (paplašinājums) | `formatetEur(-150)` | `"-2,-50 €"` | `"-1,50 €"` |

Trešais līmenis norādīja rindas, kuras izskatās pareizas, bet nav:
`Math.round` (22,5 → 23), `sort()` bez salīdzināšanas funkcijas,
`%` ar negatīvu skaitli un `![]`, kas ir `false`.

---

## 2. Labošana pēc neveiksmīga testa

**Kad lietot:** tests neizdodas. Labo vienu funkciju vienā reizē, katru jaunā čatā.

```text
Noteikums <NR.>: <NOTEIKUMA TEKSTS>.

Tests neizdevās:
<KĻŪDAS RINDA NO TERMINĀĻA, piem., KĻŪDA maksaCenti(3, true) gaidīts 22 ir 23>

Funkcija:
<IELĪMĒT TIKAI ŠO FUNKCIJU>

Paskaidro, kāpēc rezultāts ir <FAKTISKAIS REZULTĀTS>,
un dod TIKAI izlaboto funkciju <FUNKCIJAS NOSAUKUMS>.
Nemaini nosaukumu un parametrus.
```

**Pēc atbildes:**
1. Ievieto funkciju tās vietā un palaid testus (`node testi.js`).
2. Pārbaudi `git diff`: mainīta tikai šī funkcija.
3. Izveido atsevišķu commit: `U2: labots <FUNKCIJA>`.

### Piemērs no PD4 (U2.1)

```text
Noteikums N3: studentiem maksa ir puse, noapaļota uz leju.

Tests neizdevās:
KĻŪDA maksaCenti(3, true) gaidīts 22 ir 23

Funkcija:
function maksaCenti(dienas, students = false) {
  let maksa = dienas * DIENAS_MAKSA_CENTI;
  if (students) {
    maksa = Math.round(maksa / 2);
  }
  return Math.min(maksa, MAX_MAKSA_CENTI);
}

Paskaidro, kāpēc rezultāts ir 23, un dod TIKAI izlaboto funkciju maksaCenti.
Nemaini nosaukumu un parametrus.
```

- **Cēlonis:** 3 × 15 = 45, 45 / 2 = 22,5. `Math.round` skaitli ar ,5 noapaļo uz augšu (23), bet N3 prasa noapaļot uz leju.
- **Labojums:** `Math.round(maksa / 2)` → `Math.floor(maksa / 2)` (mainīta 1 rinda).
- **Testi:** 8/14 → 11/14. Commit `d6bb479` „U2: labots maksaCenti”.

Tāpat, katru funkciju savā commit, laboti `nedelasDiena`, `topKavetaji`,
`kopsavilkums` un `formatetEur`, līdz 15/15.

---

## 3. Jautājumi pirms algoritma

**Kad lietot:** ir jauna, neprecīza prasība. Kodu raksta tikai pēc jautājumiem un algoritma.

**1. solis: jautājumi**

```text
<IELĪMĒT ESOŠO KODU, ja jaunā funkcija to izmantos>

Prasība: „<PRASĪBAS TEKSTS>”

NERAKSTI KODU. Vispirms uzdod līdz <SKAITS, piem., 5> jautājumiem
par neskaidrajiem nosacījumiem, kas jāprecizē pirms algoritma izstrādes.
```

**2. solis: algoritms** (pēc atbildēm uz jautājumiem)

```text
Manas atbildes:
1) <ATBILDE>
2) <ATBILDE>
...

Tagad uzraksti algoritmu vārdos (soli pa solim, bez koda) un norādi:
1) cik operāciju tas veic atkarībā no <IEVADES IZMĒRS, piem., dienu skaita n>;
2) kuras esošās <FAILS> funkcijas tas izmanto;
3) robežgadījumus ar gaidāmo rezultātu.
```

**3. solis: kods** (tikai pēc algoritma apstiprināšanas)

```text
Uzraksti funkciju <NOSAUKUMS>(<PARAMETRI>) pēc apstiprinātā algoritma.
Izmanto esošo <FUNKCIJA> un saglabā parametrus.
Atgriez tikai jauno funkciju un atjaunināto module.exports izteiksmi.
```

**Pēc atbildes:** robežgadījumus pievieno kā testus un pārbaudi, ka visi testi izdodas.

### Piemērs no PD4 (U3)

**1. solis.** Prasība: „Kavējuma maksu aprēķināsim tikai par dienām, kurās
bibliotēka strādā. Svētdienas un svētku dienas neieskaitīsim.”

Modeļa jautājumi un atbildes (pēc precizētās specifikācijas):

| Nr. | Jautājums | Atbilde |
|---|---|---|
| 1 | Vai sestdiena ir darba diena? | Jā. Izslēdz tikai svētdienas (`nedelasDiena = 6`). |
| 2 | Vai termiņa un atdošanas diena ir iekļautas? | Skaita `termins < d ≤ atdots`. Ja `atdots ≤ termins`, rezultāts ir 0. |
| 3 | Kā norāda svētku dienas? | Parametrs `svetki = []` ar dienu numuriem gadā. |
| 4 | Vai svētki svētdienā vai dublikāti tiek atskaitīti divreiz? | Nē, tikai vienu reizi. |
| 5 | Pāreja starp gadiem, ievades validācija? | Nav jāīsteno: viens 365 dienu gads (2026). |

Visnegaidītākais bija 4. jautājums: abi nosacījumi var sakrist vienā dienā.

**2. solis, algoritms:**
1. `n = kavetasDienas(termins, atdots)`. Ja `n = 0`, atgriež 0.
2. Svētkus pārvērš par `Set`, lai dublikāti izzustu.
3. Katrai dienai no `termins + 1` līdz `atdots`: ja tā ir svētdiena **vai** svētku diena, to izlaiž, citādi skaita.
4. Atgriež skaitu.

- **Sarežģītība:** O(n + m).
- **Izmanto:** `kavetasDienas` un salaboto `nedelasDiena`.

**3. solis.** Funkcija `kavetasDarbaDienas(termins, atdots, pirmaDiena = 3, svetki = [])`
un 7 testi, piemēram, `(10, 13)` → 2, `(10, 13, 3, [11])` → 2, `(1, 365)` → 312.
Rezultāts: 22/22, commit `53e8f5a` „U3: darba dienas”.
