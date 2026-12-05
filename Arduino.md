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

### 1. Introducción y objetivo

En esta actividad voy a utilizar un LED RGB con una placa ESP32-WROVER y Arduino IDE.

Un LED RGB puede mostrar diferentes colores porque tiene tres canales de luz: rojo, verde y azul.

Vamos a realizar tres proyectos:

| Proyecto | Objetivo |
|---|---|
| 5.1 — Random Color Light | Generar colores aleatorios. |
| 5.2 — RGB LED Controlado | Seleccionar colores mediante programación. |
| 5.3 — Luz de Color Degradado | Crear cambios suaves entre diferentes colores. |

También aprenderemos a utilizar las funciones `random()`, `analogWrite()`, `setColor()` y `wheel()`.

---

### 2. ¿Qué es un LED RGB?

Un LED RGB es un componente electrónico que contiene tres pequeños LED dentro de una misma estructura.

RGB significa:

- **R = Red:** rojo.
- **G = Green:** verde.
- **B = Blue:** azul.

Al combinar estos tres colores con diferentes intensidades podemos obtener otros colores, como amarillo, naranja, morado, rosa y blanco.

#### 2.1. Diferencias entre un LED normal y un LED RGB

| LED normal | LED RGB |
|---|---|
| Elementos comunes: produce luz mediante corriente eléctrica y necesita limitar la corriente. | Elementos comunes: también produce luz mediante corriente eléctrica y necesita limitar la corriente. |
| Diferencias: normalmente tiene dos patas y emite un color fijo. | Diferencias: tiene cuatro patas y permite mezclar tres canales de luz para producir diferentes colores. |

#### 2.2. ¿Cómo funciona la mezcla de colores?

Cada color tiene un valor entre 0 y 255:

- `0` significa que el color está apagado.
- `255` representa la intensidad máxima.
- Los valores intermedios permiten controlar el brillo.

| Rojo | Verde | Azul | Color |
|---|---|---|---|
| 255 | 0 | 0 | Rojo |
| 0 | 255 | 0 | Verde |
| 0 | 0 | 255 | Azul |
| 255 | 255 | 0 | Amarillo |
| 255 | 0 | 255 | Magenta |
| 255 | 100 | 0 | Naranja |
| 255 | 255 | 255 | Blanco |

---

### 3. Materiales necesarios

Para realizar esta actividad he utilizado los siguientes componentes:

| Componente | Cantidad | Función |
|---|---|---|
| Freenove ESP32-WROVER | 1 | Ejecutar el programa. |
| GPIO Extension Board | 1 | Facilitar las conexiones. |
| Protoboard | 1 | Montar el circuito sin soldar. |
| LED RGB de ánodo común | 1 | Mostrar diferentes colores. |
| Resistencia de 220 Ω | 3 | Limitar la corriente de cada color. |
| Cable jumper rojo | 1 | Conectar GPIO4 con el canal rojo. |
| Cable jumper verde | 1 | Conectar GPIO0 con el canal verde. |
| Cable jumper azul | 1 | Conectar GPIO2 con el canal azul. |
| Cable jumper amarillo | 1 | Conectar 3,3 V con la pata común positiva. |
| Cable USB | 1 | Conectar el ESP32 al ordenador y cargar los programas. |

En total, he utilizado cuatro cables jumper y tres resistencias de 220 Ω.

#### 3.1. Fotografía de los materiales

**Fotografía — Materiales utilizados en la actividad A3**

<img width="700" height="738" alt="image" src="https://github.com/user-attachments/assets/fc0691c8-d8df-499e-905e-e8332a088bfd" />

---

### 4. Diseño del circuito

Para realizar esta actividad he seguido el esquema proporcionado en la página 4 del documento M12UF1A3.

En el esquema original aparecen los pines GPIO40, GPIO39 y GPIO38.

Sin embargo, debemos utilizar los pines GPIO4, GPIO0 y GPIO2 de la GPIO Extension Board.

En mi caso utilizo una placa Freenove ESP32-WROVER.

#### 4.1. Esquema eléctrico del LED RGB

```text
                 ESP32-WROVER

3.3V ─────────────── COMÚN (+)
                         |
                         |── LED ROJO ── [220 Ω] ── GPIO4
                         |
                         |── LED VERDE ─ [220 Ω] ── GPIO0
                         |
                         |── LED AZUL ── [220 Ω] ── GPIO2
```

El LED es de ánodo común, por lo que su pata positiva compartida debe conectarse a 3,3 V.

Cada color está conectado a un GPIO diferente mediante una resistencia de 220 Ω.

#### 4.2. ¿Qué es el ánodo común?

Un LED RGB de ánodo común tiene una pata positiva compartida por los tres colores.

En este circuito conectamos esa pata a 3,3 V.

Los GPIO controlan el brillo de cada canal mediante PWM.

Cuando un GPIO mantiene el nivel bajo, permite que circule corriente por el canal correspondiente.

