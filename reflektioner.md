## reflektioner över uppsättning,  uppgift 1:

Har valt att utföra labben hos stationära dator. 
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



