# Hardware – Documentation matérielle

## 1. Présentation

Cette documentation décrit l'architecture matérielle du projet Smart Seedling Cabinet, les interfaces entre les différents équipements et les principes de raccordement.

Elle constitue la référence technique pour :
- Comprendre l'organisation matérielle du système.
- Documenter les caractéristiques et le fonctionnement des composants.
- Définir les interfaces de communication.
- Préparer les raccordements électriques et électroniques.
- Centraliser les choix techniques et les schémas associés.

La nomenclature et les affectations de broches sont gérées dans des fichiers CSV. Les tableaux correspondants dans ce document sont générés automatiquement par le script `scripts/generate_hardware.py`.

**Règle de gestion :** les fichiers CSV constituent les sources de données. Les tableaux générés dans ce document ne doivent pas être modifiés manuellement.

## 2. Inventaire du matériel

La nomenclature des composants est maintenue dans :

`hardware/bom/components.csv`

Elle recense les composants nécessaires au projet, leurs références commerciales, leurs quantités et leur état d'avancement.

<!-- BOM:START -->
| ID | Composant | Fabricant | Référence | Quantité | Statut |
| --- | --- | --- | --- | --- | --- |
| CTRL-01 | Carte contr�leur | Espressif | WT32-SC01 Plus | 1 | Achet� |
| SEN-01 | Capteur temp�rature / humidit� | Sensirion | SHT31 | 1 | en stock |
| SEN-02 | Capteur CO2 | Sensirion | SCD40 | 17,58 � | true |
| SEN-03 | Sonde temp�rature substrat Etage 1 | YOURRYONG DE | 763312624936 | 1 | Achet� |
| SEN-04 | Sonde temp�rature substrat Etage 2 | YOURRYONG DE | 763312624936 | 1 | Achet� |
| SEN-05 | Sonde temp�rature substrat Etage 3 | YOURRYONG DE | 763312624936 | 1 | Achet� |
| EXT-01 | Extension d�interface MCP23017 | GERUI | CJMCU-2317 | 1 | Achet� |
| REL-01 | Module Relais 5V DC 8 modules | ELEGOO | FR-EL-SM-005 | 1 | Achet� |
| PWR-01 | Alimentation basse tension (5a) | MEAN WELL | HDR-60-5 | 1 | Achet� |
| ACT-01 | Chauffage soufflant (1) | / | �quipement existant | 1 | Install� |
| ACT-02 | Tapis chauffants(4) | / | �quipement existant | 1 | Install� |
| ACT-03 | Eclairages(5) | / | �quipement existant | 1 | Install� |
| ACT-04 | Humidificateur (1) | / | �quipement existant | 1 | Install� |
| ACT-05 | Ventilateur de l�armoire | / | �quipement existant | 1 | Install� |
<!-- BOM:END -->

## 3. Architecture matérielle

Le système repose sur un contrôleur embarqué chargé de l'acquisition des mesures, de la régulation et du pilotage des équipements.

L'architecture matérielle s'organise autour de quatre fonctions principales.

### 3.1. Contrôle et interface utilisateur

Le contrôleur principal assure :
- L'acquisition des données issues des capteurs.
- Le traitement des mesures.
- L'exécution des fonctions de régulation.
- Le pilotage des équipements.
- La communication avec le serveur local.
- La gestion de l'interface tactile.

Le choix définitif du contrôleur et de son écran sera documenté après validation du matériel.

### 3.2. Instrumentation

L'instrumentation doit permettre de surveiller les conditions environnementales de l'armoire.

Les grandeurs à mesurer sont notamment :
- Température ambiante.
- Humidité relative.
- Concentration en CO₂.
- Température du substrat ou des surfaces chauffantes, si nécessaire.

L'emplacement des capteurs sera défini en fonction de la configuration de l'armoire et des zones de culture.

### 3.3. Actionneurs

Les équipements pilotés par le système comprennent :
- Le chauffage soufflant.
- Le tapis chauffant.
- Les ventilateurs.
- L'éclairage.

Le contrôleur ne pilote pas directement les équipements alimentés sur le secteur. Des interfaces de puissance adaptées, isolées et correctement dimensionnées seront nécessaires entre l'électronique basse tension et les circuits électriques existants.

### 3.4. Alimentation

L'architecture d'alimentation devra distinguer :
- L'alimentation du contrôleur.
- L'alimentation des capteurs.
- Les éventuelles alimentations des interfaces de commande.
- Les circuits de puissance des équipements.

Les tensions, intensités et protections seront documentées après sélection des composants.

## 4. Interfaces de communication

Les interfaces utilisées par les composants sont recensées dans le tableau suivant.

Ce tableau est généré automatiquement à partir de `hardware/bom/components.csv`.

