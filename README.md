# FBI-MOD

**Versiune: 1.8.6 | SA:MP | B-Zone RPG | MoonLoader**

FBI-MOD este un mod dezvoltat in Lua pentru membrii factiunii FBI de pe serverul B-Zone RPG. A fost creat pentru a simplifica actiunile uzuale din cadrul factiunii, prin comenzi rapide, taste configurabile, detectarea mesajelor serverului si automatizarea unor operatiuni repetitive.

Modul nu inlocuieste regulamentul factiunii sau al serverului. Fiecare utilizator este responsabil pentru actiunile efectuate in joc.

## Functionalitati

### Follow Wanted

- Salvarea automata a suspectului selectat din `/wanted` sau localizat manual prin `/find`.
- Adaptarea la sistemul actual de localizare, cu un singur marker activ atunci cand esti ON DUTY.
- Actualizarea suspectului la o noua localizare, fara anularea prealabila a markerului.
- Notificari pentru evenimentele detectate in mesajele HQ: arestare, omorare, intrare in custodie, pierderea wanted-ului, deconectare si evadare.
- Anularea automata a localizarii la finalizarea urmaririi, in cazurile recunoscute de mod.
- Detectarea suspectului ca sofer sau pasager si afisarea informatiilor despre sofer.
- Verificarea wanted-ului soferului prin sistemul asociat tastei `/ms`.
- Mesaj contextual prin `/m` atunci cand suspectul este pasager.
- Timer AFK de 30 de secunde sau 3 minute, in functie de tipul AFK selectat.

### MDC, Cuff si Arrest

- Acces rapid la `/mdc` pentru suspectul urmarit.
- Pastrarea tintei MDC dupa cuff sau arrest, cat timp jucatorul salvat este disponibil.
- Executarea `/mdc` prin tasta configurata atunci cand te afli intr-un vehicul.
- Actiuni rapide de cuff pentru pasagerii vehiculului si arrest in locatiile configurate.

### Frisk si Confiscate

- Executarea rapida a comenzii `/frisk` pentru jucatorii din apropiere.
- Blocarea frisk-ului de pe tasta atunci cand nametag-ul jucatorului este detectat ca ascuns.
- Detectarea drogurilor normale, drogurilor imbunatatite si bombelor.
- Utilizarea aceleiasi taste pentru `/confiscate <ID> drugs` si `/confiscate <ID> bombs`.
- Cooldown de 5 secunde dupa detectie si intre cele doua comenzi de confiscare.
- Notificare cand confiscarea devine disponibila, verificarea distantei si a disponibilitatii jucatorului.

#### Cum se foloseste confiscarea

1. Configureaza tasta dorita prin `/tconfiscate` sau din meniul **Taste**.
2. Foloseste `/frisk` pe jucatorul verificat.
3. Daca sunt detectate droguri sau bombe, asteapta notificarea de disponibilitate.
4. Apasa tasta pentru a trimite comanda corespunzatoare.
5. Daca jucatorul are si droguri, si bombe, prima apasare trimite comanda pentru droguri. Dupa urmatorul cooldown, apasa din nou pentru bombe.

Confiscarea de pe tasta este disponibila doar cu Undercover OFF, la o distanta de maximum 3 unitati in joc. Rezultatul frisk expira dupa aproximativ 30 de secunde sau este inlocuit de un frisk nou. Comanda este trimisa numai la apasarea tastei; succesul confiscarii este confirmat de server, nu de mod.

### Namecover / Undercover

- Cereri Namecover prin `/nc <Nume> <drog|rob>`.
- Verificarea armurii si a armei tinute in mana la trimiterea cererii.
- Detectarea primirii, acordarii propriului Namecover si iesirii din Undercover.
- Screenshot automat la anumite etape ale actiunii Namecover.
- Eliminarea mesajului automat de multumire in cazul Self-NC detectat.
- Indicator Undercover ON/OFF in HUD si ghid Namecover in meniul Informatii.
- Acordare automata Namecover prin `/ancauto`, disponibila doar utilizatorilor autorizati.
- Protectie Auto-NC atunci cand jocul este minimizat si pentru o perioada scurta dupa revenirea in joc.

