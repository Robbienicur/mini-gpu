<div align="center">

<img src="assets/udlap-logo.png" alt="UDLAP" height="45">

<br><br>

# Mini-GPU

**Multiplicación e inversión de matrices de hasta 128×128 en una FPGA**

[![Verilog](https://img.shields.io/badge/Verilog-HDL-555555?style=flat-square)](rtl/)
[![Intel MAX 10](https://img.shields.io/badge/Intel-MAX%2010-0071C5?style=flat-square&logo=intel&logoColor=white)](#)
[![Quartus](https://img.shields.io/badge/Quartus%20Prime-Lite%2021.1-0071C5?style=flat-square)](quartus/)
[![MATLAB](https://img.shields.io/badge/MATLAB-serialport-e16737?style=flat-square&logo=mathworks&logoColor=white)](pc/)
[![ESP32](https://img.shields.io/badge/ESP32-UART-E7352C?style=flat-square&logo=espressif&logoColor=white)](esp32/)

</div>

---

Proyecto final de la materia de Sistemas Embebidos en la UDLAP.

La idea es usar la FPGA de la DE10-Lite como un acelerador para multiplicar e invertir matrices. Desde MATLAB se mandan las matrices por UART y la FPGA hace todas las cuentas, la computadora solo convierte los números y revisa que el resultado esté bien. Para multiplicar usamos 16 MACs trabajando en paralelo y para invertir usamos Gauss-Jordan in-place con pivoteo parcial. Todo va en punto fijo de 32 bits y el tamaño de la matriz se escoge en cada operación, desde 1×1 hasta 128×128, sin tener que volver a compilar.

| | |
|:--|:--|
| **Tarjeta** | Terasic DE10-Lite (Intel MAX 10 · 10M50DAF484C7G) |
| **Reloj** | 12.5 MHz (50 MHz entre 4) |
| **Operaciones** | `C = A·B` y `A⁻¹` con `det(A)` |
| **Tamaño** | 1×1 a 128×128 |
| **Números** | Punto fijo Q(32,20), de −2048 a 2047.999999 |
| **Comunicación** | MATLAB → ESP32 → UART a 115200 baudios |
| **Displays** | HEX5–HEX0 muestran los ciclos de la última operación |
| **LEDs** | LEDR0 singular, LEDR1 saturación, LEDR2 det negativo, LEDR9 ocupada |

## Cómo funciona

```
+-----------+  USB   +-----------+  UART 115200  +------------------------------------------+
|  MATLAB   |<------>|   ESP32   |<------------->| FPGA DE10-Lite                           |
| convierte |        |  puente   |   V10 / W10   |                                          |
| y compara |        | USB-UART  |               | uart_rx --> mini_gpu_top --> uart_tx     |
+-----------+        +-----------+               |                  |                       |
                                                 |         +--------+--------+              |
                                                 |         |                 |              |
                                                 |     multiplica         inversa           |
                                                 |     16 MACs            Gauss-Jordan      |
                                                 |                        16 carriles       |
                                                 |                                          |
                                                 | HEX0-5 ciclos         LEDR banderas      |
                                                 +------------------------------------------+
```

Todo dentro de la FPGA corre a 12.5 MHz. El reloj de la tarjeta es de 50 MHz, pero lo dividimos entre 4 porque a esa velocidad algunos cálculos no alcanzaban a terminar en un ciclo y de vez en cuando salían resultados raros. Como el cálculo tarda milisegundos y la UART tarda segundos, esa diferencia de velocidad ni se nota.

### Multiplicación

Un MAC es un circuito que multiplica dos números y los va sumando a lo que ya tiene guardado. En la FPGA hay 16 de ellos. En cada ciclo se lee un número de `A` y se le pasa a los 16 al mismo tiempo, y cada uno lo multiplica por una columna diferente de `B`. Cuando se termina de recorrer el renglón ya están listos 16 resultados de `C`.

```
A = | 2 3 |   B = | 6 7 |      ciclo 1:  MAC0 = 2·6 = 12         MAC1 = 2·7 = 14
    | 4 5 |       | 8 9 |      ciclo 2:  MAC0 = 12 + 3·8 = 36    MAC1 = 14 + 3·9 = 41
```

El acumulador es de 72 bits para que la suma no se desborde a la mitad, y el redondeo se hace una sola vez al final. Por eso el error de la multiplicación nunca pasa de medio paso de redondeo.

### Inversión

Es el mismo Gauss-Jordan que se hace a mano, con un cambio que tomamos del artículo de DasGupta. En vez de poner la identidad a un lado de la matriz, la inversa se va escribiendo encima de `A`. Así se ocupa la mitad de memoria y por eso alcanza para una matriz de 128×128. Para cada columna la FPGA hace lo siguiente.

1. Busca el número más grande de la columna y lo usa como pivote, eso es el pivoteo parcial.
2. Saca `1/pivote` con una tabla y dos vueltas de Newton-Raphson, porque un divisor en hardware sería lento y muy grande.
3. Multiplica el renglón del pivote por ese recíproco.
4. Elimina esa columna en los demás renglones, actualizando 16 columnas por ciclo.

```
| 4  7 |   pivote 4    | 0.25  1.75 |   pivote 2.5   |  0.6  -0.7 |
| 2  6 |  ---------->  | -0.5  2.5  |  ----------->  | -0.2   0.4 |    det = 4 · 2.5 = 10
```

El determinante sale casi gratis porque es el producto de los pivotes. Lo guardamos como mantisa y exponente, ya que en una matriz de 128×128 puede llegar a valores como 10¹⁶⁵.

### Módulos

| Archivo | Qué hace |
|:--|:--|
| `rtl/mini_gpu_top.v` | Máquina de estados, divisor de reloj, displays y LEDs |
| `rtl/multiplica.v` | Vector de 16 MACs con `B` repartida en 16 bancos |
| `rtl/inversa.v` | Gauss-Jordan in-place con pivoteo, 16 carriles y determinante |
| `rtl/recip_nr.v` | Recíproco con tabla y Newton-Raphson |
| `rtl/uart_rx.v` | Receptor UART con sincronizador de entrada |
| `rtl/uart_tx.v` | Transmisor UART |
| `rtl/decodificador.v` | Hexadecimal a 7 segmentos |

### Protocolo

| Dirección | Bytes | Contenido |
|:--|:--|:--|
| PC → FPGA | 1 | Operación, `1` multiplicar o `2` invertir |
| PC → FPGA | 1 | `n`, de 1 a 128 |
| PC → FPGA | 4·n² | `A` por renglones, int32 little-endian |
| PC → FPGA | 4·n² | `B`, solo para multiplicar |
| FPGA → PC | 4·n² | `C` o `A⁻¹` |
| FPGA → PC | 10 | Banderas, mantisa y exponente del determinante y ciclos |

## Cómo correrlo

### Requisitos

- Terasic DE10-Lite y Quartus Prime Lite 21.1
- ESP32 y Arduino IDE
- MATLAB R2019b o más nuevo, o Python 3 con `numpy` y `pyserial`

### Conexiones

| ESP32 | DE10-Lite (JP1) |
|:--|:--|
| TX2 · GPIO17 | pin 1 · V10 · `UART_RX` |
| RX2 · GPIO16 | pin 2 · W10 · `UART_TX` |
| GND | pin 12 · GND |

Hay que tener cuidado con el pin 11 del JP1, que es de 5 V y no debe conectarse al ESP32.

### Pasos

1. Abrir `quartus/mini_gpu.qpf` en Quartus, compilar y programar la tarjeta.
2. Subir `esp32/puente_esp32.ino` al ESP32 desde Arduino IDE.
3. Cambiar `PORT` en `pc/mini_gpu.m` por el puerto COM donde quedó el ESP32 y correr el script.

Al correrlo aparece un menú. Por ejemplo, para invertir una matriz de 3×3 se ve así.

```
1) A * B   2) inversa de A   3) prueba de tamanos   0) salir
Operacion: 2
Tamano n (1 a 128): 3
Matriz A (Enter = al azar): [2 1 1; 1 3 2; 1 0 0]
Resultado de la FPGA:
   -0.0000    0.0000    1.0000
   -2.0000    1.0000    3.0000
    3.0000   -1.0000   -5.0000
det FPGA = -0.99999237   det MATLAB = -1
Ciclos de la FPGA = 77  (0.00616 ms a 12.5 MHz)
```

La opción 3 prueba sola los tamaños de 2×2 a 128×128 y al final grafica cuántos ciclos tardó cada uno.

## Cómo está probado

Primero probamos cada módulo con su testbench, que están en `tb/`. Después simulamos el sistema completo mandándole bytes por la UART simulada, y comparamos cada resultado contra un modelo en Python que hace exactamente las mismas cuentas que el hardware.

Ya en el laboratorio corrimos 77 pruebas en la tarjeta desde MATLAB, buscando sobre todo los casos límite. Comparamos byte por byte lo que respondió la tarjeta contra lo que daba la simulación y salió idéntico, incluso el conteo de ciclos.

En este video se ve la tarjeta mientras corre las pruebas que se mandan desde MATLAB a través del ESP32. Los displays cambian con los ciclos de cada operación y los LEDs muestran el estado.

<p align="center">
  <a href="assets/prueba_matlab.mp4"><img src="assets/prueba_matlab.jpg" width="260" alt="Prueba de la Mini-GPU en la DE10-Lite"></a>
  <br>
  <sub>Click en la imagen para ver el video</sub>
</p>

| Grupo | Pruebas | Qué revisa |
|:--|:--:|:--|
| Tamaños de multiplicación | 14 | n de 1 a 128, incluyendo 15, 17, 31, 33 y 127 |
| Rango y redondeo | 12 | ±2047.99, −2048, saturación, medio paso de redondeo |
| Inversas normales | 21 | n de 1 a 128, escalares, matrices al azar, rotación |
| Pivoteo | 6 | identidad, permutación, antidiagonal de 128, ceros en la diagonal |
| Fuera de rango | 4 | triangular de 64, Hilbert de 4 y 6 |
| Singulares | 7 | ceros, renglones repetidos, rango 1 |
| Protocolo | 13 | bytes basura, peticiones seguidas, restos de memoria |

### Resultados

| Operación | Ciclos | Tiempo a 12.5 MHz | Error máximo |
|:--|--:|--:|--:|
| Multiplicación 64×64 | 17,920 | 1.4 ms | 4.8×10⁻⁷ |
| Multiplicación 128×128 | 137,216 | 11.0 ms | 4.8×10⁻⁷ |
| Inversa 64×64 | 17,794 | 1.4 ms | 4.8×10⁻⁶ |
| Inversa 128×128 | 133,890 | 10.7 ms | 1.8×10⁻⁶ |

El error de la inversa está medido con matrices de diagonal dominante. Con matrices mal condicionadas el error crece, algo que no se puede evitar del todo en punto fijo.

Esto es lo que ocupa el diseño según Quartus.

| Recurso | Uso |
|:--|--:|
| Elementos lógicos | 31,313 / 49,760 (63 %) |
| Memoria | 1,048,576 / 1,677,312 bits (63 %) |
| Multiplicadores de 9 bits | 268 / 288 (93 %) |

## Estructura

```
mini-gpu/
├── rtl/        # módulos en Verilog
├── tb/         # testbenches
├── quartus/    # proyecto, pines y restricciones de tiempo
├── esp32/      # puente USB a UART
├── pc/         # clientes en MATLAB y Python
└── assets/     # imágenes del README
```

## Equipo

Robbie Nicolas Curioso de Salazar · 186028<br>
Jorge Luis Rosas Castro · 182152

Profesor: Dr. Gerardo Ulises Díaz Arango<br>
Universidad de las Américas Puebla