<!-- INTERFACES:START -->
| Composant | Interface | Fonction | Affectation des broches |
| --- | --- | --- | --- |
| Carte contr�leur | GPIO / I�C | Contr�leur principal et �cran tactile | Non |
| Capteur temp�rature / humidit� | I�C | Mesure environnementale | Oui |
| Capteur CO2 | Mesure concentration CO2 |  | Non |
| Sonde temp�rature substrat Etage 1 | MAX 31865+PT100 | Mesure temp�rature substrat 1, 1/3 du lot car il comprend 3 kits (PT100 et traitement d�acquisition) | Oui |
| Sonde temp�rature substrat Etage 2 | MAX 31865+PT100 | Mesure temp�rature substrat 2, 1/3 du lot car il comprend 3 kits (PT100 et traitement d�acquisition) | Oui |
| Sonde temp�rature substrat Etage 3 | MAX 31865+PT100 | Mesure temp�rature substrat 3, 1/3 du lot car il comprend 3 kits (PT100 et traitement d�acquisition) | Oui |
| Extension d�interface MCP23017 | I2C | Permet d�ajouter des GPIO notamment pour les relais | Oui |
| Module Relais 5V DC 8 modules | GPIO | Piloter les actionneurs | Oui |
| Alimentation basse tension (5a) | DC | Alimentation �lectronique 60w 5V | Non |
| Chauffage soufflant (1) | Relais | Chauffage de l'armoire | Non |
| Tapis chauffants(4) | Relais | Chauffage du substrat | Non |
| Eclairages(5) | Relais | Eclairage de l�armoire | Non |
| Humidificateur (1) | Relais | Humidficateur si elle est trop seche | Non |
| Ventilateur de l�armoire | Relais | Faire circuler l�air dans l�armoire | Non |
<!-- INTERFACES:END -->

Les principales interfaces envisagées sont :

| Interface | Utilisation | Observations |
|---|---|---|
| GPIO | Entrées et sorties numériques | Lecture et commande |
| I²C | Capteurs environnementaux | Bus partagé, adresses à vérifier |
| SPI | Périphériques nécessitant un débit supérieur | Selon contrôleur et écran |
| UART | Communication série | Selon les équipements |
| 1-Wire | Sondes de température | Résistance de pull-up nécessaire |
| Wi-Fi | Communication avec le serveur local | Réseau local |

Les interfaces réellement utilisées seront précisées après validation du contrôleur et des composants.

## 5. Affectation des broches (GPIO)

Les affectations de broches sont maintenues dans :

`hardware/bom/pin_assignments.csv`

Ce fichier permet de documenter les raccordements entre les composants et le contrôleur.

Il peut contenir plusieurs lignes pour un même composant lorsque celui-ci utilise plusieurs signaux ou broches.

Le tableau ci-dessous est généré automatiquement à partir de ce fichier.

