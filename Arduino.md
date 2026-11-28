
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

### 1. Capítulo 2.1 — Button & LED

#### 1.1. Objetivo

El objetivo de esta práctica es aprender a controlar un LED mediante un pulsador utilizando la placa ESP32-WROVER.

En las prácticas anteriores he aprendido a controlar los LED mediante las instrucciones del programa. En esta actividad introduzco un nuevo componente de entrada: el pulsador.

Cuando presiono el pulsador, el LED se enciende y, cuando lo suelto, se apaga.

#### 1.2. Componentes necesarios

Para realizar esta práctica he utilizado los siguientes materiales:

- Placa Freenove ESP32-WROVER.
- GPIO Extension Board.
- Protoboard.
- LED rojo.
- Pulsador de cuatro patas.
- Una resistencia de 220 Ω.
- Dos resistencias de 10 kΩ.
- Cables jumper.
- Cable USB.
- Arduino IDE.

**Fotografía — Materiales utilizados**

<!-- Añadir fotografía -->

---

#### 1.3. Entrada, salida y control

Un sistema de control automático está formado por tres partes fundamentales: entrada, salida y control.

| Elemento | Componente | Función |
|---|---|---|
| Entrada | Pulsador | Permite enviar información al ESP32. |
| Control | ESP32 | Procesa la información recibida. |
| Salida | LED | Ejecuta la acción indicada por el ESP32. |

El pulsador envía una señal digital al ESP32. El microcontrolador analiza esta señal y decide si debe encender o apagar el LED.

---

#### 1.4. ¿Cómo funciona un pulsador?

El pulsador es un componente electrónico que permite abrir y cerrar un circuito eléctrico de forma temporal.

Tiene cuatro patas agrupadas en dos pares de contactos que están conectados internamente.

Cuando presiono el pulsador, los dos grupos de contactos se conectan y se cierra el circuito. Cuando lo suelto, el circuito vuelve a abrirse.

En este montaje, cuando el pulsador está presionado, el GPIO13 recibe una señal LOW. Cuando no está presionado, recibe una señal HIGH gracias a la resistencia pull-up.

**Imagen — Funcionamiento del pulsador**

<!-- Añadir imagen del pulsador -->

---

#### 1.5. Diseño del circuito original

Para realizar esta práctica he seguido el circuito proporcionado en el enunciado y en el manual de Freenove.

El circuito original contiene tres resistencias:

- Una resistencia de 220 Ω para proteger el LED.
- Una resistencia de 10 kΩ en serie con GPIO13.
- Una resistencia de 10 kΩ que funciona como pull-up.

La resistencia de 220 Ω limita la corriente eléctrica que circula por el LED y evita que se dañe.

La resistencia pull-up mantiene la entrada en un estado HIGH cuando el pulsador no está presionado, evitando que el GPIO13 tenga un estado indefinido.

**Esquema original del circuito**

<!-- Añadir imagen del circuito de la profesora -->

**Diseño personal del circuito**

<!-- Añadir esquema realizado en Draw.io u otra herramienta -->

---

#### 1.6. Conexiones del circuito

| Componente | Primer extremo | Segundo extremo |
|---|---|---|
| Cable azul | GPIO2 | Resistencia de 220 Ω |
| Resistencia de 220 Ω | GPIO2 | Ánodo del LED |
| LED | Resistencia de 220 Ω | GND |
| Cable amarillo | GPIO13 | Primera resistencia de 10 kΩ |
| Primera resistencia de 10 kΩ | GPIO13 | Nodo del pulsador |
| Segunda resistencia de 10 kΩ | 3.3V | Nodo del pulsador |
| Pulsador | Nodo del pulsador | GND |

He utilizado GPIO2 como salida digital y GPIO13 como entrada digital.

Es importante utilizar una alimentación de 3.3 V para el circuito del pulsador, ya que los pines GPIO del ESP32 trabajan con este nivel de tensión.

---

#### 1.7. Montaje en la protoboard

Para montar el circuito he seguido los siguientes pasos:

