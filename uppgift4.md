Samba to Windows
Använder hjälp med använding av LLM för denna uppgift.

- Börjar med att starta upp nfs-server maskin, här väljer jag att använda mina första skapta virtuella maskiner.
- SSH in till nfs-server
- Användning av kommando för att installera samba, som är Windows och Mac fildenings"språk" till skillnad från Linux som använder NFS.
Samba gör det möjligt att Windows och Mac kan nå samma mapp man delar i Linuxmaskinen. Man skapar alltså en koppling till 
server share mappen i servern.

```bash
sudo dnf install -y samba
```
- Sedan skapar man ett lösenord för samba och öppnar samba tjänsten i brandväggen samt gör den tillgänglig att delas.
- Efter att man skapat lösenordet behöver man  öppna brandväggen och sätta så att samba kan dela mappen vi har i ../share

Kommandon som LLM get och fungerat:
```bash
sudo smbpasswd -a user
sudo setsebool -P samba_export_all_rw on # Tillåter samba att dela mappen
sudo firewall-cmd --permanent --add-service=samba # lägger till samba tjänsten i brandväggen och låter det öppet för tjänst
sudo firewall-cmd --reload #startar om brandväggen
```

![Task-4-2](Images/task4-2.png)


Därefter behöver man lägga in ett block med namnet på vår fildelning och dess egenskaper
sudo vim /etc/samba/smb.conf
```bash
# Lägger rad längst ner
[Fildelare]
    path = /srv/share #vår path där fildelningen sker
    browseable = yes #tillåter att se
    read only = no # Så att man kan även skriva och skapa
    valid users = user # så att den känner igen användaren som ansluter
```
![Fileshare-Object](Images/task4-1.png)

Därefter ska man göra enable så att tjänsten blir igång

```bash
sudo systemctl enable --now smb
```

Därefter, i en powershell i Windows datorn gör man:

net use Z: \\192.168.56.10\fildelare /user:fran - där man säger anger ip-adressen man ansluter med, 
vilket block man ska kunna se, och vilken användare man är

![add-user-to-directory](Images/task4-5.png)

För att testa så kan man öppna utforskaren i Windwos datorn då kan man se att
man får fram vid "den här datorn" en ny enhet som är fildelaren som man kan öppna och där inne finns, i mitt fall, de test filer som skapades i Uppgift 1

Skapade en textfil och sedan testade jag att från både server och en av klienterna se om filen dök upp och om det gick att läsa genom användning av

![ViewFromWindows](Images/task4-viewFromwindows.png)

```bash

ls -l /srv/share  #server
ls -l /mnt/share # client

cat /mnt/share/TestFromWindows.txt #Client
cat /srv/share/TestFromWindows.txt #Server
```
![Fileview-from-nfs-server](Images/task4-fileview-server.png)

![Fileview-from-nfs-clinet](Images/task4-fileview-client.png)