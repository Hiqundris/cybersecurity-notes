# Setuid

## Cosa fa
Il bit setuid permette il lancio o l'esecuzione di un file da
parte di un user attraverso i permessi del proprietario del file.

## Perché funziona e quali sono i rischi
Ogni processo ha un UID reale (RUID), ovvero quello dell'user 
che lo ha lanciato e l'UID effettivo (EUID),
l'identità con cui il processo agisce (normalmente questi due
coincidono), che viene usato per decidere cosa
permettere di fare al processo (rwx).
Solo quando c'è il setuid l'UID effettivo diventa quello
del proprietario del file. Quando il kernel esegue
un file con il bit setuid controlla se è attivo e gli da
come valore l'UID del proprietario del file,
mentre l'UID reale rimane quello dell'user che lo ha lanciato
(questi due possono coincidere se, di nuovo, il proprietario
del file e l'utente che lo lancia è lo stesso). Un errore nel
codice di un setuid può portare a bug ed exploit, che
potrebbero permettere ad un user di compiere azioni che
generalmente non gli sarebbero concesse, e portare ad una
privilege escalation verticale che gli darebbe accesso al
root.

## Difesa
Le idee generali per evitare privilege escalation tramite
setuid sono relativamente poche:
Una è quella di tenere attivi pochi setuid, in modo tale da
semplificare il loro monitoraggio attraverso

`find / -perm -4000 2>/dev/null`

e confrontando il risultato nel tempo.

Un altro metodo è quello di impostare il nosuid, ovvero
un'opzione di mount sul filesystem che permette al kernel di
ignorare il bit setuid, in questo modo il file verrà 
eseguito attraverso i privilegi dell'user che lo lancia.

L'altro è non impostare il bit setuid a shell e text editor,
in quanto sarebbe possibile lanciare comandi con i privilegi
da root sulla shell. Molti text editor permettono di lanciare
comandi al loro interno, ad esempio `vi` `vim` e `nano`. Da tenere in
considerazione sono anche altri comandi, ad esempio `less` o
`more` e `find`, che permettono anch'essi di lanciare comandi
dalla loro interfaccia.

## Rilevazione
I setuid possono essere un rischio per la sicurezza del
sistema, di conseguenza, è opportuno controllarli ogni
tanto, attraverso il comando riportato nella sezione scorsa e
scrivere il suo output in un file separato e riconoscibile: 

`find / -perm -4000 2>/dev/null | sort > setuid_base.txt`

questo comando elenca i setuid attualmente attivi sulla
macchina e salva il suo risultato all'interno di
setuid_base.txt. Ciò renderà possibile in futuro confrontare
il risultato dei prossimi check, una volta salvati anche loro
in file appositi e separati, con il comando diff:

`diff setuid_base.txt setuid_check.txt > setuid_diff.txt`

Trovare un setuid nuovo ed inaspettato nel file di confronto
è già di per sè un allarme e va indagato documentando le informazioni
del file all'interno di un file apposito.
Le informazioni da salvare possono essere:
Lo stato del file prima di toccarlo attraverso il comando date:

`date -u > /percorso/indagine.txt`

Salva la data in cui il file è stato trovato, poi mostrando
permessi, proprietario, gruppo, dimensione e data di
modifica attraverso:

`ls -l /tmp/setuid >> /percorso/indagine.txt`

I metadati del file con:

`stat /tmp/setuid > /percorso/indagine_stat.txt`

L'hash  del setuid, in modo tale da mantenere
l'integrità della prova e confrontarla con l'hash del setuid
in futuro:

`sha256sum /tmp/setuid > /percorso/indagine_hash.txt`

È estremamente necessario salvare i metadati del file prima
ancora di controllarne l'hash, in quanto questo aprirebbe il
file e modificherebbe l'ultima data di accesso, macchiandone
le prove.
Una volta completati questi step è possibile indagare più a
fondo, sulla provenienza del setuid:

`dpkg -S /percorso/setuid`

Cerca il setuid nell'elenco dei pacchetti installati nel
sistema, restituendo il nome del pacchetto che ha installato
quel file. Se torna un risultato negativo, ovvero che il
file non è stato trovato, significa che nessun pacchetto
ufficiale ha installato quel setuid e che è stato creato a
mano o copiato lì da qualcuno.
In ogni caso, se il setuid appartiene ad un pacchetto
potrebbe essere comunque stato modificato, è perciò
necessario confrontarne la versione attuale con quella
registrata dal pacchetto stesso attraverso:

`dpkg -V nomepacchetto`

Questo confronta il checksum originale del pacchetto con
quello attuale, se non stampa nulla, vuol dire che non è
stato modificato, mentre stampa una riga con il suo percorso
e un `5` se il contenuto ha subito cambiamenti