1. He desconectado el cable USB del ESP32.
2. He identificado los pines GPIO2, GPIO13, 3.3V y GND.
3. He colocado el LED rojo en la protoboard.
4. He conectado GPIO2 al LED mediante una resistencia de 220 Ω.
5. He conectado la pata negativa del LED a GND.
6. He colocado el pulsador en la separación central de la protoboard.
7. He conectado GPIO13 mediante una resistencia de 10 kΩ al nodo del pulsador.
8. He colocado la segunda resistencia de 10 kΩ entre 3.3V y el nodo del pulsador.
9. He preparado la conexión del otro contacto del pulsador a GND.
10. He revisado las conexiones antes de alimentar el circuito.

Durante el montaje es importante comprobar las filas de la protoboard, la polaridad del LED y la orientación del pulsador.

**Fotografía 1 — Conexiones GPIO del ESP32**

<!-- Añadir fotografía -->

**Fotografía 2 — Montaje del LED**

<!-- Añadir fotografía -->

**Fotografía 3 — Montaje del pulsador**

<!-- Añadir fotografía -->

**Fotografía 4 — Circuito original completo**

<!-- Añadir fotografía -->

---

#### 1.8. Configuración de Arduino IDE

Para programar el ESP32 he utilizado la misma configuración que en las actividades anteriores.

| Configuración | Valor |
|---|---|
| Programa | Arduino IDE 2.3.11 |
| Placa | ESP32 Wrover Module |
| Puerto | COM3 |
| Lenguaje | C/C++ |
| GPIO del LED | 2 |
| GPIO del pulsador | 13 |

**Captura — Configuración de Arduino IDE**

<!-- Añadir captura -->

---

#### 1.9. Código Button & LED

El código utilizado corresponde al capítulo 2.1 del manual de Freenove.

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

**Captura — Código en Arduino IDE**

<img width="548" height="502" alt="image" src="https://github.com/user-attachments/assets/0c7f7652-f626-4592-bfc8-fc01eb94c900" />


**Archivo Sketch**



---

#### 1.10. Explicación del código

| Instrucción | Función |
|---|---|
| #define PIN_LED 2 | Identifica el pin del LED. |
| #define PIN_BUTTON 13 | Identifica el pin del pulsador. |
| void setup() | Configura los pines al iniciar el programa. |
| void loop() | Ejecuta continuamente las instrucciones. |
| pinMode() | Configura un pin como entrada o salida. |
| INPUT | Permite recibir información. |
| OUTPUT | Permite enviar una señal. |
| digitalRead() | Lee el estado de un pin digital. |
| digitalWrite() | Modifica el estado de un pin digital. |
| if | Comprueba si se cumple una condición. |
| else | Ejecuta una acción alternativa. |

En la función setup() configuro GPIO2 como salida y GPIO13 como entrada.

Después, en la función loop(), el ESP32 comprueba continuamente el estado del pulsador.

Si digitalRead() devuelve LOW, significa que el pulsador está presionado. En este caso, el programa envía una señal HIGH al LED para encenderlo.

Si el pulsador no está presionado, el programa envía una señal LOW al LED para apagarlo.

---

#### 1.11. Comprobación mediante el Monitor Serie

Para comprobar el funcionamiento del pulsador también he utilizado el Monitor Serie de Arduino IDE.

Al principio, el Monitor Serie no mostraba ninguna información porque el código original no contenía instrucciones de comunicación serie.

Para solucionar este problema he preparado una versión de diagnóstico añadiendo Serial.begin() y Serial.println().

```cpp
#define PIN_LED 2
#define PIN_BUTTON 13

void setup() {
  pinMode(PIN_LED, OUTPUT);
  pinMode(PIN_BUTTON, INPUT);
  Serial.begin(115200);
}

void loop() {
  if (digitalRead(PIN_BUTTON) == LOW) {
    digitalWrite(PIN_LED, HIGH);
    Serial.println("BOTON PULSADO - LED ON");
  } else {
    digitalWrite(PIN_LED, LOW);
    Serial.println("BOTON LIBRE - LED OFF");
  }

  delay(300);
}
```

