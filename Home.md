### Documentazione in riferimento al BATCH


####<i class="icon-file"></i>[Tabelle del database](#tabelle-del-database):
 * **core_batch**
 * **core_config**
 * **batch_day**
 * **core_banck_file**
 * **ref_batch_status**
 * **batch_incoming**
 * **core_batch_detail**
 * **batch_daily**
 * **core_acc_balance**


####<i class="icon-file"></i>[File java](#java-file):
* **BatchGetFile.java**
* **BatchRendicontazioni.java**
* **RendicontazioniFileManager.java**

Tabelle del database
-----------------------

<a name="core_batch"></a>core_batch:

|id |abilitato|batchname|descrizione|isrunning|schedulazione|
|---|--------:|--------:|----------:|--------:|------------:|
| 1 | TRUE| B1| Get File   	| FALSE    |0/30 |
| 2 | TRUE| B2| Bonifici Input  | FALSE    |0/30 |
| 3 | TRUE| B3| Bonifici Output | FALSE    |0/30 |
| 4 | TRUE| B4| SDD File   	| FALSE    |0/30 |
| 5 | TRUE| B5| Daily File   	| FALSE    |0/30 |
| 6 | TRUE| B6| Post Rendicont. | FALSE    |0/30 |
| 7 | TRUE| B7| Manage Ticket   | FALSE    |0/30 |

contiene i tempi di schedulazione per i chron del sistema: attualmente impostati in 30 secondi. 

----------

<a name="core_config">core_config:

