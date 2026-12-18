# Ansible

Ansible är ett verktyg för att konfigurera maskinerna genom ini och yml filer, man skapar då en playbook utifrån de filer.
Till skillnad från vagrant och arbeta med git bash så har jag behövt för Ansible att arbeta med Ubuntu genom WSL (Windows Subsystem for Linux)
då jag använder Windows dator. 

Ansible är idempotent, alltså ger den samma resultat även om man kör det två gånger, och bara visar ändringar den andra gången.

En nfs.yml skapades, och en inventory.ini fil.

I inventory filen skrevs nycklarna, värdarna (maskinerna) och variabler, så som vilka ip-adresser, dess ssh nycklar, 
och vilka inställningar som är gemensamma för alla maskiner samt nfs-inställningar.

![Inventory-file](Images/ansible-inventory.png)

I nfs.yml filen skrevs playbooken

![Yaml-file-p1](Images/ansible-yaml1.png)

![Yaml-file-p2](Images/ansible-yaml2.png)

![Yaml-file-p3](Images/ansible-yaml3.png)

Filerna är till delvis kopierate från dem yaml och inventory filer som tillgavs under lektion. Med ändringar på några rader i yaml fil, 

![Edited-part-in-nfs.yml](Images/ansible-yaml-edited.png)

(Ändringen i filen är att jag lade till raden för loop nfs_client så att den går igenom alla hoster som finns i client_group då jag har mer än 1 klient,
och att jag lagt in hostvars[item] som säkerställer att för varje klient finns en uppdaterad exportrad i /etc/exports så att inga kopior eller repetitioner av samma
dyker upp när man kör playbook igen.)

och ändring på namn för maskinerna, IP-adresserna, och nycklarna, här användes hjälp från LLM för felsökning då det gav i början några problem att kunna köra

```bash
ansible-playbook -i inventory.ini nfs.yml
```

Slutligen gick det att köra ansible-playbook och uppgiften blev lyckad, med felsökning i form av test att skapa fil som man kan se att det dyker upp i klienterna

![Ansible-playbook-success](Images/ansible-succes.png)

![File-Test](Images/Ansible-FileTest.png)

Bilden ovan visar att man skapat en fil mot båda klienterna identifierade med inventory.ini
det skapades en fil med touch inuti mappen /mnt/nfs_shared/ med namn då från host som den tar från terminalen med ubuntu.
Därefter med ls -la visar den då de filer som ligger inuti klienternas respektive mappar och vilka behörigheter de har för att se filen
rw-rw, alltså read och write behörigheter.

OBS: Har valt att ignorera Python varningarna då det inte direkt är relativt till arbetet, men kommer att undersöka felet.

