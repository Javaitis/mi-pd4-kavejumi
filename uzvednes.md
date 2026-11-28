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
