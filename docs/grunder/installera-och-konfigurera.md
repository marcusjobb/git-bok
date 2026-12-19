---
title: Installera och konfigurera Git
description: "Ladda ner Git, välj rätt inställningar vid installationen och berätta för Git vem du är. Görs en gång per dator."
author: Marcus Ackre Medina
parent: Grunder
nav_order: 15
---

# Installera och konfigurera Git

Det här gör du en gång per dator. Sedan kan du glömma det, tills du skaffar en ny dator och undrar varför Git tror att du heter ingen.

## Installera Git

Ladda ner från [git-scm.com](https://git-scm.com/). Där väljer du ditt operativsystem. Mac och Linux har egna instruktioner i [Gits installationsguide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

Under installationen:

- Välj **Git Bash** som standardterminal. Vi använder alltid Git Bash.
- Sätt default branch till **main**.
- Allt annat kan vara default.

Git Bash fungerar likadant på Windows, Mac och Linux. Det betyder att du kan följa alla guider i den här boken, och hjälpa klasskamrater, oavsett vilket operativsystem ni kör.

### Behöver jag installera Git om min IDE redan har det?

Visual Studio, Rider och IntelliJ har Git inbyggt i editorn. Så länge du bara klickar i editorn klarar du dig. Men ska du in på konsolen eller terminalen, och det ska du, behöver du Git installerat. Det är en bra idé att installera det ändå.

## Konfigurera Git

Öppna Git Bash och kör de här kommandona en gång. De berättar för Git vem du är och sparas globalt på din dator:

```bash
git config --global user.name "Ditt Namn"
git config --global user.email "din@email.com"
git config --global init.defaultBranch main
git config --global core.autocrlf false
```

Använd samma e-postadress som på ditt GitHub-konto, annars kopplas inte dina commits till dig.

Den sista raden, `core.autocrlf false`, är viktig. Windows och Linux hanterar radbrytningar på olika sätt. Den inställningen hindrar Git från att konvertera dem och förstöra filer när du samarbetar med andra.

Verifiera att det sparades:

```bash
git config --list
```

## Nästa steg

- [De tre områdena](tre-omradena.md): vad som händer mellan `add` och `commit`
- [Vanliga kommandon](vanliga-kommandon.md): det du kör varje dag, och hur du skapar en SSH-nyckel