#### 4.3. Identificación de las cuatro patas

Según el modelo representado en el documento, las patas del LED son:

| Pata | Función | Conexión |
|---|---|---|
| R | Rojo | Resistencia y GPIO4 |
| Común (+) | Positivo compartido | 3,3 V |
| G | Verde | Resistencia y GPIO0 |
| B | Azul | Resistencia y GPIO2 |

La pata común suele ser la más larga en este tipo de LED. Antes de conectarlo es importante comprobar su orientación y el orden de las patas.

#### 4.4. Diseño

**Esquema original — Conexión del Hardware**

<!-- Añadir aquí la imagen del circuito proporcionada por el profesor. -->
<!-- La imagen debe mostrar las tres resistencias, el LED RGB y el cable amarillo de 3,3 V. -->

#### 4.5. Tabla de conexiones de mi protoboard (primer y segundo extremo)

He preparado el diseño del profesor para mi **ESP32-WROVER** utilizando los pines **GPIO4 (rojo), GPIO0 (verde) y GPIO2 (azul)**.

En esta distribución el LED está en el **lado A–E** y las tres resistencias cruzan la ranura central hacia el lado **F–J**.

**Atención:** las coordenadas siguientes describen el diseño elegido. Debo compararlas con la protoboard montada antes de escribir que son los agujeros exactos de mis fotografías.

##### 4.5.1. Colocación del LED RGB

| Pata del LED | Primer extremo (componente) | Segundo extremo (agujero) |
|---|---|---|
| Roja (R) | Pata del canal rojo | A40 |
| Común positiva (+) | Pata común del LED | A41 |
| Verde (G) | Pata del canal verde | A42 |
| Azul (B) | Pata del canal azul | A43 |

Las cuatro patas se colocan en **filas distintas**.

Este orden de posiciones solo es válido si el LED se orienta de modo que sus patas sean realmente **R–común (+)–G–B**.

La pata más larga suele ser la común, pero debo verificar el componente físico.

##### 4.5.2. Conexión de las tres resistencias

| Resistencia | Primer extremo | Segundo extremo |
|---|---|---|
| Roja, 220 Ω | E40 | H40 |
| Verde, 220 Ω | E42 | H42 |
| Azul, 220 Ω | E43 | H43 |

Cada resistencia tiene un extremo en **A–E** y otro en **F–J**.

Las resistencias cruzan la ranura central y limitan la corriente de los tres canales.

##### 4.5.3. Conexión de los cuatro cables jumper

| Cable | Primer extremo | Segundo extremo |
|---|---|---|
| Rojo | J25 (solo si esa fila corresponde eléctricamente a GPIO4) | J40 |
| Verde | GPIO0 (pin identificado en la placa) | J42 |
| Azul | GPIO2 (pin identificado en la placa) | J43 |
| Amarillo | EXT-3.3V de la Extension Board | D41 |

**Utilizo cuatro cables, no cinco.**

El amarillo conecta **directamente** EXT-3.3V con D41; no necesito un cable adicional para alimentar el carril positivo.

No debo conectar la pata común a 5 V.

**Comprobación de J25:** J25 solo es una conexión GPIO4 cuando GPIO4 de mi Extension Board comparte la misma fila conectada o se ha comprobado continuidad con ese agujero.

Debo fijarme en la etiqueta **4** de la placa negra y no confiar únicamente en el número 25.

Para GPIO0 y GPIO2 debo identificar sus pines marcados **0** y **2**.

##### 4.5.4. Esquema de las filas de la protoboard

```text
            A  B  C  D  E   |   F  G  H  I  J

Fila 40:    R  ·  ·  ·  E40 ─[220 Ω]─ H40 ─ J40 ← GPIO4

Fila 41:    +  ·  ·  D41          3.3V (amarillo)

Fila 42:    G  ·  ·  ·  E42 ─[220 Ω]─ H42 ─ J42 ← GPIO0

Fila 43:    B  ·  ·  ·  E43 ─[220 Ω]─ H43 ─ J43 ← GPIO2

                   ranura central
```

Este dibujo es esquemático. Las conexiones y filas de la tabla anterior son la referencia.

#### 4.6. ¿Por qué funciona el circuito?

Los cinco agujeros de **A a E** en una misma fila están conectados internamente.

Ocurre lo mismo entre **F y J**.

Sin embargo, la ranura central separa ambos grupos.

| Agujeros | ¿Están conectados? | Explicación |
|---|---|---|
| A40 y E40 | Sí | Misma fila y lado A–E |
| H40 y J40 | Sí | Misma fila y lado F–J |
| E40 y H40 | A través de la resistencia | La ranura central separa los dos lados |
| A41 y D41 | Sí | Misma fila y lado A–E |
| A42 y E42 | Sí | Misma fila y lado A–E |
| H42 y J42 | Sí | Misma fila y lado F–J |
| A43 y E43 | Sí | Misma fila y lado A–E |
| H43 y J43 | Sí | Misma fila y lado F–J |

