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

- Klonat VM för att kunna göra Server, Klient1 och Klient2 utifrån krav från uppgift. Kloningen utfördes med hjälp av VBoxManage med följande kommandon:
```bash
VBoxManage clonevm "Corp-IT" --name "nfs-klient1" --register
VBoxManage clonevm "Corp-IT" --name "nfs-klient2" --register
```
![Kloning1](Images/VBoxManage1.png)

![Kloning2](Images/VBoxManage3.png)

Därefter sänkt hårddisken på den första VM och döpt om den:

```bash
VBoxManage modifyvm "Corp-IT" --name "Corp-IT-nfs-server" --memory 1024
```

![Modifiering](Images/VBoxManage5.png)

Lista på VMs

![VM-List](Images/VBoxManage4.png)

## Konfigurering av klonade VM
- Startat varje VM en åt gången för att ändra dess hostnamn och IP-adresserna. 
- Här användes LLM för att se vilka kommandon som gällde för att rätt ändra hostnamn och IP-adresser för Host-Only
Kommando för att ändra hostnamn och sätta upp IP-adressen för hostonly som identifieras på enp0s8:
```bash
sudo hostnamectl set-hostname nfs-klient1
sudo nmcli con mod hostonly ipv4.addresses 192.168.56.11/24
sudo nmcli con up hostonly
```
- Därefter verifierar att machine-ID skiljer sig mellan server, klient1 och klient2
- Verification testades även med användning av ping från server till klienterna genom att ha alla 3 startade.
![Ping_verification](Images/nfsping.png)

## Konfiguration kommunikation mellan maskiner

- Inuti nfs-servern skapades en server share directory, med ändrade tillgänglighet (chmod)
```bash
sudo mkdir -p /srv/share #skapar directory
sudo chown $USER:$USER /srv/share #byter ägare på mappen till användaren
```
en sudo vim fil skrevs för /etc/exports med följande kommando:
```bash
/srv/nfs/share 192.168.56.0/24(rw,sync,no_subtree_check) #för att få in alla klienter och servrar direkt
```
```bash
sudo exportfs -rav #aktiverar filen
```
![Server-share-config](Images/server-side-share.png)

- därefter tilläts nfs server att vara aktivt för att därefter kunna exportera

```bash
sudo systemctl enable --now nfs-server
```

![Server-nfs-status](Images/nfs-server-status.png)

- brandväggen öppnades för nfs service

```bash
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload
```
- Därefter gjordes ungefär samma sak fast hos klienterna:

```bash
sudo mkdir -p /mnt/share
sudo mount -t nfs 192.168.56.10:/srv/share /mnt/share #här kopplas kommunikationen mellan serverns /srv/share till klienternas /mnt/share
df -h /mnt/share # visar vad som är monterat, i det här fallet filsystemet för server mountad till klientens share
```
![Klient-config](Images/klient-side-share.png)

-Slutligen efter att alla blev klara med sina nya hostnamn, och ip-adresser, var det dags att testa kommunikationen mellan de tre maskiner.
- Hos servern skapades en text fil med echo

```bash
echo "Hej från servern" > /srv/share/test1.txt
```

som lästes med använding av cat hos klienten

```bash
cat /mnt/share/test1.txt

# därefter skrevs en ny fil med svar

echo "Svar på meddelande från klient1" > /mnt/share/test2.txt
```

![Test_Shared_File1](Images/test_shared_file1.png)

![Test_Shared_File2](Images/test_shared_file2.png)

- Efter att kollat att det fungerat hos alla, med 3 test textfiler, skapades en sista som användes för att få fram svar från båda i en och samma.

![Shared_Message_File](Images/sharedfileMessage.png)





