# Seedling Cabinet

**Contrôleur intelligent d'armoire à semis | ESP32, surveillance environnementale, automatisation et supervision locale.**

## Description

Seedling Cabinet est un projet open source visant à concevoir un système intelligent de surveillance et de pilotage d'une armoire à semis.

L'objectif est de maîtriser les conditions environnementales nécessaires au développement des semis grâce à un système d'instrumentation, d'automatisation et de supervision.

Le projet s'appuie sur un microcontrôleur ESP32 pour assurer l'acquisition des mesures, le traitement des données et le pilotage des équipements.

## Composants

La nomenclature des composants est maintenue dans `hardware/bom/components.csv`. Le tableau ci-dessous est généré automatiquement par le script `scripts/generate_hardware.py`.

<!-- BOM:START -->
| ID | Composant | Fabricant | Référence | Quantité | Statut |
| --- | --- | --- | --- | --- | --- |
| CTRL-01 | Carte contrôleur | Espressif | WT32-SC01 Plus | 1 | Acheté |
| SEN-01 | Capteur température / humidité | Sensirion | SHT31 | 1 | en stock |
| SEN-02 | Capteur CO2 | Sensirion | SCD40 | 1 | Acheté |
| SEN-03 | Sonde température substrat Etage 1 | YOURRYONG DE | 763312624936 | 1 | Acheté |
| SEN-04 | Sonde température substrat Etage 2 | YOURRYONG DE | 763312624936 | 1 | Acheté |
| SEN-05 | Sonde température substrat Etage 3 | YOURRYONG DE | 763312624936 | 1 | Acheté |
| EXT-01 | Extension d'interface MCP23017 | GERUI | CJMCU-2317 | 1 | Acheté |
| REL-01 | Module Relais 5V DC 8 modules | ELEGOO | FR-EL-SM-005 | 1 | Acheté |
| PWR-01 | Alimentation basse tension (5a) | MEAN WELL | HDR-60-5 | 1 | Acheté |
| ACT-01 | Chauffage soufflant (1) | / | équipement existant | 1 | Installé |
| ACT-02 | Tapis chauffants(4) | / | équipement existant | 1 | Installé |
| ACT-03 | Eclairages(5) | / | équipement existant | 1 | Installé |
| ACT-04 | Humidificateur (1) | / | équipement existant | 1 | Installé |
| ACT-05 | Ventilateur de l'armoire | / | équipement existant | 1 | Installé |
<!-- BOM:END -->

## Matrice de câble

Les affectations de broches sont maintenues dans `hardware/bom/pin_assignments.csv`. Le tableau ci-dessous est généré automatiquement à partir de ce fichier et constitue la référence pour la programmation.