En el **LED RGB de ánodo común**, la corriente circula desde el positivo de 3,3 V hacia el GPIO cuando ese canal se activa a nivel bajo.

##### 4.6.1. Recorrido del canal rojo

```text
EXT-3.3V
   |
Cable amarillo
   |
  D41 → A41 (común +)
          |
      LED rojo
          |
A40 → E40 → [220 Ω] → H40 → J40
                               |
                         Cable rojo
                               |
                         J25 → GPIO4
```

J25 debe estar conectado eléctricamente a GPIO4.

##### 4.6.2. Recorrido del canal verde

```text
3.3V → D41 → A41 (común +)
                 |
             LED verde
                 |
A42 → E42 → [220 Ω] → H42 → J42
                               |
                           Cable verde
                               |
                             GPIO0
```

##### 4.6.3. Recorrido del canal azul

```text
3.3V → D41 → A41 (común +)
                 |
              LED azul
                 |
A43 → E43 → [220 Ω] → H43 → J43
                               |
                           Cable azul
                               |
                             GPIO2
```

**¿Para qué sirven las resistencias?**

Limitan la corriente de cada color y protegen tanto el LED como los pines del ESP32.

No deben omitirse.

##### 4.6.4. Comprobación antes de encender

1. Desconectar el cable USB.
2. Verificar que la pata común del LED es realmente la positiva y llega a D41.
3. Verificar que el cable amarillo procede de **EXT-3.3V**, no de 5V ni de GND.
4. Confirmar que cada resistencia está **en serie** con uno de los canales de color.
5. Comprobar que no hay patas metálicas que unan accidentalmente dos filas.
6. Confirmar que **J25 equivale realmente a GPIO4** en mi Extension Board.
7. Solo después, conectar el USB y cargar el programa de prueba.

---

### 5. Montaje del circuito en la protoboard

Para realizar el montaje, primero he desconectado el cable USB de la placa ESP32.

Después he seguido estos pasos:

1. He colocado el ESP32-WROVER en la GPIO Extension Board.
2. He identificado los pines GPIO4, GPIO0 y GPIO2.
3. En el diseño del lado A–E, coloco las patas R, común (+), G y B en A40, A41, A42 y A43; comparo esta distribución con mi circuito real.
4. He comprobado cuál es la pata común positiva.
5. Coloco tres resistencias de 220 Ω cruzando la ranura central: E40–H40, E42–H42 y E43–H43.
6. Conecto el cable rojo de J25 (únicamente si está unido a GPIO4) hasta J40.
7. Conecto el pin identificado como GPIO0 a J42 con el cable verde.
8. Conecto el pin identificado como GPIO2 a J43 con el cable azul.
9. Conecto el cable amarillo directamente entre EXT-3.3V y D41 (pata común positiva).
10. Reviso que no haya cortocircuitos y compruebo que J25 corresponde eléctricamente a GPIO4.
11. Finalmente, he conectado el ESP32 al ordenador mediante USB.

#### 5.1. Fotografía del montaje completo

**Fotografía — Circuito LED RGB con ESP32-WROVER**

<img width="692" height="1601" alt="image" src="https://github.com/user-attachments/assets/9376af63-717c-4313-9498-a50a4f12400a" />

#### 5.2. Fotografía de las conexiones

**Fotografía — Resistencias, cables y LED RGB**

<img width="900" height="1600" alt="image" src="https://github.com/user-attachments/assets/be5cd24d-ed93-4117-b62f-897cb284ceff" />

<img width="900" height="1600" alt="image" src="https://github.com/user-attachments/assets/c4785dfb-26d8-43a3-9f67-ced8bfeed00e" />

<img width="1080" height="1444" alt="image" src="https://github.com/user-attachments/assets/fd1b5134-a42a-408f-876b-f3316b058c83" />

---

### 6. Configuración de Arduino IDE

Para realizar esta actividad he utilizado Arduino IDE con mi placa Freenove ESP32-WROVER.

| Configuración | Valor |
|---|---|
| Software | Arduino IDE |
| Placa física | Freenove ESP32-WROVER |
| Placa seleccionada | ESP32 Wrover Module |
| Puerto | COM correspondiente; anteriormente COM3 |
| GPIO rojo | GPIO4 |
| GPIO verde | GPIO0 |
| GPIO azul | GPIO2 |
| Lenguaje | C/C++ |
| Control del brillo | PWM |

Para cargar cada programa he seguido estos pasos:

1. Abrir Arduino IDE.
2. Seleccionar la placa ESP32-WROVER.
3. Comprobar el puerto COM.
4. Abrir el código correspondiente.
5. Pulsar `Verify` para comprobar los errores.
6. Pulsar `Upload` para cargar el programa.
7. Observar el funcionamiento del LED RGB.

#### 6.1. Prueba previa de los tres canales (opcional)

