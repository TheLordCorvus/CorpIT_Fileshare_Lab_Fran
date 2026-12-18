# Förberedelse

För uppgift 2 så valde jag att använda samma setup vagrantfil från lektion, men med ändring på ip-adresser och antal klienter som skapas

![Vagrantfil](Images/vagrantfile.png)

Till detta, då jag har vid förra uppgiften använd mig av IP-adresserna:
192.168.56.10-12

Så använder jag mig vid den här filen av IP-adresserna:
192.168.56.30-32
På så sätt kan jag undvika att de nya maskinerna krockar med de andra.

## Start-up

Efter att filen blev klar, så använder jag kommandot vagrant up
Viktigt: för att använda kommandot korrekt i VSCode så gjorde jag cd -> vagrant mappen

![vagrant-up](Images/vagrant-up-startup.png)

## Status

När setup blev klar så kollar jag av status på maskinerna:

![vagrant-status](Images/vagrant-status.png)

## Vagrant

Vagrant är ett verktyg som gör att man kan skapa och styra virtuella maskiner utifrån textil, det är alltså en
IaC (Infastructure as Code) som underlättar i sig skapelsen av VM.
Genom att använda en Box som är en Image av en färdig VM som blir en slags mall då maskinen är färdigbyggd.
Vagrant tar då och och laddar ner boxen från URL:en man anger i filen, och den skapar kopior med de konfigurations definitioner man anger i filen.