### Acceptare automata

Modul recunoaste mesajele de oferta ale serverului si poate trimite automat comenzile de acceptare pentru:

| Serviciu | Comanda |
| --- | --- |
| Amenzi (mesaje RO) | `/accept ticket` |
| Licente oferite de instructori | `/accept license` |
| Solicitari de afisare a licentelor | `/accept licenses` |
| Repair | `/accept repair` |
| Refill masina / gascan | `/accept refill` |
| Repair kit / fuel kit | `/accept kit` |

### Vehicule si alte sisteme

- **Auto Engine:** porneste motorul la detectarea mesajului corespunzator al serverului.
- **Auto Start-Stop:** opreste motorul dupa 3 secunde de stationare si il reporneste la apasarea W sau S, daca a fost oprit de acest sistem.
- **FVR Timer:** executa `/fvr` dupa timpul configurat, cu mesaje personalizabile pe `/d` la pornire, finalizare si anulare. Durata poate fi setata intre 1 si 86400 de secunde (implicit 300).
- Comenzi rapide pentru spawn, heal, repair, refill si alte actiuni uzuale.
- Deschiderea portilor si accesul la lifturi prin tasta C, in locatiile configurate.
- Comenzi prescurtate, cu posibilitate de activare sau dezactivare.
- HUD pentru statusurile FBI Helper, Duty si Undercover.
- Salvarea configuratiei locale in `fbi_key_saved.ini`.
- Verificarea librariilor necesare la pornire si sistem AutoUpdate.

## Instalare

### Cerinte

- GTA San Andreas si SA:MP.
- MoonLoader.
- SAMPFUNCS.
- Librariile `imgui`, `inicfg`, `vkeys`, `lib.samp.events`, `lib.sampfuncs`, `lib.moonloader` si `ffi` (LuaJIT).

### Pasi de instalare