Antes de realizar los proyectos, puedo comprobar que el cable rojo realmente controla **R**, el verde controla **G** y el azul controla **B**.

Utilizo el mismo `setColor()` que en el proyecto 5.1:

```cpp
const int ledPins[] = {4, 0, 2};

void setColor(int rojo, int verde, int azul) {
  analogWrite(ledPins[0], 255 - rojo);
  analogWrite(ledPins[1], 255 - verde);
  analogWrite(ledPins[2], 255 - azul);
}

void setup() {
  for (int i = 0; i < 3; i++)
    pinMode(ledPins[i], OUTPUT);

  setColor(0, 0, 0);
}

void loop() {
  setColor(255, 0, 0);
  delay(2000);

  setColor(0, 255, 0);
  delay(2000);

  setColor(0, 0, 255);
  delay(2000);
}
```

| Momento | Resultado esperado |
|---|---|
| Primeros 2 segundos | LED rojo |
| Siguientes 2 segundos | LED verde |
| Siguientes 2 segundos | LED azul |
| Después | La secuencia se repite |

Esta prueba permite comprobar las conexiones, pero no sustituye al código original del proyecto 5.1.

---

## Proyecto 5.1 — Random Color Light

### 5.1.1. Objetivo

El objetivo de este proyecto es conseguir que el LED RGB cambie de color automáticamente.

Para hacerlo utilizamos la función `random()`, que genera diferentes valores para rojo, verde y azul.

Así podemos crear muchas combinaciones de colores.

### 5.1.2. Código Arduino utilizado

Este es el código que he utilizado para el proyecto 5.1:

```cpp
const int ledPins[] = {4, 0, 2};

void setColor(int rojo, int verde, int azul) {
  analogWrite(ledPins[0], 255 - rojo);
  analogWrite(ledPins[1], 255 - verde);
  analogWrite(ledPins[2], 255 - azul);
}

void setup() {
  for (int i = 0; i < 3; i++)
    pinMode(ledPins[i], OUTPUT);

  setColor(0, 0, 0);
  randomSeed(micros());
}

void loop() {
  int rojo = random(0, 256);
  int verde = random(0, 256);
  int azul = random(0, 256);

  setColor(rojo, verde, azul);
  delay(200);
}
```

### 5.1.3. Explicación del código

El programa utiliza tres pines GPIO para controlar los colores rojo, verde y azul.

Primero se definen los pines mediante:

```cpp
const int ledPins[] = {4, 0, 2};
```

Después se crea la función `setColor()`, que permite controlar la intensidad de cada color utilizando `analogWrite()`.

En `setup()` configuramos los tres GPIO como salidas y apagamos inicialmente los canales del LED.

La función `randomSeed(micros())` inicializa la secuencia pseudoaleatoria utilizando un valor de tiempo.

Dentro de `loop()`, la función `random()` genera tres números, uno para cada color.

Después `setColor()` aplica los valores al LED RGB.

Finalmente, `delay(200)` espera 200 milisegundos antes de repetir el proceso.

| Instrucción | Función |
|---|---|
| `ledPins[]` | Define los GPIO4, GPIO0 y GPIO2. |
| `setColor()` | Controla el color del LED. |
| `analogWrite()` | Regula el brillo mediante PWM. |
| `pinMode()` | Configura los pines como salidas. |
| `setup()` | Se ejecuta una vez al iniciar. |
| `loop()` | Se repite continuamente. |
| `random()` | Genera números pseudoaleatorios. |
| `randomSeed()` | Inicializa la secuencia pseudoaleatoria. |
| `micros()` | Obtiene el tiempo transcurrido en microsegundos. |
| `delay(200)` | Espera 0,2 segundos. |

### 5.1.4. ¿Por qué utilizamos 255 - rojo?

Nuestro LED RGB es de ánodo común.

Por eso invertimos los valores para controlar los colores mediante PWM.

Ejemplo:

```cpp
analogWrite(ledPins[0], 255 - rojo);
```

Si queremos rojo máximo:

```text
rojo = 255
255 - 255 = 0
```

El canal rojo recibe el nivel de salida adecuado para encenderse al máximo.

Si queremos apagar el rojo:

```text
rojo = 0
255 - 0 = 255
```

El canal rojo permanece apagado.

### 5.1.5. Resultado de mi práctica

Después de cargar el programa en la placa ESP32, he comprobado que el LED RGB cambia de color continuamente.

He observado diferentes colores, como:

- Rojo.
- Verde.
- Azul.
- Amarillo.
- Morado.
- Naranja.

Los colores cambian aproximadamente cada 200 milisegundos.

Esto ocurre porque el programa genera diferentes intensidades para los tres canales RGB.

**Resultado:** el LED cambia de color automáticamente y el proyecto 5.1 funciona como esperaba.

### 5.1.6. Evidencias de la práctica

**Captura 1 — Código del proyecto 5.1**