<!-- PINS:START -->
| ID composant | Composant | Signal | GPIO | Interface | Direction | Statut | Remarques |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CTRL-01 | Carte contrôleur | SPI_SCK | GPIO10 | SPI | Sortie | Affecté | Horloge commune aux trois modules MAX31865 |
| CTRL-01 | Carte contrôleur | SPI_MOSI | GPIO11 | SPI | Sortie | Affecté | Données WT32 vers les trois MAX31865 |
| CTRL-01 | Carte contrôleur | SPI_MISO | GPIO12 | SPI | Entrée | Affecté | Données des MAX31865 vers WT32 |
| CTRL-01 | Carte contrôleur | GPIO_RESERVE | GPIO13 | GPIO | Entrée/Sortie | Réservé | Réserve |
| CTRL-01 | Carte contrôleur | I2C_SDA | GPIO14 | I2C | Bidirectionnel | Affecté | Bus I2C partagé |
| CTRL-01 | Carte contrôleur | I2C_SCL | GPIO21 | I2C | Sortie | Affecté | Horloge du bus I2C partagé |
| SEN-01 | Capteur température / humidité | SDA | GPIO14 | I2C | Bidirectionnel | Affecté | Adresse I2C 0x44 |
| SEN-01 | Capteur température / humidité | SCL | GPIO21 | I2C | Entrée | Affecté | Adresse I2C 0x44 |
| SEN-02 | Capteur CO2 | SDA | GPIO14 | I2C | Bidirectionnel | Affecté | Adresse I2C 0x62 |
| SEN-02 | Capteur CO2 | SCL | GPIO21 | I2C | Entrée | Affecté | Adresse I2C 0x62 |
| SEN-03 | Sonde température substrat Etage 1 | SCK | GPIO10 | SPI | Entrée | Affecté | CLK/SCK du module MAX31865 |
| SEN-03 | Sonde température substrat Etage 1 | SDI / MOSI | GPIO11 | SPI | Entrée | Affecté | Données vers le module MAX31865 |
| SEN-03 | Sonde température substrat Etage 1 | SDO / MISO | GPIO12 | SPI | Sortie | Affecté | Données du module MAX31865 |
| SEN-03 | Sonde température substrat Etage 1 | CS | GPA0 | GPIO via MCP23017 | Entrée | Affecté | CS actif à l'état bas |
| SEN-03 | Sonde température substrat Etage 1 | PT100_FIL_1 | F+ | PT100 / borne module | Entrée analogique via MAX31865 | À câbler | Premier conducteur de la PT100 |
| SEN-03 | Sonde température substrat Etage 1 | PT100_FIL_2 | RTD+ | PT100 / borne module | Entrée analogique via MAX31865 | À câbler | Deuxième conducteur |
| SEN-03 | Sonde température substrat Etage 1 | PT100_FIL_3 | RTD- | PT100 / borne module | Entrée analogique via MAX31865 | À câbler | Troisième conducteur |
| SEN-03 | Sonde température substrat Etage 1 | PONT_F-_RTD- | F- ↔ RTD- | Pontage sur module | Liaison | À vérifier | Pour le type de breakout décrit : F- doit être relié à RTD- par le cavalier/pont prévu. Vérifier la sérigraphie et les jumpers du module avant câblage. |
| SEN-03 | Sonde température substrat Etage 1 | CONFIG_3_FILS | FORCE2 ↔ FORCE+ | Configuration interne MAX31865 | Liaison | À vérifier | En mode 3 fils, FORCE2 est relié à FORCE+ côté circuit MAX31865 |
| SEN-04 | Sonde température substrat Etage 2 | SCK | GPIO10 | SPI | Entrée | Affecté | CLK/SCK du module MAX31865 |
| SEN-04 | Sonde température substrat Etage 2 | SDI / MOSI | GPIO11 | SPI | Entrée | Affecté | Données vers le module MAX31865 |
| SEN-04 | Sonde température substrat Etage 2 | SDO / MISO | GPIO12 | SPI | Sortie | Affecté | Données du module MAX31865 |
| SEN-04 | Sonde température substrat Etage 2 | CS | GPA1 | GPIO via MCP23017 | Entrée | Affecté | CS actif à l'état bas |
| SEN-04 | Sonde température substrat Etage 2 | PT100_FIL_1 | F+ | PT100 / borne module | Entrée analogique via MAX31865 | À câbler | Premier conducteur de la PT100 |
| SEN-04 | Sonde température substrat Etage 2 | PT100_FIL_2 | RTD+ | PT100 / borne module | Entrée analogique via MAX31865 | À câbler | Deuxième conducteur |
| SEN-04 | Sonde température substrat Etage 2 | PT100_FIL_3 | RTD- | PT100 / borne module | Entrée analogique via MAX31865 | À câbler | Troisième conducteur |
| SEN-04 | Sonde température substrat Etage 2 | PONT_F-_RTD- | F- ↔ RTD- | Pontage sur module | Liaison | À vérifier | Pour le type de breakout décrit : F- doit être relié à RTD- par le cavalier/pont prévu. Vérifier la sérigraphie et les jumpers du module avant câblage. |
| SEN-04 | Sonde température substrat Etage 2 | CONFIG_3_FILS | FORCE2 ↔ FORCE+ | Configuration interne MAX31865 | Liaison | À vérifier | En mode 3 fils, FORCE2 est relié à FORCE+ côté circuit MAX31865 |
| SEN-05 | Sonde température substrat Etage 3 | SCK | GPIO10 | SPI | Entrée | Affecté | CLK/SCK du module MAX31865 |
| SEN-05 | Sonde température substrat Etage 3 | SDI / MOSI | GPIO11 | SPI | Entrée | Affecté | Données vers le module MAX31865 |
| SEN-05 | Sonde température substrat Etage 3 | SDO / MISO | GPIO12 | SPI | Sortie | Affecté | Données du module MAX31865 |
| SEN-05 | Sonde température substrat Etage 3 | CS | GPA2 | GPIO via MCP23017 | Entrée | Affecté | CS actif à l'état bas |
| SEN-05 | Sonde température substrat Etage 3 | PT100_FIL_1 | F+ | PT100 / borne module | Entrée analogique via MAX31865 | À câbler | Premier conducteur de la PT100 |
| SEN-05 | Sonde température substrat Etage 3 | PT100_FIL_2 | RTD+ | PT100 / borne module | Entrée analogique via MAX31865 | À câbler | Deuxième conducteur |
| SEN-05 | Sonde température substrat Etage 3 | PT100_FIL_3 | RTD- | PT100 / borne module | Entrée analogique via MAX31865 | À câbler | Troisième conducteur |
| SEN-05 | Sonde température substrat Etage 3 | PONT_F-_RTD- | F- ↔ RTD- | Pontage sur module | Liaison | À vérifier | Pour le type de breakout décrit : F- doit être relié à RTD- par le cavalier/pont prévu. Vérifier la sérigraphie et les jumpers du module avant câblage. |
| SEN-05 | Sonde température substrat Etage 3 | CONFIG_3_FILS | FORCE2 ↔ FORCE+ | Configuration interne MAX31865 | Liaison | À vérifier | En mode 3 fils, FORCE2 est relié à FORCE+ côté circuit MAX31865 |
| EXT-01 | Extension d'interface MCP23017 | SDA | GPIO14 | I2C | Bidirectionnel | Affecté | Adresse I2C 0x20 |
| EXT-01 | Extension d'interface MCP23017 | SCL | GPIO21 | I2C | Entrée | Affecté | Bus I2C partagé |
| EXT-01 | Extension d'interface MCP23017 | GPA0 | GPA0 | GPIO | Sortie | Affecté | CS MAX31865 étage 1 |
| EXT-01 | Extension d'interface MCP23017 | GPA1 | GPA1 | GPIO | Sortie | Affecté | CS MAX31865 étage 2 |
| EXT-01 | Extension d'interface MCP23017 | GPA2 | GPA2 | GPIO | Sortie | Affecté | CS MAX31865 étage 3 |
| EXT-01 | Extension d'interface MCP23017 | GPB0 | GPB0 | GPIO | Sortie | À valider | Commande relais K1 via adaptation électrique |
| EXT-01 | Extension d'interface MCP23017 | GPB1 | GPB1 | GPIO | Sortie | À valider | Commande relais K2 via adaptation électrique |
| EXT-01 | Extension d'interface MCP23017 | GPB2 | GPB2 | GPIO | Sortie | À valider | Commande relais K3 via adaptation électrique |
| EXT-01 | Extension d'interface MCP23017 | GPB3 | GPB3 | GPIO | Sortie | À valider | Commande relais K4 via adaptation électrique |
| EXT-01 | Extension d'interface MCP23017 | GPB4 | GPB4 | GPIO | Sortie | À valider | Commande relais K5 via adaptation électrique |
| EXT-01 | Extension d'interface MCP23017 | GPB5 | GPB5 | GPIO | Sortie | Réservé | Sortie disponible |
| EXT-01 | Extension d'interface MCP23017 | GPB6 | GPB6 | GPIO | Sortie | Réservé | Sortie disponible |
| EXT-01 | Extension d'interface MCP23017 | GPB7 | GPB7 | GPIO | Sortie | Réservé | Sortie disponible |
| EXT-01 | Extension d'interface MCP23017 | GPA3 | GPA3 | GPIO | Sortie | Réservé | Sortie disponible |
| EXT-01 | Extension d'interface MCP23017 | GPA4 | GPA4 | GPIO | Sortie | Réservé | Sortie disponible |
| EXT-01 | Extension d'interface MCP23017 | GPA5 | GPA5 | GPIO | Sortie | Réservé | Sortie disponible |
| EXT-01 | Extension d'interface MCP23017 | GPA6 | GPA6 | GPIO | Sortie | Réservé | Sortie disponible |
| EXT-01 | Extension d'interface MCP23017 | GPA7 | GPA7 | GPIO | Sortie | Réservé | Sortie disponible |
| REL-01 | Module relais 5 V 8 voies | IN1 | GPB0 | GPIO via interface d'adaptation | Entrée | À valider | Commande K1 – Chauffage soufflant |
| REL-01 | Module relais 5 V 8 voies | IN2 | GPB1 | GPIO via interface d'adaptation | Entrée | À valider | Commande K2 – Tapis chauffants |
| REL-01 | Module relais 5 V 8 voies | IN3 | GPB2 | GPIO via interface d'adaptation | Entrée | À valider | Commande K3 – Éclairages |
| REL-01 | Module relais 5 V 8 voies | IN4 | GPB3 | GPIO via interface d'adaptation | Entrée | À valider | Commande K4 – Humidificateur |
| REL-01 | Module relais 5 V 8 voies | IN5 | GPB4 | GPIO via interface d'adaptation | Entrée | À valider | Commande K5 – Ventilateur de l'armoire |
| REL-01 | Module relais 5 V 8 voies | IN6 | Non connecté | GPIO | Entrée | Réservé | Relais disponible	 non câblé |
| REL-01 | Module relais 5 V 8 voies | IN7 | Non connecté | GPIO | Entrée | Réservé | Relais disponible	 non câblé |
| REL-01 | Module relais 5 V 8 voies | IN8 | Non connecté | GPIO | Entrée | Réservé | Relais disponible	 non câblé |
| ACT-01 | Chauffage soufflant | Commande | K1 / IN1 | Relais | Commande | À valider | Pilotage par relais K1 |
| ACT-02 | Tapis chauffants | Commande | K2 / IN2 | Relais | Commande | À valider | Commande groupée des quatre tapis |
| ACT-03 | Éclairages | Commande | K3 / IN3 | Relais | Commande | À valider | Commande groupée des cinq éclairages |
| ACT-04 | Humidificateur | Commande | K4 / IN4 | Relais | Commande | À valider | Pilotage par relais K4 |
| ACT-05 | Ventilateur de l'armoire | Commande | K5 / IN5 | Relais | Commande | À valider | Pilotage par relais K5 |
<!-- PINS:END -->

