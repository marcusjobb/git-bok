---
title: Skydda main med gröna checks
description: "En branch protection-regel som kräver att CI är grön innan något mergas till main. En regel i stället för en förhoppning."
author: Marcus Ackre Medina
parent: GitHub Actions
nav_order: 35
---

# Skydda main med gröna checks

Du har en workflow som bygger och testar vid varje pull request. Bra. Men en workflow som blir röd hindrar ingen från att trycka på **Merge** ändå.

## Vad en PR-gate är

Kombinera workflowen med en **branch protection-regel** på `main`: *kräv gröna checks innan merge*. Då går det inte att av misstag merga in kod som inte kompilerar eller vars tester failar. Knappen är helt enkelt grå.

Det är skillnaden mellan två meningar:

- "Vi hoppas att alla kört testerna innan de pushade."
- "Det går inte att komma runt testerna."

En regel i stället för en förhoppning.

## Så här slår du på den

1. På GitHub: **Settings → Branches → Add branch protection rule** (eller *Rulesets*, beroende på vad ditt repo använder).
2. Branch name pattern: `main`.
3. Kryssa i **Require status checks to pass before merging**.
4. Sök upp och välj jobbet från din workflow (till exempel `build-and-test` eller `build`).
5. Spara.

Jobbnamnet dyker bara upp i listan efter att workflowen körts minst en gång, så skapa en pull request först.

## Vad du ser sedan

Öppna en pull request. Så länge workflowen körs står det "Checks pending". Går något rött står det att merge är blockerad. Först när allt är grönt kan du trycka på **Merge**.

Och ja, det gäller dig också. Även om du är den som äger repot.

## Se även

- [Kompilera och testa C#](csharp-ci.md) och [Kompilera och testa Java](java-ci.md)
- [Pull requests](../branching-strategier/pull-requests.md)
