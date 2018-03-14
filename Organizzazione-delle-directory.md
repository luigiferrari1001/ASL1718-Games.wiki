### Struttura delle directory
* **Giochi**
* +-- **img** immagini generali, comuni a tutti i giochi. Comprendono le vignette epr i pop-up di risposta al completamento, 
le frecce, i bottoni indice, aiuto, ricomincia, etc. Nomi camel-case; formato ed estensione .png
*   +-- **font** fonts utilizzate nei diversi giochi per i titoli, spiegazione etc.
*   +-- **css** css utilizzati in tutti i giochi
*   +-- **lib** librerie javascript utilizzati in tutti i giochi (i.e. query.js)
*   +-- **TipoGioco** ad esempio Rebus, o Labirinto. Formato nomi camel case.
*   +----- **img** immmagini particolari del gioco (ad esempio vignette). Numerate con il numero del gioco se diverse per ogni particolare gioco di quel tipo. Ad esempio: Labirinto27-Inizio.png, Labirinto27-fine.png
*   +----- **css** fogli di stile particolari del gioco