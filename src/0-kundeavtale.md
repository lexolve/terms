---
title: Kundeavtale
level: 0
anchored_in: null
service: null
effective_from: 2026-11-11
fields:
  - name: kundeNavn
    label: Virksomhetens navn
    question: Hva heter virksomheten?
    type: text
    required: true
  - name: kundeOrgnr
    label: Org.nr.
    question: Hva er virksomhetens organisasjonsnummer?
    type: text
    required: true
  - name: kundeAdresse
    label: Adresse
    question: Hva er virksomhetens adresse?
    type: text
    required: true
  - name: lavliKontakt
    label: Kontaktperson hos Låvli
    question: Hvem er kontaktperson hos Låvli? Oppgi navn og e-postadresse.
    type: text
    required: true
  - name: kundeKontakt
    label: Kontaktperson hos virksomheten
    question: Hvem er kontaktperson hos virksomheten? Oppgi navn og e-postadresse.
    type: text
    required: true
  - name: domene
    label: Domene
    question: Hvilket underdomene på lavli.no skal tjenesten ha?
    type: text
    required: true
  - name: produksjonsdato
    label: Produksjonsdato
    question: Hvilken dato settes tjenesten i produksjon?
    type: date
    required: true
  - name: oppsett
    label: Oppsett før produksjon
    question: Hva skal Låvli sette opp før tjenesten settes i produksjon, for eksempel kunnskapsbase og innlogging med virksomhetens identitetsløsning?
    type: text
    required: false
  - name: kreditterPerManed
    label: KI-kreditter per måned
    question: Hvor mange KI-kreditter er inkludert per måned?
    type: number
    required: true
  - name: manedspris
    label: Pris per måned
    question: Hvor mange kroner koster Låvli Plattform per måned?
    type: amount
    required: true
  - name: overforbrukPris
    label: Pris per KI-kreditt ved overforbruk
    question: Hvor mange kroner koster en KI-kreditt ut over den månedlige rammen?
    type: amount
    required: false
    default: "30"
  - name: tillegg
    label: Tillegg
    question: Hvilke tillegg bestiller virksomheten, for eksempel moduler eller oppsett av kunnskapsbase?
    type: table
    required: false
    columns:
      - { name: post, label: Post }
      - { name: omfang, label: Omfang }
      - { name: pris, label: Pris }
  - name: betingelser
    label: Andre betingelser for pris, forbruk og betaling
    question: Er det avtalt andre betingelser for pris, forbruk eller betaling, for eksempel pristak, overføring av ubrukte KI-kreditter eller en annen pris for første periode?
    type: text
    required: false
  - name: fakturering
    label: Fakturering
    question: Hvor ofte faktureres faste beløp og overforbruk?
    type: choice
    required: false
    default: kvartalsvis
    options:
      - { value: månedlig, label: Månedlig }
      - { value: kvartalsvis, label: Kvartalsvis }
      - { value: årlig, label: Årlig }
  - name: betalingsfrist
    label: Betalingsfrist
    question: Hva er betalingsfristen? Ved månedlig fakturering er den 14 dager. Ved kvartalsvis og årlig fakturering gjelder 30 dager etter vilkårene, og feltet står tomt med mindre en annen frist er avtalt.
    type: text
    required: false
  - name: startdato
    label: Første avtaleperiode begynner
    question: Hvilken dato begynner den første avtaleperioden?
    type: date
    required: true
  - name: varighet
    label: Avtalt varighet
    question: Er det avtalt en annen varighet enn 12 måneder med automatisk fornyelse, for eksempel en testperiode?
    type: text
    required: false
  - name: avvik
    label: Avvik
    question: "Hvilke reelle endringer i standardvilkårene er avtalt, for eksempel om ansvar, tjenestenivå, eksportfrist eller forskning? Hvert avvik begynner med «I stedet for punkt … gjelder: …», «I tillegg til punkt … gjelder: …» eller «I tillegg gjelder: …»."
    type: list
    required: false
  - name: lavliSignatar
    label: Signatar for Låvli
    question: Hvem signerer for Låvli? Oppgi navn og stilling.
    type: text
    required: true
  - name: kundeSignatar
    label: Signatar for virksomheten
    question: Hvem signerer for virksomheten? Oppgi navn og stilling.
    type: text
    required: true
  - name: signering
    label: Signering
    question: Skal avtalen signeres digitalt eller på papir?
    type: choice
    required: true
    options:
      - { value: digitalt, label: Digitalt }
      - { value: papir, label: På papir }
