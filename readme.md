# Installation de Quartus sur Mac (puce Apple Silicon)

## Sommaire

1. [Création d'une machine virtuelle Tiny11](#1-création-dune-machine-virtuelle-tiny11)
2. [Installation de Visual C++](#2-installation-de-visual-c)
3. [Installation de Quartus](#3-installation-de-quartus)

## 1. Création d'une machine virtuelle Tiny11

### 1.1 Installation de VirtualBox

Téléchargez l'installeur de VirtualBox depuis le site officiel, puis installez-le :

<https://www.virtualbox.org/wiki/Downloads>

### 1.2 Téléchargement de l'ISO Tiny11 ARM64

Téléchargez l'ISO `tiny11_25H2_Oct25_arm64.iso` depuis le site :

<https://archive.org/details/tiny11_25H2>

L'ISO est également présente dans le dépôt GitHub.

### 1.3 Création de la machine virtuelle

1. Lancez VirtualBox et créez une nouvelle machine.

2. Remplissez les champs comme ci-dessous, en pensant à décocher **Proceed with Unattended Installation** :

   <img src="doc/1.3.1.png" width="50%" alt="Nom de la machine virtuelle et système d'exploitation">

3. Allouez 8 Go de RAM si votre machine le permet (ne dépassez pas la moitié de sa RAM totale), ainsi que 4 processeurs :

   <img src="doc/1.3.2.png" width="50%" alt="Mémoire et nombre de processeurs">

4. Remplacez la taille de disque par défaut (80 Go) par 50 Go, cela suffira :

   <img src="doc/1.3.3.png" width="50%" alt="Taille du disque dur virtuel">

### 1.4 Configuration de la machine virtuelle

#### A. USB-Blaster

Il faut donner à la machine virtuelle l'accès à un port USB. Nous ne le ferons ici que pour le FPGA.

1. Branchez votre FPGA à votre machine. Si vous utilisez un hub USB, veillez à ce qu'il soit de bonne qualité.
2. Dans **Settings > USB**, cliquez sur l'icône de port USB avec la croix verte : la liste des périphériques connectés apparaît.
3. Sélectionnez **Altera USB-Blaster**, puis cliquez sur **OK**.

<img src="doc/1.4.1.png" width="50%" alt="Ajout du filtre USB Altera USB-Blaster">

#### B. Dossier partagé

Pour transférer des fichiers de la machine hôte vers la machine virtuelle, il est préférable d'utiliser un dossier partagé.

1. Dans **Settings > Shared Folders**, cliquez sur l'icône de dossier avec la croix verte.
2. Parcourez vos dossiers et choisissez **VirtualBox VMs**.
3. Cliquez sur **OK**.

<img src="doc/1.4.2.png" width="50%" alt="Ajout d'un dossier partagé">

### 1.5 Premier lancement et installation de Windows 11

Vous pouvez dès à présent lancer la VM.

> **Attention :** appuyez sur une touche quelconque du clavier lorsque cela vous est demandé. Sinon, la VM tourne en boucle sans fin et il faut simplement la relancer.

1. Sélectionnez **English** dans le premier champ et **French** dans le second, puis cliquez sur **Next** :

   <img src="doc/1.5.1.png" width="50%" alt="Choix de la langue">

2. Sélectionnez le clavier **French (Legacy, AZERTY)**, puis cliquez sur **Next** :

   <img src="doc/1.5.2.png" width="50%" alt="Choix du clavier">

3. Cliquez sur **I don't have a product key** :

   <img src="doc/1.5.3.png" width="50%" alt="Clé de produit">

4. Cliquez sur **Accept** :

   <img src="doc/1.5.4.png" width="50%" alt="Conditions de licence">

5. Ignorez le message d'erreur et cliquez sur **Next** :

   <img src="doc/1.5.5.png" width="50%" alt="Choix du disque d'installation">

6. Attendez la fin de l'installation :

   <img src="doc/1.5.6.png" width="50%" alt="Installation de Windows 11 en cours">

7. Une fois l'installation terminée, choisissez **France** :

   <img src="doc/1.5.7.png" width="50%" alt="Choix du pays">

8. Choisissez **French (Standard, AZERTY)** :

   <img src="doc/1.5.8.png" width="50%" alt="Choix de la disposition du clavier">

9. Cliquez sur **Skip**, puis attendez la fin du chargement :

   <img src="doc/1.5.9.png" width="50%" alt="Ajout d'une seconde disposition de clavier">

10. Cliquez sur **Skip** :

    <img src="doc/1.5.10.png" width="50%" alt="Nom de l'appareil">

11. Choisissez **Set up for personal use**, puis cliquez sur **Next** :

    <img src="doc/1.5.11.png" width="50%" alt="Type d'utilisation de l'appareil">

12. Attendez la fin du chargement :

    <img src="doc/1.5.12.png" width="50%" alt="Téléchargement des mises à jour">

13. Choisir un nom puis cliquer sur next :

    <img src="doc/1.5.13.png" width="50%" alt="Téléchargement des mises à jour">    

14. Choisir un mot de passe, prendre MEA, comme votre machine linux fait en cour d'informatique :

    <img src="doc/1.5.14.png" width="50%" alt="Téléchargement des mises à jour">

15. Choisir c'est trois question de securités :

    <img src="doc/1.5.15.png" width="50%" alt="Téléchargement des mises à jour">

16. continuer l'instalation, choisir : yes, yes, required only, yes, yes

Nous vennons d'intaller windows sur Mac

## 2. Installation de Visual C++

Cette installation est indispensable : Quartus en a besoin pour son interface graphique.

Depuis la machine virtuelle, téléchargez et installez la version ARM64 :

<https://aka.ms/vc14/vc_redist.arm64.exe>

Elle est également disponible depuis la page de Microsoft :

<https://learn.microsoft.com/fr-fr/cpp/windows/latest-supported-vc-redist?view=msvc-180>

## 3. Installation de Quartus

1. Via le dossier partagé, transférez le dossier `Quartus-lite-19.1.0.670-windows` vers la VM.
2. Suivez l'installation classique de Quartus.
