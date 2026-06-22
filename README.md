# P r o j e c t W o r k S F D I T A 0 2 1
Questa repository contiene i metadati del progetto Salesforce . Per
iniziare a lavorare sulla tua Scratch Org locale , segui questi
passaggi :
## 1. P re re qui si ti
- ** Visual Studio Code ** e ** Salesforce CLI ** installati .
- Una Org Salesforce Developer con il ** Dev Hub ** abilitato ( Setup
-> Dev Hub -> Enable ) .
## 2. Autorizza il tuo Dev Hub
Apri il terminale all ’ interno di questa cartella e collega la tua
Org personale eseguendo :
‘ sf org login web -d -a MioDevHub ‘
## 3. Lancia il setup automatico
Per creare la Scratch Org ( chiamata * ProjectWork *) , caricare i
metadati e assegnarti i permessi corretti , lancia lo script
preparato :
- ** Se usi Mac / Linux :** Esegui da terminale ‘./ s e t u p _ a m b i e n t e . sh ‘
- ** Se usi Windows :** Fai doppio clic sul file ‘ s e t u p _ a m b i e n t e . bat ‘
( oppure lancialo da terminale )
Al termine dello script , la Org si aprira ’ a u t o m a t i c a m e n t e nel tuo
browser , pronta per essere utilizzata !
7.3 Push su GitHub tramite VS Code
Ora utilizziamo l’interfaccia grafica standard (Source Control) per caricare il progetto
online:
1. Cliccasull’iconaSource Control (quellaconiramidiunalbero)nellabarralaterale
sinistra di VS Code (o premi Ctrl+Shift+G / Cmd+Shift+G).
2. Clicca sul pulsante Initialize Repository.
3. Nella casella di testo Message, digita un messaggio descrittivo (es. "Initial commit
con package ProjectWorkSFDITA021 e script di automazione").
4. Clicca sul pulsante blu Commit (oppure sull’icona della spunta a forma di "V").
Se VS Code ti chiede se vuoi includere (stage) tutti i file, clicca su Yes.
5. Clicca sul pulsante Publish Branch che comparirà dopo il commit.
6. Si aprirà un menu a tendina in alto: seleziona Publish to GitHub public repo-
sitory (oppure private, a tua scelta).
4