<img width="541" height="388" alt="image" src="https://github.com/user-attachments/assets/daaf086e-d4e2-47db-bb87-bb06dafce1e8" />

**Captura 2 — Programa cargado correctamente**

<img width="543" height="479" alt="image" src="https://github.com/user-attachments/assets/2906711c-fb77-48f4-9928-26f6b755e75e" />

**Fotografía 1 — LED RGB encendido**

<img width="970" height="1600" alt="image" src="https://github.com/user-attachments/assets/07ecb1e2-8853-4c57-982d-7a356474ced3" />

**Fotografía 2 — Otro color del LED RGB**

<!-- Añadir fotografía con un color diferente. -->

### 5.1.7. Vídeo personal del proyecto 5.1

https://github.com/user-attachments/assets/86fb9ac9-3eb8-40c1-9a14-d6478304036f



https://github.com/user-attachments/assets/15936586-acb9-4a8c-aab8-f8d0461c2b1a



### 5.1.8. Preguntas

#### Pregunta 1. ¿Qué diferencias existen entre un LED normal y un LED RGB?

Un LED normal suele tener dos patas y emite un único color.

En cambio, un LED RGB tiene cuatro patas y contiene tres canales de luz: rojo, verde y azul.

La principal diferencia es que el LED RGB permite combinar diferentes intensidades de los tres colores para producir muchos otros colores.

Los dos tipos necesitan limitar la corriente para evitar daños.

#### Pregunta 2. ¿Qué ocurre si conectamos GPIO4 a la pata verde y GPIO0 a la pata roja?

Si intercambiamos estas conexiones, el programa seguirá funcionando, pero los canales rojo y verde estarán cambiados.

Por ejemplo, cuando el programa quiera mostrar rojo, encenderá el verde.

Esto ocurre porque el código continúa asociando GPIO4 con rojo y GPIO0 con verde.

En el modo aleatorio posiblemente continuaremos viendo muchos colores diferentes, pero las correspondencias entre los valores y los canales físicos serán incorrectas.

**Resultado esperado:** intercambio de los canales rojo y verde.

#### Pregunta 3. ¿Qué sucede si comentamos setColor(rojo, verde, azul) dentro de loop()?

Si comentamos esta línea:

```cpp
// setColor(rojo, verde, azul);
```

El programa continúa generando números aleatorios, pero ya no envía estos valores al LED.

En mi código, dentro de `setup()` utilizamos:

```cpp
setColor(0, 0, 0);
```

Esto deja los tres canales apagados al comenzar.

Por lo tanto, si comentamos `setColor()` dentro de `loop()`, el LED debería permanecer apagado.

Esto sucede porque `random()` solamente genera los números y `setColor()` aplica esos valores al LED.

**Resultado esperado:** el LED permanece apagado.

---

## Proyecto 5.2 — RGB LED Controlado

### 5.2.1. Objetivo

En este proyecto vamos a aprender a controlar el color del LED RGB utilizando valores específicos.

A diferencia del proyecto anterior, no utilizaremos números aleatorios para seleccionar los colores.

He elegido dos colores:

- Rojo.
- Amarillo.

El objetivo es conseguir que el LED RGB muestre el color rojo durante 2 segundos y después el amarillo durante otros 2 segundos.

Para ello utilizamos la función `setColor()`.

---

### 5.2.2. Código Arduino utilizado

Utilizamos los mismos GPIO y la misma función `setColor()` del proyecto 5.1.