---

# Kundeavtale

## 1 Parter og kontaktpersoner {#parties}

Låvli: Låvli AS, org.nr. 918 567 852, Kongens gate 3, 0153 Oslo.
Kontaktperson: {{lavliKontakt}}.

Virksomheten: {{kundeNavn}}, org.nr. {{kundeOrgnr}}, {{kundeAdresse}}.
Kontaktperson: {{kundeKontakt}}.

Den som er oppgitt som kontaktperson for [virksomheten]{.term key=virksomhet}, er også kontaktperson etter vilkårene.

## 2 Leveranse {#delivery}

Låvli leverer Låvli Plattform til [virksomheten]{.term key=virksomhet} på {{domene}}.lavli.no.
Tjenesten settes i produksjon {{produksjonsdato}}.
{{#if oppsett}}
Før det setter Låvli opp {{oppsett}}.
{{/if}}

## 3 Bestilling {#order}

- Låvli Plattform: {{kreditterPerManed}} [KI-kreditter]{.term key=KI-kreditt} per måned, {{manedspris}} kr per måned.
- Overforbruk ut over den månedlige rammen: {{overforbrukPris}} kr per KI-kreditt.
{{#each tillegg}}
- {{post}}: {{omfang}}, {{pris}} kr.
{{/each}}

{{#if betingelser}}
{{betingelser}}

{{/if}}
Faste beløp faktureres {{fakturering}} på forskudd, overforbruk {{fakturering}} etterskuddsvis.
{{#if betalingsfrist}}
Betalingsfristen er {{betalingsfrist}}.
{{/if}}
Prisene kan justeres etter [punkt 2 om avtale, pris og betaling](3-spesielle-vilkar-plattform.md#payment) i Spesielle vilkår for Låvli Plattform.

## 4 Avtaleperiode {#term}

Den første avtaleperioden begynner {{startdato}}.
{{#if varighet}}
{{varighet}}
{{else}}
Avtalen gjelder for 12 måneder om gangen og fornyes automatisk.
{{/if}}
Oppsigelse og sletting følger ellers [punkt 5 om oppsigelse og sletting](3-spesielle-vilkar-plattform.md#termination) i Spesielle vilkår for Låvli Plattform.

## 5 Avtaledokumenter {#documents}

Følgende dokumenter er også en del av avtalen, i gjeldende versjon på [vilkar.lavli.no](https://vilkar.lavli.no):

- [Overordnede vilkår for Låvlis tjenester](1-overordnede-vilkar.md)
- [Generelle vilkår for virksomheter](2-generelle-vilkar-virksomheter.md)
- [Spesielle vilkår for Låvli Plattform](3-spesielle-vilkar-plattform.md)
- [Databehandleravtale](2-databehandleravtale.md)
- [Personvern for Låvli Plattform](4-personvern-plattform.md)
- [Sikkerhet](2-sikkerhet.md)

Endringer i dokumentene varsles etter reglene i dem, og gjelder også for denne avtalen.
Det som står i denne kundeavtalen, kan bare endres skriftlig av begge parter.

## 6 Avvik fra standardvilkårene {#deviations}

{{#each avvik}}
- {{this}}
{{else}}
Det er ingen avvik fra standardvilkårene.
{{/each}}

## 7 Signaturer {#signatures}

{{#if (eq signering "papir")}}
[STED:sted for signering], [DATO:dato for signering]

For Låvli AS:

[SIGNATUR:signatur fra underskriver for Låvli]

{{lavliSignatar}}

[STED:sted for signering], [DATO:dato for signering]

For {{kundeNavn}}:

[SIGNATUR:signatur fra underskriver for virksomheten]

{{kundeSignatar}}
{{else}}
Avtalen signeres digitalt.

For Låvli AS:

{{lavliSignatar}}

For {{kundeNavn}}:

{{kundeSignatar}}
{{/if}}
