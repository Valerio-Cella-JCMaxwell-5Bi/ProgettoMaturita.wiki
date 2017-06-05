# Analisi dei requisiti interni

<ul>
  <li>Piskel</li>
  <li>Unity 2D</li>
  <li>Uso di Youtube per l'apprendimento di vari passaggi in Unity 2D</li>
  <li>Uso del linguaggio C# e Unityscript</li>
</ul>

## Architettura di alto livello

Il gioco in questione, "Stranger Things", è suddiviso in quattro scene(chiamate così in Unity), ciascuna delle quali ha una propria funzione. In allegato gli screen con le loro funzioni.

## Menu

In questa prima scena, sarà possibile decidere cosa fare, come iniziare il gioco oppure uscire. <img src="https://github.com/Valerio-Cella-JCMaxwell-5Bi/ProgettoMaturita/blob/master/Immagini/menu.png"

## Scelta dei personaggi

In questa seconda scena, sarà possibile scegliere il personaggio con cui giocare, cliccandoci sopra ( per il momento è possibile utilizzarne soltanto uno).

<img src="https://github.com/Valerio-Cella-JCMaxwell-5Bi/ProgettoMaturita/blob/master/Immagini/chooseyourhero.png?raw=true"

EDIT: Questa scena è stata inglobata all'interno della scena Menu, con l'aggiunta della descrizione dei personaggi

## Game

In questa terza scena, invece, si potrà controllare il personaggio scelto, giocando.

<img src="https://github.com/Valerio-Cella-JCMaxwell-5Bi/ProgettoMaturita/blob/master/Immagini/game.PNG"
.
EDIT: Aggiunta la vita del personaggio con tutorial comandi ad avvio partita.

## Game Over

In questa scena, quando la vita del personaggio arriverà a 0, il gioco andrà appunto in game over, e quindi, il giocatore potrà scegliere se riprovare o uscire dal gioco, appunto rispondendo al classico " Try again ?" se il giocatore risponderà sì, verrà ricaricata la scena game, se invece verrà premuto il tasto no, si uscirà dal gioco.