---
title: "FIELDS.SAV"
date: 2026-09-12
author: "artemisia666, b00leant"
description: "Approccio sinestetico a bassissima risoluzione"
thumbnail: "/media/content/fields-sav-10.jpg"
langs: ["it"]
---

{{< lang "it" >}}

Frutto della collaborazione fra art_emisia666 e b00leant, questa sezione di M*CRO è un viaggio sinestetico nella capitale attraverso gli occhi e le orecchie di un processore DMG-01, il cuore pulsante di un GameBoy.

![Una persona con una Game Boy Camera davanti a una delle opere esposte](/media/content/fields-sav-20.jpg)

## Incipit

Nel lontano 2016 comprai la mia GameBoy Camera a Porta Portese. La montai sull’omonima console che avevo comprato sul ciglio di una strada qualche anno prima.
Ci ho messo qualche anno a capire per cosa avrei davvero voluto utilizzarla, io sono una feticista dell’oggetto e inizialmente il retrogaming era solo una scusa per accumulare.
In tempi recenti ho sviluppato un’ossessione per i grandi palazzi di cemento e gli elementi architettonici astratti, così mi sono resa conto che con i suoi 128 x 112 pixel la GameBoy Camera era perfetta per immortalare questo tipo di oggetti: grandi, squadrati e ben illuminati.
Nonostante la sua piccola risoluzione io pensavo in grande: come si può esperire al massimo un’immagine composta solo da una manciata di pixel? Ho pensato a mosaici, improbabili stencil e altri metodi bizzarri destinati a fallire, finché ho trovato una tecnica per stampare grandi manifesti usando la stampante di casa.
Era fatta: avevo il mezzo, il soggetto e lo scopo. Un grande manifesto è perfetto per la bassa risoluzione, basta guardarlo da distanza sufficiente.
Ma è solo grazie al contributo del mio compagno di collettivo Stefano che il progetto ha preso una piega coerente: espandere la percezione visiva aggiungendo  quella acustica, con una registrazione riprodotta dallo stesso strumento usato per scattare le foto. 
Insieme abbiamo portato avanti questo progetto fino a realizzare una vera mostra in 0,014 megapixel.
(art_emisia666)

## La sfida ingegneristica

I problemi che io e Viola abbiamo affrontato sono due:
Estrarre il dato video per digitalizzare ed ingrandire le foto
Consentire di riprodurre il suono emulando l’esperienza di un supporto fisico per la riproduzione audio. 

## Immagine 2-bit

La GameBoy Camera non consente di salvare su file come una comune fotocamera, per cui Viola ha dovuto ricorrere al “circuit bending” attraverso un dispositivo che  capta il segnale video consentendole di digitalizzarlo più facilmente. 

## Suono 4-bit

In quanto alla componente audio il processo è stato  quello di emulare l’esperienza di ascolto musicale verosimilmente a quella di una musicassetta o un vinile.Questo è stato possibile troncando le registrazioni in tanti diversi campioni molto corti, automatizzando il processo con dei semplici algoritmi di siamo riusciti a dividere un file .mp3 in più parti per avere una struttura dati più piccola e gestibile.
Trattando i campioni come tasselli di un grande mosaico, li abbiamo concatenati e disposti in sequenza all’interno del software più diffuso in per comporre musica direttamente su Nintendo GameBoy: LSDj* (Little Sound DJ).
Una volta creato il progetto musicale si è potuto procedere con la codifica che ha convertito il salvataggio  (.sav) in istruzioni per il processore. 
Si riporta di seguito un piccolo estratto della conversione da suono a linguaggio assembly che in media arriva a sfiorare le 35.000 righe di codice:

Infine abbiamo compilato il tutto nella cosiddetta ROM, eseguendo il tutto dalla storica cartuccia!
(b00leant)

## Vedere

6 gigantografie in scala di grigi 2-bit (4 colori) di luoghi con iconico e riconoscibile rumore ambientale scattate con la GBCamera e realizzati incollando insieme fogli A4 (figg. 1-2-3)

![Gigantografia a pixel realizzata con fogli affiancati](/media/content/fields-sav-10.jpg)

## Ascoltare

Ogni gigantografia avrà accanto un vero GameBoy con delle cuffie. Verranno riprodotti le versioni in 8bit dei rumori ambientali del luogo fotografato, composte per l’occasione.

![Due Game Boy e cuffie esposti per l'ascolto](/media/content/fields-sav-03.jpg)

Proposte di luoghi: Tangenzale Est, Parco degli Acquedotti, stazione Tuscolana, Stazione Termini

{{< /lang >}}