<!-- PINS:START -->
| ID composant | Composant | Signal | GPIO | Interface | Direction | Statut | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CTRL-01 | Carte contrôleur | SPI_SCK | GPIO10 | SPI | Sortie | Affecté | Horloge commune aux 3 MAX31865 |
| CTRL-01 | Carte contrôleur | SPI_MOSI | GPIO11 | SPI | Sortie | Affecté | Données ESP32 vers les 3 MAX31865 |
| CTRL-01 | Carte contrôleur | SPI_MISO | GPIO12 | SPI | Entrée | Affecté | Données des 3 MAX31865 vers ESP32 |
| CTRL-01 | Carte contrôleur | GPIO_RESERVE | GPIO13 | GPIO | Entrée/Sortie | Réservé | GPIO disponible pour une évolution |
| CTRL-01 | Carte contrôleur | I2C_SDA | GPIO14 | I2C | Bidirectionnel | Affecté | Bus I2C partagé |
| CTRL-01 | Carte contrôleur | I2C_SCL | GPIO21 | I2C | Sortie | Affecté | Horloge du bus I2C partagé |
| SEN-01 | Capteur température / humidité | SDA | GPIO14 | I2C | Bidirectionnel | Affecté | Adresse I2C 0x44 |
| SEN-01 | Capteur température / humidité | SCL | GPIO21 | I2C | Entrée | Affecté | Adresse I2C 0x44 |
| SEN-02 | Capteur CO2 | SDA | GPIO14 | I2C | Bidirectionnel | Affecté | Adresse I2C 0x62 |
| SEN-02 | Capteur CO2 | SCL | GPIO21 | I2C | Entrée | Affecté | Adresse I2C 0x62 |
| SEN-03 | Sonde température substrat Etage 1 | SCK | GPIO10 | SPI | Entrée | Affecté | MAX31865 étage 1, bus SPI partagé |
| SEN-03 | Sonde température substrat Etage 1 | MOSI | GPIO11 | SPI | Entrée | Affecté | MAX31865 étage 1, bus SPI partagé |
| SEN-03 | Sonde température substrat Etage 1 | MISO | GPIO12 | SPI | Sortie | Affecté | MAX31865 étage 1, bus SPI partagé |
| SEN-03 | Sonde température substrat Etage 1 | CS | GPA0 | SPI via MCP23017 | Entrée | À valider | Sélection MAX31865 étage 1, actif LOW |
| SEN-04 | Sonde température substrat Etage 2 | SCK | GPIO10 | SPI | Entrée | Affecté | MAX31865 étage 2, bus SPI partagé |
| SEN-04 | Sonde température substrat Etage 2 | MOSI | GPIO11 | SPI | Entrée | Affecté | MAX31865 étage 2, bus SPI partagé |
| SEN-04 | Sonde température substrat Etage 2 | MISO | GPIO12 | SPI | Sortie | Affecté | MAX31865 étage 2, bus SPI partagé |
| SEN-04 | Sonde température substrat Etage 2 | CS | GPA1 | SPI via MCP23017 | Entrée | À valider | Sélection MAX31865 étage 2, actif LOW |
| SEN-05 | Sonde température substrat Etage 3 | SCK | GPIO10 | SPI | Entrée | Affecté | MAX31865 étage 3, bus SPI partagé |
| SEN-05 | Sonde température substrat Etage 3 | MOSI | GPIO11 | SPI | Entrée | Affecté | MAX31865 étage 3, bus SPI partagé |
| SEN-05 | Sonde température substrat Etage 3 | MISO | GPIO12 | SPI | Sortie | Affecté | MAX31865 étage 3, bus SPI partagé |
| SEN-05 | Sonde température substrat Etage 3 | CS | GPA2 | SPI via MCP23017 | Entrée | À valider | Sélection MAX31865 étage 3, actif LOW |
| EXT-01 | Extension d'interface MCP23017 | SDA | GPIO14 | I2C | Bidirectionnel | Affecté | Adresse I2C 0x20 |
| EXT-01 | Extension d'interface MCP23017 | SCL | GPIO21 | I2C | Entrée | Affecté | Horloge du bus I2C |
| EXT-01 | Extension d'interface MCP23017 | GPA0 | GPA0 | GPIO | Sortie | Affecté | CS MAX31865 étage 1 |
| EXT-01 | Extension d'interface MCP23017 | GPA1 | GPA1 | GPIO | Sortie | Affecté | CS MAX31865 étage 2 |
| EXT-01 | Extension d'interface MCP23017 | GPA2 | GPA2 | GPIO | Sortie | Affecté | CS MAX31865 étage 3 |
| EXT-01 | Extension d'interface MCP23017 | GPB0 | GPB0 | GPIO | Sortie | À valider | Commande relais K1 chauffage soufflant |
| EXT-01 | Extension d'interface MCP23017 | GPB1 | GPB1 | GPIO | Sortie | À valider | Commande relais K2 tapis chauffants |
| EXT-01 | Extension d'interface MCP23017 | GPB2 | GPB2 | GPIO | Sortie | À valider | Commande relais K3 éclairages |
| EXT-01 | Extension d'interface MCP23017 | GPB3 | GPB3 | GPIO | Sortie | À valider | Commande relais K4 humidificateur |
| EXT-01 | Extension d'interface MCP23017 | GPB4 | GPB4 | GPIO | Sortie | À valider | Commande relais K5 ventilateur |
| EXT-01 | Extension d'interface MCP23017 | GPB5 | GPB5 | GPIO | Sortie | Réservé | Sortie disponible |
| EXT-01 | Extension d'interface MCP23017 | GPB6 | GPB6 | GPIO | Sortie | Réservé | Sortie disponible |
| EXT-01 | Extension d'interface MCP23017 | GPB7 | GPB7 | GPIO | Sortie | Réservé | Sortie disponible |
| EXT-01 | Extension d'interface MCP23017 | GPA3-GPA7 | GPA3-GPA7 | GPIO | Sortie | Réservé | Sorties disponibles |
| REL-01 | Module Relais 5V DC 8 modules | IN1 | GPB0 | GPIO via interface adaptation | Entrée | À valider | Relais K1 chauffage soufflant |
| REL-01 | Module Relais 5V DC 8 modules | IN2 | GPB1 | GPIO via interface adaptation | Entrée | À valider | Relais K2 tapis chauffants |
| REL-01 | Module Relais 5V DC 8 modules | IN3 | GPB2 | GPIO via interface adaptation | Entrée | À valider | Relais K3 éclairages |
| REL-01 | Module Relais 5V DC 8 modules | IN4 | GPB3 | GPIO via interface adaptation | Entrée | À valider | Relais K4 humidificateur |
| REL-01 | Module Relais 5V DC 8 modules | IN5 | GPB4 | GPIO via interface adaptation | Entrée | À valider | Relais K5 ventilateur |
| REL-01 | Module Relais 5V DC 8 modules | IN6 | Non connecté | GPIO | Entrée | Réservé | Relais disponible |
| REL-01 | Module Relais 5V DC 8 modules | IN7 | Non connecté | GPIO | Entrée | Réservé | Relais disponible |
| REL-01 | Module Relais 5V DC 8 modules | IN8 | Non connecté | GPIO | Entrée | Réservé | Relais disponible |
| ACT-01 | Chauffage soufflant | Commande | K1 / IN1 | Relais | Entrée | À valider | Pilotage par relais K1 |
| ACT-02 | Tapis chauffants | Commande | K2 / IN2 | Relais | Entrée | À valider | Commande groupée des 4 tapis |
| ACT-03 | Eclairages | Commande | K3 / IN3 | Relais | Entrée | À valider | Commande groupée des 5 éclairages |
| ACT-04 | Humidificateur | Commande | K4 / IN4 | Relais | Entrée | À valider | Pilotage par relais K4 |
| ACT-05 | Ventilateur de l'armoire | Commande | K5 / IN5 | Relais | Entrée | À valider | Pilotage par relais K5 |
<!-- PINS:END -->

