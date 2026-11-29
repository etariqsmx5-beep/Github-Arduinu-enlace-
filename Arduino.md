
# ARDUINO & ESP32

## Cuaderno de prácticas y documentación técnica

## 1. Presentación

En este cuaderno voy a guardar las actividades que realizamos en clase de Arduino.

Aquí explicaré lo que he aprendido, los pasos que he seguido, los códigos utilizados y los resultados de cada práctica.

También añadiré capturas de pantalla, imágenes, vídeos, esquemas de los circuitos y los errores que he encontrado durante las actividades.

## 2. Índice general

### Actividades

- [A0 — Preparación del entorno](#a0)
- [A1 — Blink + Semáforo](#a1)
- [A2 — LED + Button](#a2)
- [A3 — LED RGB](#a3)
- [A4 — LED Bar](#a4)
- [A5 — Serial IO](#a5)
- [A6 — WiFi](#a6)

---

## A0
### Preparación del entorno


# 2. Investigación sobre Arduino

## 2.1. ¿Qué es Arduino?

Es una plataforma de creación de código abierto que permite crear diferentes tipos de microordenadores de una sola placa base. Está basada en hardware y software libre y fácil de usar para los creadores y desarrolladores.

Hay muchos dispositivos que se pueden conectar a Arduino, incluidos sensores, luces, actuadores, pantallas, altavoces y otros componentes.

---

## 2.2. ¿Cuáles son sus características más importantes?

Las características más importantes de Arduino son:

- **Fácil de programar:** Arduino utiliza un entorno de programación llamado Arduino IDE, que funciona en Windows, macOS y Linux.

- **Hardware y software libre:** Sus diseños y herramientas son de código abierto, lo que permite estudiar, modificar y compartir proyectos.

- **Microcontrolador:** Es el componente principal de la placa y se encarga de ejecutar las instrucciones del programa. El tipo de microcontrolador depende del modelo de Arduino.

- **Pines de entrada y salida:** Permiten conectar sensores, botones, luces y motores. Dispone de pines digitales y entradas analógicas.

- **Alimentación:** Algunas placas, como Arduino UNO R3, pueden funcionar mediante USB de 5 V o una fuente externa recomendada de 7 a 12 V.

- **Versatilidad:** Se puede utilizar para crear muchos proyectos diferentes, como robots, alarmas o sistemas de iluminación automática.

---

## 2.3. ¿Cuál es el origen de Arduino?

Arduino nació en el año 2005 en el Instituto de Diseño Interactivo de Ivrea, en Italia.

Este proyecto surgió porque los estudiantes necesitaban una herramienta económica y fácil de utilizar para aprender electrónica y programación en las aulas.

Con el tiempo, Arduino se hizo muy popular y empezó a utilizarse en escuelas, universidades y proyectos de robótica.

---

## 2.4. ¿Qué modelos de Arduino hay?

Los modelos más conocidos de Arduino son Arduino UNO R3, Arduino Mega 2560 y Arduino Leonardo. Cada modelo tiene diferentes características, como el número de pines, la memoria y el microcontrolador que utiliza.

### Tabla comparativa de los modelos de Arduino

| Características | Arduino UNO R3 | Arduino Mega 2560 | Arduino Leonardo |
|---|---|---|---|
| Microcontrolador | ATmega328P | ATmega2560 | ATmega32U4 |
| Voltaje de funcionamiento | 5 V | 5 V | 5 V |
| Voltaje de entrada recomendado | 7–12 V | 7–12 V | 7–12 V |
| Pines digitales | 14 | 54 | 20 |
| Entradas analógicas | 6 | 16 | 12 |
| Memoria Flash | 32 KB | 256 KB | 32 KB |
| Memoria SRAM | 2 KB | 8 KB | 2,5 KB |
| Reloj | 16 MHz | 16 MHz | 16 MHz |

---

## 2.5. ¿Para qué sirve Arduino?

Arduino sirve para crear proyectos electrónicos y controlar diferentes dispositivos mediante programación.

Con los **sensores**, puede recibir información del entorno, como la temperatura, la luz o el movimiento. Después, el **microcontrolador** procesa esa información y, mediante los **actuadores**, puede realizar acciones, como encender una luz o mover un motor.

Arduino se utiliza en diferentes ámbitos:

- **Proyectos personales:** creación de robots, luces decorativas y sistemas de automatización.

- **Educación y prototipos:** permite aprender programación y electrónica y probar nuevas ideas.

- **Industria y negocios:** se utiliza para desarrollar prototipos de sistemas de control, monitorizar procesos y recoger datos mediante sensores.

**Ejemplo:** Arduino puede detectar cuando una habitación está oscura y encender automáticamente una luz.

---

## 2.6. ¿Qué lenguaje utiliza Arduino?

Arduino utiliza un lenguaje de programación basado en **C/C++**, que es relativamente fácil de aprender gracias a sus funciones y bibliotecas.

Este lenguaje permite escribir instrucciones para controlar sensores, luces, motores y otros componentes electrónicos.

---

## 2.7. ¿Qué es Arduino IDE?

Arduino IDE (Entorno de Desarrollo Integrado) es un software gratuito y de código abierto que permite escribir, compilar y cargar programas en las placas Arduino. También ofrece herramientas para detectar errores y depurar programas compatibles.

Está compuesto por diferentes herramientas:

- **Editor de código:** permite escribir y modificar el código fuente.

- **Compilador:** convierte el código escrito en C/C++ en instrucciones que puede ejecutar el microcontrolador.

- **Herramienta de carga:** permite enviar el programa compilado a la placa Arduino mediante USB.

- **Depurador:** ayuda a detectar y corregir errores durante la ejecución, en placas compatibles.

Arduino IDE es compatible con Windows, macOS y Linux.

---

### 3. Instalación de Arduino IDE

#### 3.1. Descarga de Arduino IDE

Para descargar Arduino IDE, he entrado en la página oficial de Arduino:

https://www.arduino.cc/en/software

He seleccionado la versión para Windows y he descargado el programa.

La versión que he utilizado es **Arduino IDE 2.3.11**.

#### 3.2. Instalación en el equipo

Después de descargar Arduino IDE, he seguido estos pasos:

1. Abrir el archivo descargado.
2. Seguir las instrucciones de instalación.
3. Aceptar los permisos necesarios.
4. Completar la instalación.
5. Abrir Arduino IDE para comprobar que funciona.

He instalado el programa en la partición **D:** del ordenador del aula.

Arduino IDE nos permite escribir código, comprobar errores y cargar los programas en la placa ESP32.

**Captura — Arduino IDE instalado**

<p align="center">
  <img src="https://github.com/user-attachments/assets/ff8fbfa5-7478-49f7-97a0-a16dc99ab273" width="500" alt="Arduino IDE" />
</p>

---

### 4. Puesta a punto de Arduino IDE

#### 4.1. Comprobación del controlador CH343

En el enunciado se menciona el controlador CH343, que sirve para comunicar determinadas placas ESP32 con el ordenador mediante USB.

En mi caso, he utilizado la placa **Freenove ESP32-WROVER**.

Para comprobar la conexión USB:

1. He conectado la placa al ordenador mediante USB.
2. He abierto el Administrador de dispositivos de Windows.
3. He comprobado el apartado de puertos COM.
4. He identificado el puerto correspondiente a mi placa.

Mi placa se ha reconocido mediante el puerto **COM3**.

Esto me ha permitido comunicar Arduino IDE con el ESP32 y cargar los programas.

**Captura — Comprobación del puerto USB**

<img width="481" height="406" alt="image" src="https://github.com/user-attachments/assets/e267a7f7-f7f2-484f-bdcc-a7ec841f78ff" />

---

#### 4.2. Configuración del entorno de Arduino

Para poder programar mi placa ESP32, he instalado el paquete correspondiente en Arduino IDE.

He seguido estos pasos:

1. Abrir Arduino IDE.
2. Entrar en `File > Preferences`.
3. Buscar `Additional Boards Manager URLs`.
4. Añadir el siguiente enlace:

`https://espressif.github.io/arduino-esp32/package_esp32_index.json`

5. Guardar los cambios.
6. Abrir `Boards Manager`.
7. Buscar `esp32`.
8. Instalar `esp32 by Espressif Systems`.
9. Esperar a que termine la instalación.

Este paquete permite programar diferentes placas ESP32 desde Arduino IDE.

**Captura — Instalación de ESP32**

<img width="517" height="430" alt="image" src="https://github.com/user-attachments/assets/63660ce0-3470-4eab-aaef-b0527036e0c2" />

---

#### 4.3. Selección de la placa ESP32

Después de instalar el paquete ESP32, he seleccionado la placa que estoy utilizando.

He seguido estos pasos:

1. Abrir Arduino IDE.
2. Entrar en `Tools > Board`.
3. Buscar las placas ESP32.
4. Seleccionar `ESP32 Wrover Module`.

**Mi placa:** Freenove ESP32-WROVER.

**Modelo seleccionado:** ESP32 Wrover Module.

Es importante seleccionar correctamente la placa para poder cargar los programas sin errores.

**Captura — Selección de ESP32 Wrover Module**

*<img width="570" height="450" alt="image" src="https://github.com/user-attachments/assets/ff06c4c8-57a7-4e02-bb81-bcddacad1028" />
*

---

#### 4.4. Comprobación del puerto USB

Después de configurar la placa, he comprobado que Arduino IDE reconoce el puerto USB.

He seguido estos pasos:

1. Conectar el ESP32 al ordenador.
2. Abrir Arduino IDE.
3. Entrar en `Tools > Port`.
4. Seleccionar `COM3`.

En mi caso, he utilizado el puerto **COM3** para comunicar el ordenador con el ESP32.

**Captura — Puerto COM3**

*<img width="287" height="225" alt="image" src="https://github.com/user-attachments/assets/6ffbaefc-023c-44b5-a7e8-3bd06c907289" />
*

---

#### 4.5. Verificación del funcionamiento

Por último, he comprobado que Arduino IDE funciona correctamente y que puedo cargar programas en mi placa ESP32.

He seguido estos pasos:

1. Abrir Arduino IDE.
2. Seleccionar `ESP32 Wrover Module`.
3. Seleccionar el puerto `COM3`.
4. Abrir el programa de prueba.
5. Pulsar `Verify` para comprobar el código.
6. Pulsar `Upload` para cargarlo en el ESP32.
7. Esperar a que termine la carga.

En mi caso, el programa se ha compilado y cargado correctamente.

Arduino IDE ha mostrado los siguientes mensajes:

- `Done compiling`
- `Done uploading`
- `Hard resetting via RTS pin`

Esto significa que el programa se ha compilado y enviado correctamente a la placa ESP32.

**Captura — Programa cargado correctamente**

*<img width="759" height="416" alt="image" src="https://github.com/user-attachments/assets/0c5f0357-e5ca-45c4-819f-3a3f71beaa99" />
*

---

[↑ Volver al índice](#2-índice-general)

---


## A1
### Blink y Semáforo

### 1. Capítulo 0 — Blink

#### 1.1. Objetivo

El objetivo de esta práctica es aprender a controlar el parpadeo de un LED utilizando la placa ESP32 y Arduino IDE.

Con un programa, podemos hacer que el LED se encienda y se apague automáticamente.

#### 1.2. Lista de componentes

Para realizar esta práctica necesitamos:

- **Placa Freenove ESP32-WROVER:** permite ejecutar el programa.
- **Cable USB:** sirve para conectar la placa al ordenador, alimentarla y cargar el código.


#### 1.3. Configuración de Arduino IDE

##### 1.3.1. Selección del modo de carga

Para cargar el programa, primero he conectado la placa ESP32 al ordenador mediante un cable USB.

Después, en Arduino IDE, he seleccionado el modelo de mi placa: **ESP32 Wrover Module**.

Para enviar el código he utilizado la opción **Upload**.

##### 1.3.2. Selección del puerto serie

Después de conectar la placa al ordenador, he entrado en `Tools > Port` y he seleccionado el puerto **COM3**.

Este puerto permite la comunicación entre Arduino IDE y mi placa ESP32.

##### 1.3.3. Compilación y carga del programa

Para comprobar y cargar el programa he seguido estos pasos:

1. Abrir Arduino IDE.
2. Seleccionar la placa ESP32 Wrover Module.
3. Seleccionar el puerto COM3.
4. Abrir el programa Blink.
5. Pulsar **Verify** para comprobar si el código tiene errores.
6. Pulsar **Upload** para enviar el programa a la placa.
7. Comprobar que el programa se ha cargado correctamente.

---

#### 1.4. Control y solución de incidencias técnicas

Para evitar problemas durante las prácticas, es importante tomar algunas precauciones:

- **Desconectar el cable USB:** antes de colocar o cambiar LEDs, resistencias o cables jumper en la protoboard.
- **Revisar las conexiones:** comprobar que cada cable esté conectado en el lugar correcto.
- **Comprobar la polaridad del LED:** identificar correctamente la pata positiva (+) y la negativa (−).
- **Utilizar resistencias:** para limitar la corriente y evitar dañar los LEDs.
- **Comprobar la placa y el puerto:** verificar que hemos seleccionado el modelo ESP32 Wrover Module y el puerto COM correspondiente.

Estas precauciones nos ayudan a evitar errores de conexión y posibles daños en los componentes.

#### 1.5. Preguntas

##### 1.5.1. Información sobre el LED azul que parpadea

En el manual de Freenove se explica que el LED azul de la placa ESP32-S3 está conectado al pin GPIO2.

Con el programa Blink podemos hacer que este LED se encienda y se apague cada segundo.

En mi caso, he utilizado una placa ESP32-WROVER, que es diferente a la del manual.

##### 1.5.2. ¿Qué son void setup() y void loop()?

Son dos funciones que utilizamos cuando programamos en Arduino.

- **void setup():** se ejecuta una sola vez cuando encendemos la placa. Sirve para preparar los pines que vamos a utilizar.
- **void loop():** se repite todo el tiempo mientras la placa está encendida. Aquí ponemos las instrucciones que queremos que se repitan.

Por ejemplo, en el programa Blink, `loop()` hace que el LED se encienda y se apague continuamente.

##### 1.5.3. ¿Qué significa la línea #define LED_BUILTIN 2?

Esta línea sirve para darle un nombre al pin número 2.

```cpp
#define LED_BUILTIN 2
```

En vez de escribir el número 2 cada vez, podemos utilizar `LED_BUILTIN` en nuestro código.

Así es más fácil entender qué pin estamos utilizando.

##### 1.5.4. ¿Qué significa delay(1000);?

La función `delay()` sirve para hacer una pausa en el programa.

El número 1000 significa 1000 milisegundos, que es lo mismo que un segundo.

Por ejemplo:

- `delay(1000);` = 1 segundo.
- `delay(2000);` = 2 segundos.
- `delay(3000);` = 3 segundos.

En Blink, utilizamos esta función para dejar el LED encendido un segundo y apagado otro segundo.

##### 1.5.5. Funciones utilizadas en el script

| Función | ¿Para qué sirve? |
|---|---|
| `#define` | Para dar un nombre a un valor. |
| `void setup()` | Para preparar los pines al iniciar. |
| `void loop()` | Para repetir las instrucciones. |
| `pinMode()` | Para indicar si un pin es de entrada o salida. |
| `digitalWrite()` | Para encender o apagar el LED mediante un pin. |
| `HIGH` | Para poner el pin en nivel alto. |
| `LOW` | Para poner el pin en nivel bajo. |
| `delay()` | Para esperar un tiempo antes de continuar. |

**Referencia:** https://www.arduino.cc/reference/en/

---

### 2. Práctica 1 — LED

#### 2.1. Objetivo

En esta práctica vamos a aprender a conectar un LED a la placa ESP32 utilizando una protoboard y algunos cables.

La idea es conseguir que el LED se encienda y se apague utilizando un programa de Arduino.

#### 2.2. Componentes necesarios

Para hacer esta práctica he utilizado los siguientes materiales:

- **ESP32-WROVER:** es la placa que vamos a programar.
- **GPIO Extension Board:** nos facilita conectar los cables.
- **Protoboard:** sirve para colocar los componentes.
- **LED rojo:** es la luz que queremos encender.
- **Resistencia de 220 Ω:** sirve para proteger el LED.
- **Cables jumper:** sirven para conectar los componentes.
- **Cable USB:** conecta el ESP32 al ordenador.

#### 2.3. Diseño del circuito

<img width="553" height="317" alt="image" src="https://github.com/user-attachments/assets/f4af9899-f579-49a3-bf7a-a72fc341ae1b" />


#### 2.4. Montaje en la protoboard

Para montar el circuito, primero desconecto la placa ESP32 del ordenador para evitar problemas al colocar los componentes.

Después sigo estos pasos:

1. Coloco el LED rojo en la protoboard.
2. Compruebo cuál es la pata positiva y cuál es la negativa.
3. Coloco una resistencia de 220 Ω.
4. Conecto el LED al pin GPIO2 utilizando la resistencia.
5. Conecto la pata negativa del LED a GND.
6. Reviso que los cables estén bien colocados.
7. Conecto otra vez la placa al ordenador mediante USB.

Una vez conectado todo, ya puedo cargar el programa en Arduino IDE.

#### 2.5. Código Blink

Para hacer que el LED parpadee, utilizamos este código:

```cpp
#define LED_BUILTIN 2

void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000);

  digitalWrite(LED_BUILTIN, LOW);
  delay(1000);
}
```

Este programa hace que el LED se encienda durante un segundo y después se apague durante otro segundo.

Como está dentro de `void loop()`, se repite continuamente.

#### 2.6. Preguntas

##### 2.6.1. ¿Qué ocurre al conectar el jumper del pin 2 a 5V?

Si conectamos el LED a la alimentación de 5 V, manteniendo la resistencia y la conexión a GND, debería quedarse encendido todo el tiempo.

Esto pasa porque ahora recibe electricidad directamente y ya no depende de las instrucciones del programa.

Por eso, en lugar de parpadear, el LED debería permanecer encendido.

**Resultado de mi prueba:** Pendiente de comprobar.

**Importante:** antes de mover los cables debemos desconectar el USB. No hay que conectar 5 V directamente a un pin GPIO del ESP32.

##### 2.6.2. ¿Qué ocurre al conectar los jumpers a los polos de la pila?

Si conectamos el LED al positivo y al negativo de una pila de 5 V, con la resistencia colocada correctamente, debería encenderse.

En este caso, el LED no necesita el programa de Arduino para encenderse, porque recibe la electricidad directamente de la pila.

Por eso, debería quedarse encendido y no parpadear.

**Resultado de mi prueba:** Al final, he comprobado que ha quedado encendido y no parpadea.

#### 2.7. Evidencias del montaje

Aquí añadiré las fotografías del circuito.

**Captura 1 — Materiales utilizados**

<img width="1277" height="1955" alt="1000168281" src="https://github.com/user-attachments/assets/221a0e9e-9ba1-4a73-9026-e0f461f6d01e" />

**Captura 2 — Conexión del LED**

<img width="3056" height="3056" alt="1000166728" src="https://github.com/user-attachments/assets/cd6cfb45-74ce-4675-a579-180b9266fc38" />

**Captura 3 — Código Blink**

<img width="959" height="496" alt="image" src="https://github.com/user-attachments/assets/19e6754b-f71f-401a-aba1-8cee7201be8d" />

**Captura 4 — Funcionamiento del LED**

https://github.com/user-attachments/assets/48c9a594-656d-4e4d-be16-7d4a82ece9f9

---

### 3. Práctica 2 — Semáforo

#### 3.1. Objetivo

En esta práctica vamos a construir un semáforo con tres LED utilizando la placa ESP32.

La idea es conseguir que las luces se enciendan una detrás de otra, sin que estén encendidas al mismo tiempo.

Para hacerlo vamos a utilizar una protoboard, resistencias, cables y un programa en Arduino IDE.

#### 3.2. Componentes necesarios

Para montar el semáforo he utilizado estos materiales:

| Componente | Cantidad |
|---|---|
| ESP32-WROVER | 1 |
| GPIO Extension Board | 1 |
| Protoboard | 1 |
| LED rojo | 1 |
| LED azul | 1 |
| LED verde | 1 |
| Resistencias de 220 Ω | 3 |
| Cables jumper | Varios |
| Cable USB | 1 |

**Nota:** En mi montaje he utilizado un LED azul en lugar del amarillo, aunque en la actividad se pide utilizar rojo, amarillo y verde.

#### 3.3. Diseño del circuito en Draw.io

<img width="531" height="282" alt="image" src="https://github.com/user-attachments/assets/6c8ea9af-1579-4428-a2cb-0107c5191144" />

#### 3.4. Conexiones de la protoboard

Para montar el semáforo he colocado los tres LED en la protoboard y los he conectado a diferentes pines de la placa ESP32.

Cada LED tiene una resistencia de 220 Ω para evitar que pase demasiada corriente.

He utilizado los siguientes pines:

- **GPIO2:** LED rojo.
- **GPIO13:** LED azul.
- **GPIO14:** LED verde.

### Tabla de conexiones

| Conexión | Rojo | Azul | Verde |
|---|---|---|---|
| Pata larga (+) | J40 | J45 | J50 |
| Pata corta (−) | J41 | J46 | J51 |
| Resistencia 220 Ω | F40–F43 | F45–F48 | F50–F53 |
| Cable GPIO en protoboard | G43 | G48 | G53 |
| Pin GPIO | GPIO2 | GPIO13 | GPIO14 |
| Cable GND en protoboard | G41 | G46 | G51 |
| Conexión a tierra | GND | GND | GND |

Estas son las posiciones que he utilizado como referencia para conectar los componentes de mi semáforo.

#### 3.5. Código Arduino del semáforo

Después de conectar los LED, he utilizado este código para controlar las luces:

```cpp
#define LED_ROJO 2
#define LED_AZUL 13
#define LED_VERDE 14

void setup() {
  pinMode(LED_ROJO, OUTPUT);
  pinMode(LED_AZUL, OUTPUT);
  pinMode(LED_VERDE, OUTPUT);
}

void loop() {
  // LED ROJO - 3 segundos
  digitalWrite(LED_ROJO, HIGH);
  digitalWrite(LED_AZUL, LOW);
  digitalWrite(LED_VERDE, LOW);
  delay(3000);

  // LED AZUL - 3 segundos
  digitalWrite(LED_ROJO, LOW);
  digitalWrite(LED_AZUL, HIGH);
  digitalWrite(LED_VERDE, LOW);
  delay(3000);

  // LED VERDE - 1 segundo
  digitalWrite(LED_ROJO, LOW);
  digitalWrite(LED_AZUL, LOW);
  digitalWrite(LED_VERDE, HIGH);
  delay(1000);

  digitalWrite(LED_VERDE, LOW);
}
```

### Captura de código Semáforo:

<img width="859" height="539" alt="image" src="https://github.com/user-attachments/assets/121103b1-5017-4c0e-b209-7b2190cf7f23" />

### ¿Cómo funciona mi código?

Primero se enciende el LED rojo durante 3 segundos.

Después se apaga el rojo y se enciende el azul durante otros 3 segundos.

Por último, se apaga el azul y se enciende el verde durante 1 segundo.

Cuando termina, vuelve a empezar desde el rojo.

| LED | Tiempo |
|---|---|
| Rojo | 3 segundos |
| Azul | 3 segundos |
| Verde | 1 segundo |

Así consigo que las luces se enciendan por turnos y no todas a la vez.

#### 3.6. Montaje del circuito

Para montar mi semáforo, primero he desconectado el cable USB de la placa ESP32.

Después he seguido estos pasos:

1. He colocado los tres LED en la protoboard.
2. He comprobado las patas positivas y negativas de cada LED.
3. He colocado una resistencia de 220 Ω para cada LED.
4. He conectado los cables a los pines GPIO2, GPIO13 y GPIO14.
5. He conectado las patas negativas de los LED a GND.
6. He revisado que los cables estuvieran bien conectados.
7. He conectado la placa al ordenador con el cable USB.
8. He abierto Arduino IDE.
9. He seleccionado `ESP32 Wrover Module` y el puerto `COM3`.
10. He pulsado `Verify` para comprobar el código.
11. Después he pulsado `Upload` para cargarlo en la placa.

Al principio tuve que revisar algunas conexiones porque los LED no funcionaban como esperaba.

Después de corregir los cables y comprobar el código, conseguí que los tres LED se encendieran uno detrás de otro.

Para comprobarlo, también he grabado un vídeo donde se puede ver el funcionamiento del semáforo.

#### 3.8. Vídeo personal de la práctica

En este vídeo muestro el funcionamiento del semáforo que he montado con la placa ESP32. Los tres LED se encienden uno detrás de otro.

https://github.com/user-attachments/assets/42677446-6aaa-4988-a1eb-3cb9592470c9


#### 3.9. Evidencias


<img width="800" height="800" alt="1000168107" src="https://github.com/user-attachments/assets/92316690-c512-4f63-bd02-4c9fce3bbe46" />


<img width="800" height="800" alt="1000168116" src="https://github.com/user-attachments/assets/ebd81404-f170-4290-bc85-d187399888bf" />


<img width="802" height="800" alt="1000168124" src="https://github.com/user-attachments/assets/d054bfb7-1382-4d4d-b23f-661d281955ce" />


[↑ Volver al índice](#2-índice-general)

---


## A2
### LED + Button

### Capítulo 2.1 — Button & LED

#### 2.1.1. Objetivo

El objetivo de esta práctica es aprender a controlar el estado de un LED mediante un pulsador utilizando la placa ESP32-WROVER.

Cuando presiono el pulsador, el LED se enciende y, cuando lo suelto, se apaga.

---

#### 2.1.2. Entrada, salida y control

Un dispositivo de control automático está formado por tres partes fundamentales:

| Elemento | Componente | Función |
|---|---|---|
| Entrada | Pulsador | Envía información al ESP32. |
| Control | ESP32-WROVER | Procesa la información y ejecuta las instrucciones del programa. |
| Salida | LED rojo | Se enciende o se apaga según el estado del pulsador. |

En esta práctica, el ESP32 comprueba continuamente el estado del pulsador y decide si debe encender o apagar el LED.

---

#### 2.1.3. Lista de componentes

Para realizar esta práctica he utilizado los siguientes materiales:

| Componente | Cantidad |
|---|---|
| Freenove ESP32-WROVER | 1 |
| GPIO Extension Board | 1 |
| Protoboard | 1 |
| LED rojo | 1 |
| Pulsador de cuatro patas | 1 |
| Resistencia de 220 Ω | 1 |
| Resistencia de 10 kΩ | 2 |
| Cable jumper azul | 1 |
| Cable jumper amarillo | 1 |
| Cable jumper negro | 2 |
| Cable USB | 1 |

**Fotografía — Materiales utilizados**

<img width="1188" height="1598" alt="Materiales utilizados" src="https://github.com/user-attachments/assets/aba07e6a-6b6d-4c5c-9820-0a930015c7b5" />

---

#### 2.1.4. Funcionamiento del pulsador

El pulsador es un componente electrónico que permite abrir y cerrar un circuito eléctrico de manera temporal.

Tiene cuatro pines agrupados en dos pares de contactos que están conectados internamente.

Cuando presiono el pulsador, los dos grupos de contactos se conectan y se cierra el circuito. Cuando lo suelto, el circuito vuelve a abrirse.

En mi montaje, cuando el pulsador está presionado, GPIO13 recibe una señal LOW.

Cuando no está presionado, recibe una señal HIGH gracias a la resistencia pull-up.

**Imagen — Estructura del pulsador**

<img width="1204" height="1599" alt="apagada" src="https://github.com/user-attachments/assets/d62e1454-5df0-4040-a592-742c83a11e1d" />

---

#### 2.1.5. Diseño del circuito

Para realizar esta actividad he seguido el esquema proporcionado por la profesora en la página 8 del enunciado.

En el manual se utiliza una placa ESP32-S3, pero en mi caso he utilizado una placa Freenove ESP32-WROVER.

Por este motivo, he identificado los pines correspondientes de mi GPIO Extension Board.

El circuito utiliza tres resistencias:

- Una resistencia de 220 Ω para proteger el LED.
- Una resistencia de 10 kΩ en serie con GPIO13.
- Una resistencia pull-up de 10 kΩ para mantener estable la entrada del pulsador.

**Esquema eléctrico del circuito**

<!-- Añadir esquema eléctrico de la profesora -->

**Diseño del circuito en la protoboard**

<img width="1204" height="1599" alt="apagada" src="https://github.com/user-attachments/assets/d781f352-22c0-4a5f-aa57-0626587b3745" />

---

#### 2.1.6. Conexiones de mi circuito

Para realizar el montaje he utilizado cuatro cables jumper de diferentes colores.

##### Tabla de conexiones del LED

| Componente | Primer extremo | Segundo extremo |
|---|---|---|
| Cable azul | GPIO2, fila 27 derecha | Fila 40 derecha |
| Resistencia de 220 Ω | Fila 40 derecha | Zona de fila 44 derecha |
| LED rojo | Ánodo (+), conectado a la resistencia | Cátodo (-), zona de fila 45 |
| Cable negro | Fila del cátodo del LED | Carril azul izquierdo, GND |

##### Tabla de conexiones del pulsador

| Componente | Primer extremo | Segundo extremo |
|---|---|---|
| Cable amarillo | GPIO13, fila 27 izquierda | Zona de fila 49 izquierda |
| Primera resistencia de 10 kΩ | Zona de fila 49 izquierda | Nodo del pulsador, zona de fila 55 izquierda |
| Segunda resistencia de 10 kΩ | Nodo del pulsador, zona de fila 55 derecha | Carril rojo derecho, 3.3 V |
| Cable negro | Contacto del pulsador, zona de fila 57 izquierda | Carril azul izquierdo, GND |
| Pulsador | Contactos de señal, zona de fila 55 | Contactos de GND, zona de fila 57 |

Las filas indicadas son referencias aproximadas de mi montaje. Los componentes que deben compartir una conexión tienen que estar conectados a la misma pista eléctrica de la protoboard.

Es importante comprobar que los carriles utilizados reciben realmente GND y 3.3 V.

##### Función de los cables

| Color | Función |
|---|---|
| Azul | Conecta GPIO2 con el circuito del LED. |
| Amarillo | Conecta GPIO13 con el circuito del pulsador. |
| Negro | Conecta el LED y el pulsador a GND. |

---

#### 2.1.7. Montaje en la protoboard

Para realizar el montaje he seguido estos pasos:

1. He desconectado el cable USB del ESP32.
2. He identificado los pines GPIO2 y GPIO13.
3. He colocado el LED rojo en la parte derecha de la protoboard.
4. He conectado el cable azul desde GPIO2 hasta el circuito del LED.
5. He colocado una resistencia de 220 Ω para proteger el LED.
6. He conectado la pata negativa del LED a GND mediante un cable negro.
7. He colocado el pulsador atravesando la separación central de la protoboard.
8. He conectado el cable amarillo desde GPIO13 hasta una resistencia de 10 kΩ.
9. He colocado la segunda resistencia de 10 kΩ entre 3.3 V y el nodo del pulsador.
10. He conectado el otro contacto del pulsador a GND mediante el segundo cable negro.
11. He revisado todas las conexiones.
12. He conectado nuevamente el ESP32 al ordenador mediante USB.

Al principio he tenido dificultades para identificar las filas de la protoboard y los pines de mi placa.

Después de revisar las conexiones y corregir el montaje, he conseguido que el circuito funcione correctamente.

**Fotografía principal — Circuito completo**

En esta fotografía se puede observar el montaje final con el LED rojo, el pulsador, las tres resistencias y los cuatro cables jumper conectados a la placa ESP32-WROVER.

<img width="1204" height="1599" alt="Fottographia completo" src="https://github.com/user-attachments/assets/0230d2ba-79a1-4d9d-80de-137d66ba7562" />

---

#### 2.1.8. Código Button & LED

Después de montar el circuito, he utilizado el código correspondiente al capítulo 2.1 del repositorio de Freenove.

Este código también aparece en la página 50 del manual de referencia.

```cpp
#define PIN_LED 2
#define PIN_BUTTON 13

void setup() {
  pinMode(PIN_LED, OUTPUT);
  pinMode(PIN_BUTTON, INPUT);
}

void loop() {
  if (digitalRead(PIN_BUTTON) == LOW) {
    digitalWrite(PIN_LED, HIGH);
  } else {
    digitalWrite(PIN_LED, LOW);
  }
}
```

##### Configuración de Arduino IDE

| Configuración | Valor |
|---|---|
| Software | Arduino IDE 2.3.11 |
| Modelo físico | Freenove ESP32-WROVER |
| Placa seleccionada | ESP32 Wrover Kit (all versions) |
| Puerto | COM3 |
| GPIO del LED | GPIO2 |
| GPIO del pulsador | GPIO13 |
| Configuración del LED | OUTPUT |
| Configuración del pulsador | INPUT |
| Lenguaje | C/C++ |
| Sketch | Sketch_02.1_ButtonAndLed.ino |

##### Compilación y carga del programa

Primero he pulsado Verify para comprobar que el código no contiene errores de compilación.

Después he pulsado Upload para cargar el programa en la placa ESP32.

Arduino IDE ha mostrado los siguientes mensajes:

- `Hash of data verified.`
- `Hard resetting via RTS pin...`

Estos mensajes indican que los datos del programa se han escrito y verificado correctamente y que la placa se ha reiniciado.

**Captura — Selección de la placa, código y carga del programa**

<p align="center">
  <img width="548" height="502" alt="Código Button and LED y carga correcta" src="https://github.com/user-attachments/assets/0c7f7652-f626-4592-bfc8-fc01eb94c900" />
</p>

**Archivo Sketch — Button & LED**

<!-- Añadir enlace a Sketch_02.1_ButtonAndLed.ino -->

---

#### 2.1.9. Análisis del código

En este código utilizamos la estructura de control `if` para conocer el estado del pulsador.

En primer lugar, configuramos GPIO2 como salida mediante `OUTPUT` y GPIO13 como entrada mediante `INPUT`.

La función `digitalRead()` permite leer continuamente el estado del pulsador.

Si el pulsador está presionado, el GPIO13 recibe una señal LOW y el programa envía una señal HIGH al LED para encenderlo.

En caso contrario, se ejecuta la condición `else` y el LED se apaga.

| Instrucción | Función |
|---|---|
| `#define` | Define un nombre para el número del pin. |
| `setup()` | Configura los pines al iniciar el programa. |
| `loop()` | Repite continuamente las instrucciones. |
| `pinMode()` | Configura los pines. |
| `INPUT` | Configura un pin como entrada. |
| `OUTPUT` | Configura un pin como salida. |
| `digitalRead()` | Lee el estado del pulsador. |
| `digitalWrite()` | Controla el estado del LED. |
| `if` | Comprueba si se cumple una condición. |
| `else` | Ejecuta una acción alternativa. |
| `HIGH` | Nivel lógico alto. |
| `LOW` | Nivel lógico bajo. |

---

#### 2.1.10. Resultado de la práctica

Después de cargar el programa y revisar las conexiones, he comprobado el funcionamiento del circuito.

| Acción | GPIO13 | GPIO2 | Resultado |
|---|---|---|---|
| Sin pulsar | HIGH | LOW | LED apagado |
| Pulsar | LOW | HIGH | LED encendido |
| Mantener pulsado | LOW | HIGH | LED encendido |
| Soltar | HIGH | LOW | LED apagado |

El circuito funciona correctamente.

El LED solamente permanece encendido mientras mantengo presionado el pulsador.

Su funcionamiento es parecido al timbre de una puerta.

**Fotografía — LED encendido**

<img width="1204" height="1500" alt="image" src="https://github.com/user-attachments/assets/3ecee6f4-92ad-4205-8686-5e1e3c7af244" />


**Fotografía — LED apagado**

<img width="1204" height="1599" alt="apagada" src="https://github.com/user-attachments/assets/34b437bb-5f09-46ba-b036-6385762584a1" />

---

#### 2.1.11. Vídeo personal de la práctica

https://github.com/user-attachments/assets/018f1dc8-4c6e-40c0-8f06-7aec015517ec

---

### Capítulo 2.2 — Mini Table Lamp

#### 2.2.1. Objetivo

El objetivo de esta práctica es crear una pequeña lámpara controlada mediante un pulsador.

Cuando presiono el botón una vez, el LED se enciende. Cuando vuelvo a presionarlo, el LED se apaga.

A diferencia de la práctica anterior, no necesito mantener el pulsador presionado continuamente para que el LED permanezca encendido.

Su funcionamiento es parecido al interruptor de una lámpara doméstica.

---

#### 2.2.2. Lista de componentes

Para realizar esta práctica utilizo los mismos materiales que en el capítulo 2.1.

| Componente | Cantidad |
|---|---|
| Freenove ESP32-WROVER | 1 |
| GPIO Extension Board | 1 |
| Protoboard | 1 |
| LED rojo | 1 |
| Pulsador de cuatro patas | 1 |
| Resistencia de 220 Ω | 1 |
| Resistencia de 10 kΩ | 2 |
| Cable jumper azul | 1 |
| Cable jumper amarillo | 1 |
| Cable jumper negro | 2 |
| Cable USB | 1 |

No es necesario modificar las conexiones físicas del circuito.

La diferencia entre las dos prácticas se encuentra en el programa que cargamos en el ESP32.


<img width="1188" height="1598" alt="Materiales utilizados" src="https://github.com/user-attachments/assets/f2c08f42-b2a5-43ab-8573-7ebeb6225692" />


#### 2.2.3. Diseño y conexiones del circuito

Para realizar Mini Table Lamp reutilizo el montaje de Button & LED.

El LED permanece conectado a GPIO2 y el pulsador a GPIO13.

##### Tabla de conexiones del LED

| Componente | Primer extremo | Segundo extremo |
|---|---|---|
| Cable azul | GPIO2, fila 27 derecha | Fila 40 derecha |
| Resistencia de 220 Ω | Fila 40 derecha | Zona de fila 44 derecha |
| LED rojo | Ánodo (+), conectado a la resistencia | Cátodo (-), zona de fila 45 |
| Cable negro | Fila del cátodo del LED | Carril azul izquierdo, GND |

##### Tabla de conexiones del pulsador

| Componente | Primer extremo | Segundo extremo |
|---|---|---|
| Cable amarillo | GPIO13, fila 27 izquierda | Zona de fila 49 izquierda |
| Primera resistencia de 10 kΩ | Zona de fila 49 izquierda | Nodo del pulsador, zona de fila 55 izquierda |
| Segunda resistencia de 10 kΩ | Nodo del pulsador, zona de fila 55 derecha | Carril rojo derecho, 3.3 V |
| Cable negro | Contacto del pulsador, zona de fila 57 izquierda | Carril azul izquierdo, GND |
| Pulsador | Contactos de señal, zona de fila 55 | Contactos de GND, zona de fila 57 |

Las posiciones indicadas son referencias aproximadas de mi montaje.

Mantengo las mismas conexiones eléctricas, las tres resistencias y los cuatro cables jumper utilizados en la práctica anterior.

**Esquema eléctrico — Mini Table Lamp**

<!-- Añadir esquema -->

**Fotografía — Montaje completo de Mini Table Lamp**

<img width="710" height="1399" alt="montaje completo de mii tabla" src="https://github.com/user-attachments/assets/4b805212-e6ef-4ffc-b774-c2479380130d" />

---

#### 2.2.4. Código Mini Table Lamp

Para realizar esta práctica utilizo el código correspondiente al capítulo 2.2 del manual de Freenove, página 53.

```cpp
#define PIN_LED 2
#define PIN_BUTTON 13

void setup() {
  pinMode(PIN_LED, OUTPUT);
  pinMode(PIN_BUTTON, INPUT);
}

void loop() {
  if (digitalRead(PIN_BUTTON) == LOW) {
    delay(20);

    if (digitalRead(PIN_BUTTON) == LOW) {
      reverseGPIO(PIN_LED);
    }

    while (digitalRead(PIN_BUTTON) == LOW);
    delay(20);
    while (digitalRead(PIN_BUTTON) == LOW);
  }
}

void reverseGPIO(int pin) {
  digitalWrite(pin, !digitalRead(pin));
}
```

##### Configuración de Arduino IDE

| Configuración | Valor |
|---|---|
| Software | Arduino IDE 2.3.11 |
| Modelo físico | Freenove ESP32-WROVER |
| Placa seleccionada | ESP32 Wrover Kit (all versions) |
| Puerto | COM3, si no ha cambiado |
| GPIO del LED | GPIO2 |
| GPIO del pulsador | GPIO13 |
| Configuración del LED | OUTPUT |
| Configuración del pulsador | INPUT |
| Lenguaje | C/C++ |
| Sketch | Sketch_02.2_Tablelamp.ino |

##### Compilación y carga del programa

Para cargar el programa sigo estos pasos:

1. Abro Arduino IDE.
2. Selecciono ESP32 Wrover Kit (all versions).
3. Compruebo el puerto COM.
4. Abro el código Mini Table Lamp.
5. Pulso Verify para comprobar el código.
6. Pulso Upload para cargar el programa en el ESP32.
7. Compruebo el funcionamiento de la lámpara.

**Configuración y código Mini Table Lamp**

<img width="290" height="338" alt="image" src="https://github.com/user-attachments/assets/f667f03d-89fe-4e47-8e5a-19358c980960" />


**Captura — Compilación y carga del programa**

<img width="581" height="494" alt="image" src="https://github.com/user-attachments/assets/01521283-fc3c-4b89-8794-60d6db5c5fa0" />


**Archivo Sketch — Mini Table Lamp**

<!-- Añadir enlace a Sketch_02.2_Tablelamp.ino -->

---

#### 2.2.5. Análisis del código

El programa comprueba continuamente el estado del pulsador mediante la función `digitalRead()`.

Cuando detecta que el pulsador está presionado, espera 20 milisegundos mediante `delay(20)` y vuelve a comprobar su estado.

Si el pulsador continúa presionado, ejecuta la función `reverseGPIO()` para cambiar el estado del LED.

Después utiliza la estructura `while` para esperar hasta que el usuario suelte el pulsador.

Finalmente, realiza otra espera de 20 milisegundos y vuelve a comprobar el estado del pulsador para reducir el efecto rebote.

| Instrucción | Función |
|---|---|
| `digitalRead()` | Lee el estado del pulsador. |
| `if` | Comprueba si el pulsador está presionado. |
| `delay(20)` | Realiza una espera de 20 milisegundos. |
| `while` | Espera mientras el pulsador permanece presionado. |
| `reverseGPIO()` | Invierte el estado del LED. |
| `digitalWrite()` | Modifica el estado de la salida. |
| `!` | Invierte un valor lógico. |

---

#### 2.2.6. Efecto rebote

El efecto rebote es un fenómeno que se produce cuando presionamos o soltamos un pulsador.

Los contactos metálicos pueden producir pequeñas vibraciones antes de alcanzar un estado estable.

Estas vibraciones son demasiado rápidas para que las personas podamos detectarlas, pero el ESP32 puede interpretarlas como varias pulsaciones diferentes.

Esto podría provocar que el LED se encendiera y apagara varias veces con una sola pulsación.

Para reducir este problema utilizamos una técnica llamada antirrebote o debounce.

En este programa utilizamos `delay(20)` para esperar 20 milisegundos y volver a comprobar el estado del pulsador.

De esta manera se reduce la posibilidad de detectar pulsaciones falsas.

**Imagen — Efecto rebote del pulsador**

<img width="1050" height="1586" alt="efecte rebote" src="https://github.com/user-attachments/assets/02d67ed5-53ec-41db-bd35-b4153550bd73" />

---

#### 2.2.7. Función reverseGPIO()

La función `reverseGPIO()` permite leer el estado actual de un pin y escribir el valor contrario.

```cpp
void reverseGPIO(int pin) {
  digitalWrite(pin, !digitalRead(pin));
}
```

La función recibe como parámetro el número del pin que queremos controlar.

La función `digitalRead(pin)` lee el estado actual del pin.

El operador lógico `!` invierte el valor leído.

| Estado actual | Estado contrario |
|---|---|
| HIGH | LOW |
| LOW | HIGH |
| 1 | 0 |
| 0 | 1 |

Después, la función `digitalWrite()` escribe el valor contrario en el pin.

Por lo tanto, si el LED está encendido, la función lo apaga. Si está apagado, lo enciende.

Esto permite utilizar un único pulsador para controlar los dos estados de la lámpara.

---

#### 2.2.8. Resultado de la práctica

El funcionamiento esperado de Mini Table Lamp es el siguiente:

| Acción | GPIO13 | Estado del LED |
|---|---|---|
| Primera pulsación | LOW | Encendido |
| Soltar el pulsador | HIGH | Permanece encendido |
| Segunda pulsación | LOW | Apagado |
| Soltar el pulsador | HIGH | Permanece apagado |

El LED cambia de estado con cada pulsación y mantiene su estado después de soltar el botón.

La principal diferencia respecto a Button & LED es que no es necesario mantener el pulsador presionado para que la lámpara permanezca encendida.

**Fotografía 1 — Lámpara encendida**

<img width="1050" height="1586" alt="efecte rebote" src="https://github.com/user-attachments/assets/9b788d2c-2cb6-4f92-9c62-fda4085d46b1" />


**Fotografía 2 — Lámpara apagada**

<img width="1204" height="1599" alt="apagada" src="https://github.com/user-attachments/assets/beece6ab-8b71-4e81-99c9-4e4c4a7d6a15" />

---

#### 2.2.9. Vídeo personal de la práctica

En el siguiente vídeo se muestra el funcionamiento de Mini Table Lamp y cómo el LED cambia de estado cada vez que presiono el pulsador.

https://github.com/user-attachments/assets/fc89491b-136b-4696-b6d5-5856888440df

---

### Conclusión personal

Con esta actividad he aprendido a utilizar un pulsador como dispositivo de entrada y un LED como dispositivo de salida.

También he comprendido cómo el ESP32 recibe información, la procesa y ejecuta diferentes acciones según las instrucciones del programa.

Al principio he tenido dificultades para identificar los pines GPIO y realizar las conexiones en la protoboard, ya que mi placa ESP32-WROVER es diferente del modelo ESP32-S3 utilizado en el manual.

Durante la actividad he aprendido a revisar las conexiones, identificar las resistencias y configurar correctamente Arduino IDE.

También he comprendido la diferencia entre un pulsador de funcionamiento momentáneo y un sistema que mantiene su estado, como Mini Table Lamp.

He aprendido a utilizar las estructuras de control `if`, `else` y `while`, además de comprender la función `reverseGPIO()` y la importancia del efecto rebote.

Finalmente, he comprendido que podemos utilizar el mismo circuito electrónico para realizar diferentes funciones modificando únicamente el código del ESP32.

---

### Bibliografía y recursos

- Manual Freenove C Tutorial, capítulo 2, páginas 46-53.
- Enunciado M12UF1A2 — LED + Button, páginas 7-10.
- [Arduino IDE](https://www.arduino.cc/en/software)
- [Arduino Language Reference](https://docs.arduino.cc/language-reference/)
- [Repositorio Freenove](https://github.com/Freenove/Freenove_Ultimate_Starter_Kit_for_ESP32/tree/master/C/Sketches)
- [Página oficial de Freenove](https://www.freenove.com/)

[↑ Volver al índice](#2-índice-general)

---

## A3
### LED RGB

---

## A4
### LED Bar

---

## A5
### Serial IO

---

## A6
### WiFi

---

## Conceptos importantes

## Registro de incidencias

## Bibliografía y recursos
