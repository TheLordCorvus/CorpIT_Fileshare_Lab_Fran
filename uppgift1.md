# Uppsättning av VM

- Laddat ner Oracle Virtual Box, med Linux Operativsystem version 10.3
- Satt upp VM - med dess namn (Corp-IT), operativsystem, Minne 2048 MB RAM, hårddisk 20 GB, CPU 1
![VM-Setup](Images/VMCreation.png)
![VM-Setup2](Images/VMCreation2.png)
- VM-ets nätverk konfigurerat som bryggat
- Startat upp VM och skapat användare med sudo behörigheter
![User_Creation](Images/UserCreation.png)
- Vid uppstart av VM, öppnat terminal och kontrollerat IP-addressen som tilldelats genom kommandot: 'ip a'.
- Testa att göra ssh VM-username@VM-IP via gitbash
- Via gitbash utföra följande kommandon:
```bash
sudo dnf update
sudo dnf install nfs-utils
```
## Konfiguration av VM

- Nerstängning av VM för att konfiguerera en Adapter 2 för att göra den Host-Only, planerat för att undvika
möjliga problem med DHCP som ger ut nya IP-addresser, alltså valde jag att sätta upp fasta IP-adresser för VM

![Host-Only_Adapter](Images/HostOnly.png)
![Host-Only-Network](Images/HostOnly2.png)

- Startat VM och SSH:a in
- Användning av LLM för att sätta upp fast IP och felsökning

## Kloning av VM

- Klonat VM för att kunna göra Server, Klient1 och Klient2 utifrån krav från uppgift.
- Startat varje VM en åt gången för att ändra dess hostnamn och IP-adresserna





