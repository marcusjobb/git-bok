---
title: Kompilera och testa Java
description: "En komplett CI-pipeline för ett Maven-projekt: bygger och kör testerna vid varje push och pull request."
author: Marcus Ackre Medina
parent: GitHub Actions
nav_order: 32
---

# Kompilera och testa Java

Har du någonsin glömt att köra testerna innan du pushade? Välkommen i klubben. Tänk om någon annan alltid gjorde det åt dig. Det är precis vad den här workflowen gör för ett Maven-projekt.

## Workflow-filen

`.github/workflows/ci.yml`:

```yaml
name: Java CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Installera JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven

      - name: Bygg och testa
        run: mvn clean verify
```

Committa filen och pusha. Fliken **Actions** på GitHub visar varje steg i realtid.

## Läs den som en receptlista

Uppifrån och ner:

- **`on:`** säger när den ska köras. Här vid push till `main` och vid varje pull request mot `main`, alltså innan koden hamnar i `main`.
- **`runs-on:`** väljer maskin: en färsk virtuell Ubuntu-maskin, varje gång.
- **`actions/checkout@v4`** hämtar repots kod till maskinen.
- **`actions/setup-java@v4`** installerar JDK 21. `cache: maven` sparar de nedladdade beroendena till nästa körning, så att bygget går fortare.
- **`mvn clean verify`** är samma kommando som du kör lokalt. GitHub kör det bara åt dig. `verify` kompilerar, kör testerna och kontrollerar resultatet. Misslyckas ett test blir steget rött.

Använder du Gradle byter du sista steget mot `./gradlew build` och `cache: gradle`.

## Tolka resultatet

| Status | Betyder |
|--------|---------|
| ✅ Grön bock | Kompilerar och alla tester gröna |
| ❌ Rött kryss på "Bygg och testa" | Kompileringsfel eller ett test som misslyckas. Loggen visar vilket |

Klicka på det röda krysset i GitHub → Actions → jobbet → steget för att se hela loggen. Det är samma information som du hade fått lokalt, men körd på GitHubs servrar.

Blir det rött första gången? Helt normalt. YAML är petigt med indrag, börja leta där.

## Utöka workflowen

Samma mönster går att bygga vidare på. Det här steget sparar den färdiga jar-filen, men bara på `main`:

```yaml
      - name: Spara jar-filen
        if: github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: app
          path: target/*.jar
```

`if: github.ref == 'refs/heads/main'` gör att steget bara körs efter merge, inte på varje förslag på en ändring.

## Nästa steg

- [Skydda main med gröna checks](pr-gate.md): gör det omöjligt att merga kod som inte byggs
- [Exempel](exempel/index.md): roligare workflows än `mvn verify`
