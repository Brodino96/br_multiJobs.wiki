***

# Configurazione

Inserite all'interno del file `config.lua` la lista dei nomi che volete dare ai job, se il nome **NON** sarà presente in quel file allora sarà impossibile settarlo 

_(fatta eccezione la modifica manuale del database o tramite altro script)_

***

# Utilizzo

## Settare un job

Per settare un job ad un giocatore potete utilizzare `comandi`:
* `/setjob1`
* `/setjob2`
* `/setjob3`

o in alternativa un piccolo `menu` accessibile tramite comando:
* `/jobmanager`

## Estrapolare la lista di job

Per ottenere i job tramite codice potete usare dei semplici exports
* Client:
  * `exports["br_multiJobs"]:getJobs()`
* Server:
  * `exports["br_multiJobs"]:getJobs(target)`

Ovviamente target sta per il **server id** del giocatore di cui volete la lista di jobs

Questi exports ritorneranno un **array** composto in questo modo:
```lua
{ [1] = "job1", [2] = "job2", [3] = "job3" }
```

***