## Datasheets

| Composant | Référence | Lien |
| --- | --- | --- |
| WT32-SC01 Plus | WT32-SC01 | [Datasheet PDF](docs/datasheets/WT32-SC01.pdf) |
| SHT31 | SHT31 | [Datasheet PDF](docs/datasheets/SHT31%20Datasheet.pdf) |
| SCD40 | SCD40/SCD41 | [Datasheet PDF](docs/datasheets/CD_DS_SCD40_SCD41_Datasheet_D1.pdf) |
| MAX31865 | MAX31865 | [Datasheet PDF](docs/datasheets/MAX31865%20Datasheet.pdf) |
| MCP23017 | CJMCU-2317 | [Datasheet PDF](docs/datasheets/MCP23017%20Datasheet.pdf) |
| HDR-60-5 | HDR-60-5 | [Datasheet PDF](docs/datasheets/HDR-60-5.PDF) |

## Schémas et câblage

### Schéma électronique

Le schéma complet du projet est disponible dans :
- [`docs/schematics/Schéma_CCDE_seedling_cabinet.pdf`](docs/schematics/Schéma_CCDE_seedling_cabinet.pdf)

### Plan de câblage

#### Bus I2C (GPIO14/GPIO21)

```
ESP32 WT32-SC01 Plus
├── GPIO14 (SDA) ──────┬─── SHT31 (SEN-01) @ 0x44
│                      ├─── SCD40 (SEN-02) @ 0x62
│                      └─── MCP23017 (EXT-01) @ 0x20
│
└── GPIO21 (SCL) ──────┬─── SHT31 (SEN-01)
                       ├─── SCD40 (SEN-02)
                       └─── MCP23017 (EXT-01)
```

