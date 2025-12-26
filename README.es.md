# Asteroids Game 🚀

[![en](https://img.shields.io/badge/lang-en-red.svg)](README.md)
[![es](https://img.shields.io/badge/lang-es-yellow.svg)](README.es.md)

Un clon clásico del juego Asteroids construido con Python y Pygame. Controla una nave espacial, destruye asteroides y sobrevive el mayor tiempo posible.

## 🎮 Descripción

Este proyecto es un juego de asteroides implementado desde cero utilizando programación orientada a objetos. El jugador controla una nave triangular que puede rotar y moverse, disparando proyectiles para destruir asteroides que aparecen desde los bordes de la pantalla.

### Objetivos del Proyecto

- Introducción a proyectos Python multi-archivo
- Práctica con documentación de bibliotecas externas (Pygame)
- Aplicación práctica de programación orientada a objetos
- Gestión de colisiones y física simple de juego

## 📋 Prerrequisitos

- **Python 3.13+** instalado
- **uv** (gestor de proyectos/paquetes Python)
- Acceso a una shell Unix-like (bash, zsh)
- **Para WSL usuarios**: X11 server configurado (WSLg con X11)

## 🛠️ Instalación

### 1. Clonar o navegar al proyecto

```bash
cd asteroids-game
```

### 2. Configurar el entorno virtual

```bash
# Establecer versión de Python
uv python pin 3.13

# Crear entorno virtual
uv venv

# Activar el entorno virtual
source .venv/bin/activate
```

Deberías ver `(asteroids-game)` al inicio de tu prompt de terminal.

### 3. Instalar dependencias

```bash
uv add pygame==2.6.1
```

### 4. Verificar instalación de Pygame

```bash
uv run -m pygame
```

Debería mostrar información sobre la versión de Pygame instalada.

## 🎯 Cómo Jugar

### Ejecutar el juego

```bash
uv run main.py
```

### Controles

- **W**: Mover hacia adelante
- **S**: Mover hacia atrás  
- **A**: Rotar a la izquierda
- **D**: Rotar a la derecha
- **ESPACIO**: Disparar
- **Cerrar ventana**: Salir del juego

### Objetivo

Destruye asteroides disparándoles antes de que colisionen con tu nave. Los asteroides grandes se dividen en asteroides más pequeños cuando los destruyes.

## 🐧 Nota para Usuarios de WSL

Si estás ejecutando el juego en WSL (Windows Subsystem for Linux), el código incluye configuración específica para X11:

```python
os.environ['SDL_VIDEODRIVER'] = 'x11'
os.environ['DISPLAY'] = ':0'
```

Esto es necesario porque Wayland en WSLg tiene bajo rendimiento con aplicaciones gráficas. Si experimentas problemas de rendimiento, asegúrate de que WSLg esté correctamente configurado en tu sistema.

## 📁 Estructura del Proyecto

```
asteroids-game/
├── main.py              # Punto de entrada principal
├── player.py            # Clase del jugador
├── asteroid.py          # Clase de asteroides
├── asteroidfield.py     # Generador de asteroides
├── shot.py              # Clase de proyectiles
├── circleshape.py       # Clase base para objetos circulares
├── constants.py         # Constantes del juego
├── logger.py            # Sistema de logging
├── pyproject.toml       # Configuración del proyecto
└── README.md            # Este archivo
```

## 🎨 Características

- ✅ Física de movimiento realista
- ✅ Sistema de colisiones
- ✅ Asteroides que se dividen al ser destruidos
- ✅ Sistema de disparo con cooldown
- ✅ Generación procedural de asteroides
- ✅ Logging de eventos del juego

## 🔧 Tecnologías

- **Python 3.13**
- **Pygame 2.6.1**
- **uv** para gestión de dependencias

## 📝 Licencia

Proyecto educativo - siéntete libre de usar y modificar.