```cpp
const int ledPins[] = {4, 0, 2};

void setColor(int rojo, int verde, int azul) {
  analogWrite(ledPins[0], 255 - rojo);
  analogWrite(ledPins[1], 255 - verde);
  analogWrite(ledPins[2], 255 - azul);
}

void setup() {
  for (int i = 0; i < 3; i++)
    pinMode(ledPins[i], OUTPUT);

  setColor(0, 0, 0);
}

void loop() {
  // Color rojo
  setColor(255, 0, 0);
  delay(2000);

  // Color amarillo
  setColor(255, 255, 0);
  delay(2000);
}

---

### 5.2.3. Explicación del código

En este programa no utilizamos la función `random()` para elegir los colores.

En su lugar, indicamos directamente los valores de rojo, verde y azul.

**Primero ejecutamos:**

```cpp
setColor(255, 0, 0);
delay(2000);
```

Esto enciende solamente el canal rojo durante 2 segundos.

**Después ejecutamos:**

```cpp
setColor(255, 255, 0);
delay(2000);
```

Esto enciende los canales rojo y verde al máximo y apaga el azul.

La mezcla de luz roja y verde produce el color amarillo.

Como las instrucciones están dentro de `loop()`, la secuencia se repite continuamente.

---

### 5.2.4. Tabla de colores utilizados

| Color | Rojo | Verde | Azul | Tiempo |
|---|---|---|---|---|
| Rojo | 255 | 0 | 0 | 2 segundos |
| Amarillo | 255 | 255 | 0 | 2 segundos |

**¿Por qué aparece el rojo?**

Porque el canal rojo tiene intensidad máxima (255) y los canales verde y azul están apagados (0).

**¿Por qué aparece el amarillo?**

Porque mezclamos la luz roja (255) con la luz verde (255), mientras el canal azul permanece apagado.

No necesitamos un LED amarillo independiente.

---

### 5.2.5. Resultado esperado

El LED RGB debe alternar entre rojo y amarillo.

Primero muestra rojo durante 2 segundos y después amarillo durante otros 2 segundos.

El proceso se repite continuamente.

| Tiempo | Color esperado |
|---|---|
| 0–2 segundos | Rojo |
| 2–4 segundos | Amarillo |
| 4–6 segundos | Rojo |
| 6–8 segundos | Amarillo |

**Resultado de mi prueba:** pendiente de comprobar en el ESP32.

---

### 5.2.6. Evidencias

**Captura 1 — Código del proyecto 5.2**

<img width="766" height="486" alt="image" src="https://github.com/user-attachments/assets/c979c469-87ae-4732-8607-653ae83d96cc" />

<img width="559" height="485" alt="image" src="https://github.com/user-attachments/assets/c90ba4e6-dcdf-405c-b111-026414deb6ef" />

**Fotografía 1 — LED rojo**

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/28e8f879-8a1c-4629-86b4-9dc8e556eab8" />

<img width="900" height="1600" alt="image" src="https://github.com/user-attachments/assets/852e2d46-febc-4506-932d-749d227a7372" />

**Fotografía 2 — LED amarillo**

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/e3a84525-3a5d-45d2-ad6a-bccb4f554dab" />

---

### 5.2.7. Vídeo personal del proyecto 5.2

https://github.com/user-attachments/assets/14a7dca1-f55e-4142-b594-94346a8bb2e1

---

### 5.2.8. Preguntas:

#### Pregunta 1. ¿Qué función tenemos que dejar de utilizar para evitar colores aleatorios?

Tenemos que dejar de utilizar la función `random()`.

Esta función genera números pseudoaleatorios dentro del intervalo indicado.

En el proyecto 5.1 la utilizamos para generar intensidades diferentes de rojo, verde y azul.

En el proyecto 5.2 utilizamos valores fijos mediante `setColor()` para elegir los colores.

#### Pregunta 2. Utiliza al menos dos combinaciones RGB y explica por qué aparecen esos colores.

He elegido estas dos combinaciones:

**Primera combinación: rojo**

```cpp
setColor(255, 0, 0);
```

El canal rojo tiene una intensidad de 255, mientras que los canales verde y azul están apagados.

Por lo tanto, el LED RGB muestra el color rojo.

**Segunda combinación: amarillo**

```cpp
setColor(255, 255, 0);
```

Los canales rojo y verde tienen una intensidad máxima de 255 y el azul está apagado.

La mezcla de luz roja y verde produce el color amarillo.

#### Pregunta 3. ¿Podemos controlar los colores cambiando los intervalos de random()?

Sí. Podemos limitar los intervalos para controlar la gama de colores aleatorios.

Por ejemplo:

```cpp
int rojo = random(200, 256);
int verde = random(0, 80);
int azul = random(0, 50);
```

En este ejemplo el rojo tendrá siempre una intensidad alta, mientras que el verde y el azul tendrán intensidades más bajas.

Por esta razón, los colores resultantes tenderán hacia tonos rojizos.

Esto permite controlar la gama de colores, aunque los valores continúan siendo aleatorios dentro de los límites establecidos.

---

## Proyecto 5.3 — Luz de Color Degradado

### 5.3.1. Objetivo

En este proyecto vamos a realizar una transición suave entre diferentes colores utilizando un LED RGB.

A diferencia del proyecto 5.1, donde los colores cambian rápidamente de forma aleatoria, aquí queremos que el cambio sea progresivo.

Para conseguirlo utilizamos la función `wheel()`.

### 5.3.2. ¿Qué es un gradiente?

Un gradiente es una transición gradual entre dos o más colores.

Por ejemplo:

```text
ROJO → NARANJA → AMARILLO → VERDE
                              |
                              v
                            CIAN
                              |
                              v
                            AZUL
                              |
                              v
                           MORADO
                              |
                              v
                             ROJO
```

En lugar de cambiar de un color a otro de golpe, el LED muestra muchos colores intermedios.

### 5.3.3. Materiales y circuito

Para este proyecto utilizamos los mismos materiales y el mismo circuito del proyecto 5.1.

No es necesario cambiar los cables ni las resistencias.

Seguimos utilizando:

| Canal | GPIO | Resistencia |
|---|---|---|
| Rojo | GPIO4 | 220 Ω |
| Verde | GPIO0 | 220 Ω |
| Azul | GPIO2 | 220 Ω |
| Común (+) | 3,3 V | Conexión directa |

### 5.3.4. Código Arduino utilizado

Este código está adaptado a los pines GPIO4, GPIO0 y GPIO2 de mi ESP32-WROVER.

Mantengo el control mediante `analogWrite()` y añado la función `wheel()` para crear el degradado.

```cpp
const int ledPins[] = {4, 0, 2};

