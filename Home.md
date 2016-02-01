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


####<i class="icon-file"></i>[File java](#file-java):
* **BatchGetFile.java**
* **BatchRendicontazioni.java**
* **RendicontazioniFileManager.java**



Tabelle del database
-----------------------

core_batch:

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

core_config:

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
