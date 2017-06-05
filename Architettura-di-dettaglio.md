# Architettura di dettaglio
## Trama
A Hawkins, nell'Indiana, vivevano un gruppo composto da quattro amici (Mike, Dustin, Will e Lucas), un giorno Will sparisce a causa di circostanze paranormali e il gruppo inizia a cercarlo. 
Durante le ricerche, i tre finiscono in un bosco, all'interno del quale incontrano Eleven, una ragazza della loro età che è stata sottoposta a vari esperimenti governativi, che le hanno fatto sviluppare poteri psichici. Da quel momento la ragazza si unirà alle ricerche con il resto del gruppo.
Una notte vanno a cercare Will in un bosco, e vengono attaccati da una strana creatura, e da quel momento si separano e inziano a vagare da soli nel bosco.

## Struttura

Abbiamo realizzato il videogioco Stranger Things, utilizzando il motore grafico Unity 2D, perché ci sembrava il più comodo da usare.
Prima di tutto, abbiamo cominciato con la creazione dei personaggi. Utilizzando Piskel, sono stati creati quattro personaggi con annesse animazioni, impiegando sulle 5 ore ciascuno, per un totale di circa 30. 
Una volta creati i personaggi, siamo passati alla creazione vera e propria del videgioco  su Unity. 
Abbiamo suddiviso il lavoro in Unity in tre scene con annessi script:
## Scene

<b>Menu principale</b> : In questa prima scena, abbiamo inserito una sorta di sfondo, con il titolo del gioco "Stranger Things", con in basso i personaggi principali, ed a sinitra i bottoni, ossia : Play, Load, Option ed Exit.
In questa scena, abbiamo anche aggiunto la scelta personaggi con relativa descrizione.

<b>Gioco :</b> In questa scena, si verrà portati all'interno del gioco vero e proprio, in cui si potrà controllare il personaggio e interagire con l'ambiente circostante(terreno). Il giocatore si muoverà su un terreno creato nello stesso Canvas del personaggio.

<b>Game Over :</b> In questa scena, una volta che il personaggio sarà morto, si verrà portati in una schermata in cui potrai premre sul bottone "Try again?" e si potrà rispondere premendo "yes" o "no". Premendo yes, si ricomincerà da capo, premendo no, si invece si uscirà.

## Script

Ognuna delle già citate scene ha degli script, che sono i seguenti:

Camera: Questo script consentirà di avere appunto una telecamera, che seguirà i movimenti del giocatore

<b>Menu</b>: Questo script, situato anch'esso all'interno della scena " menu principale" permetterà ai bottoni Play, options, load e quit di funzionare, e quindi cliccando su uno di questi pulsanti, succederà qualcosa di diverso, per esempio, cliccando su play, il gioco si avvierà.

<b>Pause:</b> Questo script è situato all'interno della scena Game. Premendo ESC, apparirà un menù temporaneo che consentirà all'utente di decidere cosa fare, ci saranno quattro bottoni : Resume, Restart, MainMenu E Quit. Se si clicca su Resume, il menù scomparirà e si tornerà al gioco, premendo invece Restart il gioco ricomincierà ecc..

<b>PlayerMovement:</b> Questo script, situato all'interno di gioco, consente al giocatore di muoversi con un preciso set di tasti disponibili. Infatti, con l'ausilio delle freccie direzionali, si potrà andare avanti, indetro e premendo spazio, anche saltare.

<b>PlayerAttack:</b> Questo script, anch'esso situato all'interno della scena Gioco, consentirà al giocatore di attaccare un bersaglio. Premendo F, infatti si potrà utilizzare una spada.

<b>GameOver:</b> Questo script, situato nella scena GameOver, consentirà come detto nella descrizione dell'omonima scena, di scegliere se ricominciare o meno il gioco cliccando su yes/no alla domanda "Try Again?"

Dopo la creazione delle attuali scene e Scripts, abbiamo aggiunto la colonna sonora in 8 bit della serie TV a cui il gioco è ispirato.