|chiave |descrizione |value |
|:------|:---------- |:---- |
|2PAY_PARAM| parametri2pay| value ([json value](#jsonvalue))| 


#### <i class="icon-refresh"></i> jsonvalue

{
...

	"pay": {
		"pathParam": {
			"path_banca_sdd": "/data/archive/dev/extract/",
		    "path_banca_bonifici_output": "/data/archive/dev/extract/",
	        "path_banca_bonifici_input": "/data/archive/dev/extract/",
		    "path_banca_daily_input": "/data/archive/dev/extract/",
		    "path_banca_input": "/data/archive/dev/banca/input/"
		}
	}
...
}

nella chiava 2PAY_PARAM è presente un json con i parametri di configurazione tra cui i percorsi in cui il chron controlla la presenza dei file per effettuare il batch (sopra è riportata la parte di nostro interesse). 

----------


<a name="batch_day">batch_day:

|id |day |
|:--|:-- |
| 1 | yyyyMMdd| 


L'ID della tabella deve sempre essere settato ad uno. La colonna **day** deve contenere la data corrente nel formato indicato. Questa tabella viene utilizzata quando il chron trova i file presenti nel percorso specificato. Viene effettuato un controllo con la data corrente e la data presente nella colonna **day** che deve coincidere.
Nel caso in questione quando nel percorso indicato da **path_banca_input** sono presenti i due file con estensione .xml e .txt viene effettuato un controllo della data corrente e la data presente nella tabella batch_day. I file dovrebbero essere nominati come:
    
    current_date + name.txt
    current_date + name.xml

----------

core_bank_file:

|id |userinsert |namefile |tipo_flusso |status |
|:--|:--------- |:------- |:---------- |:----- |

vengono riportate solo le colonne di interesse.

Contiene le informazioni sul tipo, nome del file e lo status corrente del batch.

----------

ref_batch_status:

|id |status|description|is_error|sequence|created_on|
|:--|:---- |:--------- |:------ |:------ |:-------- |
|1  |LOADED	   |Batch files loaded|FALSE|1|2015-07-27 14:04:28.469356|
|2  |PARSING   |Parsing and processing batch files|FALSE|1|2015-07-27 14:04:28.469356|
|3  |DONE      |Final Processing|FALSE|1|2015-07-27 14:04:28.469356|
|5  |VERIFY    |Pending Verification|FALSE|1|2015-07-27 14:04:28.469356|
|7  |TRANSFER  |Transfer from batch table to core tables|FALSE|1|2015-07-27 14:04:28.469356|
|100|ERRPREBAL|Failed pre-batch balance check|FALSE|1|2015-07-27 14:04:28.469356|
|101|ERRPOSBAL |Failed post-batch balance check|FALSE|1|2015-07-27 14:04:28.469356|


Contiene le informazioni sul tipo di status che il batch può assumere.

----------

batch_incoming:

|id |iban|importomovimento|json|
|:--|:---|:-------------- |:-- |

vengono riportate solo le colonne di interesse.

Contiene le informazioni del withdraw (bonifico) come l'importo, l'iban e un json contenente informazioni generali riferite al bonifico.

----------

core_batchdetail:

|id|currentdescription|datafine|datainizio|dataultimoaggiornamento|idbatch|
|:--|:--|:--|:--|:--|:--|


Contiene dettagli riferiti al batch (da approfondire meglio).

----------

core_acc_balance


> **Note:** L'account con idaccount=7 deve avere lo stesso saldo riportato nel file batch txt nella riga 2 colonna 92 alla 99.

----------

Java File
-----------------------

* ###Startup
 * [PayStartUp.java](#paystartup)
   * loadScheduler
 * [TimerService2Pay.java](#timerservice2pay)
   * timeout

* ###Batch
 * [BatchGetFile.java](#batchgetfile)
 * [BatchBonificiInput.java](#batchbonificiinput)
 * [BatchBonificoOutput.java](#batchbonificooutput)
 * [BatchManageTicket.java](#batchmanageticket)
 * [BatchPostRendicontazioni.java](#batchpostrendicontazioni)
 * [BatchRendicontazioni.java](#batchrendicontazioni)
 * [BatchSDDFile.java](#batchsddfile)

-------------

<a name="paystartup">**PayStartUp**

La classe PayStartUp lancia all'avvio del server il metodo **loadScheduler** che crea un oggetto _TimerService2Pay_ per ogni tipo di batch presente nella tabella [core_batch](#core_batch) il quale verrà eseguito ogni 30 secondi tramite il metodo _timeout_.

<a name="timerservice2pay">**TimerService2Pay**

La classe TimerService2Pay nel metodo _timeout_ eseguito ogni 30 secondi, tramite _timer.getInfo()_ ottiene le informazioni del batch da eseguire. Se le condizioni consentono l'esecuzioni del batch viene chiamato il metodo _batch.isSomethingToDo()_.

--------

**Batch**
Attualmente i tipi di batch sono 7, tutti implementano l'interfaccia _IGestoreBatch_ con le seguenti procedure:
 * isSomethingToDo
 * eseguiBatch
 * endBatch
 * getBatch
 * startBatch

la funzione **isSomethingToDo** del corrispondente batch viene eseguita ogni 30 secondi.

------------

####<a name="batchgetfile">BatchGetFile


Nella tabella [core_batch](#core_batch) il batch è segnato come B1.
La procedura esecuzione del batch prevede:

1. Il percorso di riferimento è memorizzato nella tabella [core_config](#core_config) nel campo "_pay: pathParam: path_banca_input_": "/data/archive/dev/banca/input/".
2. Se vengono trovati dei file all'interno del percorso di riferimento viene eseguita la funzione **eseguiBatch** ciclando per ogni file trovato.
3. Ricavare la data corrente e confrontarla con quella presente nella tabella [batch_day](#batch_day).
4. Controllare il tipo di flusso.
5. Alla fine del processo viene eseguita la procedura _endBatch_ che aggiorna le tabelle coinvolte.

------------

<a name="batchbonificiinput">**BatchBonificiInput**
Nella tabella [core_batch](#core_batch) segnato come B2

------------

<a name="batchbonificooutput">**BatchBonificoOutput**
Nella tabella [core_batch](#core_batch) segnato come B3

------------

<a name="batchmanageticket">**BatchManageTicket**
Nella tabella [core_batch](#core_batch) segnato come B7

------------

<a name="batchpostrendicontazioni">**BatchPostRendicontazioni**
Nella tabella [core_batch](#core_batch) segnato come B6

------------

<a name="batchrendicontazioni">**BatchRendicontazioni**
Nella tabella [core_batch](#core_batch) segnato come B5

------------

<a name="batchsddfile">**BatchSDDFile**
Nella tabella [core_batch](#core_batch) segnato come B4

------------




####BatchRendicontazioni.java
####RendicontazioniFileManager.java