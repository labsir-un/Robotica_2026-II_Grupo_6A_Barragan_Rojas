# Robótica 2026-II – Laboratorio No. 03: Robótica Industrial – Análisis y Operación del Manipulador EPSON T3-401S



## Índice
1. [Resumen](#1-resumen)
2. [Comparación de manipuladores](#2-comparación-de-manipuladores)
3. [Configuración Home del EPSON T3-401S](#3-configuración-home-del-epson-t3-401s)
4. [Movimientos manuales](#4-movimientos-manuales)
5. [Niveles de velocidad](#5-niveles-de-velocidad)
6. [EPSON RC+ 7.0: funcionalidades y comunicación](#6-epson-rc-70-funcionalidades-y-comunicación)
7. [Tipos de trayectorias en EPSON RC+ 7.0](#7-tipos-de-trayectorias-en-epson-rc-70)
8. [EPSON RC+ 7.0 vs RoboDK vs RobotStudio](#8-epson-rc-70-vs-robodk-vs-robotstudio)
9. [Gripper neumático por vacío](#9-gripper-neumático-por-vacío)
10. [Plano de planta](#10-plano-de-planta)
11. [Rutina de movimiento de los huevos (patrón de caballo)](#11-rutina-de-movimiento-de-los-huevos-patrón-de-caballo)
12. [Resultados](#12-resultados)
13. [Análisis, limitaciones y mejoras](#13-análisis-limitaciones-y-mejoras)
14. [Evidencia de funcionamiento / Videos](#14-evidencia-de-funcionamiento--videos)
15. [Anexos](#15-anexos)

---

## 1. Resumen

En este laboratorio se trabajó con el manipulador SCARA **EPSON T3-401S** y el software **EPSON RC+ 7.0**. Se comparó el robot con el Motoman MH6 y el ABB IRB 140 (laboratorios anteriores), se documentaron su configuración Home, el movimiento manual y los niveles de velocidad, y se utilizo un **gripper neumático por vacío** (ventosa) capaz de levantar un huevo.

La tarea práctica consistió en mover **dos huevos** ubicados inicialmente en esquinas opuestas de una cubeta de 30 posiciones (6×5), de forma **alternada** (un huevo y luego el otro), de manera que **cada huevo pase por las 30 posiciones** de la cubeta y con la restricción de que **solo se mueven como un caballo de ajedrez**. Esto equivale a encontrar un *recorrido del caballo*  para cada huevo, sin que los dos coincidan en la misma casilla en ningún paso.

El programa (`caballos_epson.txt`, SPEL+) hace tres cosas:

1. **Calcula** un recorrido del caballo para cada huevo.
2. **Verifica** que los dos recorridos no colisionen (misma casilla en el mismo paso) ni se intercambien de casilla.
3. **Ejecuta** los 58 traslados (29 por huevo) con una cubeta definida como `Pallet` y un gripper de vacío comandado por la salida digital 9.

---

## 2. Comparación de manipuladores

| Característica | EPSON T3-401S | Motoman MH6 | ABB IRB 140 |
|---|---|---|---|
| Tipo de robot | SCARA (4 ejes) | Articulado vertical (6 ejes) | Articulado vertical (6 ejes) |
| Grados de libertad | 4 (X, Y, Z, U) | 6 | 6 |
| Carga útil | 1 kg nominal / 3 kg máx. | 6 kg | 6 kg |
| Alcance | 400 mm (brazo 1: 225 mm, brazo 2: 175 mm) | ≈ 1 422 mm | ≈ 810 mm |
| Repetibilidad | ±0.02 mm (J1–J3), ±0.02° (J4) | ±0.08 mm | ≈ 0.03 mm |
| Velocidad máxima | J1+J2: 3 700 mm/s · J3: 1 000 mm/s · J4: 2 600 °/s | S 220, L 200, U 220, R 410, B 410, T 610 °/s | 200, 200, 260, 360, 360, 450 °/s |
| Rango de movimiento | J1 ±132°, J2 ±141°, J3 150 mm, J4 ±360° | S ±170°, L +155/−90°, U +250/−175°, R ±180°, B +225/−45°, T ±360° | A1 ±180°, A2 +110/−90°, A3 +50/−230°, A4 ±200°, A5 ±115°, A6 ±400° |
| Tiempo de ciclo estándar | 0.54 s (arco de 25 mm × 100 mm, 0.5 kg) | No aplica | No aplica |
| Peso | 16 kg | ≈ 130 kg | ≈ 98 kg |
| Controlador | Integrado en la base | Controlador Yaskawa (DX200 / YRC1000 según versión) | IRC5 |
| Software de programación | EPSON RC+ 7.0 (lenguaje SPEL+) | Pendant (INFORM) / MotoSim | RobotStudio (RAPID) |
| Montaje | Sobre mesa | Piso, pared, techo | Piso, pared, techo, inclinado |
| Aplicaciones típicas | Pick & place, ensamble de piezas pequeñas, alimentación de piezas, inspección | Manipulación, ensamble, soldadura, dispensado | Ensamble, manipulación de piezas, empaque, aplicaciones de laboratorio |



**Análisis:** El T3-401S es un robot mucho más pequeño y liviano (16 kg frente a 98–130 kg) que trabaja en un volumen reducido, pero es el más repetible y rápido en el plano horizontal. Al ser SCARA tiene solo 4 grados de libertad. Es rígido en Z y flexible en el plano XY, justo lo que se necesita para tomar un huevo y dejarlo en una casilla de la cubeta. No puede orientar la herramienta en X o Y, algo que sí hacen el MH6 y el IRB 140 con sus 6 ejes.

---

## 3. Configuración Home del EPSON T3-401S

En Epson, la posición **Home** es una posición **definida por el usuario** que sirve como posición de reposo y arranque. No es lo mismo que el cero mecánico de las articulaciones (pulso 0) ni que los datos de calibración (`Calib`, `CalPls`).

**Cómo se define:**

- En **Tools → Robot Manager → Home Config** se lleva el robot a la posición deseada, se lee con *Read Current Position* y se guarda. La posición se almacena **en pulsos de encoder** (`HomeSet`).
- En la misma pantalla se define el **orden en que se mueven las articulaciones** al ir a Home (`Hordr`). Esto evita colisiones, por ejemplo subir primero el eje Z y luego mover el plano XY.
- En el programa, la instrucción `Home` lleva el robot a esa posición siguiendo ese orden. `HomeDef` indica si Home está definida y `AtHome` indica si el robot está en ella.

**Posición Home usada en la práctica:**

| Articulación | Descripción | Valor en pulsos | Valor en unidades |
|---|---|---|---|
| J1 | Rotación del brazo 1 | 204800 | 90 (°) |
| J2 | Rotación del brazo 2 | 0 | 0 (°) |
| J3 | Eje Z (subida/bajada) | 0 | 0 (mm) |
| J4 | Rotación U de la herramienta | 0 | 0 (°) |



En el programa, `Home` se ejecuta **al inicio** (después de `Motor On`) y **al final** de la rutina, para que el robot siempre empiece y termine en una posición conocida y segura.

---

## 4. Movimientos manuales

El movimiento manual (*jog*) se hace desde **Tools → Robot Manager → pestaña Jog & Teach** de EPSON RC+ 7.0. También se puede hacer con el Teach Pendant opcional (TP2/TP3), cuyas teclas cumplen las mismas funciones.

**Procedimiento:**

1. Conectar el PC al robot por USB (**Setup → PC to Controller Communication**) y abrir Robot Manager.
2. En la pestaña de control, activar **Motor On** (en *Power Low* para trabajar con velocidad limitada).
3. En la pestaña **Jog & Teach**, elegir el modo de movimiento en el campo **Mode**.
4. Elegir la velocidad (**Speed**: Low/High) y el tipo de paso (**Jog Distance**).
5. Pulsar los botones de jog del eje deseado. En el pendant, el movimiento se habilita manteniendo apretado el **Enable Switch** mientras se pulsa la tecla de jog.

**Modos de movimiento (`Mode`):**

| Modo | Qué hace | Botones de jog |
|---|---|---|
| **Joint** | Mueve cada articulación por separado | J1, J2, J3, J4 (+/−) |
| **World** | Mueve la punta del robot en el sistema cartesiano base | X, Y, Z, U (+/−) |
| **Tool** | Igual que World pero con los ejes de la herramienta activa | X, Y, Z, U (+/−) |
| **Local** | Cartesiano respecto a un sistema local definido por el usuario | X, Y, Z, U (+/−) |

**Traslaciones y rotaciones:**

- **Traslaciones:** `+X/−X`, `+Y/−Y` y `+Z/−Z` en modo World, Tool o Local.
- **Rotación:** al ser SCARA, el único giro de la herramienta es **U**, alrededor del eje Z. No existen giros alrededor de X o Y como en un robot de 6 ejes, por lo que la ventosa siempre queda vertical.
- Para cambiar entre articular y cartesiano basta con cambiar el campo `Mode`. En el pendant se usa la tecla `Mode` hasta que el display muestra la letra del modo deseado.
- Además existe la **configuración de brazo** (*Lefty / Righty*), que indica la postura del codo (J2) con la que se alcanza un mismo punto cartesiano.

**Tipo de paso (`Jog Distance`):**

| Opción | Efecto |
|---|---|
| Continuous | El robot se mueve mientras se mantenga pulsado el botón |
| Long | Un paso largo por cada pulsación |
| Medium | Un paso medio por cada pulsación |
| Short | Un paso corto, para ajustes finos (por ejemplo, al enseñar los puntos de la cubeta) |

Los valores de cada paso son configurables en Robot Manager.

---

## 5. Niveles de velocidad

**En movimiento manual:**

| Nivel | Uso |
|---|---|
| **Low** | Velocidad de jog baja: acercarse a un objeto, enseñar puntos con precisión |
| **High** | Velocidad de jog alta: movimientos grandes y rápidos de reposicionamiento |

- **Cómo se cambia:** con el campo **Speed** en la pestaña *Jog & Teach* o con la tecla `Speed` del Teach Pendant.
- **Cómo se identifica:** en Robot Manager se ve el valor seleccionado en el campo Speed. En el display del pendant se muestra una letra (**L** = Low, **H** = High) en la línea de estado.
- Aparte existe el modo de potencia **Power Low / Power High**, que limita la velocidad y la aceleración máximas del robot por seguridad. En *Power Low* el robot no alcanza las velocidades programadas aunque el programa pida más, y se usa al enseñar y probar. *Power High* se usa para ejecutar a la velocidad real.

**En programa (SPEL+):**

| Instrucción | Qué ajusta |
|---|---|
| `Speed n` | Velocidad de movimientos punto a punto (`Go`, `Jump`, `Pulse`), 1–100 % |
| `Accel a, d` | Aceleración y desaceleración de los movimientos punto a punto, 1–100 % |
| `SpeedS`, `AccelS` | Velocidad y aceleración de los movimientos con interpolación cartesiana (`Move`, `Arc`) |

En esta práctica se usó `Accel 100, 100` y `Speed 100` (máximos relativos) para la rutina completa. El tiempo real de la rutina depende de si el controlador estaba en *Power Low* o *Power High* (véase la sección 12).

---

## 6. EPSON RC+ 7.0: funcionalidades y comunicación

**Principales funcionalidades:**

| Herramienta | Función |
|---|---|
| **Editor de proyectos** | Edita programas SPEL+ (`.prg`), funciones, variables globales y archivos de puntos |
| **Robot Manager** | Motor On/Off, Power Low/High, Jog & Teach, definición de Home, Tool, Local, Arm, pallets y puntos |
| **Run Window / Command Window** | Ejecuta el programa y permite enviar instrucciones sueltas (`Home`, `Go P1`, `On 9`) |
| **I/O Monitor** | Muestra y fuerza entradas y salidas digitales del controlador |
| **Task Manager** | Muestra y controla las tareas (multitarea de SPEL+) |
| **Simulator** | Simula el robot en 3D para probar trayectorias antes de ejecutarlas en el equipo |

**Cómo se comunica con el manipulador:**

- El PC se conecta al **controlador integrado** del T3-401S por **USB** (Setup → *PC to Controller Communication*). También hay opción de Ethernet.
- Al ejecutar un programa, RC+ lo **compila**, lo **transfiere** al controlador y este lo ejecuta de forma autónoma. El PC solo supervisa y recibe los `Print` y el estado.

**Qué hace RC+ para mover el robot:**

1. Compila el código SPEL+ a código objeto y lo envía al controlador.
2. El controlador interpreta cada instrucción de movimiento y resuelve la **cinemática inversa** del SCARA, teniendo en cuenta la postura del brazo (Lefty/Righty).
3. Genera la **trayectoria** (perfil de velocidad y aceleración según `Speed`/`Accel`) y cierra el **lazo de servo** de los motores de las cuatro articulaciones.
4. Gestiona las **E/S digitales** (`On`, `Off`, `Wait`) en paralelo a la lógica del programa.

---

## 7. Tipos de trayectorias en EPSON RC+ 7.0

| Instrucción SPEL+ | Tipo de movimiento | Equivalente RAPID (RobotStudio) | Uso |
|---|---|---|---|
| `Go` | Punto a punto (articular), la punta no sigue línea recta | `MoveJ` | Desplazamientos libres |
| `Jump` | Punto a punto con **subida, traslado horizontal y bajada** en Z (límite en `LimZ`) | Sin equivalente directo (se arma con `MoveL` + `MoveJ`) | *Pick & place*: es la instrucción natural para mover una pieza entre casillas |
| `Move` | Interpolación lineal cartesiana | `MoveL` | Trayectorias rectas, bajar la ventosa verticalmente |
| `Arc`, `Arc3` | Arco circular por punto intermedio y final | `MoveC` | Curvas |
| `Pass` | Pasa cerca de los puntos sin detenerse | Zonas (`z10`, `z50`…) | Trayectorias suaves |
| `Pulse` | Movimiento directo a pulsos de encoder | – | Pruebas y Home |

**Comparación.** En RC+ la suavidad entre puntos se maneja con instrucciones y parámetros (`Pass`, `CP`, `Fine`) y no con una estructura `zonedata` como en RAPID. En RoboDK las trayectorias se generan y simulan para cualquier marca y luego se exportan a cada lenguaje mediante un *post-procesador*.

En esta práctica se usó **solo `Jump`**, porque cada traslado de huevo es un *pick & place* completo: subir, desplazarse y bajar.

---

## 8. EPSON RC+ 7.0 vs RoboDK vs RobotStudio

| Aspecto | EPSON RC+ 7.0 | RoboDK | ABB RobotStudio |
|---|---|---|---|
| Fabricante / alcance | Epson, solo robots Epson | Independiente, más de 50 marcas | ABB, solo robots ABB |
| Lenguaje | SPEL+ | Python y post-procesadores a cada lenguaje | RAPID |
| Simulación | Simulador 3D integrado (opcional) | Simulación de cualquier robot, con CAD/CAM | **Controlador virtual** que ejecuta el mismo software del robot real |
| Conexión al robot real | USB / Ethernet, ejecuta en el controlador | Conexión por driver o generación de programa | Conexión con IRC5 real |
| Puntos fuertes | Integración total con el robot, depuración, E/S, multitarea | Neutral a marcas, programación fuera de línea, rutas desde CAD | Simulación muy fiel (tiempos, zonas, E/S, banda) |
| Limitaciones | Solo Epson, simulación menos realista | Depende del post-procesador y de la calibración de la celda | Solo ABB, requiere PC potente |
| Uso ideal | Programar y operar robots Epson | Entornos con varias marcas, fabricación con CAD/CAM | Celdas ABB y validación antes de producción |

**Qué significa cada herramienta para nosotros.**

- **EPSON RC+ 7.0** es el entorno completo de un solo fabricante. Lo que se programa corre directamente en el controlador del robot, con acceso a todas las funciones, como `Jump`, `Pallet` y las E/S.
- **RobotStudio** fue la herramienta de simulación más realista. Permite validar la lógica, las zonas y las E/S antes de pasar al robot real.
- **RoboDK** es la herramienta más flexible porque no depende de una marca. Sirve para generar trayectorias desde un modelo CAD y llevarlas a distintos robots.

---

## 9. Gripper neumático por vacío

### 9.1 Diseño

El gripper levanta cada huevo por **succión** en la parte superior de la cáscara. Se eligió una **ventosa de fuelle** porque su labio blando se adapta a la curvatura del huevo, sella con poca fuerza de contacto y no lo daña.

```mermaid
flowchart LR
    AIR["Aire comprimido<br/>(red del laboratorio)"] --> REG["Regulador de presión"]
    REG --> VAL["Electroválvula 24 V"]
    VAL --> VG["Generador de vacío<br/>(eyector Venturi)"]
    VG --> TUB["Manguera 6 mm OD"]
    TUB --> VENT["Ventosa de fuelle"]
    VENT --> EGG(["Huevo"])
    CTRL["Controlador T3-401S<br/>Salida digital 9"] -. "señal de mando" .-> VAL
```

<!-- VERIFICAR: que el esquema (regulador, electroválvula, eyector Venturi) coincida con lo realmente armado; ajustar el diagrama si se usó otra configuración. -->

### 9.2 Componentes

| Componente | Función |
|---|---|
| Ventosa de fuelle (silicona) | Se adapta a la superficie curva del huevo y hace el sello |
| Electroválvula | Abre y cierra el paso de aire según la salida digital del robot |
| Generador de vacío (eyector Venturi) | Genera el vacío a partir del aire comprimido |
| Manguera de 6 mm | Conecta las partes (el T3-401S tiene conectores neumáticos de 6 mm en el brazo) |
| Salida digital 9 del controlador | Señal de mando de la electroválvula |

### 9.3 Dimensionamiento de la ventosa

La fuerza de sujeción necesaria para levantar un huevo (masa ≈ 60 g) se estima con un factor de seguridad $S$:

$$
\begin{aligned}
F_{\text{necesaria}} &= m \, (g + a) \, S \\
&= 0.06\,\mathrm{kg} \cdot (9.81 + 10)\,\mathrm{m/s^2} \cdot 2 \\
&\approx 2.4\,\mathrm{N}
\end{aligned}
$$

con una aceleración vertical supuesta $a = 10\ \mathrm{m/s^2}$ y un factor de seguridad $S = 2$.

La fuerza que ejerce una ventosa es $F = \Delta p \cdot A$. Con un vacío de $\Delta p = 40\ \mathrm{kPa}$, el área y el diámetro mínimos son:

$$
A = \frac{F}{\Delta p} = \frac{2.4\,\mathrm{N}}{40\,000\,\mathrm{Pa}} \approx 6 \times 10^{-5}\,\mathrm{m^2}
\quad\Rightarrow\quad
d = \sqrt{\frac{4A}{\pi}} \approx 9\,\mathrm{mm}
$$

Con una ventosa de diámetro mayor y un vacío moderado hay holgura suficiente. Para un objeto frágil como el huevo conviene un vacío moderado y regulado, ya que un vacío excesivo marca la cáscara.

### 9.4 Configuración de las E/S digitales

| Señal | Tipo | Función | Estado |
|---|---|---|---|
| Salida digital 9 | Salida | Mando de la electroválvula | **OFF** = ventosa aspirando (agarre). **ON** = ventosa sin vacío (reposo / soltar) |

La lógica es **invertida** respecto a lo intuitivo: el programa deja la salida 9 en `On` al iniciar (ventosa en reposo), la pasa a `Off` para **agarrar** y a `On` para **soltar**. Después de cada cambio se espera 0.3 s (`Wait 0.3`) para dar tiempo a que el vacío se genere o se libere.

<!-- VERIFICAR: la lógica On/Off de la salida 9 corresponde al código entregado; confirmar que coincide con el cableado/válvula real. -->

---

## 10. Plano de planta

La cubeta de cartón (≈ 30 × 30 cm, 30 posiciones) está fijada con cinta sobre la mesa de la celda, frente al robot. Se definió como un **pallet de 6 × 5** posiciones (6 a lo largo del eje X del pallet y 5 a lo largo del eje Y), numeradas de 1 a 30 recorriendo primero el eje X:

```
posición = c · 6 + r + 1      (r = 0..5 sobre X,  c = 0..4 sobre Y)
```

El plano está visto **desde arriba, con la base del robot en la parte inferior**. El eje X del pallet apunta hacia el frente (alejándose del robot) y el eje Y hacia la izquierda. Los dos huevos arrancan en **esquinas opuestas, sobre la diagonal de pendiente negativa**: el **huevo A** abajo a la derecha (la más cercana al robot) y el **huevo B** arriba a la izquierda (la más lejana).

```mermaid
block-beta
    columns 5
    p30["30 · Huevo B (inicio)"] p24["24"] p18["18"] p12["12"] p6["6 · Point_x"]
    p29["29"] p23["23"] p17["17"] p11["11"] p5["5"]
    p28["28"] p22["22"] p16["16"] p10["10"] p4["4"]
    p27["27"] p21["21"] p15["15"] p9["9"] p3["3"]
    p26["26"] p20["20"] p14["14"] p8["8"] p2["2"]
    p25["25 · Point_y"] p19["19"] p13["13"] p7["7"] p1["1 · Huevo A (inicio) · Origin"]
    space:5
    robot["Base del robot EPSON T3-401S"]:5

    classDef egg fill:#f9d56e,stroke:#b8860b,color:#000
    classDef ref fill:#cfe8ff,stroke:#1f6feb,color:#000
    classDef rob fill:#e0e0e0,stroke:#555,color:#000
    class p30,p1 egg
    class p6,p25 ref
    class robot rob
```

| Elemento | Posición del pallet | Ubicación en el plano |
|---|---|---|
| Huevo A (inicio) y `Origin` | 1 | Abajo a la derecha (cerca del robot) |
| `Point_x` (extremo del eje X) | 6 | Arriba a la derecha |
| `Point_y` (extremo del eje Y) | 25 | Abajo a la izquierda |
| Huevo B (inicio) | 30 | Arriba a la izquierda (lejos del robot) |

- **Huevo A** parte de la posición **1** (esquina del origen del pallet) y **huevo B** de la posición **30** (esquina opuesta).
- El `Pallet 1` se define con tres puntos enseñados con el robot: `Origin` (posición 1), `Point_x` (posición 6) y `Point_y` (posición 25). El controlador interpola las otras 27 posiciones.
## 11. Rutina de movimiento de los huevos (patrón de caballo)

### 11.1 Estrategia

El problema se separa en dos partes:

1. **Planificación (en el controlador, antes de mover el robot):** se calcula una secuencia de 30 casillas para cada huevo, donde cada paso es un movimiento de caballo, no se repite ninguna casilla y los dos huevos nunca coinciden.
2. **Ejecución:** se recorren los 29 pasos, y en cada paso se mueve primero un huevo y luego el otro.

**Cómo se calcula el recorrido (`Solve`):**

- Se usa **retroceso** (*backtracking*) recursivo sobre un tablero de 6 × 5 por cada huevo (`Brd`), guardando la secuencia en `Pth`.
- Para decidir a qué casilla ir primero se usa la **regla de Warnsdorff**: se prueban primero las casillas con **menos salidas libres**. Así el recorrido tiende a no dejar casillas aisladas.
- Los 8 movimientos del caballo se guardan en los vectores `dr` y `dc`.
- Para el huevo B se agrega una restricción: en el paso `n+1` no puede caer en la casilla donde estará A en ese mismo paso (`Pth(0, n+1)`).

**Verificaciones antes de mover (`main`):**

- **Colisión:** `Pth(0, i) = Pth(1, i)` para algún paso (dos huevos en la misma casilla).
- **Intercambio:** `Pth(0, i+1) = Pth(1, i)` y `Pth(1, i+1) = Pth(0, i)` (los dos huevos intercambian casillas, lo que es imposible físicamente).

**Orden de ejecución (`Palletized`):**

- Normalmente se mueve primero A y luego B.
- Si la casilla de destino de A está **ocupada por B** en ese momento (`Pth(0, i+1) = Pth(1, i)`), se mueve **primero B** para liberarla.

### 11.2 Diagrama de flujo del programa principal

```mermaid
flowchart TD
    A(["Inicio: Function main"]) --> B["Cargar movimientos del caballo<br/>dr(0..7), dc(0..7)"]
    B --> C["Solve(0, 0, 0, 1)<br/>Recorrido del huevo A desde la casilla 1"]
    C --> D{"¿found = 1?"}
    D -- "No" --> E(["Print «No tour for A» y salir"])
    D -- "Sí" --> F["Solve(1, 5, 4, 1)<br/>Recorrido del huevo B desde la casilla 30"]
    F --> G{"¿found = 1?"}
    G -- "No" --> H(["Print «No tour for B» y salir"])
    G -- "Sí" --> I["Imprimir tableros de A y B"]
    I --> J{"¿Pth(0,i) = Pth(1,i)<br/>para algún i de 1 a 30?"}
    J -- "Sí" --> K(["Print «Collision found!» y salir"])
    J -- "No" --> L{"¿Intercambio directo en algún paso?<br/>Pth(0,i+1) = Pth(1,i) y Pth(1,i+1) = Pth(0,i)"}
    L -- "Sí" --> M(["Print «Swap conflict» y salir"])
    L -- "No" --> N["Motor On, Accel 100,100, Speed 100"]
    N --> O["Home"]
    O --> P["On 9 (ventosa en reposo)"]
    P --> Q["Call Palletized"]
    Q --> R["Home"]
    R --> S([Fin])
```

### 11.3 Diagrama de flujo de la ejecución (`Palletized`)

```mermaid
flowchart TD
    A(["Palletized"]) --> B["Pallet 1, Origin, Point_x, Point_y, 6, 5"]
    B --> C["i = 1"]
    C --> D{"¿i ≤ 29?"}
    D -- "No" --> Z([Fin])
    D -- "Sí" --> E{"¿Pth(0,i+1) = Pth(1,i)?<br/>(destino de A ocupado por B)"}
    E -- "Sí" --> F["MoveKnight(1, i)<br/>mover B primero"]
    F --> G["MoveKnight(0, i)"]
    E -- "No" --> H["MoveKnight(0, i)"]
    H --> I["MoveKnight(1, i)"]
    G --> J["i = i + 1"]
    I --> J
    J --> D
```

### 11.4 Secuencia de un traslado (`MoveKnight`)

```mermaid
sequenceDiagram
    participant P as Programa SPEL+
    participant R as Robot T3-401S
    participant V as Salida 9 (vacío)
    P->>R: Jump Pallet(1, casilla actual)
    P->>V: Off 9 (ventosa aspira)
    P->>P: Wait 0.3 s (se forma el vacío)
    P->>R: Jump Pallet(1, casilla siguiente) con el huevo
    P->>V: On 9 (ventosa suelta)
    P->>P: Wait 0.3 s (se libera el huevo)
    P->>P: Print origen -> destino
```

### 11.5 Diagrama de flujo del cálculo del recorrido (`Solve`)

```mermaid
flowchart TD
    A(["Solve(k, r, c, n)"]) --> B["Brd(k,r,c) = n<br/>Pth(k,n) = c*6 + r + 1"]
    B --> C{"¿n = 30?"}
    C -- "Sí" --> D(["found = 1 y salir"])
    C -- "No" --> E["d = 0"]
    E --> F{"¿d ≤ 7?"}
    F -- "No" --> G(["Retroceso: Brd(k,r,c) = 0, found = 0"])
    F -- "Sí" --> H["m = 0"]
    H --> I{"¿m ≤ 7?"}
    I -- "No" --> J["d = d + 1"]
    J --> F
    I -- "Sí" --> K{"¿Casilla destino dentro<br/>del tablero y libre?"}
    K -- "No" --> N["m = m + 1"]
    K -- "Sí" --> L{"¿Degree de la casilla = d?"}
    L -- "No" --> N
    L -- "Sí" --> M{"¿k = 0 o la casilla ≠ Pth(0, n+1)?"}
    M -- "No" --> N
    M -- "Sí" --> O["Solve(k, nr, nc, n+1)"]
    O --> P{"¿found = 1?"}
    P -- "Sí" --> Q(["Salir con found = 1"])
    P -- "No" --> N
    N --> I
```

### 11.6 Recorridos obtenidos

Salida esperada del programa (`Print "Knight A:"` / `Print "Knight B:"`). Cada número es el **orden de visita** de esa casilla; filas = `r`, columnas = `c`:

```
Knight A:                 Knight B:
  1 28 15 20  7            16 13  4 25 18
 14 21  8 27 16             5 26 17 14  3
 29  2 17  6 19            12 15 30 19 24
 22 13 24  9 26            27  6 23  2  9
  3 30 11 18  5            22 11  8 29 20
 12 23  4 25 10             7 28 21 10  1
```

Secuencia de posiciones del pallet (1–30) para cada huevo:

| Huevo | Secuencia |
|---|---|
| **A** | 1 → 9 → 5 → 18 → 29 → 21 → 25 → 14 → 22 → 30 → 17 → 6 → 10 → 2 → 13 → 26 → 15 → 23 → 27 → 19 → 8 → 4 → 12 → 16 → 24 → 28 → 20 → 7 → 3 → 11 |
| **B** | 30 → 22 → 26 → 13 → 2 → 10 → 6 → 17 → 28 → 24 → 11 → 3 → 7 → 20 → 9 → 1 → 14 → 25 → 21 → 29 → 18 → 5 → 16 → 27 → 19 → 8 → 4 → 12 → 23 → 15 |

**Propiedades verificadas:**

- Cada huevo visita **las 30 posiciones** exactamente una vez (29 movimientos de caballo cada uno).
- **No hay colisiones** (nunca están en la misma casilla en el mismo paso) **ni intercambios** de casilla.
- Hay un único paso donde cambia el orden de ejecución: en el **paso 23**, A quiere ir de la posición 12 a la 16 pero B está en la 16. Por eso B se mueve primero (16 → 27) y después A.

---

## 12. Resultados

### 12.1 Cantidades de la rutina

| Magnitud | Valor |
|---|---|
| Pasos de la rutina | 29 |
| Traslados totales (2 huevos × 29) | 58 |
| Instrucciones `Jump` (2 por traslado) | 116 |
| Cambios de la salida 9 | 116 (58 agarres y 58 liberaciones) |
| Esperas fijas (`Wait 0.3`) | 116 × 0.3 s = **34.8 s** de tiempo muerto |
| Pasos con orden invertido (B primero) | 1 (paso 23) |
| Posiciones visitadas por huevo | 30 de 30 |

### 12.2 Tiempos medidos

Para medir el tiempo de la rutina se agregó un temporizador de SPEL+ alrededor de `Palletized`:

```
TmReset 0
Call Palletized
Print "Tiempo de la rutina: " + Str$(Tmr(0)) + " s"
```

| Medición | Simulación (RC+ Simulator) | Robot real |
|---|---|---|
| Tiempo total de `Palletized` | ⚠️ COMPLETAR s | ⚠️ COMPLETAR s |
| Tiempo medio por traslado (total / 58) | ⚠️ COMPLETAR s | ⚠️ COMPLETAR s |
| Modo de potencia usado | – | ⚠️ COMPLETAR (Power Low / Power High) |

### 12.3 Desempeño del gripper y precisión

| Aspecto | Resultado |
|---|---|
| Traslados exitosos / total | ⚠️ COMPLETAR / 58 |
| Huevos caídos o desprendidos | ⚠️ COMPLETAR |
| Huevos dañados | ⚠️ COMPLETAR |
| Desviación al centro de las casillas (pallet interpolado vs casilla real) | ⚠️ COMPLETAR mm |
| Casillas donde hubo que corregir la posición | ⚠️ COMPLETAR |

### 12.4 Diferencias entre simulación y robot real

| Aspecto | Simulación | Robot real |
|---|---|---|
| Posición de las casillas | Exactas (pallet ideal) | Dependen de la calidad de los 3 puntos enseñados y de la cubeta |
| Gripper | No se simula el vacío ni el sello | Hay que esperar la formación del vacío (`Wait 0.3`) |
| Tiempo | Sin limitación de potencia | Depende de *Power Low/High* |
| Huevo | Sin masa ni fragilidad | Superficie curva, masa y riesgo de rotura |

Causas probables de las diferencias de posición y de tiempo:

- **Cubeta de cartón:** las casillas no están a paso perfectamente uniforme ni el pallet es perfectamente plano, mientras que el controlador interpola de forma lineal a partir de tres puntos.
- **Puntos enseñados a mano:** `Origin`, `Point_x` y `Point_y` tienen el error de quien los enseñó. Ese error se amplifica hacia las casillas lejanas. La repetibilidad del robot (±0.02 mm) no es el factor limitante.
- **Tiempos de vacío:** la espera fija de 0.3 s es un valor empírico, y el vacío real depende de la presión de aire y del sello.
- **Limitación de potencia:** en *Power Low* el controlador reduce velocidad y aceleración, por lo que el tiempo real puede ser mayor que el de la simulación.

---

## 13. Análisis, limitaciones y mejoras

- **El algoritmo no es óptimo, pero funciona.** Warnsdorff con retroceso encuentra rápido un recorrido válido. No busca el de menor distancia total ni el de menor tiempo.
- **Sin sensor de vacío.** El programa no verifica que el huevo esté realmente agarrado, solo espera 0.3 s. Un presostato conectado a una entrada digital permitiría confirmar el agarre y reintentar si falla.
- **Velocidad máxima con objetos frágiles.** Se usa `Speed 100` y `Accel 100, 100`. Para huevos conviene bajar la aceleración y la velocidad en los traslados con el huevo agarrado.
- **`LimZ` explícito.** `Jump` sube hasta el límite definido por `LimZ`. Se recomienda fijarlo explícitamente en el programa para controlar la altura de traslado.
- **No se define `Tool`.** La altura de la ventosa queda incluida implícitamente en la coordenada Z de los puntos enseñados. Definir una herramienta (`Tool`) con el desfase de la ventosa haría el programa independiente de la altura del gripper.
- **Cubeta reubicable.** Como los traslados se hacen con `Pallet(1, n)`, mover la cubeta solo requiere enseñar de nuevo los tres puntos del pallet. El resto del programa no cambia.

**Conclusión.** El laboratorio permitió comparar tres robots de distinta arquitectura, operar el T3-401S manualmente y por programa, y resolver un problema combinatorio (recorrido de caballo para dos huevos sin colisiones) integrando planificación y verificación en el controlador con un gripper de vacío comandado por una salida digital.

---

## 14. Evidencia de funcionamiento / Videos

> Los videos inician con la introducción oficial del laboratorio LabSIR.

| Video | Enlace |
|---|---|
| Simulación en EPSON RC+ 7.0 y ejecución física de la trayectoria completa | ⚠️ COMPLETAR (enlace) |
| Gripper neumático levantando un huevo | ⚠️ COMPLETAR (enlace) |

---

## 15. Anexos

- **Anexo A – Código EPSON RC+ 7.0 (SPEL+):** [`codigo/caballos_epson.txt`](codigo/caballos_epson.txt)
- **Anexo B – Archivo de puntos del proyecto (`Origin`, `Point_x`, `Point_y`):** ⚠️ COMPLETAR (ruta al archivo de puntos en el repositorio)
- **Anexo C – Plano de planta de la celda:** ⚠️ COMPLETAR (ruta a la imagen o SVG)