1. Inchide complet jocul.
2. Instaleaza [MoonLoader](https://www.blast.hk/moonloader/download.php) si SAMPFUNCS, daca nu sunt deja instalate.
3. Instaleaza [pachetul de librarii suplimentare](https://www.blast.hk/threads/190033/), pastrand structura folderelor. Librariile trebuie sa ajunga in `moonloader/lib/`, nu in `moonloader/lib/lib/`.
4. Descarca fisierul oficial `fbimodfly.luac` din [repository-ul FBI-MOD](https://github.com/florynnfly/fbimod).
5. Copiaza fisierul in folderul `moonloader` din directorul principal GTA San Andreas. Evita sa pastrezi simultan doua versiuni active ale modului.
6. Porneste jocul si conecteaza-te pe server.
7. Foloseste `/fbihelp` pentru a deschide meniul, configureaza limba jocului daca este solicitat si seteaza tastele dorite.

Structura orientativa:

```text
GTA San Andreas/
└── moonloader/
    ├── fbimodfly.luac
    ├── lib/
    ├── config/
    │   └── fbi_key_saved.ini
    └── moonloader.log
```

**Important:** `ffi` face parte din LuaJIT, utilizat de MoonLoader. Nu trebuie descarcat separat un fisier `ffi.lua`. Daca lipseste aceasta componenta, verifica instalarea MoonLoader.

## Comenzi si configurare

### Administrarea modului

| Comanda | Descriere |
| --- | --- |
| `/fbimod` | Activeaza sau dezactiveaza sistemele principale ale modului. |
| `/fbihelp` | Deschide meniul principal. |
| `/fbiupdate` | Afiseaza informatiile despre versiuni si changelog-ul. |
| `/showtaste` sau `/showkeys` | Afiseaza tastele configurate. |
| `/restartmodfbi` | Reincarca scriptul. |
| `/debugfbi` | Activeaza sau dezactiveaza Debug (acces autorizat). |

### Configurarea tastelor

| Comanda | Actiune |
| --- | --- |
| `/twan` | Wanted |
| `/tmdc` | MDC |
| `/tacuff` | Cuff |
| `/tarrest` | Arrest |
| `/tfrisk` | Frisk |
| `/tconfiscate` | Confiscate Drugs / Bombs |
| `/treqlic` | Request licenses |
| `/tmesajm` | Mesaj `/m` |
| `/tms` | Somarea suspectului prin `/ms` |
| `/trep` | Repair |
| `/tref` | Refill |

Tastele se pot configura si din `/fbihelp` > **Taste**. Configureaza taste distincte inainte de prima utilizare, deoarece valorile implicite pot coincide (F5).

### Suspect si Namecover

| Comanda | Descriere |
| --- | --- |
| `/wanted` | Deschide lista suspectilor, cand esti ON DUTY. |
| `/smdc` | Acceseaza MDC pentru tinta salvata. |
| `/csf` | Reface localizarea suspectului salvat. |
| `/ssu` | Trimite `/su` cu ID-ul suspectului salvat. |
| `/afk <ID>` | Deschide selectia tipului AFK si porneste timerul dupa alegere. |
| `/afk` | Anuleaza timerul AFK selectat. |
| `/saer` | Anunta pe `/d` ca suspectul este in aer. |
| `/hy` | Anunta necesitatea utilizarii Hydra pentru suspectul aflat in aer. |
| `/nc <Nume> drog` | Trimite cerere Namecover pentru droguri. |
| `/nc <Nume> rob` | Trimite cerere Namecover pentru robberi. |
| `/eucover` | Schimba manual statusul Undercover in mod. |
| `/ancauto` | Activeaza sau dezactiveaza Auto-NC (acces autorizat). |

### FVR Timer

| Comanda | Descriere |
| --- | --- |
| `/fvrstart` | Porneste timerul. |
| `/fvrstop` | Anuleaza timerul. |
| `/fvrstatus` | Afiseaza timpul ramas. |
| `/fvrtime <secunde>` | Seteaza durata urmatorului timer. |

Exemplu: `/fvrtime 5`, urmat de `/fvrstart`, programeaza executarea comenzii `/fvr` dupa 5 secunde.

Mesajele si departamentul se pot configura din `/fbihelp` > **Systeme** > **FVR Timer**.

### Alte comenzi

| Comanda | Descriere |
| --- | --- |
| `/home`, `/cln` | Spawn la casa/rent sau HQ clan. |
| `/fbi`, `/lspd`, `/lvpd`, `/sfpd`, `/ng` | Spawn in garajul departamentului ales. |
| `/dha` | Executa `/duty` si `/heal`. |
| `/ifvs` | Selecteaza Infernus din `/fvs`, conform configuratiei de spawn. |
| `/diau` | Anunta pe `/d` preluarea vehiculului detectat in garajele configurate. |

### Comenzi prescurtate

Disponibile dupa activarea optiunii din `/fbihelp` > **Systeme**. Lista completa si descrierea comenzilor sunt disponibile in acelasi meniu.

| Alias | Comanda server |
| --- | --- |
| `/ha` | `/heal` |
| `/sa` | `/stopanim` |
| `/not` | `/notifications` |
| `/sp` | `/spawnchange` |
| `/st` | `/stats` |
| `/fd <ID/nume>` | `/find <ID/nume>` |
| `/cf` | `/cancel find` |
| `/kc` | `/killcp` |
| `/mb` | `/members` |
| `/cmb` | `/clanmembers` |
| `/at <ID>` | `/accept ticket <ID>` |
| `/gj` | `/getjob` |
| `/gk <ID/nume>` | `/givekey <ID/nume>` |
| `/en` | `/engine` |
| `/missm` | `/missed messages` |
| `/missc` | `/missed calls` |
| `/mi` | `/mirela` |
| `/sal`, `/nb` | Salut / noapte buna pe `/r`, `/c` si `/ac` |
| `/bg <arma> <gloante>` | `/buygun <arma> <gloante>` |
| `/ma` | `/maraton` |
| `/toff`, `/ton` | `/turn off`, `/turn on` |
| `/cch` | Curata vizual chat-ul |
| `/sj` | `/switchjob` |
| `/scl`, `/sc` | `/servicecalls` |
| `/ra` | `/raport` |
| `/ej <ID/nume>` | `/eject <ID/nume>` |
| `/arep <ID>` | `/accept repair <ID>` |
| `/aref <ID>` | `/accept refill <ID>` |
| `/akit <ID>` | `/accept kit <ID>` |

## AutoUpdate

Versiunea compilata verifica automat daca exista o versiune mai noua in repository. Actualizarea foloseste un fisier temporar si un backup al versiunii anterioare in timpul inlocuirii fisierului, apoi reincarca scriptul.

Pentru dezvoltare, verificarea automata este dezactivata implicit atunci cand scriptul ruleaza dintr-un fisier `.lua`, pentru a evita suprascrierea versiunii de lucru.

## Changelog - 1.8.6

- Adaptat Follow Wanted la sistemul actual de localizare ON DUTY.
- Imbunatatita finalizarea urmaririi si gestionarea markerului la procesarea suspectului.
- Extinsa detectarea evadarii dupa jaf, inclusiv jaf ATM in mesajele RO recunoscute.
- Adaugata detectarea suspectului ca sofer sau pasager si verificarea wanted-ului soferului.
- Imbunatatite actiunile `/m`, `/ms` si MDC, inclusiv dupa cuff si arrest.
- Adaugat indicatorul Duty si restrictionat Follow Wanted din `/wanted` atunci cand esti OFF DUTY.
- Imbunatatita detectarea cererilor Namecover si a Self-NC.
- Adaugata protectie Auto-NC pentru joc minimizat.
- Adaugat sistemul Confiscate Drugs / Bombs, cu detectarea drogurilor imbunatatite, cooldown si verificari de distanta.
- Permisa configurarea FVR Timer incepand de la o secunda.
- Corectii de detectie, afisare si stabilitate.

## Limitari cunoscute

- Detectiile depind de formatul mesajelor serverului. Daca acesta se modifica, pot fi necesare actualizari ale modului.
- Suportul pentru mesajele in engleza este partial. Acceptarea automata a amenzilor recunoaste momentan formatul in romana.
- Sistemul Confiscate retine obiectele ramase pe baza comenzilor trimise, fara confirmarea automata a succesului de la server. In cazul unui refuz, repeta frisk-ul.
- Pentru urmatoarea versiune este planificata uniformizarea ordinii de afisare a mesajelor si de executare a comenzilor de acceptare automata.

## Depanare

Daca FBI-MOD nu porneste, verifica instalarea MoonLoader, SAMPFUNCS si a librariilor necesare. Daca modul raporteaza o librarie lipsa, instaleaz-o si reporneste complet jocul.

Daca o problema persista, verifica `moonloader/moonloader.log`. Pentru raportarea unei probleme, trimite versiunea FBI-MOD, limba jocului, pasii de reproducere, mesajul original al serverului si, daca este disponibil, un screenshot sau fragmentul relevant din log. Elimina parolele si alte date sensibile inainte de trimitere.

## Autor si contact

**Autor:** florynn_fly

- GitHub: [florynnfly/fbimod](https://github.com/florynnfly/fbimod)
- Discord: [Server FBI-MOD](https://discord.gg/hnXYaP7p4)
- In-game: florynn_fly

Pentru probleme, propuneri sau imbunatatiri, ma poti contacta in joc sau pe Discord.

Foloseste versiunea distribuita de autor si respecta regulamentul B-Zone RPG.