La función Serial.begin(115209) inicia la comunicación entre el ESP32 y el ordenador.

La función Serial.println() permite mostrar información sobre el estado del pulsador.

De esta forma puedo comprobar si el ESP32 detecta correctamente las pulsaciones.

**Captura — Monitor Serie**

<!-- Añadir captura -->

---

#### 1.12. Funcionamiento del circuito

El funcionamiento esperado del circuito es el siguiente:

| Acción | GPIO13 | GPIO2 | LED |
|---|---|---|---|
| Sin pulsar | HIGH | LOW | Apagado |
| Pulsar | LOW | HIGH | Encendido |
| Mantener pulsado | LOW | HIGH | Encendido |
| Soltar | HIGH | LOW | Apagado |

Este sistema funciona de manera similar al timbre de una puerta, ya que solamente permanece activo mientras el pulsador está presionado.

**Fotografía — LED encendido**

<!-- Añadir fotografía -->

**Fotografía — LED apagado**

<!-- Añadir fotografía -->

#### 1.13. Vídeo personal de la práctica

En el siguiente vídeo se puede comprobar el funcionamiento del circuito Button & LED.

<!-- Añadir vídeo -->

---

### 2. Modificación del circuito: una resistencia menos

#### 2.1. Objetivo

En el enunciado de la actividad se propone diseñar el mismo circuito utilizando una resistencia menos.

El objetivo es simplificar el montaje sin modificar su funcionamiento.

#### 2.2. ¿Qué resistencia podemos eliminar?

Para simplificar el circuito podemos eliminar la resistencia de 10 kΩ situada en serie entre GPIO13 y el nodo del pulsador y sustituirla por una conexión directa.

Debemos conservar la resistencia de 220 Ω porque protege el LED.

También debemos conservar la resistencia pull-up de 10 kΩ porque mantiene la entrada GPIO13 en un estado definido cuando el pulsador no está presionado.

#### 2.3. Montaje del circuito simplificado

Los pasos para realizar esta modificación son:

1. Desconectar el cable USB.
2. Retirar la resistencia de 10 kΩ situada en serie con GPIO13.
3. Conectar GPIO13 directamente al nodo del pulsador.
4. Mantener la resistencia pull-up de 10 kΩ.
5. Mantener la resistencia de 220 Ω del LED.
6. Revisar las conexiones.
7. Cargar el mismo código de Button & LED.
8. Comprobar el funcionamiento del pulsador.

**Esquema — Circuito simplificado**

<!-- Añadir esquema -->

**Fotografía — Circuito con una resistencia menos**

<!-- Añadir fotografía -->

#### 2.4. Comparación de los circuitos

| Característica | Original | Simplificado |
|---|---|---|
| Número de resistencias | 3 | 2 |
| Resistencia del LED | 220 Ω | 220 Ω |
| Resistencia pull-up | 10 kΩ | 10 kΩ |
| Resistencia en serie con GPIO13 | 10 kΩ | No |
| Código Arduino | El mismo | El mismo |
| Funcionamiento esperado | Igual | Igual |

El circuito simplificado permite controlar el LED mediante el pulsador utilizando menos componentes.

No es necesario modificar el código porque los pines GPIO2 y GPIO13 mantienen las mismas funciones.

**Vídeo — Circuito simplificado**

<!-- Añadir vídeo -->

---

### 3. Capítulo 2.2 — Mini Table Lamp

#### 3.1. Objetivo

El objetivo de esta práctica es crear una pequeña lámpara controlada mediante un pulsador.

A diferencia de la actividad Button & LED, en esta práctica no es necesario mantener el pulsador presionado para que el LED permanezca encendido.

Cuando pulso el botón una vez, el LED se enciende. Cuando vuelvo a pulsarlo, el LED se apaga.

El funcionamiento es parecido al interruptor de una lámpara doméstica.

---

#### 3.2. Componentes necesarios

Para realizar esta práctica utilizo los mismos componentes que en el capítulo anterior:

- ESP32-WROVER.
- GPIO Extension Board.
- Protoboard.
- LED rojo.
- Pulsador.
- Una resistencia de 220 Ω.
- Dos resistencias de 10 kΩ.
- Cables jumper.
- Cable USB.

