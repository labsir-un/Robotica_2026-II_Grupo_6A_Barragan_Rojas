# Robótica 2026-II – Laboratorio No. 04: Robótica de Desarrollo – Introducción a ROS 2 Lyrical Luth y Turtlesim

**Integrantes:**
- Julieth Manuela Rojas Castro
- Diego Andrés Barragán Martínez

**Entorno:** Ubuntu 26.04 LTS · ROS 2 Lyrical Luth · Python 3 (`rclpy`) · `turtlesim`

## Índice
1. [Resumen](#1-resumen)
2. [Estructura del repositorio y ejecución](#2-estructura-del-repositorio-y-ejecución)
3. [Arquitectura de comunicación en ROS 2](#3-arquitectura-de-comunicación-en-ros-2)
4. [Control manual mediante teclado](#4-control-manual-mediante-teclado)
5. [Acciones complementarias y trayectorias automáticas](#5-acciones-complementarias-y-trayectorias-automáticas)
6. [Dibujo automático de letras personalizadas](#6-dibujo-automático-de-letras-personalizadas)
7. [Sistema líder-seguidor con dos tortugas](#7-sistema-líder-seguidor-con-dos-tortugas)
8. [Diagramas de flujo](#8-diagramas-de-flujo)
9. [Verificación de la arquitectura ROS 2](#9-verificación-de-la-arquitectura-ros-2)
10. [Evidencia de funcionamiento](#10-evidencia-de-funcionamiento)
11. [Video explicativo](#11-video-explicativo)
12. [Referencias](#12-referencias)

---

## 1. Resumen

En este laboratorio se desarrolló un paquete propio en **ROS 2 Lyrical Luth** (`my_turtle_controller`) escrito en Python con `rclpy` para controlar el simulador **Turtlesim** sin utilizar el nodo `turtle_teleop_key`.

El nodo principal (`turtle_controller`, implementado en `move_turtle.py`) integra en una única arquitectura **no bloqueante** a 20 Hz:

1. **Control manual por teclado** (flechas direccionales) con lectura directa en modo *raw* desde la terminal.
2. **Trayectorias geométricas y acciones especiales** (cuadrado, triángulo equilátero, control del lápiz, reinicio, parada inmediata y modo automático con evasión de bordes).
3. **Dibujo automático de las iniciales** de los integrantes del equipo (`J`, `M`, `R`, `C`, `D`, `A`, `B`).
4. **Sistema líder-seguidor** en el que una segunda tortuga (`turtle2`), creada mediante el servicio `/spawn`, persigue continuamente a `turtle1` usando control proporcional sobre la distancia y el error angular.

---

## 2. Estructura del repositorio y ejecución

### 2.1 Estructura del paquete

```text
my_turtle_controller/
├── my_turtle_controller/
│   ├── __init__.py
│   └── move_turtle.py          # Nodo ROS 2 principal (TurtleController)
├── resource/
│   └── my_turtle_controller
├── test/                       # Pruebas de estilo y linters de ament
├── package.xml
├── setup.cfg
└── setup.py                    # Define el ejecutable move_turtle
```

<!-- COMPLETAR: ajustar el árbol de carpetas si el repositorio incluye una carpeta images/ o la raíz del workspace src/. -->

### 2.2 Compilación y ejecución

Desde la raíz del *workspace* en Ubuntu 26.04 LTS con ROS 2 Lyrical Luth cargado:

```bash
# 1. Compilar el paquete
colcon build --packages-select my_turtle_controller

# 2. Cargar el entorno del workspace
source install/setup.bash
```

Abrir dos terminales (con ROS 2 y el *workspace* cargados en ambas):

```bash
# Terminal 1: iniciar el simulador Turtlesim
ros2 run turtlesim turtlesim_node

# Terminal 2: ejecutar el controlador propio
ros2 run my_turtle_controller move_turtle
```

> **Nota:** `turtlesim_node` debe estar ejecutándose antes de lanzar `move_turtle` para que el nodo cree automáticamente a `turtle2` al iniciar mediante el servicio `/spawn`.

---

## 3. Arquitectura de comunicación en ROS 2

El sistema se compone de dos nodos principales en ejecución: `/turtlesim` (simulador) y `/turtle_controller` (nodo propio en Python). La comunicación combina tópicos (publicación/suscripción) y servicios (petición/respuesta asíncrona).

```mermaid
flowchart LR
    KEY(["Teclado<br/>(stdin raw)"]) --> CTRL["/turtle_controller<br/>(move_turtle.py)"]
    CTRL -- "Twist<br/>/turtle1/cmd_vel" --> SIM["/turtlesim<br/>(turtlesim_node)"]
    CTRL -- "Twist<br/>/turtle2/cmd_vel" --> SIM
    SIM -- "Pose<br/>/turtle1/pose" --> CTRL
    SIM -- "Pose<br/>/turtle2/pose" --> CTRL
    CTRL -. "Srv: /spawn<br/>/reset · /turtle1/set_pen" .-> SIM
```

### 3.1 Nodos, tópicos y servicios utilizados

| Elemento | Nombre | Tipo de mensaje / servicio | Rol en `/turtle_controller` | Función |
|---|---|---|---|---|
| **Nodo** | `/turtle_controller` | `rclpy.node.Node` | Propio | Gestiona teclado, trayectorias, letras, servicios y seguimiento |
| **Nodo** | `/turtlesim` | `turtlesim_node` | Simulador | Simula la cinemática 2D y renderiza `turtle1` y `turtle2` |
| **Tópico** | `/turtle1/cmd_vel` | `geometry_msgs/msg/Twist` | Publicador | Envía velocidades lineales y angulares a la tortuga líder |
| **Tópico** | `/turtle2/cmd_vel` | `geometry_msgs/msg/Twist` | Publicador | Envía velocidades de seguimiento a la tortuga seguidora |
| **Tópico** | `/turtle1/pose` | `turtlesim_msgs/msg/Pose` | Suscriptor | Lee $(x, y, \theta)$ de `turtle1` para modo automático y seguimiento |
| **Tópico** | `/turtle2/pose` | `turtlesim_msgs/msg/Pose` | Suscriptor | Lee $(x, y, \theta)$ de `turtle2` para calcular el error respecto a `turtle1` |
| **Servicio** | `/spawn` | `turtlesim_msgs/srv/Spawn` | Cliente | Crea `turtle2` en $(1.0,\; 1.0,\; 0.0)$ al iniciar y después de cada reinicio |
| **Servicio** | `/reset` | `std_srvs/srv/Empty` | Cliente | Reinicia el lienzo y las tortugas a su estado inicial |
| **Servicio** | `/turtle1/set_pen` | `turtlesim_msgs/srv/SetPen` | Cliente | Activa o desactiva el trazo del lápiz (blanco, grosor 3 px) |

### 3.2 Diseño no bloqueante

Para evitar que las figuras o letras bloqueen la lectura del teclado o detengan a `turtle2`, el nodo no usa pausas bloqueantes (`time.sleep`) durante las trayectorias:

- El bucle principal en `main()` alterna `rclpy.spin_once(node, timeout_sec=0.01)` con la lectura de teclado `get_key(timeout=0.02)`.
- Un único temporizador (`control_timer`) ejecuta `control_loop()` a **20 Hz** (cada `0.05 s`).
- Las trayectorias se cargan como una cola (`trajectory_queue`) de segmentos `(linear_x, angular_z, duracion)` o comandos de lápiz `('pen', off)`, evaluando el tiempo transcurrido con `time.monotonic()`.
- El método `follower_step()` se ejecuta en cada ciclo de `control_loop()` independientemente del modo activo (`idle`, `trajectory` o `auto`).

---

## 4. Control manual mediante teclado

La lectura de teclas se implementó en `get_key(timeout=0.02)` usando los módulos estándar `termios`, `tty` y `select`, lo que permite capturar caracteres sin esperar `Enter` y restaurar siempre la configuración original de la terminal en un bloque `finally`. Las flechas direccionales se detectan leyendo su secuencia de escape ANSI de 3 bytes (`\x1b[A`, `\x1b[B`, `\x1b[C`, `\x1b[D`).

| Tecla | Secuencia | Velocidad lineal (`linear.x`) | Velocidad angular (`angular.z`) | Acción |
|---|---|---|---|---|
| `↑` | `\x1b[A` | `+1.0` | `0.0` | Avanzar hacia adelante |
| `↓` | `\x1b[B` | `-1.0` | `0.0` | Retroceder |
| `←` | `\x1b[D` | `0.0` | `+1.0` | Girar a la izquierda (antihorario) |
| `→` | `\x1b[C` | `0.0` | `-1.0` | Girar a la derecha (horario) |
| `Q` | `q` / `Q` | `0.0` | `0.0` | Detener completamente y cancelar rutinas |
| `Ctrl+C` | `\x03` | — | — | Finalización segura del nodo |

Cualquier tecla de dirección o parada llama primero a `cancel_motion()`, cancelando de inmediato cualquier figura, letra o modo automático que estuviera en curso.

---

## 5. Acciones complementarias y trayectorias automáticas

Todas las acciones se implementaron de forma modular mediante métodos independientes en la clase `TurtleController`:

| Tecla | Método | Descripción técnica |
|---|---|---|
| `S` | `square()` | Encola 4 repeticiones de avance (`linear.x = 2.0`, `1.0 s`) y giro de $90^\circ$ (`angular.z = pi/2`, `1.0 s`). Duración total: `8.0 s`. |
| `T` | `triangle()` | Encola 3 repeticiones de avance (`linear.x = 2.0`, `1.0 s`) y giro de $120^\circ$ (`angular.z = 2*pi/3`, `1.0 s`). Duración total: `6.0 s`. |
| `P` | `toggle_pen()` | Alterna el estado del lápiz vía `/turtle1/set_pen` (`r=255, g=255, b=255, width=3`). No cancela trayectorias en curso, permitiendo activar/desactivar el trazo al vuelo. |
| `Z` | `reset_turtle()` | Llama de forma asíncrona al servicio `/reset`, restablece el estado del lápiz y, mediante el *callback* `_on_reset_done`, vuelve a crear `turtle2` en `(1.0, 1.0, 0.0)`. |
| `O` | `auto_step()` | Activa o desactiva el modo autónomo con evasión de bordes. |
| `Q` | `cancel_motion()` | Cancela la cola de trayectoria o el modo automático y publica velocidad cero. |

> **Decisión de diseño sobre el mapeo de teclas:** las teclas de **reinicio** y **modo automático** (originalmente sugeridas como `R` y `A` en la guía) se reasignaron a **`Z`** y **`O`**, respectivamente, para evitar conflictos con las iniciales **`R`** (*Rojas*) y **`A`** (*Andrés*) de los integrantes del equipo.

### 5.1 Lógica del modo automático con evasión de bordes (`auto_step`)

El lienzo de Turtlesim cubre aproximadamente $[0, 11.08] \times [0, 11.08]$ con centro en $(5.5, 5.5)$. En modo `auto`:

- **Zona segura** ($1.5 \le x \le 9.5$ y $1.5 \le y \le 9.5$): la tortuga avanza con `linear.x = 2.0` y cada `1.0 s` actualiza `angular.z` con un valor aleatorio uniforme en $[-2.0,\; 2.0]\ \mathrm{rad/s}$.
- **Zona cercana a bordes** ($x < 1.5$, $x > 9.5$, $y < 1.5$ o $y > 9.5$): se calcula el ángulo hacia el centro $(5.5, 5.5)$ y el error angular normalizado en $[-\pi, \pi]$. Si $\vert{}e_\theta\vert{} > 0.2\ \mathrm{rad}$, la tortuga gira en su sitio (`angular.z = ±2.5`); una vez orientada hacia el interior, avanza en línea recta (`linear.x = 2.0`) hasta regresar a la zona segura.

---

## 6. Dibujo automático de letras personalizadas

Se implementaron 7 métodos independientes correspondientes a todas las iniciales únicas de los nombres y apellidos de los integrantes del equipo:

- **Julieth Manuela Rojas Castro:** `J`, `M`, `R`, `C`
- **Diego Andrés Barragán Martínez:** `D`, `A`, `B`, `M`

Todas las letras se construyen sobre una altura base de 2 unidades usando segmentos rectos y arcos circulares exactos (relación $v = R \cdot \omega$ con duración de `1.0 s` por tramo) y suponen que `turtle1` parte orientada hacia el este ($\theta = 0$).

| Tecla | Inicial(es) | Método | Composición de la trayectoria |
|---|---|---|---|
| `J` | **J**ulieth | `J()` | Barra superior (`2.0`), giro $-90^\circ$, trazo vertical (`1.0`), arco de $90^\circ$ ($v = \pi/2$, $\omega = -\pi/2$) y remate (`1.0`). |
| `M` | **M**anuela, **M**artínez | `M()` | Giro al norte ($+90^\circ$), asta izquierda (`2.0`), giro $-135^\circ$, diagonal descendente ($\sqrt{2}$), giro $+90^\circ$, diagonal ascendente ($\sqrt{2}$), giro $-135^\circ$ y asta derecha (`2.0`). |
| `R` | **R**ojas | `R()` | Asta vertical (`2.0`), techo (`1.5`), semicírculo superior ($v = \pi/2$, $\omega = -\pi$), retorno (`1.5`), giro $180^\circ$, avance (`1.5`), curva de la pierna ($v = \pi/4$, $\omega = -\pi/2$) y remate (`0.5`). |
| `C` | **C**astro | `C()` | Levanta el lápiz (`('pen', True)`), se desplaza `2.0` y gira $180^\circ$ para posicionarse sin rayar; baja el lápiz (`('pen', False)`), traza `1.0`, ejecuta el semicírculo ($v = \pi$, $\omega = +\pi$) y cierra con `1.0`. |
| `D` | **D**iego | `D()` | Asta vertical (`2.0`), tramo superior (`1.0`), semicírculo completo ($v = \pi$, $\omega = -\pi$) y tramo inferior (`1.0`). |
| `A` | **A**ndrés | `A()` | Se inclina $-\operatorname{atan2}(1, 2)$ desde el norte, sube $\sqrt{5}$, gira $-2\operatorname{atan2}(2, 1)$ en el vértice, baja $\sqrt{5}$, retrocede $-\sqrt{5}/2$ hasta el punto medio, gira $-(\pi - \operatorname{atan2}(2, 1))$ y traza la barra horizontal (`1.0`). |
| `B` | **B**arragán | `B()` | Asta vertical (`2.0`) seguida de dos lóbulos semicirculares apilados: cada uno con trazo `1.5`, semicírculo ($v = \pi/2$, $\omega = -\pi$) y retorno `1.5`, separados por un giro de $-\pi$. |

> **Uso del servicio de lápiz en la cola de trayectorias:** en la letra `C`, los comandos `('pen', True)` y `('pen', False)` se insertan directamente en `trajectory_queue`. Al procesarlos, `trajectory_step()` llama a `set_pen()` y añade una espera no bloqueante de `0.1 s` para garantizar que el servicio se aplique antes de mover la tortuga.

---

## 7. Sistema líder-seguidor con dos tortugas

Al arrancar `TurtleController` (y tras cada reinicio con `Z`), el nodo invoca de forma asíncrona el servicio `/spawn` para crear `turtle2` en $(x=1.0,\; y=1.0,\; \theta=0.0)$, con manejo de excepciones en `_on_spawn_done` en caso de que la tortuga ya exista.

En cada ciclo de `control_loop()` (20 Hz), `follower_step()` calcula la posición y orientación relativa de `turtle1` $(x_1, y_1)$ respecto a `turtle2` $(x_2, y_2, \theta_2)$:

$$\Delta x = x_1 - x_2, \qquad \Delta y = y_1 - y_2, \qquad d = \sqrt{\Delta x^2 + \Delta y^2}$$

$$\theta_{\text{obj}} = \operatorname{atan2}(\Delta y, \Delta x), \qquad e_\theta = \operatorname{atan2}\!\big(\sin(\theta_{\text{obj}} - \theta_2),\; \cos(\theta_{\text{obj}} - \theta_2)\big)$$

Para evitar que `turtle2` se superponga sobre `turtle1`, se define una distancia mínima de parada $d_{\text{stop}} = 0.8$:

- **Si $d > d_{\text{stop}}$:** se aplica un control proporcional saturado con un factor de alineación $\alpha = \max(0,\; \cos e_\theta)$ que atenúa la velocidad lineal cuando `turtle2` aún está girando hacia la líder:

$$v_2 = \min\!\big(2.0,\; 1.5\,(d - d_{\text{stop}})\big)\cdot \max(0,\; \cos e_\theta)$$

$$\omega_2 = \operatorname{clamp}\!\big(4.0\,e_\theta,\; -4.0,\; 4.0\big)$$

- **Si $d \le d_{\text{stop}}$:** se publica $v_2 = 0$ y $\omega_2 = 0$, manteniendo a `turtle2` detenida a una distancia segura.

---

## 8. Diagramas de flujo

### 8.1 Funcionamiento general del nodo (`main` y lectura de teclado)

```mermaid
flowchart TD
    A(["Inicio: rclpy.init()<br/>Crear nodo TurtleController"]) --> B["Inicializar publicadores, suscriptores,<br/>clientes de servicio y timer a 20 Hz"]
    B --> C["Llamar servicio /spawn<br/>para crear turtle2 en (1.0, 1.0, 0.0)"]
    C --> D{"¿rclpy.ok()?"}
    D -- "No" --> Z(["node.destroy_node()<br/>rclpy.shutdown() · Fin"])
    D -- "Sí" --> E["rclpy.spin_once(0.01 s)<br/>Ejecuta callbacks de pose y control_loop()"]
    E --> F["Leer tecla sin bloqueo<br/>get_key(timeout=0.02 s)"]
    F --> G{"¿Tecla = Ctrl+C?"}
    G -- "Sí" --> Z
    G -- "No" --> H{"¿Se presionó una tecla?"}
    H -- "No" --> D
    H -- "Sí" --> I{"Tipo de tecla en move_turtle()"}
    I -- "Flechas (↑ ↓ ← →)" --> J["cancel_motion()<br/>Publicar Twist en /turtle1/cmd_vel"]
    I -- "S / T" --> K["Cargar segmentos de cuadrado<br/>o triángulo en trajectory_queue<br/>mode = 'trajectory'"]
    I -- "J M R C D A B" --> L["Cargar segmentos de la letra<br/>en trajectory_queue<br/>mode = 'trajectory'"]
    I -- "O" --> M["Alternar mode = 'auto' / 'idle'"]
    I -- "P" --> N["toggle_pen()<br/>Servicio /turtle1/set_pen"]
    I -- "Z" --> O["cancel_motion() + /reset<br/>Re-crear turtle2 en callback"]
    I -- "Q" --> P["cancel_motion()<br/>Publicar Twist(0, 0) en /turtle1/cmd_vel"]
    J --> D
    K --> D
    L --> D
    M --> D
    N --> D
    O --> D
    P --> D
```

### 8.2 Bucle de control a 20 Hz (`control_loop` y sistema líder-seguidor)

```mermaid
flowchart TD
    A(["Timer cada 0.05 s:<br/>control_loop()"]) --> B{"¿Estado self.mode?"}
    B -- "'trajectory'" --> C["trajectory_step(now)<br/>Procesar segmento o cambio de lápiz<br/>y publicar en /turtle1/cmd_vel"]
    B -- "'auto'" --> D["auto_step(now)<br/>Leer /turtle1/pose, evadir bordes<br/>y publicar en /turtle1/cmd_vel"]
    B -- "'idle'" --> E["Sin comando automático para turtle1"]
    C --> F["follower_step()"]
    D --> F
    E --> F
    F --> G{"¿Poses de turtle1 y turtle2<br/>disponibles?"}
    G -- "No" --> Z([Fin del ciclo])
    G -- "Sí" --> H["Calcular dx, dy, distancia d<br/>y error angular e_theta"]
    H --> I{"¿d > 0.8?"}
    I -- "Sí" --> J["Calcular v2 y w2 proporcionales<br/>con factor de alineación cos(e_theta)"]
    I -- "No" --> K["v2 = 0.0, w2 = 0.0"]
    J --> L["Publicar Twist en /turtle2/cmd_vel"]
    K --> L
    L --> Z
```

---

## 9. Verificación de la arquitectura ROS 2

Durante la ejecución simultánea de `turtlesim_node` y `move_turtle` en Ubuntu 26.04 LTS con ROS 2 Lyrical Luth, se verificó la arquitectura de comunicación activa utilizando las herramientas de inspección de ROS 2. La ejecución en consola de estos comandos, sus salidas en tiempo real y el grafo generado por `rqt_graph` se pueden apreciar directamente en el [video explicativo (Sección 11)](#11-video-explicativo).

| Comando / Herramienta | Qué permite observar | Relación con la arquitectura ROS 2 |
|---|---|---|
| `ros2 node list` | Lista los nodos activos en ejecución (`/turtlesim` y `/turtle_controller`). | Confirma el registro e independencia modular entre el simulador y el controlador propio. |
| `ros2 topic list` | Muestra los tópicos disponibles, incluidos `/turtle1/cmd_vel`, `/turtle1/pose`, `/turtle2/cmd_vel` y `/turtle2/pose`. | Evidencia la creación de los canales de comunicación para ambas tortugas tras invocar `/spawn`. |
| `ros2 topic echo /turtle1/pose` | Imprime en tiempo real los mensajes `turtlesim_msgs/msg/Pose` ($x$, $y$, $\theta$ y velocidades) de la tortuga líder. | Muestra el flujo de retroalimentación que consume `/turtle_controller` para la evasión de bordes y el seguimiento de `turtle2`. |
| `ros2 topic info /turtle1/cmd_vel` | Indica el tipo de mensaje (`geometry_msgs/msg/Twist`) y el conteo de conexiones (1 publicador y 1 suscriptor). | Verifica el acoplamiento publicación/suscripción entre `/turtle_controller` (publicador) y `/turtlesim` (suscriptor). |
| `ros2 service list` | Enumera los servicios expuestos por los nodos, entre ellos `/spawn`, `/reset` y `/turtle1/set_pen`. | Confirma las interfaces síncronas/asíncronas usadas para crear `turtle2`, reiniciar la simulación y conmutar el lápiz. |
| `rqt_graph` | Genera el diagrama visual de nodos y tópicos activos en tiempo real. | Permite validar de forma gráfica el flujo bidireccional de datos entre `/turtle_controller` y `/turtlesim` para ambas tortugas. |

---

## 10. Evidencia de funcionamiento

La evidencia completa de la ejecución en **Ubuntu 26.04 LTS** con **ROS 2 Lyrical Luth** se puede revisar en tiempo real en el [video explicativo (Sección 11)](#11-video-explicativo), donde se demuestran todos los requerimientos del laboratorio:

- **Control manual con teclado:** desplazamiento lineal y angular de `turtle1` con las flechas direccionales (`↑`, `↓`, `←`, `→`) y detención inmediata con `Q`.
- **Acciones complementarias y trayectorias automáticas:** trazado del cuadrado (`S`), triángulo equilátero (`T`), activación/desactivación del lápiz (`P`), modo autónomo con evasión de bordes (`O`) y reinicio completo de la simulación (`Z`).
- **Dibujo de letras personalizadas:** ejecución desde teclado de las iniciales de los integrantes del equipo (`J`, `M`, `R`, `C`, `D`, `A`, `B`), incluyendo el levantamiento automático del lápiz en la letra `C`.
- **Sistema líder-seguidor:** creación automática de `turtle2` mediante `/spawn` y seguimiento continuo hacia `turtle1` tanto en control manual como durante trayectorias automáticas, respetando la distancia de parada.
- **Inspección de la arquitectura ROS 2:** salida en consola de `ros2 node list`, `ros2 topic list`, `ros2 topic echo /turtle1/pose`, `ros2 topic info /turtle1/cmd_vel`, `ros2 service list` y visualización del grafo en `rqt_graph`.

---

**Conclusión.** La implementación en ROS 2 Lyrical Luth permitió consolidar la arquitectura de nodos, tópicos y servicios en Python (`rclpy`) sin depender de nodos preconstruidos como `turtle_teleop_key`. El diseño basado en un temporizador a 20 Hz con cola de segmentos no bloqueante hizo posible combinar control manual, figuras geométricas, letras personalizadas (incluyendo control de lápiz intercalado en `C`), evasión automática de bordes y seguimiento continuo de `turtle2` mediante control proporcional dentro de un solo nodo modular y estable.

## 11. Video explicativo

<!-- COMPLETAR: reemplazar ID_DEL_VIDEO por el ID real del video en YouTube. -->

[![Ver video explicativo en YouTube](https://img.youtube.com/vi/ID_DEL_VIDEO/hqdefault.jpg)](https://youtu.be/ID_DEL_VIDEO)

---

## 12. Referencias

1. LabSIR UN. *Intro Linux - Ubuntu 22.04* [Repositorio en GitHub]. Disponible en: https://github.com/labsir-un/ROB_Intro_Linux
2. LabSIR UN. *Intro ROS 2 Lyrical Luth* [Repositorio en GitHub]. Disponible en: https://github.com/labsir-un/Robotica_2026-II_Instalacion_ROS2_Lyrical_Ubuntu_26.04
3. LabSIR UN. *Intro Turtlesim con ROS 2 Lyrical Luth* [Repositorio en GitHub]. Disponible en: https://github.com/labsir-un/Robotica_2026-II_Turtlesim_ROS2_Lyrical
4. LabSIR UN. *Arquitectura de funcionamiento de ROS 2 Lyrical Luth* [Repositorio en GitHub]. Disponible en: https://github.com/labsir-un/Robotica_2026-II_Arquitectura_Funcionamiento_ROS2_Graph
5. Open Robotics. *ROS 2 Lyrical Luth Installation Guide*. Disponible en: https://docs.ros.org/en/lyrical/Get-Started/Installation.html
6. Open Robotics. *Using turtlesim, ros2, and rqt - ROS 2 Lyrical Luth Tutorial*. Disponible en: https://docs.ros.org/en/lyrical/Get-Started/Introducing-Turtlesim/Introducing-Turtlesim.html
