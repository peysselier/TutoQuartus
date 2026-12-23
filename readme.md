# Installation de Quartus sur Mac (puce Apple Silicon)

## Sommaire

1. [Création d'une machine virtuelle Tiny11](#1-création-dune-machine-virtuelle-tiny11)
2. [Affichage en plein écran](#2-affichage-en-plein-écran)
3. [Configuration d'Internet](#3-configuration-dinternet)
4. [Installation de Visual C++](#4-installation-de-visual-c)
5. [Installation de Quartus](#5-installation-de-quartus)
6. [Création d'un projet test](#6-création-dun-projet-test)
7. [Installation du pilote pour le FPGA](#7-installation-du-pilote-pour-le-fpga)
8. [Création des fichiers .bdf et .sof, puis téléversement sur le FPGA](#8-création-des-fichiers-bdf-et-sof-puis-téléversement-sur-le-fpga)

## 1. Création d'une machine virtuelle Tiny11

### 1.1 Installation de VirtualBox

Téléchargez l'installeur de VirtualBox depuis le site officiel, puis installez-le :

<https://www.virtualbox.org/wiki/Downloads>

### 1.2 Téléchargement de l'ISO Tiny11 ARM64

Téléchargez l'ISO `tiny11_25H2_Oct25_arm64.iso` depuis le site :

<https://archive.org/details/tiny11_25H2>

### 1.3 Création de la machine virtuelle

1. Lancez VirtualBox et créez une nouvelle machine.

2. Remplissez les champs comme ci-dessous, en pensant à décocher **Proceed with Unattended Installation** :

   <img src="img/1.3.1.png" width="50%" alt="Nom de la machine virtuelle et système d'exploitation">

3. Allouez 8 Go de RAM si votre machine le permet (ne dépassez pas la moitié de sa RAM totale), ainsi que 4 processeurs :

   <img src="img/1.3.2.png" width="50%" alt="Mémoire et nombre de processeurs">

4. Remplacez la taille de disque par défaut (80 Go) par 50 Go, cela suffira :

   <img src="img/1.3.3.png" width="50%" alt="Taille du disque dur virtuel">

### 1.4 Configuration de la machine virtuelle

#### A. USB-Blaster

Il faut donner à la machine virtuelle l'accès à un port USB. Nous ne le ferons ici que pour le FPGA.

1. Branchez votre FPGA à votre machine. Si vous utilisez un hub USB, veillez à ce qu'il soit de bonne qualité.
2. Dans **Settings > USB**, cliquez sur l'icône de port USB avec la croix verte : la liste des périphériques connectés apparaît.
3. Sélectionnez **Altera USB-Blaster**, puis cliquez sur **OK**.

<img src="img/1.4.1.png" width="50%" alt="Ajout du filtre USB Altera USB-Blaster">

#### B. Dossier partagé

Pour transférer des fichiers de la machine hôte vers la machine virtuelle, il est préférable d'utiliser un dossier partagé.

1. Dans **Settings > Shared Folders**, cliquez sur l'icône de dossier avec la croix verte.
2. Parcourez vos dossiers et choisissez **VirtualBox VMs**.
3. Cochez **Auto-mount** et saisissez `Z` dans le champ **Mount Point**.
4. Cliquez sur **OK**.

<img src="img/1.4.2.png" width="50%" alt="Ajout d'un dossier partagé">

### 1.5 Premier lancement et installation de Windows 11

Vous pouvez dès à présent lancer la VM.

> **Attention :** appuyez sur une touche quelconque du clavier lorsque cela vous est demandé. Sinon, la VM tourne en boucle sans fin et il faut simplement la relancer.

1. Sélectionnez **English** dans le premier champ et **French** dans le second, puis cliquez sur **Next** :

   <img src="img/1.5.1.png" width="50%" alt="Choix de la langue">

2. Sélectionnez le clavier **French (Legacy, AZERTY)**, puis cliquez sur **Next** :

   <img src="img/1.5.2.png" width="50%" alt="Choix du clavier">

3. Cliquez sur **I don't have a product key** :

   <img src="img/1.5.3.png" width="50%" alt="Clé de produit">

4. Cliquez sur **Accept** :

   <img src="img/1.5.4.png" width="50%" alt="Conditions de licence">

5. Ignorez le message d'erreur et cliquez sur **Next** :

   <img src="img/1.5.5.png" width="50%" alt="Choix du disque d'installation">

6. Attendez la fin de l'installation :

   <img src="img/1.5.6.png" width="50%" alt="Installation de Windows 11 en cours">

7. Une fois l'installation terminée, choisissez **France** :

   <img src="img/1.5.7.png" width="50%" alt="Choix du pays">

8. Choisissez **French (Standard, AZERTY)** :

   <img src="img/1.5.8.png" width="50%" alt="Choix de la disposition du clavier">

9. Cliquez sur **Skip**, puis attendez la fin du chargement :

   <img src="img/1.5.9.png" width="50%" alt="Ajout d'une seconde disposition de clavier">

10. Cliquez sur **Skip** :

    <img src="img/1.5.10.png" width="50%" alt="Nom de l'appareil">

11. Choisissez **Set up for personal use**, puis cliquez sur **Next** :

    <img src="img/1.5.11.png" width="50%" alt="Type d'utilisation de l'appareil">

12. Attendez la fin du chargement :

    <img src="img/1.5.12.png" width="50%" alt="Téléchargement des mises à jour">

13. Choisissez un nom, puis cliquez sur **Next** :

    <img src="img/1.5.13.png" width="50%" alt="Choix du nom d'utilisateur">

14. Choisissez un mot de passe. Prenez `MEA`, comme sur votre machine Linux en cours d'informatique :

    <img src="img/1.5.14.png" width="50%" alt="Choix du mot de passe">

15. Choisissez trois questions de sécurité :

    <img src="img/1.5.15.png" width="50%" alt="Choix des questions de sécurité">

16. Poursuivez l'installation en choisissant successivement : **Yes**, **Yes**, **Required only**, **Yes**, **Yes**.

Windows est maintenant installé sur votre Mac.

## 2. Affichage en plein écran

Pour l'instant, la fenêtre de la VM est toute petite. Pour régler cela, il faut installer les additions invité de VirtualBox (`VBoxGuestAdditions.iso`).

1. Dans la barre d'outils, cliquez sur **Devices > Optical Drives > VBoxGuestAdditions.iso**. Un nouveau disque, **CD Drive**, apparaît dans l'explorateur de fichiers Windows.

2. Ouvrez ce disque et lancez `VBoxWindowsAdditions`. Ne changez rien aux options d'installation, puis attendez le redémarrage :

   <img src="img/2.1.1.png" width="50%" alt="Contenu du disque VirtualBox Guest Additions">

3. Au redémarrage, les icônes risquent d'être minuscules. Dans la barre d'outils, allez dans **View > Virtual Screen 1** et choisissez l'échelle (**Scale**) qui vous convient, de sorte que la barre des tâches Windows soit visible.

## 3. Configuration d'Internet

### 3.1 Téléchargement des pilotes virtio-win

Depuis votre Mac, téléchargez la dernière version stable de l'ISO `virtio-win` depuis ce dépôt GitHub :

<https://github.com/virtio-win/virtio-win-pkg-scripts/blob/master/README.md>

Ou directement depuis ce dépôt Fedora :

<https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/>

### 3.2 Configuration de la VM

Effectuez ces étapes avec la VM éteinte.

1. Dans **Settings > Network**, sélectionnez **Paravirtualized Network (virtio-net)** dans le champ **Adapter Type** :

   <img src="img/3.1.1.png" width="50%" alt="Choix du type de carte réseau">

2. Dans **Settings > Storage**, cliquez sur `VBoxGuestAdditions.iso`, puis sur le petit disque bleu, et choisissez **Choose a Disk File...** :

   <img src="img/3.1.2.png" width="50%" alt="Remplacement du disque VBoxGuestAdditions.iso">

3. Sélectionnez l'ISO `virtio-win` dans vos téléchargements, puis cliquez sur **OK** :

   <img src="img/3.1.3.png" width="50%" alt="ISO virtio-win sélectionnée dans le lecteur optique">

### 3.3 Installation du pilote réseau

Démarrez la VM. Internet ne fonctionne pas encore, c'est normal : il reste à installer le pilote.

1. Faites un clic droit sur le bouton **Démarrer**, puis cliquez sur **Device Manager** :

   <img src="img/3.1.4.png" width="50%" alt="Ouverture du gestionnaire de périphériques">

2. Dans **Other devices**, faites un clic droit sur **Ethernet Controller**, puis choisissez **Update driver > Browse my computer for drivers**.

3. Cliquez sur **Browse**, sélectionnez le disque **D:**, puis cliquez sur **OK** et sur **Next** :

   <img src="img/3.1.5.png" width="50%" alt="Sélection du disque virtio-win pour la recherche du pilote">

À la fin de cette installation, Internet fonctionne :

<img src="img/3.1.6.png" width="25%" alt="Icône de connexion réseau dans la barre des tâches">

## 4. Installation de Visual C++

Cette installation est indispensable : Quartus en a besoin pour son interface graphique.

> **Attention :** si aucun navigateur n'est installé par défaut, ouvrez le Microsoft Store et installez celui de votre choix (Firefox dans mon cas).

1. Depuis la machine virtuelle, téléchargez la version ARM64 :

   <https://aka.ms/vc14/vc_redist.arm64.exe>

   Elle est également disponible depuis la page de Microsoft :

   <https://learn.microsoft.com/fr-fr/cpp/windows/latest-supported-vc-redist?view=msvc-180>

2. Une fois le téléchargement terminé, ouvrez le fichier, acceptez les conditions, puis lancez l'installation :

   <img src="img/4.1.1.png" width="50%" alt="Installation de Visual C++ Redistributable ARM64">

## 5. Installation de Quartus

1. Via le dossier partagé, transférez le dossier `Quartus-lite-19.1.0.670-windows` vers la VM, puis copiez-le sur le bureau de celle-ci.

2. Ouvrez ce dossier, allez dans `components`, puis ouvrez le fichier `Mine.txt`.

3. Suivez les instructions d'installation qu'il contient :

   <img src="img/5.1.1.png" width="50%" alt="Dossier components et instructions du fichier Mine.txt">

   À la fin de l'installation, un message d'erreur signale un mauvais pilote. Cela ne pose pas de problème pour la simulation : nous nous en occuperons dans la [partie 7](#7-installation-du-pilote-pour-le-fpga).

4. À la première ouverture de Quartus, une fenêtre apparaît. Choisissez **Run the Quartus Prime software**, puis cliquez sur **OK** :

   <img src="img/5.1.2.png" width="50%" alt="Choix de la licence au premier lancement de Quartus">

Vous pouvez dès à présent créer et simuler vos schémas, mais pas encore les implémenter sur le FPGA.

## 6. Création d'un projet test

> **Remarque :** toutes les étapes de cette partie sont expliquées plus en détail dans le tutoriel [QuartusTutorial.pdf](QuartusTutorial.pdf), disponible dans ce dépôt.

1. Dans le dossier **Documents** de la VM, créez un dossier `Quartus`, puis un sous-dossier `tuto_quartus`.

2. Dans Quartus, allez dans **File > New Project Wizard**. Une nouvelle fenêtre s'ouvre, cliquez sur **Next** :

   <img src="img/6.1.1.png" width="50%" alt="Page d'introduction du New Project Wizard">

3. Remplissez les champs comme suit, puis cliquez sur **Next** :

   - **Working directory** (dossier de travail) : sélectionnez le dossier `tuto_quartus` que vous venez de créer, soit `C:/Users/<votre_nom>/Documents/Quartus/tuto_quartus`.
   - **Name of this project** (nom du projet) : saisissez `tuto_quartus`.
   - **Top-level design entity** (entité principale) : saisissez également `tuto_quartus`.

   > **Important :** le nom du dossier doit absolument être identique à celui saisi dans les deux champs du bas, majuscules et minuscules comprises.

   <img src="img/6.1.2.png" width="50%" alt="Dossier, nom du projet et entité principale">

4. Gardez **Empty project**, puis cliquez sur **Next** :

   <img src="img/6.1.3.png" width="50%" alt="Choix du type de projet">

5. Ne changez rien sur cette page et cliquez sur **Next** :

   <img src="img/6.1.4.png" width="50%" alt="Ajout de fichiers au projet">

6. Choisissez le FPGA cible, puis cliquez sur **Next** :

   - **Family** : sélectionnez **MAX 10 (DA/DF/DC/SA/SC)**.
   - **Available devices** : sélectionnez `10M50DAF484C6GES` dans la liste.

   <img src="img/6.1.5.png" width="50%" alt="Choix de la famille et du modèle de FPGA">

7. Sur la ligne **Simulation**, choisissez **ModelSim** dans la colonne **Tool Name** et **Verilog HDL** dans la colonne **Format(s)**, puis cliquez sur **Next** :

   <img src="img/6.1.6.png" width="50%" alt="Choix de l'outil de simulation">

8. Vérifiez que votre résumé correspond à la capture d'écran ci-dessous (seul le nom d'utilisateur dans le chemin du projet peut différer). Si ce n'est pas le cas, revenez en arrière avec **Back** et reprenez les étapes concernées. Si tout est correct, cliquez sur **Finish** pour créer le projet :

   <img src="img/6.1.7.png" width="50%" alt="Résumé des paramètres du projet">

## 7. Installation du pilote pour le FPGA

### 7.1 Installation du certificat

1. Récupérez le fichier [USB-Blaster-ARM.zip](USB-Blaster-ARM.zip) de ce dépôt et placez-le dans le dossier partagé avec la VM.

2. Dans la VM, faites un clic droit sur ce fichier, puis cliquez sur **Extract All...**. Saisissez le chemin `C:\USB-Blaster-ARM`, puis cliquez sur **Extract** :

   <img src="img/7.1.1.png" width="50%" alt="Extraction de l'archive USB-Blaster-ARM">

3. Dans le dossier extrait, ouvrez `usbblstr.cer` (le fichier de type **Security Certificate**), puis cliquez sur **Install Certificate...** :

   <img src="img/7.1.2.png" width="50%" alt="Ouverture du certificat usbblstr.cer">

4. Choisissez **Local Machine**, puis cliquez sur **Next** :

   <img src="img/7.1.3.png" width="50%" alt="Choix de l'emplacement Local Machine">

5. Choisissez **Place all certificates in the following store**, puis cliquez sur **Browse...** :

   <img src="img/7.1.4.png" width="50%" alt="Choix manuel du magasin de certificats">

6. Choisissez **Trusted Root Certification Authorities**, puis cliquez sur **OK** :

   <img src="img/7.1.5.png" width="50%" alt="Sélection du magasin Trusted Root Certification Authorities">

7. Cliquez sur **Next** pour lancer l'installation. Une fois celle-ci terminée, cliquez sur **OK** :

   <img src="img/7.1.6.png" width="50%" alt="Magasin de certificats sélectionné">

### 7.2 Redémarrage sans vérification de la signature des pilotes

Il faut maintenant redémarrer la VM avec l'option 7 (**Disable driver signature enforcement**).

1. Faites un clic droit sur le bouton **Démarrer**, puis cliquez sur **Terminal (Admin)** pour ouvrir un terminal en mode administrateur :

   <img src="img/7.2.1.png" width="50%" alt="Ouverture d'un terminal administrateur">

2. Dans ce terminal, entrez la commande suivante :

   ```powershell
   shutdown /r /o /t 0
   ```

   <img src="img/7.2.2.png" width="50%" alt="Commande de redémarrage dans le terminal">

3. Cliquez sur **Troubleshoot** :

   <img src="img/7.2.3.png" width="50%" alt="Menu Choose an option">

4. Cliquez sur **Advanced options** :

   <img src="img/7.2.4.png" width="50%" alt="Menu Troubleshoot">

5. Cliquez sur **Startup Settings** :

   <img src="img/7.2.5.png" width="50%" alt="Menu Advanced options">

6. Cliquez sur **Restart** :

   <img src="img/7.2.6.png" width="50%" alt="Menu Startup Settings">

7. Attendez l'affichage de la liste des options, puis appuyez sur la touche `7` :

   <img src="img/7.2.7.png" width="50%" alt="Liste des options de démarrage">

### 7.3 Installation du pilote

1. Au redémarrage, ouvrez de nouveau un terminal administrateur et tapez la commande suivante :

   ```powershell
   pnputil /add-driver C:\USB-Blaster-ARM\usbblstr.inf /install
   ```

2. Si une fenêtre rouge s'ouvre, cliquez sur **Install this driver software anyway** :

   <img src="img/7.2.8.png" width="50%" alt="Installation du pilote et avertissement de sécurité Windows">

3. Débranchez la carte de votre machine, puis rebranchez-la.

4. Faites un clic droit sur le bouton **Démarrer**, ouvrez **Device Manager**, puis vérifiez que la carte apparaît dans **Universal Serial Bus controllers** sous le nom **Altera USB-Blaster**. Si elle n'apparaît pas, recommencez les étapes précédentes.

## 8. Création des fichiers .bdf et .sof, puis téléversement sur le FPGA

### 8.1 Le fichier .bdf

> **Remarque :** pour toute question, référez-vous à la section D de [QuartusTutorial.pdf](QuartusTutorial.pdf).

1. Pour créer le fichier `.bdf`, allez dans **File > New**, choisissez **Block Diagram/Schematic File**, puis cliquez sur **OK** :

   <img src="img/8.1.1.png" width="50%" alt="Création d'un fichier Block Diagram/Schematic">

2. Nous ne nous attarderons pas ici sur le schéma : câblez simplement une porte AND, comme ci-dessous :

   <img src="img/8.1.2.png" width="50%" alt="Schéma d'une porte AND à deux entrées">

3. Une fois le câblage terminé, enregistrez le fichier avec le même nom que celui du dossier (`tuto_quartus`), puis lancez la compilation en cliquant sur le triangle bleu dans la barre d'outils de Quartus :

   <img src="img/8.1.3.png" width="50%" alt="Lancement de la compilation">

4. Il faut maintenant assigner les entrées et sorties. Pour cela, allez dans **Assignments > Pin Planner** :

   <img src="img/8.1.4.png" width="50%" alt="Ouverture du Pin Planner depuis le menu Assignments">

5. Dans la fenêtre qui s'ouvre, remplissez la colonne **Location** des entrées et de la sortie comme suit :

   | Node Name   | Direction | Location  |
   | ----------- | --------- | --------- |
   | `pin_name1` | Input     | `PIN_C10` |
   | `pin_name2` | Input     | `PIN_C11` |
   | `pin_name3` | Output    | `PIN_A8`  |

   <img src="img/8.1.5.png" width="50%" alt="Assignation des broches dans le Pin Planner">

6. Fermez la fenêtre, puis relancez la compilation.

### 8.2 Le fichier .sof

> **Remarque :** pour toute question, référez-vous à la section I de [QuartusTutorial.pdf](QuartusTutorial.pdf).

1. Une fois la compilation terminée, cliquez sur **Programmer**. Une nouvelle fenêtre s'ouvre, cliquez sur **Hardware Setup...** :

   <img src="img/8.2.1.png" width="50%" alt="Fenêtre Programmer sans matériel sélectionné">

2. Dans **Currently selected hardware**, choisissez **USB-Blaster**, puis cliquez sur **Close** :

   <img src="img/8.2.2.png" width="50%" alt="Sélection de l'USB-Blaster dans Hardware Setup">

3. Vérifiez que la ligne `output_files/tuto_quartus.sof` est bien présente. Si ce n'est pas le cas, référez-vous à la section I de [QuartusTutorial.pdf](QuartusTutorial.pdf) :

   <img src="img/8.2.3.png" width="50%" alt="Fenêtre Programmer prête pour le téléversement">

4. Cliquez sur **Start** pour lancer le téléversement.

Une fois le téléversement terminé, il ne vous reste plus qu'à tester : actionnez les deux premiers interrupteurs de votre carte et observez le comportement de la porte AND.