No es necesario modificar el circuito original, ya que la diferencia entre las dos prácticas se encuentra principalmente en el código.

---

#### 3.3. Diseño y montaje del circuito

El LED continúa conectado al GPIO2 y el pulsador al GPIO13.

GPIO2 funciona como salida digital y GPIO13 como entrada digital.

Para realizar la práctica Mini Table Lamp puedo reutilizar el montaje anterior y cargar un nuevo programa en Arduino IDE.

**Esquema — Mini Table Lamp**

<!-- Añadir esquema -->

**Fotografía — Montaje completo**

<!-- Añadir fotografía -->

---

#### 3.4. ¿Qué es el efecto rebote?

El efecto rebote es un fenómeno que se produce cuando presionamos o soltamos un pulsador.

Los contactos metálicos pueden realizar pequeñas vibraciones antes de alcanzar un estado estable.

Estas vibraciones son demasiado rápidas para que las personas podamos detectarlas, pero el ESP32 puede interpretarlas como varias pulsaciones diferentes.

Esto podría provocar que el LED se encendiera y apagara varias veces con una sola pulsación.

Para evitar este problema utilizamos una técnica llamada antirrebote o debounce.

En el programa utilizamos delay(20) para esperar 20 milisegundos y volver a comprobar el estado del pulsador.

De esta manera se reduce la posibilidad de detectar pulsaciones falsas.

**Imagen — Efecto rebote**

<!-- Añadir imagen de la página 51 del manual -->

---

#### 3.5. Código Mini Table Lamp

Para realizar esta práctica he utilizado el código correspondiente al capítulo 2.2 del manual de Freenove.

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

**Captura — Código Mini Table Lamp**

<!-- Añadir captura -->

**Archivo Sketch**

<!-- Añadir archivo o enlace Sketch_02.2_Tablelamp.ino -->

**Captura — Compilación y carga del programa**

<!-- Añadir captura -->

---

#### 3.6. Explicación del código

| Instrucción | Función |
|---|---|
| digitalRead() | Lee el estado del pulsador. |
| if | Comprueba si el pulsador está presionado. |
| delay(20) | Reduce el efecto rebote. |
| while | Espera mientras el pulsador permanece presionado. |
| reverseGPIO() | Invierte el estado del LED. |
| ! | Operador lógico de negación. |
| digitalWrite() | Modifica el estado de la salida. |

Primero, el programa comprueba si el pulsador está presionado.

Después espera 20 milisegundos y vuelve a comprobar su estado para confirmar que se trata de una pulsación real.

Si la pulsación es válida, ejecuta la función reverseGPIO() para cambiar el estado del LED.

A continuación, utiliza while para esperar hasta que el usuario suelte el pulsador.

Finalmente, vuelve a esperar 20 milisegundos y comprueba la liberación del pulsador para reducir el efecto rebote.

---

#### 3.7. ¿Qué hace la función reverseGPIO()?

La función reverseGPIO() recibe como parámetro el número del pin que queremos controlar.

```cpp
void reverseGPIO(int pin) {
  digitalWrite(pin, !digitalRead(pin));
}
```

La función digitalRead(pin) lee el estado actual del pin.

El operador ! invierte este estado:

| Estado actual | Estado invertido |
|---|---|
| HIGH | LOW |
| LOW | HIGH |
| 1 | 0 |
| 0 | 1 |

Después, digitalWrite() escribe el valor contrario en el pin.

Por lo tanto, si el LED está encendido, la función lo apaga. Si está apagado, lo enciende.

Esto permite utilizar un único pulsador para controlar los dos estados del LED.

---

#### 3.8. Funcionamiento de Mini Table Lamp

| Acción | Resultado esperado |
|---|---|
| Estado inicial | LED apagado |
| Primera pulsación | LED encendido |
| Soltar el pulsador | LED permanece encendido |
| Segunda pulsación | LED apagado |
| Soltar el pulsador | LED permanece apagado |

