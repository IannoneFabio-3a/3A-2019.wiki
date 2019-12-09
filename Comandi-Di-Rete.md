

IP = Internet Protocol (indirizzo del proprio computer)

Ping = è il segnale che manda la macchina {"ping"+"indirizzoIP"=fa vedere in quanti millesimi di secondo(ms) manda il segnale} Comandi:

    ifconfig: permette di vedere l'indirizzo IP della propria
    nc = netcat
    nc -l -p+ "password" comando che crea un server dove si può accedere ad esso da un altro computer facendo il comando nc+"indirizzo IP"+"password"(il server in questione è una semplice chat)
    figlet: è un comando che permette di mandare un messaggio con dei caratteri più "belli" da vedere, prima di poterlo utilizzare bisogna prima installarlo utilizzando il comando ["sudo" + "apt" + "install" + "figlet"] dopo averlo installato per poterlo utilizzare bisogna digitare questo comando ["figlet" + "la parola/frase" + "|"+ "nc" + "indirizzo IP" + "password"].

