# 🤖 TurtleBot3 Line Follower - Environnement Urbain Réaliste

Projet de robotique : Robot suiveur de ligne avec ROS 2, Gazebo et OpenCV.

## 📋 Description

Ce projet implémente un robot TurtleBot3 capable de :
- ✅ Suivre une ligne blanche/jaune sur une route
- ✅ Évoluer dans un environnement urbain réaliste (arbres, bâtiments, véhicules)
- ✅ Détecter et gérer la perte de ligne
- ✅ Fonctionner avec différentes trajectoires (droite, virages, zigzag)

## 🛠️ Technologies utilisées

- **ROS 2 Humble**
- **Gazebo 11**
- **Python 3**
- **OpenCV** (cv2, cv_bridge)
- **TurtleBot3 Waffle Pi**

## 📂 Structure du projet
```
turtlebot3_ws/
├── src/
│   ├── line_follower/              # Package principal
│   │   ├── line_follower/
│   │   │   └── line_follower_node.py
│   │   ├── setup.py
│   │   └── package.xml
│   └── turtlebot3_simulations/
│       └── turtlebot3_gazebo/
│           └── launch/
│               ├── turtlebot3_line_world.launch.py
│               ├── turtlebot3_city_road.launch.py
│               ├── turtlebot3_advanced_line.launch.py
│               └── turtlebot3_zigzag.launch.py
└── my_line_follower_world/
    └── worlds/
        ├── line_world.world
        ├── city_road_world.world
        ├── advanced_line_world.world
        └── zigzag_world.world
```

## 🚀 Installation

### Prérequis
- Ubuntu 22.04
- ROS 2 Humble
- Gazebo 11

### Installation des dépendances
```bash
sudo apt update
sudo apt install ros-humble-turtlebot3-gazebo
sudo apt install ros-humble-image-view
sudo apt install python3-opencv
pip install numpy==1.24.3
```

### Cloner et compiler le projet
```bash
cd ~
git clone https://github.com/VOTRE_USERNAME/turtlebot3-line-follower.git turtlebot3_ws
cd ~/turtlebot3_ws
colcon build --symlink-install
source install/setup.bash
```

## 🎮 Utilisation

### 1. Monde simple (ligne droite)
```bash
# Terminal 1 - Lancer Gazebo
export TURTLEBOT3_MODEL=waffle_pi
ros2 launch turtlebot3_gazebo turtlebot3_line_world.launch.py

# Terminal 2 - Lancer le suiveur de ligne
source ~/turtlebot3_ws/install/setup.bash
ros2 run line_follower line_follower_node
```

### 2. Environnement urbain réaliste
```bash
# Terminal 1
export TURTLEBOT3_MODEL=waffle_pi
ros2 launch turtlebot3_gazebo turtlebot3_city_road.launch.py

# Terminal 2
ros2 run line_follower line_follower_node
```

### 3. Circuit avec virages
```bash
export TURTLEBOT3_MODEL=waffle_pi
ros2 launch turtlebot3_gazebo turtlebot3_advanced_line.launch.py
```

### 4. Trajectoire en zigzag
```bash
export TURTLEBOT3_MODEL=waffle_pi
ros2 launch turtlebot3_gazebo turtlebot3_zigzag.launch.py
```

## 🎯 Fonctionnalités

### Détection de ligne
- Conversion HSV pour détecter lignes blanches et jaunes
- ROI (Region of Interest) sur le bas de l'image
- Calcul du centre de masse avec les moments d'image

### Contrôle du robot
- Vitesse linéaire : 0.8 m/s
- Contrôle proportionnel pour la rotation
- Gestion de la perte de ligne en 3 phases :
  1. Inertie (0-10 frames)
  2. Recherche rotative (10-30 frames)
  3. Arrêt complet (30+ frames)

## 📊 Paramètres ajustables

Dans `line_follower_node.py` :
```python
# Vitesse
twist.linear.x = 0.8  # Vitesse linéaire (m/s)
twist.angular.z = -float(error) / 250.0  # Gain rotation

# Seuils de détection
lower_white = np.array([0, 0, 150])
upper_white = np.array([180, 50, 255])
lower_yellow = np.array([20, 100, 100])
upper_yellow = np.array([30, 255, 255])