### 5.1. Règles d'affectation

L'affectation des broches doit tenir compte :
- Des broches déjà utilisées par l'écran et les périphériques intégrés.
- Des fonctions réservées par le contrôleur.
- Des contraintes électriques des entrées et sorties.
- Des éventuelles limitations propres à la carte ESP32.
- Des besoins d'extension futurs.

Les affectations ne seront considérées comme validées qu'après vérification du brochage constructeur et essais matériels.

## 6. Schémas et documentation technique

Les documents techniques associés au matériel sont organisés dans les répertoires suivants :

| Répertoire | Contenu |
|---|---|
| `hardware/bom/` | Nomenclature et affectations de broches |
| `hardware/datasheets/` | Fiches techniques constructeurs |
| `hardware/schematics/` | Schémas électroniques |
| `hardware/wiring/` | Plans de câblage et raccordements |
| `hardware/pcb/` | Fichiers de conception des circuits imprimés |

Chaque composant retenu devra, dans la mesure du possible, être associé à sa fiche technique constructeur.

Les schémas devront permettre d'identifier clairement :
- Les alimentations et leurs tensions.
- Les connexions entre le contrôleur et les capteurs.
- Les interfaces de commande des actionneurs.
- Les protections et dispositifs d'isolation.
- Les borniers et connecteurs utilisés.

## 7. Sécurité électrique

Les circuits basse tension de commande et les circuits de puissance doivent être clairement séparés.

Les interfaces de commande devront être adaptées aux caractéristiques électriques des équipements pilotés.

Les principes suivants devront être respectés :
- Isolation électrique entre la logique de commande et les circuits secteur.
- Dimensionnement adapté des relais, contacteurs ou SSR.
- Protection contre les surintensités.
- Prévention des échauffements et des courts-circuits.
- Maintien d'un fonctionnement sûr en cas de perte de communication ou de défaillance du contrôleur.

Toute intervention sur les circuits secteur doit respecter les règles de sécurité électrique applicables.

## 8. Processus de mise à jour documentaire

La documentation matérielle est alimentée par deux fichiers CSV :

| Fichier | Rôle |
|---|---|
| `hardware/bom/components.csv` | Inventaire des composants et définition des besoins d'affectation |
| `hardware/bom/pin_assignments.csv` | Affectations des signaux et broches du contrôleur |

Le script `scripts/generate_hardware.py` assure la synchronisation et la génération des tableaux.

### Procédure de mise à jour

1. Ajouter ou modifier les composants dans `components.csv`.
2. Indiquer si une affectation de broches est nécessaire.
3. Exécuter le script de génération.
4. Vérifier les nouvelles lignes créées dans `pin_assignments.csv`.
5. Compléter les signaux et les affectations GPIO.
6. Relancer le script pour actualiser les tableaux de ce document.

Commande à exécuter depuis la racine du projet :

```powershell
python scripts/generate_hardware.py
```

Les affectations déjà renseignées ne doivent pas être écrasées lors de la synchronisation.

## 9. Points à définir

- [ ] Valider le contrôleur et l'écran tactile.
- [ ] Finaliser la nomenclature des composants.
- [ ] Déterminer le nombre et l'emplacement des capteurs.
- [ ] Définir l'architecture d'alimentation basse tension.
- [ ] Définir les interfaces de commande des équipements.
- [ ] Établir l'affectation définitive des GPIO.
- [ ] Réaliser les schémas électroniques.
- [ ] Réaliser les plans de câblage.
- [ ] Valider l'intégration matérielle complète.

