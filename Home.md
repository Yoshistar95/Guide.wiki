##[AGE (a9lh guide enhancement)](http://bob.me.tz/age/)

[For the original English Guide click here (done by Plailect).]
(https://github.com/Plailect/Guide/wiki/Home)  
[Pour visiter ce tutoriel en français, cliquez ici (traduit par Ginkyway).](https://github.com/Ginkyway/Guide/wiki/Accueil)    
[Para visitar este tutorial en Español, pulsa aquí (traducido por egarrote).](http://www.elotrolado.net/hilo_mega-tuto-instalar-arm9loaderhax-y-AuReiNand_2162112)    
[Para visitar este tutorial em português, clique aqui (traduzido por HenryLeon e asaver).](https://github.com/HenryLeonheart/Guide_Portuguese/wiki)    
[~~Para visitar este tutorial em Português Brasileiro, clique aqui (traduzido por Haagenti).~~](https://github.com/Haagenti/Guide-pt_BR/wiki)    
[Für den Deutschen Guide klickt hier (Übersetzt von Konsolenumbau.Expert).](https://github.com/KonsoleHL/Guide/wiki)    
[如需查看本教程的中文版，请点击这里（由majia67翻译）](
https://github.com/majia67/3DS-ARM9LoaderHax-Guide/wiki/)

**De doorgestreepte vertalingen zijn verouderd en bevat instructies, als het wordt gelezen, die jouw systeem in een BRICK kan laten eindigen!**

#### Lees eerst alle introductie pagina's voordat je verder gaat.

**Voordat je begint met deze guide, moet je op de hoogte zijn van de risico's van het hacken van je 3DS: ELKE keer dat je je systeem modificeert, is er altijd kans op een PERMANENTE brick. Ze zijn zeldzaam, maar nog steeds mogelijk, dus zorg ervoor dat je ALLE intructies PRECIES goed volgt.**

Deze guide is gemaakt om een gebruiker te helpen om van zijn/haar 3DS systeem van volledig legitieme firmware naar een arm9loaderhax werkende custom firmware te brengen (die een bijna volledige toegang tot het apparaat mogelijk maakt voor dingen zoals het installeren van software naar het home menu).

**Er was wat verwarring over wat voor soort systeem sommige gebruikers bezitten en wat voor naam het gebruikte. Zie [deze](https://github.com/Plailect/Guide/wiki/Device-Info) pagina voor een plaatje voor elk soort 3DS apart.**

Deze guide werkt voor de New 3DS, Old 3DS en 2DS voor de regio's EUR, JPN en USA op firmwares 11.0.0 of lager.

Deze guide gebruikt arm9loaderhax, het nieuwste en beste methode voor Custom Firmware die ons bijna het volledige controle geeft over het systeem alleen maar milliseconden verwijdert van de boot, die erg veel lijkt op Bootmii voor de Wii. De voordelen van dit is ontelbaar en dus aangeraden om deze guide te gebruiken boven alle anderen die afhankelijk zijn van oudere softwares (zoals menuhax of rxTools). (we gebruiken rxTools in de 9.2.0 update guide, omdat geen enkel andere zulke oude software ondersteunt.)

Deze guide zal je in stappen doornemen om een entrypoint te krijgen om Homebrew Launcher te booten, downgraden naar 9.2.0 om ARM9-kernel opnieuw toegankelijk te maken, downgraden naar 2.1.0 om de console-unieke OTP te krijgen en daarna arm9loaderhax + Luma3DS te installeren voor permanent Homebrew op SysNAND en échte custom firmware.

**Als alles gaat volgens plan, dan zul je niks verliezen qua data en saves van spellen en softwares waarmee je was begonnen (spellen, NNID, saves, etc. wordt bewaard)**

De Chinese, Koreaanse en Taiwanese regio's met 4.x die na het blokkeren van de OTP kwam, kunnen *niet* ver genoeg downgraden om de unieke OTP te krijgen om voor arm9loaderhax te kunnen gebruiken.

Een groot deel van deze guide zijn langdurige NAND dumps en downgrades, waardoor het *meerdere* uren kan duren om alles voor elkaar te krijgen dankzij de trage 3DS processor.

C, K, and T regio's kunnen misschien tijdelijk switchen naar U, E of J, maar dat valt buiten deze guide.

Deze guide was geschreven door mij met de process verfijned en softwares gemaakt door het volk over [#Cakey op Freenode](http://webchat.freenode.net/?channels=%23Cakey). Zie de credits pagina voor een volledig lijst, deze guide zou er niet zijn zonder hem.

Sha256Sum | Zip File
:---: | :---:
<sub>5736ec8d40303b549f11c06b3811817531e17646a91ee2bb0d94afff69cf3a4e</sub> | <sub>2.1.0E(Full).zip</sub>
<sub>95520c64f3b42a13b8bf266b86edbef9e3ec5e32643ebb6c97f846c2a2647980</sub> | <sub>2.1.0J(Full).zip</sub>
<sub>919e4423a45e019b1984ca7da341ac39282e7992fae62ea37d385b37a8ac621f</sub> | <sub>2.1.0U(Full).zip</sub>
<sub>e7fbaf4ee01b81a3c2297028ef3fddc002f6933bfd20c2453bc6137bda89e5fd</sub> | <sub>9.2.0-20E(Full)_n3DS.zip</sub>
<sub>79407686741732f90db30cd591254f1c591df2dbd9787be78a03b1aceef9f2fe</sub> | <sub>9.2.0-20E(Full).zip</sub>
<sub>9ba7bc4eeab39b484e710d7ad05bfeae3b143812d85bbe128f283a79aa1ba80b</sub> | <sub>9.2.0-20J(Full)_n3DS.zip</sub>
<sub>14c74b462f2db9ba0bdcf1060bfd89345ac9cf863a35092baadd503d6040b837</sub> | <sub>9.2.0-20J(Full).zip</sub>
<sub>38ea53d81763408178d796492d6397cfc1eae422a8a2a4b1270678e1ab30043c</sub> | <sub>9.2.0-20U(Full)_n3DS.zip</sub>
<sub>ff6e7ced330120cdc34cba4536e4ec6609653234d5414f2a727263dfabfe46a3</sub> | <sub>9.2.0-20U(Full).zip</sub>
