# Reflektioner över uppgifterna

## reflektioner över uppsättning,  uppgift 1:

Har valt att utföra labben hos stationära dator. 
Av säkerhetsskäl så har jag valt att täcka över visa delar på de bilder jag kommer att använda för dokumentation

Har hittills arbetat med laptop för alla virtuella arbeten men eftersom den är långsammare för att ladda ner viktiga
funktioner och verktyg så börjar jag från 0 med denna labb.

Började med att ladda ner Oracle och linux, har lyckats sätta upp men funderar över hur jag kan sätta upp alla VM,
utan problem med DHCP att man får nytt IP och undvika att behöva ändra det varje gång det ger problem att SSH:a

Väljer att använda Host-Only nätverk som blir ett privat nätverk mellan datorn och mina VM:ar och då kan jag sätta upp
fasta IP-addresser och därmed undvika problemet ovan.

Använder mig av LLM för att säkra och felsöka hur det går till med att använda Host-only,
har lyckats använda en grupp IP-adresser så jag har 3 VM uppsatta; en NFS-server, och två nfs-klienter.

Genom LLMs förslag satte jag upp de olika IP-adresser och bytte hostnamn på maskinerna så att det står
Nfs-server och respektive nfs-klient (1 och 2).

Jag går även igeonm anteckningar från lektionerna över vad som fortsätter, så som firewall öppning och montering.

Anteckningarna och minne på lektionerna hjälpte att hitta rätt till de rader som gällde för mitt arbete.

Har lyckats öppna upp brandväggen och dela /srv/share samt montera /mnt/share hos server respektive klienter.
Var tvungen att göra chmod på /srv/share och någon mer för att kunna läsa mellan maskinerna.

Då jag har lite tendens att skriva snabbt så har jag fått några felmeddelanden som, som tur var, bara gällde att jag missat någon bokstav eller skrivit någon bokstav extra,
coolt att det är så spellsensitive.

Kanske inte bästa idén, men har valt att inte göra VM-erna ssh inloggning utan lösenord, har alltid säkerhet i första tanken och vill undvika att senare glömma bort det lösenord jag satt upp.

Testat mig fram med att göra echo "meddelande" > /srv/share / /mnt/share med tre olika text filer som jag lyckades göra cat på mellan varandra.
Att använda VSCode gör hela arbetet mycket bekvämligare och roligare att arbeta med, att kunna ha flera terminaler som fönster och att jag kan bekvämt skriva in text i filerna och sedan spara får mig även att bli lugnare med dokumentation och funderingar.

Ligger dock dåligt med tid så jag hoppas att jag hinner bli klar med allt plus bonus frågan, funderar under tiden över hur jag kommer få in 10 minuter max av video.

Medans jag satte upp allt installerade jag även Vagrant och har ansible kvar att fixa. Jag passar även på att gå igenom lektions repositoryn.

## Reflektioner över uppgift 2:

Att arbeta med Vagrant blir roligt, det är nog det enda jag kan tänka. 
Jag använder den Vagrant innehåll som gick igenom under lektion, tar bort de rader som inte tillhör windows och byter ut IP-adresserna till de jag väljer.
Jag har satt upp tre maskiner på filen, en för nfs och två klienter.

## Reflektioner över uppgift 3:

Det som verkade enklare blev mer komplicerat. Att jag använt mig av lite annat konfiguration med detta fasta IP, och felsökning med LLM då jag inte kunde få in rätt
kopiering av nycklar har gjort att jag behövt luta mig mer på LLM.

Har behövt göra ändringar i inventory.ini och nfs.yml filerna för att det ska kunna köra ansible och identifiera rätt.

Tydligen var det lite mer komplicerat att fixa, fick även fel med att skriva en dublett i yml filen vilket orsakade även fel.
Notering: Om en kodbit upprepas så kommer det att orsaka fel.

Lyckades göra klart uppgiften och med felsökningen även verifiera att filer som skapades dök upp i klienterna, dock är den kommandot skrivet från LLM
för att jag blev stressad, kommer nog testa egna filer senare efter att uppgiften blir klar.

## Reflektioner över uppgift 4:

Tror att denna uppgift har varit ungefär lättare än andra men eftersom man kunde stödja sig mer med LLM, den var ändå rolig att arbeta med
Dock började jag med vagrant nfs server och fick lite strul där, så valde att gå tillbaka till första nfs servern och där gick det smidigt.