La principal diferencia respecto a Button & LED es que la lámpara conserva su estado después de soltar el botón.

**Fotografía 1 — Lámpara encendida**

<!-- Añadir fotografía -->

**Fotografía 2 — Lámpara apagada**

<!-- Añadir fotografía -->

#### 3.9. Vídeo personal de la práctica

En el siguiente vídeo se muestra el funcionamiento de Mini Table Lamp y cómo el LED cambia de estado al presionar el pulsador.

<!-- Añadir vídeo -->

---

### 4. Comparación entre Button & LED y Mini Table Lamp

| Característica | Button & LED | Mini Table Lamp |
|---|---|---|
| Entrada | Pulsador | Pulsador |
| Salida | LED | LED |
| Circuito | El mismo | El mismo |
| GPIO LED | 2 | 2 |
| GPIO pulsador | 13 | 13 |
| Primera pulsación | Enciende | Enciende |
| Al soltar | Apaga | Permanece encendido |
| Segunda pulsación | Enciende | Apaga |
| Efecto rebote | No tratado | Tratado |
| Ejemplo cotidiano | Timbre | Interruptor |

Gracias a estas dos prácticas he comprendido que podemos utilizar los mismos componentes electrónicos para realizar diferentes funciones simplemente modificando el programa.

---

### 5. Incidencias y soluciones

Durante la preparación de esta actividad he encontrado diferentes dificultades relacionadas con las conexiones de la protoboard y la programación del ESP32.

| Incidencia | Causa | Solución |
|---|---|---|
| Código incorrecto | Estaba utilizando el código del semáforo anterior. | Sustituirlo por el código Button & LED. |
| Dificultad para identificar los GPIO | Mi placa es diferente de la utilizada en el manual. | Identificar las etiquetas de mi GPIO Extension Board. |
| Dificultad con las conexiones | Confusión entre las filas y columnas de la protoboard. | Revisar las conexiones y los dos extremos de cada cable. |
| Monitor Serie vacío | El código original no enviaba información al ordenador. | Preparar un código de diagnóstico con Serial.begin() y Serial.println(). |
| Posibles pulsaciones falsas | Efecto rebote del pulsador. | Utilizar delay(20) y volver a comprobar su estado. |

Estas incidencias me han permitido comprender la importancia de revisar tanto las conexiones físicas como el código antes de realizar las pruebas.

---

### 6. Conclusión personal

Con esta actividad he aprendido a utilizar un pulsador como dispositivo de entrada y un LED como dispositivo de salida.

También he comprendido cómo el ESP32 puede recibir información, procesarla y ejecutar una acción según las instrucciones del programa.

Al principio me resultaba difícil identificar las conexiones de la protoboard y distinguir los pines GPIO de mi placa, ya que mi modelo ESP32-WROVER es diferente del modelo ESP32-S3 utilizado en el manual.

Durante la actividad he aprendido a revisar las conexiones, identificar los componentes y utilizar el Monitor Serie para diagnosticar posibles problemas.

Además, he comprendido la diferencia entre un pulsador de funcionamiento momentáneo y un sistema que mantiene su estado, como Mini Table Lamp.

Esta práctica me ha ayudado a conocer nuevas estructuras de programación, como if, else y while, y a entender la importancia del efecto rebote en los circuitos electrónicos.

Finalmente, he aprendido que utilizando el mismo circuito podemos conseguir diferentes comportamientos modificando únicamente el código del ESP32.

---

### 7. Bibliografía y recursos

- Manual Freenove C Tutorial, capítulo 2, páginas 46-53.
- Enunciado de la actividad M12UF1A2 — LED + Button.
- [Arduino IDE](https://www.arduino.cc/en/software)
- [Arduino Language Reference](https://docs.arduino.cc/language-reference/)
- [Repositorio Freenove](https://github.com/Freenove/Freenove_Ultimate_Starter_Kit_for_ESP32/tree/master/C/Sketches)
- [Página oficial de Freenove](https://www.freenove.com/)

[↑ Volver al índice](#2-índice-general)

---


[↑ Volver al índice](#2-índice-general)

---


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