void setColor(int rojo, int verde, int azul) {
  analogWrite(ledPins[0], 255 - rojo);
  analogWrite(ledPins[1], 255 - verde);
  analogWrite(ledPins[2], 255 - azul);
}

// Convertir un color RGB de 24 bits
void setColor(long rgb) {
  int rojo = (rgb >> 16) & 0xFF;
  int verde = (rgb >> 8) & 0xFF;
  int azul = rgb & 0xFF;

  setColor(rojo, verde, azul);
}

// Calcular un color según una posición
long wheel(int pos) {
  pos = pos % 256;

  if (pos < 85) {
    return ((long)(255 - pos * 3) << 16)
         | ((long)(pos * 3) << 8);
  }
  else if (pos < 170) {
    pos = pos - 85;

    return ((long)(255 - pos * 3) << 8)
         | (long)(pos * 3);
  }
  else {
    pos = pos - 170;

    return ((long)(pos * 3) << 16)
         | (long)(255 - pos * 3);
  }
}

void setup() {
  for (int i = 0; i < 3; i++)
    pinMode(ledPins[i], OUTPUT);

  setColor(0, 0, 0);
}

void loop() {
  for (int i = 0; i < 256; i++) {
    setColor(wheel(i));
    delay(20);
  }
}
```

### 5.3.5. Explicación del código

| Instrucción | Función |
|---|---|
| `ledPins[]` | Define los GPIO utilizados. |
| `setColor(int,int,int)` | Envía las intensidades al LED. |
| `setColor(long rgb)` | Extrae los tres colores de un número RGB. |
| `wheel()` | Calcula un color según una posición. |
| `for` | Repite instrucciones mientras cambia la posición. |
| `if / else if / else` | Decide qué parte del degradado calcular. |
| `delay(20)` | Introduce una pausa entre cambios. |

#### 5.3.5.1. ¿Por qué utilizamos wheel()?

La función `wheel()` recibe un número entre 0 y 255 y calcula los valores RGB correspondientes.

Así podemos recorrer progresivamente una secuencia de colores.

Cada vez que cambia la posición, también cambia un poco la mezcla de colores.

Esto permite crear un degradado en lugar de cambios bruscos.

#### 5.3.5.2. ¿Qué significa 0xFF?

Es una representación hexadecimal.

`0xFF` equivale a 255 en decimal.

En el código se utiliza para obtener los valores rojo, verde y azul de un color almacenado en un solo número.

### 5.3.6. Resultado esperado

El LED RGB debe cambiar suavemente entre diferentes colores.

En lugar de saltar de rojo a verde, mostrará también las tonalidades intermedias.

El ciclo completo de 256 pasos con pausas de 20 milisegundos dura aproximadamente 5,12 segundos, sin contar el tiempo de ejecución de las instrucciones.

**Resultado de mi prueba:**

### 5.3.7. Evidencias

**Captura 1 — Código del degradado**

<img width="272" height="419" alt="image" src="https://github.com/user-attachments/assets/d5020356-cfc7-4a9c-9253-f0eeed7b3f36" />

<img width="500" height="476" alt="image" src="https://github.com/user-attachments/assets/7212bd28-c23c-468d-b1e0-a32fc10bab95" />

**Fotografía 1 — Primer color**

<img width="602" height="1600" alt="image" src="https://github.com/user-attachments/assets/b117fe70-6068-42c8-b8c1-1bdad153c7af" />

**Fotografía 2 — Color intermedio**

<img width="717" height="1600" alt="image" src="https://github.com/user-attachments/assets/674b5072-eb47-4ebe-a2dc-9e0ebacf1599" />

### 5.3.8. Vídeo personal del proyecto 5.3

https://github.com/user-attachments/assets/e06179bb-f4e0-4c87-b740-d367a5257da5

https://github.com/user-attachments/assets/b3ae7c2b-afe9-49f9-aa07-45a271a91020

### 5.3.9. Preguntas

#### Pregunta 1. ¿Qué diferencia hay respecto al proyecto anterior y qué es un gradiente?

En el proyecto anterior utilizamos colores específicos que cambian de manera directa.

En este proyecto, los colores cambian de forma progresiva.

Un gradiente es una transición suave entre diferentes colores.

En el código, la función `wheel()` calcula los colores intermedios y la función `setColor()` los aplica al LED.

El bucle `for` permite recorrer todos los valores de la secuencia, mientras que `delay(20)` introduce una pausa muy pequeña entre cada cambio.

Esto produce una transición visual suave.

#### Pregunta 2. ¿Qué es long y cuál es su diferencia con int?

`int` y `long` son tipos de datos que permiten almacenar números enteros.

En el ESP32-WROVER, ambos normalmente ocupan 32 bits.

En este ejercicio utilizamos `long` para almacenar un color RGB completo mediante un número de 24 bits.

Por ejemplo:

```cpp
long color = 0xFF8000;
```

Este valor representa una combinación de rojo, verde y azul.

Aunque en el ESP32 también podría utilizarse un `int` de 32 bits para estos valores, el manual utiliza `long` para representar el color completo.

#### Pregunta 3. Explica el funcionamiento de wheel().

La función `wheel()` recibe un número que representa una posición dentro de un ciclo de colores.

Según esa posición, calcula las intensidades de rojo, verde y azul.

Utiliza condiciones `if`, `else if` y `else` para dividir el ciclo en diferentes tramos.

De esta manera, el color cambia progresivamente y podemos generar un degradado continuo.

#### Pregunta 4. ¿Para qué sirve ledcWrite() y qué salida produce?

La función `ledcWrite()` se utiliza para establecer el ciclo de trabajo de una señal PWM en el ESP32.

PWM significa modulación por ancho de pulsos.

Permite regular el brillo del LED encendiendo y apagando una salida muy rápidamente.

Por ejemplo, un ciclo de trabajo intermedio produce aproximadamente un brillo intermedio.

En la API actual de Arduino-ESP32, `ledcWrite(pin, duty)` devuelve:

- `true` si consigue establecer el ciclo de trabajo.
- `false` si ocurre un error.

La señal física que controla es una salida PWM, no un voltaje analógico continuo.

En mi código he utilizado `analogWrite()` para controlar PWM de forma más sencilla.

**Nota:** el manual del profesor utiliza una versión anterior de las funciones LEDC. La configuración de estas funciones ha cambiado en versiones recientes de Arduino-ESP32.

---

### 7. Control y solución de incidencias técnicas

Durante la actividad es importante comprobar tanto las conexiones del circuito como el programa.

| Problema | Posible causa | Solución |
|---|---|---|
| El LED no se enciende | Alimentación incorrecta. | Comprobar la conexión de 3,3 V. |
| Solamente aparece un color | Algún canal no funciona. | Revisar las resistencias y GPIO. |
| Los colores están intercambiados | Los canales están conectados a pines equivocados. | Comprobar R, G y B. |
| El programa no se carga | Placa o puerto incorrecto. | Revisar Arduino IDE. |
| El LED no cambia de color | `setColor()` no se ejecuta. | Comprobar el código. |
| El degradado no es suave | Pausa demasiado grande o cálculo incorrecto. | Revisar `delay()` y `wheel()`. |

Antes de modificar el circuito, debemos desconectar el cable USB para evitar cortocircuitos.

También debemos comprobar que las resistencias sean de 220 Ω y que la pata común reciba 3,3 V, no 5 V.

---

### 8. Comparación de los tres proyectos

| Característica | 5.1 Random | 5.2 Controlado | 5.3 Degradado |
|---|---|---|---|
| Colores | Aleatorios | Elegidos | Progresivos |
| Utiliza `random()` | Sí | No | No |
| Utiliza `setColor()` | Sí | Sí | Sí |
| Utiliza `wheel()` | No | No | Sí |
| Tipo de cambio | Rápido e imprevisible | Entre colores fijos | Suave |
| Circuito | LED RGB | Mismo circuito | Mismo circuito |

---

### 9. Conclusión personal

Con esta actividad he aprendido cómo funciona un LED RGB y cómo podemos controlar diferentes colores utilizando una placa ESP32-WROVER.

He comprendido que un LED RGB contiene tres canales de luz: rojo, verde y azul. Al modificar la intensidad de estos canales, podemos obtener diferentes colores.

En el proyecto 5.1 he utilizado la función `random()` para generar colores aleatorios y he comprobado que el LED puede mostrar varios colores, como rojo, verde, azul, amarillo, naranja y morado.

Los proyectos 5.2 y 5.3 permiten aprender otras dos formas de controlar el LED: seleccionando colores fijos y creando transiciones suaves.

También he aprendido la función de las resistencias de 220 Ω, las conexiones GPIO y la importancia de utilizar correctamente la alimentación de 3,3 V.

Esta actividad me ayuda a comprender cómo un mismo circuito electrónico puede realizar diferentes funciones cambiando el código del programa.

---

### 10. Bibliografía y webgrafía

- M12UF1A3 — LED RGB.
- Manual Freenove ESP32 — RGB LED.
- [Arduino Language Reference](https://docs.arduino.cc/language-reference/)
- [Arduino IDE](https://www.arduino.cc/en/software)
- [Espressif — LED Control y PWM](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/ledc.html)
- [Guía de migración Arduino-ESP32 2.x a 3.0](https://docs.espressif.com/projects/arduino-esp32/en/latest/migration_guides/2.x_to_3.0.html)
- [Freenove](https://www.freenove.com/)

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
