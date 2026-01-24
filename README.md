# 🤖 Robot PWM - Système de Contrôle Robotique avec STM32F4 et FreeRTOS


**Un système embarqué avancé pour le contrôle robotique avec acquisition de données multi-capteurs et communication sans fil**

[Caractéristiques](#-caractéristiques) • [Architecture](#-architecture) • [Installation](#-installation) • [Utilisation](#-utilisation) • [Documentation](#-documentation)

</div>

---

## 📋 Table des Matières

- [À Propos](#-à-propos)
- [Caractéristiques](#-caractéristiques)
- [Architecture](#-architecture)
- [Matériel Requis](#-matériel-requis)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Utilisation](#-utilisation)
- [Structure du Projet](#-structure-du-projet)
- [Documentation Technique](#-documentation-technique)
- [Contribution](#-contribution)
- [Licence](#-licence)

---

## 🎯 À Propos

Ce projet implémente un système de contrôle robotique complet basé sur la carte **STM32F4 Discovery**, utilisant le système d'exploitation temps réel **FreeRTOS** pour gérer plusieurs tâches simultanées. Le système permet le contrôle de moteurs via PWM, l'acquisition de données multi-capteurs (ADC), la mesure de température via I2C, et la communication bidirectionnelle via UART pour le contrôle à distance.

### Objectifs du Projet

- Contrôle précis de moteurs via modulation PWM
- Acquisition multi-canal de données analogiques
- Monitoring de température en temps réel
- Communication UART pour contrôle à distance
- Architecture multitâche robuste avec FreeRTOS

---

## ✨ Caractéristiques

### 🎮 Contrôle Robotique
- **Contrôle PWM** : Modulation de largeur d'impulsion pour contrôle de vitesse variable
- **Direction** : Support complet des mouvements (Avant, Arrière, Gauche, Droite, Stop)
- **4 Moteurs** : Contrôle indépendant de 4 moteurs via TIM4

### 📊 Acquisition de Données
- **3 Canaux ADC** : Acquisition simultanée sur les canaux 4,5 et 6
- **Déclenchement Timer** : Échantillonnage périodique via TIM2 (toutes les 15 secondes)
- **Mode Scan** : Conversion multi-canal optimisée

### 🌡️ Capteur de Température
- **DS1621** : Capteur de température numérique I2C
- **Précision** : Résolution 0.5°C
- **Intégration** : Communication I2C sur PB8 (SCL) et PB9 (SDA)

### 📡 Communication
- **UART** : Communication série bidirectionnelle (USART2, 9600 bauds)
- **Commandes** : Réception de commandes texte (AVANCE, RECULE, GAUCHE, DROITE, STOP)
- **Télémétrie** : Envoi automatique des données capteurs

### ⚙️ Système Temps Réel
- **FreeRTOS** : Système d'exploitation temps réel pour multitâche
- **7 Tâches** : Architecture modulaire avec gestion des priorités
- **Queues & Sémaphores** : Communication inter-tâches sécurisée

---

## 🏗️ Architecture

### Architecture Logicielle

```
┌─────────────────────────────────────────────────────────────┐
│                    STM32F4 Discovery                        │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              FreeRTOS Scheduler                       │  │
│  │                                                       │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐           │  │
│  │  │ ADC Task  │  │ ADC Task │  │ ADC Task │           │  │
│  │  │   CH1     │  │   CH2    │  │   CH3    │           │  │
│  │  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘           │  │
│  │        │              │              │                 │  │
│  │        └──────────────┼──────────────┘                 │  │
│  │                       │                                │  │
│  │              ┌────────▼────────┐                       │  │
│  │              │  Receive Data   │                       │  │
│  │              │     Task        │                       │  │
│  │              └────────┬────────┘                       │  │
│  │                       │                                │  │
│  │              ┌────────▼────────┐                       │  │
│  │              │ Send to Phone   │                       │  │
│  │              │     Task        │                       │  │
│  │              └─────────────────┘                       │  │
│  │                                                       │  │
│  │  ┌──────────────────┐  ┌──────────────────┐         │  │
│  │  │ Receive Command  │  │  Stop Robot      │         │  │
│  │  │     Task         │  │     Task         │         │  │
│  │  └──────────────────┘  └──────────────────┘         │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │   ADC    │  │   UART   │  │   PWM    │  │   I2C    │  │
│  │  (TIM2)  │  │ (USART2) │  │  (TIM4)  │  │  (I2C1)  │  │
│  └────────┴──────────────┴──────────────┴──────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Flux de Données

1. **Acquisition** : TIM2 déclenche l'ADC → 3 canaux convertis → Interruption ADC
2. **Traitement** : Les tâches ADC envoient les valeurs dans une queue
3. **Agrégation** : La tâche `Receive_Data` collecte 3 valeurs + température
4. **Transmission** : La tâche `Send_to_Smartphone` formate et envoie via UART
5. **Commande** : UART reçoit les commandes → Queue → Tâche de contrôle moteur

### Périphériques Utilisés

| Périphérique | Fonction | Configuration |
|-------------|----------|--------------|
| **TIM2** | Déclenchement ADC | PSC=8399, ARR=149999 (15s) |
| **TIM4** | PWM Moteurs | 4 canaux (PD12-PD15), 1kHz |
| **ADC1** | Acquisition analogique | 3 canaux (PA4, PA5, PA6), 12 bits |
| **USART2** | Communication série | 9600 bauds, PA2/PA3 |
| **I2C1** | Capteur température | 100 kHz, PB8/PB9 |
| **EXTI0** | Interruption externe | PA0, front montant |

---

## 🔧 Matériel Requis

### Composants Principaux
- **Carte de développement** : STM32F4 Discovery (STM32F407VG)
- **Capteur de température** : DS1621 (I2C)
- **Moteurs** : 4 moteurs DC avec drivers
- **Capteurs analogiques** : 3 potentiometers connectés aux canaux ADC
- **Module de communication** : Module Bluetooth (optionnel pour smartphone)

### Connexions

#### Moteurs (GPIOD)
- **PD12** : PWM Moteur 1 (CH1 TIM4)
- **PD13** : PWM Moteur 2 (CH2 TIM4)
- **PD14** : PWM Moteur 3 (CH3 TIM4)
- **PD15** : PWM Moteur 4 (CH4 TIM4)
- **PD0-PD3** : Direction des moteurs

#### ADC (GPIOA)
- **PA4** : Canal ADC1_IN4
- **PA5** : Canal ADC1_IN5
- **PA6** : Canal ADC1_IN6

#### UART (GPIOA)
- **PA2** : USART2_TX
- **PA3** : USART2_RX

#### I2C (GPIOB)
- **PB8** : I2C1_SCL
- **PB9** : I2C1_SDA

#### Interruption
- **PA0** : EXTI0 (déclenchement)

---

## 📦 Installation

### Prérequis

1. **IDE** : Keil MDK-ARM (µVision 5)
2. **Pack STM32** : STM32F4xx Device Family Pack
3. **FreeRTOS** : Version 7.5.2 
4. **Programmeur** : ST-Link (intégré sur STM32F4 Discovery)

### Étapes d'Installation

1. **Cloner le dépôt**
   ```bash
   git clone https://github.com/votre-username/robot_pwm.git
   cd robot_pwm
   ```

2. **Ouvrir le projet**
   - Ouvrir `rc_robot/MDK-ARM/STM32F4-Discovery-rc_robot-freertos.uvprojx` dans Keil µVision

3. **Compiler le projet**
   - Sélectionner la configuration de build
   - Cliquer sur "Build"

4. **Programmer la carte**
   - Connecter la carte STM32F4 Discovery via USB
   - Cliquer sur "Download"
   - Vérifier que le firmware est chargé avec succès


---

## ⚙️ Configuration

### Paramètres Système

- **Fréquence CPU** : 84 MHz (APB1: 42 MHz, APB2: 84 MHz)
- **Fréquence Système** : 168 MHz (HSE 8 MHz → PLL)
- **Priorités FreeRTOS** : 4 niveaux (1-4, 4 = plus haute priorité)

### Configuration PWM

```c
TIM4->PSC = 84-1;      // Prescaler pour 1 MHz
TIM4->ARR = 1000-1;    // Période 1 ms → 1 kHz PWM
// Vitesse : CCRx = 0-1000 (0-100%)
```

### Configuration ADC

```c
// Échantillonnage toutes les 15 secondes
TIM2->PSC = 8399;      // 10 kHz
TIM2->ARR = 149999;    // 15 secondes
// Résolution : 12 bits (0-4095)
```

### Configuration UART

```c
USART2->BRR = (SystemCoreClock/4)/9600;  // 9600 bauds
```

---

## 🚀 Utilisation

### Commandes Robot

Envoyer les commandes suivantes via UART (terminaison `\n` ou `\r\n`) :

| Commande | Action | Description |
|----------|--------|-------------|
| `AVANCE` | Avancer | Les 2 moteurs avant activés |
| `RECULE` | Reculer | Les 2 moteurs arrière activés |
| `GAUCHE` | Tourner à gauche | Moteur gauche activé |
| `DROITE` | Tourner à droite | Moteur droit activé |
| `STOP` | Arrêter | Tous les moteurs arrêtés |




## 📁 Structure du Projet

```
 rc_robot/                          # Projet principal robot
    ├── main.c                         # Code principal
    ├── FreeRTOS/                      # FreeRTOS config
    ├── CMSIS/                         # CMSIS Core
    ├── STM32F4xx_StdPeriph_Driver/    # Drivers STM32
    ├── STM32F4_Discovery/             # Utilitaires Discovery
    ├── startup/                       # Fichiers de démarrage
    └── MDK-ARM/                       # Projet Keil
        └── *.uvprojx                  # Fichier projet Keil
```

### Fichiers Clés

- **`rc_robot/main.c`** : Code principal avec toutes les tâches FreeRTOS
- **`FreeRTOS/FreeRTOSConfig.h`** : Configuration FreeRTOS


---

## 📚 Documentation Technique

### Tâches FreeRTOS

| Tâche | Priorité | Fonction | Période |
|-------|----------|----------|---------|
| `vTask_ADC_CH1` | 1 | Lecture canal ADC 1 | 1 seconde |
| `vTask_ADC_CH2` | 1 | Lecture canal ADC 2 | 1 seconde |
| `vTask_ADC_CH3` | 1 | Lecture canal ADC 3 | 1 seconde |
| `vTask_Receive_Data` | 2 | Agrégation données + température | Événement |
| `vTask_Send_To_Smartphone` | 2 | Envoi données UART | Événement |
| `TASK_RECEIVE_COMMAND` | 3 | Traitement commandes UART | Événement |
| `TASK_STOP_ROBOT` | 4 | Arrêt d'urgence | Événement |

### Queues et Sémaphores

- **`ADC_Queue`** : Queue pour valeurs ADC (taille: 3)
- **`Buffer_Queue`** : Queue pour buffer complet (taille: 1, 4 uint16_t)
- **`QUEUE_REC_CMD`** : Queue pour commandes UART (taille: 5)
- **`SEM_STOP`** : Sémaphore binaire pour arrêt d'urgence

### Interruptions

- **`ADC_IRQHandler`** : Gestion conversion ADC (EOC)
- **`USART2_IRQHandler`** : Réception caractères UART
- **`EXTI0_IRQHandler`** : Déclenchement TIM2 (démarrage acquisition)

### Fonctions Principales

#### Contrôle Moteurs
```c
void Motor_Set(RobotCmd_t cmd, uint32_t speed);
```
Contrôle les moteurs selon la commande et la vitesse PWM.

#### Acquisition Température
```c
float I2C_ReadTemperature(void);
```
Lit la température depuis le DS1621 via I2C.

#### Communication UART
```c
void USART2_SendString(char *s);
```
Envoie une chaîne de caractères via USART2.

---

## 🙏 Remerciements

- **STMicroelectronics** pour les outils et la documentation STM32
- **FreeRTOS** pour le système d'exploitation temps réel
- La communauté open-source pour le support et les ressources

---

**Fait avec ❤️ pour la robotique embarquée**