#### Bus SPI (GPIO10, GPIO11, GPIO12)

```
ESP32 WT32-SC01 Plus
├── GPIO10 (SCLK) ─────┬─── MAX31865 Étage 1 (SEN-03)
│                      ├─── MAX31865 Étage 2 (SEN-04)
│                      └─── MAX31865 Étage 3 (SEN-05)
│
├── GPIO11 (MOSI) ─────┬─── MAX31865 Étage 1
│                      ├─── MAX31865 Étage 2
│                      └─── MAX31865 Étage 3
│
└── GPIO12 (MISO) ─────┬─── MAX31865 Étage 1
                       ├─── MAX31865 Étage 2
                       └─── MAX31865 Étage 3

Chip Select via MCP23017:
├── GPA0 ──── MAX31865 Étage 1 (CS)
├── GPA1 ──── MAX31865 Étage 2 (CS)
└── GPA2 ──── MAX31865 Étage 3 (CS)
```

#### Relais (via MCP23017)

```
MCP23017 (EXT-01) @ I2C 0x20
├── GPB0 ──── Relais IN1 ──── ACT-01 : Chauffage soufflant
├── GPB1 ──── Relais IN2 ──── ACT-02 : Tapis chauffants
├── GPB2 ──── Relais IN3 ──── ACT-03 : Éclairages
├── GPB3 ──── Relais IN4 ──── ACT-04 : Humidificateur
└── GPB4 ──── Relais IN5 ──── ACT-05 : Ventilateur de l'armoire
```

#### Sondes de température PT100

```
Chaque sonde PT100 (SEN-03, SEN-04, SEN-05) se connecte à son module MAX31865 correspondant :

PT100 3-fils
├─ Fil 1 (F+)  ──── F+ du module MAX31865
├─ Fil 2 (RTD+) ──── RTD+ du module MAX31865
├─ Fil 3 (RTD-) ──── RTD- du module MAX31865
└─ Cavalier : F- ↔ RTD- sur le module (vérifier la sérigraphie)
```

## Mise à jour

Lorsque vous modifiez les fichiers CSV (`hardware/bom/components.csv` ou `hardware/bom/pin_assignments.csv`), exécutez le script de génération pour mettre à jour ce README :

```bash
python scripts/generate_hardware.py
```

## Documentation additionnelle

- `firmware/` : Code source ESP32
- `media/` : Photographies du projet
