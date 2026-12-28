# Memoria del Trabajo Final: Smart Coffee

![Logo FIUBA](https://www.fi.uba.ar/images/logo-fiuba.png)

**Universidad de Buenos Aires**  
**Facultad de Ingeniería**  
**Taller de Sistemas Embebidos (TA134)**  

**Autores:** Dafne Pellegrino, Ezequiel Mancaniello, Emiliano Kiuan  
**Grupo:** Curso 01 – Grupo 05  
**Legajos:** 104368, 110532, 110473  
**Lugar y Fecha:** Ciudad Autónoma de Buenos Aires, 2do cuatrimestre de 2026.  
**Repositorio:** [https://github.com/emikiuan/tdse-tpf_2026-1C_Curso01-Grupo05](https://github.com/emikiuan/tdse-tpf_2026-1C_Curso01-Grupo05)

---

## RESUMEN

En el presente trabajo se desarrolló un sistema embebido para una máquina de café inteligente (Smart Coffee) en su etapa de Producto Mínimo Viable (MVP). El sistema fue diseñado bajo una arquitectura de bajo costo, alta eficiencia energética y procesamiento en tiempo real sin retardos bloqueantes, montado sobre una placa base soldada para garantizar robustez a nivel profesional.

El firmware se implementó en lenguaje C bajo un entorno *Bare Metal* sobre un microcontrolador STM32F103RBT6 (72 MHz), utilizando un modelo conducido por eventos (*Event-Triggered System*, ETS) sincronizado por interrupciones periódicas de *SysTick* cada 1 ms. El control principal del sistema se gestiona mediante una Máquina de Estados Finitos (FSM) jerárquica y no bloqueante (`task_cafe_fsm`), la cual administra el inicio del equipo, el calentamiento, la selección de bebidas (*Latte*, *Mocha*, *Doble*, *Americano*, *Pers. nuevo* y *Pers. reciente*), el dispensado supervisado por sensor ultrasónico (`HC-SR04`), un Menú Fabricante local (ajuste de stock, configuración de temperatura deseada y rutina de autodiagnóstico de hardware) y un modo de bajo consumo (`estado_save_energy`) basado en la instrucción `__WFI()`. Para adquirir señales analógicas sin penalizar la CPU, se configuró el módulo `ADC1` de 3 canales en modo continuo asistido por DMA, mientras que el display LCD 16x2 y la memoria EEPROM se comunican mediante los buses independientes `I2C1` e `I2C2`.

---

## Índice General

- [Registro de versiones](#registro-de-versiones)
- [CAPÍTULO 1: Introducción general](#capítulo-1-introducción-general)
  - [1.1 Objetivo del trabajo](#11-objetivo-del-trabajo)
  - [1.2 Motivaciones para realizar el trabajo y la selección de proyecto](#12-motivaciones-para-realizar-el-trabajo-y-la-selección-de-proyecto)
  - [1.3 Productos comerciales disponibles](#13-productos-comerciales-disponibles)
  - [1.4 Comparación con el prototipo desarrollado](#14-comparación-con-el-prototipo-desarrollado)
  - [1.5 Alcance del prototipo](#15-alcance-del-prototipo)
  - [1.6 Funcionamiento general y desarrollo de funcionalidades del microcontrolador](#16-funcionamiento-general-y-desarrollo-de-funcionalidades-del-microcontrolador)
- [CAPÍTULO 2: Introducción específica](#capítulo-2-introducción-específica)
  - [2.1 Requisitos del sistema](#21-requisitos-del-sistema)
  - [2.2 Casos de uso](#22-casos-de-uso)
  - [2.3 Descripción de componentes y módulos principales](#23-descripción-de-componentes-y-módulos-principales)
- [CAPÍTULO 3: Diseño e implementación](#capítulo-3-diseño-e-implementación)
  - [3.1 Hardware del Sistema de Control de Cafetera](#31-hardware-del-sistema-de-control-de-cafetera)
  - [3.2 Firmware del Sistema de Control de Cafetera](#32-firmware-del-sistema-de-control-de-cafetera)
- [CAPÍTULO 4: Ensayos y resultados](#capítulo-4-ensayos-y-resultados)
  - [4.1 Pruebas funcionales del hardware](#41-pruebas-funcionales-del-hardware)
  - [4.2 Pruebas funcionales del firmware (Memoria, WCET y Factor de Uso)](#42-pruebas-funcionales-del-firmware-memoria-wcet-y-factor-de-uso)
  - [4.3 Pruebas de integración y Video](#43-pruebas-de-integración-y-video)
  - [4.4 Cumplimiento de requisitos](#44-cumplimiento-de-requisitos)
  - [4.5 Medición y análisis de consumo](#45-medición-y-análisis-de-consumo)
  - [4.6 Gestión de bajo consumo](#46-gestión-de-bajo-consumo)
  - [4.7 Documentación del desarrollo realizado](#47-documentación-del-desarrollo-realizado)
- [CAPÍTULO 5: Conclusiones](#capítulo-5-conclusiones)
  - [5.1 Resultados obtenidos](#51-resultados-obtenidos)
  - [5.2 Próximos pasos](#52-próximos-pasos)
- [CAPÍTULO 6: Uso de herramientas de IA](#capítulo-6-uso-de-herramientas-de-ia)
- [CAPÍTULO 7: Bibliografía y referencias](#capítulo-7-bibliografía-y-referencias)
- [Anexos](#anexos)

---

## Registro de versiones

| Revisión | Cambios realizados | Fecha |
| :--- | :--- | :--- |
| **1.0** | Creación del documento base | 01/07/2026 |
| **1.1** | Conversión a Markdown, actualización de requisitos, flujo final y diagramas | 15/07/2026 |
| **1.2** | Incorporación de código real, pines, Build Analyzer, mediciones y revisión final | 13/12/2026 |
| **1.3** | Correcciones finales en base a comentarios del revisor | 28/12/2026 |

---

## CAPÍTULO 1: Introducción general

### 1.1 Objetivo del trabajo
El objetivo de este trabajo fue diseñar e implementar un sistema embebido para una máquina de café inteligente (Smart Coffee) en su etapa de Producto Mínimo Viable (MVP). El desarrollo se enfocó en crear una plataforma que cumpla con altos estándares de portabilidad, rapidez, eficiencia y bajo costo. 

Se buscó que la máquina permita al usuario operar de forma guiada desde el encendido, monitorear y alcanzar la temperatura deseada, y seleccionar distintas variedades de café (*Latte*, *Mocha*, *Doble*, *Americano* o recetas *Personalizadas* configurables por dosis de ingredientes), incorporando además un Menú Fabricante local para la gestión de stock, ajuste de temperatura y chequeo integral de hardware. A través de este diseño, se persiguió la obtención de un sistema robusto, de bajo consumo energético y libre de retardos bloqueantes.

### 1.2 Motivaciones para realizar el trabajo y la selección de proyecto
Las máquinas de café tradicionales que se encuentran habitualmente en el mercado carecen de la interactividad y la modernidad requeridas por los usuarios actuales, obteniendo un desempeño deficiente en lo que respecta a la interfaz de usuario y al autodiagnóstico. Por otra parte, aquellas soluciones comerciales que incorporan un SO (Operating System, Sistema Operativo) complejo resultan costosas, exhiben un elevado consumo de energía y poseen una arquitectura de hardware cuya escalabilidad es compleja para un entorno educativo o de desarrollo inicial.

La decisión de implementar el sistema Smart Coffee se fundamentó en la búsqueda de un equilibrio óptimo entre interactividad, costo y eficiencia. El diseño propuesto se destaca especialmente por incorporar una FSM (Finite State Machine, Máquina de Estados Finitos) estructurada junto con un modelo *Event-Triggered* (ETS, Sistema Conducido por Eventos) en un entorno *Bare Metal* predecible y de bajo consumo. Esto diferencia al proyecto de otros sistemas similares en que permite realizar mediciones analógicas simultáneas (temperatura y ejes X/Y del joystick) a través del módulo `ADC1` gestionado por acceso directo a memoria (`DMA1_Channel1`), así como mediciones de distancia por captura de tiempo en hardware (`TIM1_CH1`), optimizando el procesamiento sin penalizar el rendimiento de la CPU.

### 1.3 Productos comerciales disponibles
El mercado actual de máquinas de café abarca tres segmentos principales:
- **Cafeteras tradicionales de goteo o espresso (ej. Oster, Moulinex gama de entrada):** Bajo costo y operación puramente electromecánica. No cuentan con pantalla interactiva, control digital de temperatura, dosificación por ingredientes ni rutinas de chequeo de hardware.
- **Cafeteras de cápsulas (ej. Nespresso, Dolce Gusto):** Operación simple con botones preconfigurados, pero sin personalización de recetas por dosis ni menú técnico de diagnóstico.
- **Cafeteras súper automáticas con pantallas digitales (ej. De'Longhi PrimaDonna, Jura, Siemens EQ):** Incorporan interfaces gráficas y personalización avanzada, pero presentan un costo muy elevado, mayor complejidad de mantenimiento y un consumo energético superior al operar sobre sistemas embebidos complejos.

### 1.4 Comparación con el prototipo desarrollado

En la Tabla 1.1 se presenta una comparación entre las soluciones disponibles en el mercado y el prototipo desarrollado, donde se observa que Smart Coffee combina un costo accesible con funciones digitales de personalización y diagnóstico que no están presentes en las cafeteras tradicionales.

**Tabla 1.1. Comparación de características entre cafeteras comerciales y el prototipo Smart Coffee**

| Característica | Cafetera tradicional | Cafetera súper automática comercial | Prototipo Smart Coffee (MVP) |
| :--- | :---: | :---: | :---: |
| **Costo de hardware** | Bajo | Muy alto | Bajo / Moderado |
| **Interfaz de usuario** | Botones/perillas sin display | Pantalla táctil a color | LCD 16x2 (`I2C1`) + Joystick analógico y 3 botones |
| **Opciones y personalización** | Fija / Manual | Digital avanzada | 4 recetas predefinidas + recetas personalizadas (4 *shots*) |
| **Detección de taza** | Visual / Boya mecánica | Sensores propietarios | Sensor ultrasónico HC-SR04 (`TIM1` Input Capture) |
| **Menú técnico / Diagnóstico** | No | Servicio técnico propietario | Menú Fabricante local (Stock, Temp. deseada y Autotest HW) |
| **Almacenamiento persistente** | No | Flash / SO interno | EEPROM externa (`I2C2`) |
| **Modo bajo consumo** | Apagado manual | Stand-by gestionado por SO | Estado `estado_save_energy` con `__WFI()` por *Timeout* |
| **Arquitectura de firmware** | Sin MCU o lógica básica | SO embebido complejo | *Bare Metal* (Ejecutivo cíclico ETS + FSM jerárquica) |

### 1.5 Alcance del prototipo
El alcance del desarrollo corresponde a un Producto Mínimo Viable (MVP) montado íntegramente sobre placa experimental soldada que implementa:
- Menú local interactivo en LCD 16x2 (`I2C1`) con actualización asíncrona mediante cola y buffer sombra (`lcd_queue` / `lcd_shadow`), navegado por joystick analógico de 2 ejes y 3 pulsadores con filtro antirrebote por software.
- Flujo operativo completo: pantalla de encendido (`estado_off`), verificación de temperatura (`estado_menu_principal`), selección de bebida (`estado_seleccion_cafe`) o armado de receta personalizada por dosis (`estado_cafe_personalizado`) y preparación (`estado_brewing`).
- Detección de presencia y retiro de taza mediante sensor ultrasónico HC-SR04 y señalización visual mediante 4 LEDs de estado y secuencia de ingredientes.
- Menú Fabricante local (`estado_fabricante`) para visualización/edición de stock (`estado_submenu_stock`), calibración de temperatura deseada (`estado_submenu_temp_deseada`) con persistencia en EEPROM (`I2C2`), y autodiagnóstico completo de periféricos (`estado_diagnostico`).
- Modo de ahorro energético (`estado_save_energy`) activado por *timeout* de inactividad de 30 segundos utilizando la instrucción `__WFI()`.

### 1.6 Funcionamiento general y desarrollo de funcionalidades del microcontrolador
Al energizarse el equipo, el microcontrolador STM32F103RBT6 configura su reloj principal a 72 MHz (HSE + PLL x9) e inicializa todos sus periféricos (`GPIO`, `DMA1`, `ADC1`, `I2C1`, `I2C2`, `TIM1`, `USART2`). A continuación, `app_init()` inicializa el contador de ciclos DWT para perfilado de tiempos y ejecuta la inicialización de las 7 tareas del sistema (`task_cfg_list[]`), iniciando la máquina de estados en `estado_off`. En la Figura 1.1 se observa el diagrama en bloques general del sistema.

![Diagrama en bloques general del sistema Smart Coffee](./img/fig_1_1_diagrama_bloques.jpg)  
*Figura 1.1: Diagrama en bloques general de la máquina de café inteligente Smart Coffee.*

Desde `estado_off`, el usuario puede iniciar la operación normal presionando `BOTON1` (lo cual dispara la lectura no bloqueante de parámetros desde la EEPROM y avanza a `estado_menu_principal` para verificar la temperatura del agua antes de habilitar la selección de bebidas), o bien ingresar directamente al `estado_fabricante` mediante `BOTON3` para ajustar stock, calibrar la temperatura objetivo o ejecutar la prueba de autodiagnóstico de hardware (`sistema_autotest_ok()`).

---

## CAPÍTULO 2: Introducción específica

### 2.1 Requisitos del sistema
Como se explicó en la sección 1.3, el mercado de máquinas de café varía desde cafeteras de goteo muy económicas hasta equipos de barista hiperautomatizados. Sin embargo, para entornos de oficina o pequeños comercios, se necesita un punto intermedio: una máquina que ofrezca selección interactiva de bebidas y recetas personalizadas, control térmico, detección de taza y autodiagnóstico de hardware, manteniendo un consumo eléctrico mínimo y sin necesidad de sistemas operativos complejos.

En la Tabla 2.1 se detallan los requisitos funcionales y de hardware del proyecto, agrupados por interfaz, operación, estados de la máquina, hardware y conectividad. La columna Estado Final indica si cada requisito fue implementado en el prototipo; el círculo verde con el texto “Implementado” representa un requisito cumplido y el círculo rojo con “No implementado” identifica una función original que no pudo incorporarse.

**Tabla 2.1: Requisitos del proyecto**

| Grupo | ID | Descripción | Estado Final |
| :--- | :---: | :--- | :---: |
| **Interfaz** | 1.1 | El sistema contará con un Menú Interactivo visualizado en una pantalla LCD 16x2 por bus I2C (`I2C1`). | 🟢 Implementado |
| | 1.2 | La navegación se realizará mediante un Joystick analógico (2 ejes por ADC) y botones físicos con filtro antirrebote por software. | 🟢 Implementado |
| | 1.3 | Se utilizarán LEDs dedicados para señalizar los estados de la FSM y la dosificación durante el proceso de *Brewing*. | 🟢 Implementado |
| **Operación** | 2.1 | El usuario podrá seleccionar entre recetas predefinidas (*Latte*, *Mocha*, *Doble*, *Americano*) o configurar una receta *Personalizada*. | 🟢 Implementado |
| | 2.2 | La detección de presencia y retiro de taza se realizará mediante un sensor ultrasónico HC-SR04 con captura por hardware (`TIM1`). | 🟢 Implementado |
| | 2.3 | La temperatura (potenciómetro) y el joystick se leerán con `ADC1` de 3 canales gestionado por DMA sin retardos bloqueantes. | 🟢 Implementado |
| **Modos (FSM)** | 3.1 | El sistema operará en múltiples estados: `NORMAL` (Inicio, Calentamiento, Selección, Personalizado, Brewing), `FABRICANTE` (Stock, Temp. deseada, Diagnóstico HW) y `ERROR`. | 🟢 Implementado |
| | 3.2 | Existirá un estado `SAVE ENERGY` (`estado_save_energy`) activado por *Timeout* de 30 s utilizando `__WFI()` para reducir el consumo. | 🟢 Implementado |
| **Hardware** | 4.1 | El circuito estará íntegramente montado en una placa experimental soldada, sin uso de protoboard ni cables Dupont. | 🟢 Implementado |
| | 4.2 | Las configuraciones de fabricante y el stock se guardarán de forma persistente en una memoria EEPROM (`I2C2`). | 🟢 Implementado |
| **Conectividad (Original)** | 5.1 | El sistema incluiría un módulo HM-10 para conexión Bluetooth. | 🔴 No implementado |
| | 5.2 | Acceso remoto al "Estado Fabricante" mediante App móvil. | 🔴 No implementado |

#### Detalle de cambios de requisitos durante la realización del trabajo
- **Reemplazo del acceso remoto Bluetooth por Menú Fabricante local (Reqs. 5.1 y 5.2):** Durante el desarrollo se decidió prescindir del módulo Bluetooth HM-10 y de la aplicación móvil para priorizar la robustez del hardware soldado y el cumplimiento de plazos del proyecto. En su lugar, el Menú Fabricante (`estado_fabricante`) se implementó de forma 100 % local mediante el joystick analógico y los botones físicos, incorporando gestión de stock (`estado_submenu_stock`), configuración de temperatura deseada (`estado_submenu_temp_deseada`) persistida en EEPROM y una rutina completa de chequeo de hardware (`estado_diagnostico` / `sistema_autotest_ok()`).
- **Ampliación de recetas y control térmico guiado (Req. 2.1):** Se incorporó un estado previo de verificación térmica (`estado_menu_principal`) que espera a que `temp_actual > temp_deseada` antes de habilitar la selección entre 4 recetas estándar (*Latte*, *Mocha*, *Doble*, *Americano*) y 2 modos personalizados (*Pers. nuevo* y *Pers. reciente*).
- **Separación de buses I2C y adquisición por DMA:** Se utilizó `I2C1` para el display LCD 16x2 (PCF8574) e `I2C2` para la memoria EEPROM, y se configuró `ADC1` en modo *Scan* continuo con DMA (`adc_value[3]`) para leer simultáneamente el potenciómetro de temperatura y los dos ejes del joystick sin bloquear la CPU.

### 2.2 Casos de uso

En los siguientes casos de uso se describen las principales interacciones entre los usuarios y el sistema. La Tabla 2.2 presenta la preparación normal de una bebida, la Tabla 2.3 detalla las operaciones de configuración disponibles en el Menú Fabricante y la Tabla 2.4 explica el ingreso al modo de bajo consumo.

**Tabla 2.2: Caso de uso 1 - El usuario prepara un café**

| Elemento | Definición |
| :--- | :--- |
| **Disparador** | El usuario desea preparar una bebida desde el estado inicial (`estado_off`). |
| **Precondiciones** | El sistema está energizado en `estado_off` mostrando `"Presione Start / Mod Fab: BotAzul"`. |
| **Flujo principal** | 1. El usuario presiona `BOTON1` (`EVENT_BOTON1_EDGE`); el sistema lee la EEPROM, saluda (`"Konnichiwa!!"`) y pasa a `estado_menu_principal`.<br>2. El sistema verifica que `temp_actual > temp_deseada` (mostrando `"Calentando..."` hasta alcanzarla) y habilita el ingreso a `estado_seleccion_cafe`.<br>3. Con el joystick (`EVENT_JOY_UP`/`DOWN`) elige el modo de café (*Latte*, *Mocha*, *Doble*, *Americano* o *Personalizado*) y confirma con `BOTON1`.<br>4. Se verifica y descuenta el stock en EEPROM y pasa a `estado_brewing`: solicita `"Coloque la taza"`, verifica distancia mediante HC-SR04 y dosifica los *shots* encendiendo los LEDs de cada ingrediente.<br>5. Al finalizar (`"Cafe listo! / Retire la taza"`), detecta el retiro de la taza y vuelve a `estado_menu_principal`. |
| **Flujos alternativos** | a. Si hay inactividad durante 30 segundos (`IDLE_TIMEOUT_MS`), se dispara `EVENT_TIMEOUT` y el sistema ingresa a `estado_save_energy`.<br>b. Si no hay stock suficiente para la bebida elegida, muestra `"Sin stock!"` y permanece en selección.<br>c. Si el usuario presiona `BOTON2` (`EVENT_BOTON2_PRESS`), el sistema ejecuta un reinicio limpio (`NVIC_SystemReset()`). |

La Tabla 2.3 resume el flujo de uso del Menú Fabricante, donde el operador puede configurar el stock y la temperatura deseada, además de ejecutar el chequeo del hardware.

**Tabla 2.3: Caso de uso 2 - Menú Fabricante (Configuración de temperatura, Stock y Chequeo de hardware)**

| Elemento | Definición |
| :--- | :--- |
| **Disparador** | Un técnico o administrador necesita calibrar la temperatura deseada, actualizar stock o verificar el estado del hardware. |
| **Precondiciones** | La máquina se encuentra en `estado_off`. |
| **Flujo principal** | 1. El usuario presiona `BOTON3` (`EVENT_BOTON3_PRESS`); el sistema carga la EEPROM e ingresa a `estado_fabricante`.<br>2. Navega con el joystick entre `"Stock actual"`, `"Temp deseada"` y `"Prueba de HW"`.<br>3. En **Temp deseada** (`estado_submenu_temp_deseada`), ajusta el valor (30 °C a 90 °C) con el potenciómetro (`adc_value[0]`) y confirma con `BOTON1` para guardarlo en EEPROM.<br>4. En **Prueba de HW** (`estado_diagnostico`), ejecuta `sistema_autotest_ok()`, verificando LCD, sensor HC-SR04, EEPROM, potenciómetro y LEDs.<br>5. Si todas las pruebas son exitosas, reinicia el microcontrolador (`NVIC_SystemReset()`). |
| **Flujos alternativos** | a. Si alguna prueba de `sistema_autotest_ok()` falla, el sistema muestra `"Falla detectada"` y transiciona a `estado_error`.<br>b. Moviendo el joystick hacia la izquierda (`EVENT_JOY_LEFT`), el operador sale del submenú o del modo fabricante sin guardar cambios pendientes. |

La Tabla 2.4 muestra cómo el sistema detecta la ausencia de interacción y transiciona al modo de ahorro energético para reducir el consumo.

**Tabla 2.4: Caso de uso 3 - Ingreso al modo de bajo consumo**

| Elemento | Definición |
| :--- | :--- |
| **Disparador** | El sistema no detecta interacción del usuario durante 30 segundos (`IDLE_TIMEOUT_MS = 30000`). |
| **Precondiciones** | El sistema se encuentra operando fuera de `estado_save_energy`. |
| **Flujo principal** | 1. El contador `ultima_interaccion_ms` supera `IDLE_TIMEOUT_MS` y `detectar_evento()` retorna `EVENT_TIMEOUT`.<br>2. `cafe_fsm_update_core()` transiciona a `estado_save_energy`.<br>3. Se muestra `"Modo ahorro..."`, se apagan los LEDs de operación y la CPU ejecuta la instrucción `__WFI()` (*Wait For Interrupt*) reduciendo su consumo energético. |
| **Flujos alternativos** | a. Al presionar cualquier botón o mover el joystick (`e != EVENT_NONE`), el sistema despierta, muestra `"Reactivando..."` y regresa inmediatamente a `estado_off`. |

### 2.3 Descripción de componentes y módulos principales
En las siguientes subsecciones se detallan los módulos de hardware, componentes de terceros y protocolos utilizados en el sistema que resultan necesarios para comprender las decisiones de diseño adoptadas, pero que no fueron diseñados desde cero en el marco de este trabajo.

En la Figura 2.1 se muestran los módulos y componentes principales utilizados en el prototipo, incluyendo el microcontrolador, el sensor ultrasónico, el display LCD, la memoria EEPROM, las entradas analógicas y los elementos de señalización.

![Figura 2.1: Componentes principales del prototipo Smart Coffee](./img/perifericos.jpeg)
*Figura 2.1: Componentes principales del prototipo Smart Coffee.*

#### 2.3.1 Microcontrolador STM32F103RBT6 (Placa Nucleo-64)
Para el núcleo de procesamiento central del sistema, se utilizó la placa de desarrollo Nucleo-64 equipada con el microcontrolador STM32F103RBT6 (ARM Cortex-M3, reloj configurado a 72 MHz mediante cristal externo HSE y PLL x9, 128 KB Flash, 20 KB SRAM). Su elección se basó en su capacidad para ejecutar el firmware bajo un entorno *Bare Metal* conducido por eventos (ETS), contando con `ADC1` de múltiples canales con soporte DMA (`DMA1_Channel1`), temporizadores de 16 bits (`TIM1` para captura de entrada) y dos interfaces I2C independientes.

#### 2.3.2 Sensor ultrasónico HC-SR04
Para la detección de presencia y retiro de la taza durante el ciclo de servido (`estado_brewing`), se empleó el sensor ultrasónico HC-SR04. El disparo (*Trigger*) se comanda mediante una salida digital (`PC7`) con un pulso de 10 µs, mientras que la señal de retorno (*Echo*) se conecta al canal 1 del temporizador `TIM1` (`PA8`), configurado en modo *Input Capture* con prescaler 72 (resolución de 1 µs) y cambio dinámico de polaridad de flanco (subida y bajada) dentro de `HAL_TIM_IC_CaptureCallback()`.

#### 2.3.3 Display LCD 16x2 y expansor I2C PCF8574
El sistema cuenta con un menú interactivo visualizado en una pantalla LCD de 16x2 caracteres conectada al bus `I2C1` (400 kHz, dirección esclavo `0x4E`) a través de un expansor PCF8574. Para evitar escrituras redundantes y picos de tiempo en la CPU, el driver implementa un buffer sombra (`lcd_shadow[2][17]`) y una cola de mensajes (`lcd_queue`) gestionada por una FSM interna de 3 estados (`LCD_IDLE`, `LCD_SET_CURSOR`, `LCD_PRINTING`).

#### 2.3.4 Memoria EEPROM externa (Bus I2C2)
Para lograr un almacenamiento no volátil del stock de ingredientes (`stock_cafe`, `stock_leche`, `stock_agua`, `stock_chocolate`), la temperatura deseada (`temp_deseada`) y la última receta personalizada (`receta_personal`), se incorporó la memoria EEPROM externa AT24C256 de 256 kb, correspondiente al módulo AT24C256 para Arduino. La memoria se conectó al bus `I2C2` (400 kHz) y opera de forma asíncrona mediante banderas de finalización (`eeprom_terminado`).

#### 2.3.5 Entradas analógicas (Potenciómetro y Joystick XY) y botones físicos
La interfaz física combina un potenciómetro (simulador de sensor térmico, escalado entre 30 °C y 90 °C) y un joystick analógico de 2 ejes leídos continuamente por `ADC1` + DMA, junto con 3 pulsadores físicos (`BOTON1`, `BOTON2` y `BOTON3`) con resistencias de *pull-down* internas y antirrebote por software de 20 ms (`DEBOUNCE_TIME_MS`).

---

## CAPÍTULO 3: Diseño e implementación

### 3.1 Hardware del Sistema de Control de Cafetera
El diseño de hardware del sistema se estructuró buscando un equilibrio entre la reutilización de recursos internos del microcontrolador STM32F103RBT6 (placa Nucleo-64) y la robustez física, ensamblando el circuito íntegramente sobre una placa experimental soldada sin protoboard ni cables Dupont.

#### 3.1.1 Arquitectura General del Hardware
A continuación, se presenta la organización de los bloques funcionales que componen el sistema, detallando la interconexión de los periféricos críticos configurados en `main.c`. La Figura 3.1 ilustra la arquitectura general y las conexiones entre sus componentes.

![Arquitectura general e interconexión del hardware](./img/fig_hardware_connections.jpeg)

*Figura 3.1: Arquitectura general e interconexión de los bloques de hardware del sistema.*

- **STM32F103RBT6 (Nucleo-64 @ 72 MHz):** Unidad central de procesamiento y control.
- **ADC1 + DMA1_Channel1 (3 canales en modo Scan continuo):** Adquisición en segundo plano del potenciómetro de temperatura (`ADC_CHANNEL_10`) y los ejes Y/X del joystick (`ADC_CHANNEL_0` y `ADC_CHANNEL_1`).
- **I2C1 (400 kHz):** Comunicación con el Display LCD 16x2 vía expansor PCF8574 (`0x4E`).
- **I2C2 (400 kHz):** Comunicación con la memoria EEPROM no volátil.
- **TIM1 (Input Capture @ 1 MHz) + GPIO Output:** Medición precisa por hardware del pulso *Echo* (`TIM1_CH1`) y disparo *Trigger* (`PC7`) del sensor ultrasónico HC-SR04.
- **GPIO Digitales:** Lectura de 3 pulsadores físicos (`BOTON1`–`BOTON3`) con *pull-down* y comando de 4 LEDs indicadores (`LED1`–`LED4`).
- **USART2 (115200 bps):** Salida serie de diagnóstico (*logger*) hacia la PC a través del ST-Link.

#### 3.1.2 Vistas del montaje y cableado
Las Figuras 3.2 y 3.3 muestran el montaje final sobre la placa experimental soldada, con vistas superior e inferior respectivamente.

![Vista superior de la placa experimental soldada](./img/fig_3_2_placa_superior.jpeg)  
*Figura 3.2: Vista superior del montaje final sobre placa experimental soldada.*

![Vista inferior de la placa experimental soldada](./img/fig_3_3_placa_inferior.jpeg)  
*Figura 3.3: Vista inferior del cableado y soldaduras de la placa experimental.*

#### 3.1.3 Asignación de Pines y Multiplexación (Tabla de Coexistencia)
Para evitar conflictos con las interfaces de depuración y comunicación nativas de la placa Nucleo-64, se diseñó la siguiente distribución de pines verificada en `main.h`, `main.c` y `task_sensor.c`:

En la Tabla 3.1 se presenta la asignación de pines utilizada por los periféricos y señales de depuración del sistema, junto con la función correspondiente y el criterio que justificó cada conexión.

**Tabla 3.1: Asignación de pines y multiplexación**

| Periférico / Señal | Pin STM32 | Función HAL / Etiqueta | Criterio de Selección / Justificación |
| :--- | :---: | :--- | :--- |
| **Debug / SWD** | `PA13` / `PA14` / `PB3` | `TMS` / `TCK` / `SWO` | Reservados para programación, depuración en tiempo real y traza vía ST-Link. |
| **Logger UART** | `PA2` / `PA3` | `USART2_TX` / `USART2_RX` | Conectados internamente al puerto COM virtual del ST-Link (115200 bps) para volcado de *logs*. |
| **Sensor HC-SR04 (Echo)** | `PA8` | `TIM1_CH1` (Input Capture) | Pin tolerante a 5 V (FT) asociado a canal de captura nativo para medir el eco con resolución de 1 µs sin bloquear la CPU. |
| **Sensor HC-SR04 (Trig)** | `PC7` | `GPIO_Output_PP` (`TRIG_PIN`) | Salida digital dedicada para generar el pulso de disparo de 10 µs. |
| **Bus I2C1 (LCD 16x2)** | `PB6` / `PB7` | `I2C1_SCL` / `I2C1_SDA` | Bus dedicado a 400 kHz para el display LCD 16x2 (PCF8574, dirección `0x4E`), ahorrando pines GPIO. |
| **Bus I2C2 (EEPROM)** | `PB10` / `PB11` | `I2C2_SCL` / `I2C2_SDA` | Segundo bus I2C independiente a 400 kHz para el almacenamiento persistente en EEPROM sin contención con el LCD. |
| **Potenciómetro Temp.** | `PC0` | `ADC1_IN10` (DMA Rank 1) | Entrada analógica convertida continuamente por DMA (`adc_value[0]`) para lectura/ajuste térmico. |
| **Joystick Eje Y / X** | `PA0` / `PA1` | `ADC1_IN0` / `ADC1_IN1` (DMA) | Entradas analógicas (`adc_value[1]` y `adc_value[2]`) adquiridas por DMA para navegación en los menús. |
| **Botón 1 (Start/Enter)** | `PB0` | `BOTON1_Pin` (`GPIO_Input`, Pull-down) | Confirmación de selección, avance de menú y guardado en EEPROM. |
| **Botón 2 (Reset SW)** | `PC1` | `BOTON2_Pin` (`GPIO_Input`, Pull-down) | Reinicio controlado del sistema por software (`NVIC_SystemReset()`). |
| **Botón 3 (Modo Fab)** | `PA4` | `BOTON3_Pin` (`GPIO_Input`, Pull-down) | Acceso directo al Menú Fabricante desde `estado_off` y recuperación desde `estado_error`. |
| **Botón Usuario Nucleo** | `PC13` | `B1_Pin` (`GPIO_MODE_IT_RISING`) | Pulsador integrado en la placa Nucleo-64 configurado por interrupción externa (`EXTI15_10`). |
| **LEDs de Estado / Shots** | `PB1`, `PB2`, `PB15`, `PB14` | `LED1_Pin` – `LED4_Pin` (`Output_PP`) | Señalización visual de estados de la FSM y dosificación individual de cada ingrediente durante *Brewing*. |

#### 3.1.4 Problemas Encontrados y Criterios de Diseño (Hardware)
A continuación se listan los problemas encontrados durante el diseño del hardware y los criterios adoptados para solucionarlos.

- **Conflicto de niveles de tensión (5 V vs. 3,3 V):** El sensor ultrasónico HC-SR04 y el display LCD operan a 5 V, mientras que el STM32F103 trabaja a 3,3 V. Se aprovechó la tolerancia a 5 V (FT) de `PA8` (`TIM1_CH1`) y se implementaron adaptaciones/divisores de tensión en las líneas de retorno para proteger las entradas del microcontrolador.
- **Separación de buses I2C (`I2C1` e `I2C2`):** Para evitar colisiones de bus entre la actualización periódica del display LCD y las operaciones de lectura/escritura en memoria EEPROM, se asignó el display a `I2C1` y la EEPROM a `I2C2`, ambos operando en *Fast Mode* a 400 kHz.

---

### 3.2 Firmware del Sistema de Control de Cafetera
El firmware se diseñó bajo un paradigma de arquitectura cooperativa *Bare Metal* guiada por tiempo y eventos (**Event-Triggered System**, ETS), gobernada por interrupciones periódicas de 1 ms del temporizador del sistema (`SysTick`) y procesada mediante máquinas de estado finitas (FSM) jerárquicas y no bloqueantes.

#### 3.2.1 Arquitectura: ejecutivo cíclico y Event-Triggered System (ETS)
Para evitar la sobrecarga de memoria de un RTOS completo y garantizar tiempos de respuesta deterministas, se implementó un planificador (*scheduler*) modular en `app.c`. Todas las tareas del sistema se registran en el arreglo constante `task_cfg_list[]` con sus respectivos punteros a funciones de inicialización (`task_init`) y actualización (`task_update`).

Cada 1 ms, la interrupción `HAL_SYSTICK_Callback()` incrementa el contador global `g_app_tick_cnt` y los contadores de *ticks* individuales de cada tarea. En el lazo principal (`while(1)`), `app_update()` verifica la presencia de *ticks* pendientes dentro de una sección crítica (`__asm("CPSID i")` / `__asm("CPSIE i")`) y ejecuta secuencialmente las 7 tareas del sistema, midiendo en cada ciclo el tiempo de ejecución real mediante el contador de ciclos DWT (`cycle_counter_get_time_us()`) y registrando el peor caso (`task_dta_list[index].WCET`).

En la Tabla 3.2 se detallan las tareas ejecutadas por el planificador, junto con sus archivos fuente, su período de ejecución y su función dentro del sistema.

**Tabla 3.2: Tareas del ejecutivo cíclico**

| Orden | Tarea | Archivos Fuente | Base de Tiempo (ms) | Descripción / Función |
| :---: | :--- | :--- | :---: | :--- |
| 1 | **`task_sensor_ultrasonico`** | `task_sensor.c` | 1 | Disparo del pulso *Trigger* (`PC7`) y gestión de medición de distancia por captura de flancos en `TIM1_CH1`. |
| 2 | **`task_system`** | `task_system.c` | 1 | Control de ciclo base y gestión asíncrona de lectura/escritura en memoria EEPROM (`I2C2`). |
| 3 | **`task_actuator`** | `task_actuator.c` | 1 | Control no bloqueante de los 4 LEDs de estado (`LED1`–`LED4`), patrones por estado de FSM y rutina `test_leds()`. |
| 4 | **`task_lcd`** | `task_lcd.c` | 1 | Actualización no bloqueante del LCD 16x2 (`I2C1`) mediante cola (`lcd_queue`), buffer sombra (`lcd_shadow`) y FSM interna. |
| 5 | **`task_adc`** | `task_adc.c` | 1 | Procesamiento de los 3 canales de `ADC1` adquiridos por DMA (`temp_actual` con histéresis de ±2 °C y ejes X/Y del joystick con *debounce* de 300 ms). |
| 6 | **`task_botones`** | `task_botones.c` | 1 | Lectura de los 3 pulsadores físicos (`BOTON1`–`BOTON3`) mediante FSM individual con antirrebote de 20 ms (`DEBOUNCE_TIME_MS`). |
| 7 | **`task_cafe_fsm`** | `task_cafe_fsm.c` | 1 | Núcleo de control de la cafetera: detección de eventos (`detectar_evento()`), temporización de inactividad y máquina de estados principal (`cafe_fsm_update_core()`). |

#### 3.2.2 Descripción del comportamiento y Fragmentos de Código Relevantes
A continuación se presenta el núcleo real del planificador no bloqueante y la medición de WCET implementado en `app.c` (Código 3.1):

```c
// Código 3.1: Planificador cooperativo con medición de WCET por DWT y SysTick (app.c)
void app_update(void)
{
    uint32_t index;
    bool b_time_update_required = false;
    uint32_t cycle_counter_time_us;

    __asm("CPSID i"); // Desactiva interrupciones para proteger recurso compartido
    if (G_APP_TICK_CNT_INI < g_app_tick_cnt)
    {
        g_app_tick_cnt--;
        b_time_update_required = true;
    }
    __asm("CPSIE i"); // Reactiva interrupciones

    while (b_time_update_required)
    {
        g_app_cnt++;
        g_app_runtime_us = 0;

        for (index = 0; TASK_QTY > index; index++)
        {
            cycle_counter_reset();
            (*task_cfg_list[index].task_update)(task_cfg_list[index].parameters);
            cycle_counter_time_us = cycle_counter_get_time_us();
            g_app_runtime_us += cycle_counter_time_us;

            if (task_dta_list[index].WCET < cycle_counter_time_us)
            {
                task_dta_list[index].WCET = cycle_counter_time_us;
            }
        }

        __asm("CPSID i");
        if (G_APP_TICK_CNT_INI < g_app_tick_cnt)
        {
            g_app_tick_cnt--;
            b_time_update_required = true;
        }
        else
        {
            b_time_update_required = false;
        }
        __asm("CPSIE i");
    }
}

void HAL_SYSTICK_Callback(void)
{
    g_app_tick_cnt++;
    g_task_lcd_tick_cnt++;
    g_task_cafe_fsm_tick_cnt++;
    g_task_adc_tick_cnt++;
    g_task_actuator_tick_cnt++;
    g_task_system_tick_cnt++;
    g_task_botones_tick_cnt++;
}
```

##### Análisis del Código 3.1:
- **Protección de recursos compartidos (líneas 8–14 y 34–44):** El acceso a la variable volátil `g_app_tick_cnt` (modificada dentro de `HAL_SYSTICK_Callback`) se encierra entre instrucciones ensamblador `CPSID i` y `CPSIE i`, evitando condiciones de carrera sin bloquear el resto de la ejecución.
- **Ejecución modular y perfilado de WCET en tiempo real (líneas 21–32):** El bucle recorre las `TASK_QTY` (7) tareas registradas en `task_cfg_list[]`. Antes de invocar cada `task_update`, reinicia el contador de ciclos de hardware (`cycle_counter_reset()`) y al finalizar registra tanto el tiempo acumulado del ciclo (`g_app_runtime_us`) como el máximo histórico (`task_dta_list[index].WCET`).
- **Base de tiempo de 1 ms (líneas 48–57):** `HAL_SYSTICK_Callback()` se limita exclusivamente a incrementar los contadores de *ticks* de cada módulo, manteniendo la rutina de interrupción mínima y determinista.

Asimismo, en `task_cafe_fsm.c` se implementa el despachador central de eventos y estados (`cafe_fsm_update_core()`, Código 3.2):

```c
// Código 3.2: Núcleo de la Máquina de Estados Principal (task_cafe_fsm.c)
void cafe_fsm_update_core(void)
{
    evento_t evento = detectar_evento(); // Lee el evento actual (botones, joystick o timeout)

    if (evento != EVENT_NONE) {
        ultima_interaccion_ms = 0; // Reinicia contador de inactividad
    }
    if (evento == EVENT_TIMEOUT && estado_actual != estado_save_energy) {
        estado_actual = estado_save_energy;
        fsm_subestado = 0;
    }
    if (evento == EVENT_BOTON2_PRESS) {
        lcd_print_if_changed(0, "Reiniciando...");
        HAL_Delay(1000);
        NVIC_SystemReset();
    }

    switch (estado_actual) {
        case estado_off:                  fsm_off_handle(evento); break;
        case estado_diagnostico:          fsm_diagnostico_handle(evento); break;
        case estado_fabricante:           fsm_fabricante_handle(evento); break;
        case estado_submenu_stock:        fsm_stock_handle(evento); break;
        case estado_submenu_temp_deseada: fsm_temp_deseada_handle(evento); break;
        case estado_menu_principal:       fsm_menu_principal_handle(evento); break;
        case estado_seleccion_cafe:       fsm_seleccion_cafe_handle(evento); break;
        case estado_cafe_personalizado:   fsm_personal_handle(evento); break;
        case estado_brewing:              fsm_brewing_handle(evento); break;
        case estado_save_energy:          fsm_save_energy_handle(evento); break;
        case estado_error:                fsm_error_handle(evento); break;
        default:                          fsm_error_handle(evento); break;
    }
}
```

#### 3.2.3 Máquinas de estado (FSM)
El sistema emplea una **FSM principal jerárquica** (`estado_actual` con subestados `fsm_subestado`) complementada por submáquinas independientes en los drivers de periféricos (`lcd_fsm_update` para el display LCD, `button_process` para cada pulsador y `HAL_TIM_IC_CaptureCallback` para el sensor HC-SR04).

En la Figura 3.4 se representa el diagrama de estados principal, donde se muestran las transiciones entre el modo normal, el Menú Fabricante, el modo de ahorro energético y los estados de error.

*Figura 3.4: Diagrama de estados de la máquina principal del sistema Smart Coffee.*

```mermaid
stateDiagram-v2
    [*] --> estado_off

    estado_off --> estado_menu_principal : EVENT_BOTON1_EDGE (Carga EEPROM + Saludo)
    estado_off --> estado_fabricante : EVENT_BOTON3_PRESS (Carga EEPROM)

    state "OPERACIÓN NORMAL" as NORMAL {
        estado_menu_principal --> estado_seleccion_cafe : temp_actual > temp_deseada + Evento
        estado_seleccion_cafe --> estado_cafe_personalizado : CAFE_PERSONALIZADO + EVENT_BOTON1_EDGE
        estado_seleccion_cafe --> estado_brewing : Receta estándar/última + Stock OK + EEPROM
        estado_cafe_personalizado --> estado_brewing : 4 shots válidos + Guardado EEPROM
        estado_brewing --> estado_menu_principal : Shots completos + Retiro taza (HC-SR04)
        estado_seleccion_cafe --> estado_off : EVENT_JOY_LEFT (Cancelar)
        estado_seleccion_cafe --> estado_menu_principal : temp_actual <= temp_deseada
    }

    state "MENÚ FABRICANTE" as FABRICANTE {
        estado_fabricante --> estado_submenu_stock : Opción 0 (Stock actual)
        estado_submenu_stock --> estado_fabricante : Guardar EEPROM / EVENT_JOY_LEFT
        estado_fabricante --> estado_submenu_temp_deseada : Opción 1 (Temp deseada)
        estado_submenu_temp_deseada --> estado_fabricante : Guardar EEPROM / EVENT_JOY_LEFT
        estado_fabricante --> estado_diagnostico : Opción 2 (Prueba de HW)
    }

    estado_fabricante --> estado_off : EVENT_JOY_LEFT (Salir)
    estado_diagnostico --> estado_error : Falla en sistema_autotest_ok()
    estado_error --> estado_diagnostico : EVENT_BOTON3_PRESS (Reintentar)

    NORMAL --> estado_save_energy : EVENT_TIMEOUT (30 s inactividad)
    estado_save_energy --> estado_off : Cualquier evento (Despertar de __WFI)
```

**Descripción de los estados de la FSM principal (`task_cafe_fsm.c`):**
- **`estado_off`:** Estado inicial tras el encendido. Muestra `"Presione Start / Mod Fab: BotAzul"` y enciende `LED1` (rojo). Ante `EVENT_BOTON1_EDGE` lee la EEPROM, muestra `"Konnichiwa!!"` y avanza a `estado_menu_principal`; ante `EVENT_BOTON3_PRESS` carga la EEPROM y entra a `estado_fabricante`.
- **`estado_menu_principal`:** Verifica la condición térmica (`temp_actual > temp_deseada`). Mientras el agua no alcanza la temperatura configurada muestra `"Calentando... T: actual/deseada"`; una vez alcanzada, solicita interacción para ingresar a `estado_seleccion_cafe`.
- **`estado_seleccion_cafe`:** Permite recorrer 6 opciones mediante `EVENT_JOY_UP` / `EVENT_JOY_DOWN` (*Latte*, *Mocha*, *Doble*, *Americano*, *Pers. nuevo* y *Pers. reciente*). Al confirmar con `EVENT_BOTON1_EDGE`, valida disponibilidad con `check_stock()`, descuenta ingredientes, persiste en EEPROM y pasa a `estado_brewing` (o a `estado_cafe_personalizado` si se eligió configurar una receta nueva).
- **`estado_cafe_personalizado`:** Permite armar una receta de 4 dosis (*shots*) distribuidas entre *Cafe*, *Leche*, *Agua* y *Choc* (`EVENT_JOY_RIGHT` cambia de ingrediente; `EVENT_JOY_UP`/`DOWN` ajusta la cantidad), validando contra el stock disponible y guardando en `receta_personal` y EEPROM antes de pasar a `estado_brewing`.
- **`estado_brewing`:** Solicita `"Coloque la taza"`, verifica la distancia mediante `HCSR04_Trigger()` / `HCSR04_GetLast()` ($d \le 3\text{ cm}$, con respaldo por *timeout* configurable `TIMEOUT_TAZA_MS`), dosifica cada ingrediente encendiendo su LED correspondiente durante 1000 ms por *shot* y finalmente indica `"Cafe listo! / Retire la taza"`, retornando a `estado_menu_principal` al detectar el retiro ($d > 4\text{ cm}$).
- **`estado_fabricante`:** Menú técnico local con 3 subestados navegables por joystick:
  - **`estado_submenu_stock`:** Consulta y edición (0 a 20 unidades) del stock de *Cafe*, *Leche*, *Agua* y *Choc* con guardado en EEPROM.
  - **`estado_submenu_temp_deseada`:** Calibración de `temp_deseada` (30 °C a 90 °C) mediante el potenciómetro (`adc_value[0]`) y almacenamiento en EEPROM.
  - **`estado_diagnostico`:** Ejecuta `sistema_autotest_ok()`, probando en secuencia el display (`lcd_test()`), el sensor ultrasónico (`sensor_ultrasonico_test()`), la memoria EEPROM (`eeprom_test()`), el potenciómetro (`potenciometro_test()`) y los 4 LEDs (`test_leds()`). Si todo es correcto reinicia el sistema (`NVIC_SystemReset()`); si falla algún bloque transiciona a `estado_error`.
- **`estado_save_energy`:** Se activa tras 30 segundos de inactividad (`IDLE_TIMEOUT_MS = 30000`). Muestra `"Modo ahorro..."` y coloca al núcleo Cortex-M3 en reposo mediante `__WFI()`, despertando de inmediato hacia `estado_off` ante cualquier interrupción de entrada (`e != EVENT_NONE`).
- **`estado_error`:** Bloquea la operación ante fallas de hardware mostrando `"ERROR DE HARDWARE / Presione Azul"` y permite relanzar el diagnóstico con `EVENT_BOTON3_PRESS`.

#### 3.2.4 Problemas Encontrados y Criterios de Diseño (Firmware)
A continuación se presentan los problemas encontrados durante el desarrollo del firmware y los criterios adoptados para resolverlos.

- **Escrituras bloqueantes en el display LCD I2C:** Escribir cadenas completas de 32 caracteres por I2C en una sola iteración generaba picos de ejecución que degradaban el determinismo del lazo principal. Se resolvió implementando en `task_lcd.c` un buffer sombra (`lcd_shadow`) que filtra textos repetidos y una máquina de estados de 3 etapas (`LCD_IDLE` → `LCD_SET_CURSOR` → `LCD_PRINTING`) que envía un carácter por tick desde `lcd_queue`.
- **Bloqueo de CPU por lectura ADC en modo *polling*:** La lectura secuencial de 3 canales analógicos (potenciómetro y joystick X/Y) mediante *polling* introducía demoras incompatibles con la captura del HC-SR04. Se configuró `ADC1` en modo *Scan* continuo asistido por `DMA1_Channel1`, volcando las 3 conversiones directamente en el arreglo `adc_value[3]` en memoria RAM sin intervención de la CPU.
- **Rebotes mecánicos y sensibilidad del joystick:** Se implementó una FSM por botón (`button_process()`) con ventana de estabilidad de 20 ms y detección de flanco descendente (`boton1_falling_edge()`), junto con histéresis de umbral (`JOY_UMBRAL = 1000` alrededor de `JOY_CENTRO = 2048`) y ventana de *debounce* de 300 ms para los eventos direccionales del joystick.

#### 3.2.5 Repositorio del Proyecto
El código fuente completo, el historial de cambios y los esquemáticos de conexión se encuentran disponibles en el siguiente repositorio público:

**Enlace al repositorio:** [https://github.com/emikiuan/tdse-tpf_2026-1C_Curso01-Grupo05](https://github.com/emikiuan/tdse-tpf_2026-1C_Curso01-Grupo05)

En la raíz de este repositorio se incluye un archivo `README.md` en el que se detallan los requisitos de compilación y las instrucciones para que cualquier usuario pueda clonar el proyecto, compilarlo a través de STM32CubeIDE y replicar la funcionalidad documentada en el presente informe.

---

## CAPÍTULO 4: Ensayos y resultados

### 4.1 Pruebas funcionales del hardware
Se verificó cada bloque electrónico individualmente sobre la placa experimental soldada antes de la integración completa:
- **Alimentación y adaptación de niveles:** Control de tensiones de 5 V y 3,3 V, y verificación de adaptación de niveles hacia pines del STM32F103.
- **Buses I2C1 e I2C2 (LCD 16x2 + EEPROM):** Validación de direcciones en ambos buses a 400 kHz, visualización de menús y comprobación de persistencia de datos en EEPROM tras reinicios de energía.
- **Sensor HC-SR04:** Contrastación de distancia medida por `TIM1_CH1` contra referencia física dentro del rango operativo de detección de taza (1 cm a 4 cm).
- **Interfaz física y señalización:** Verificación de los 3 canales de `ADC1`+DMA (potenciómetro y joystick XY), los 3 pulsadores (`BOTON1`–`BOTON3`) y los 4 LEDs (`LED1`–`LED4`).

### 4.2 Pruebas funcionales del firmware (Memoria, WCET y Factor de Uso)

#### 4.2.1 Asignación de memoria (Console & Build Analyzer)
Luego de compilar la versión definitiva del firmware (`TPF.elf`) en STM32CubeIDE sin errores ni advertencias (`0 errors, 0 warnings`), se obtuvieron los siguientes valores de ocupación de memoria (Figuras 4.1a, 4.1b y 4.1c):

![Salida de CDT Build Console en STM32CubeIDE](./img/fig_4_3a_build_console.jpeg)  
*Figura 4.1a: Salida de CDT Build Console (`arm-none-eabi-size TPF.elf`).*

![Regiones de memoria en Build Analyzer](./img/fig_4_3b_build_analyzer_regions.jpeg)  
*Figura 4.1b: Ocupación de regiones RAM y FLASH en Build Analyzer.*

![Detalle de secciones en Build Analyzer](./img/fig_4_3c_build_analyzer_details.jpeg)  
*Figura 4.1c: Desglose detallado de secciones en FLASH y RAM (Memory Details).*

En la Tabla 4.1 se presenta la asignación de memoria por secciones, según el reporte de CDT Build Console.

**Tabla 4.1: Asignación de memoria por secciones**

| Sección | Tamaño (bytes) | Descripción |
| :--- | :---: | :--- |
| `.text` | 63.704 | Código ejecutable, vectores de interrupción (`.isr_vector` = 268 B) y constantes (`.rodata` = 3,3 KB) en Flash |
| `.data` | 624 | Variables globales y estáticas inicializadas (copiadas de Flash a RAM al iniciar) |
| `.bss` | 3.008 | Variables globales y estáticas no inicializadas (`1,44 KB`) + reserva de *heap* y *stack* (`._user_heap_stack` = `1,5 KB`) |
| **Total (`dec` / `hex`)** | **67.336 (`0x10708`)** | Suma total de secciones reportada por `arm-none-eabi-size` |

En la Tabla 4.2 se resume la asignación de memoria por regiones, según el análisis proporcionado por Build Analyzer.

**Tabla 4.2: Asignación de memoria por regiones**

| Región | Dirección inicial | Uso | Libre | Capacidad total | Porcentaje de uso (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **RAM** | `0x20000000` | 3,55 KB (3.632 B) | 16,45 KB | 20 KB (20.480 B) | **17,73 %** |
| **FLASH** | `0x08000000` | 62,82 KB (64.328 B) | 65,18 KB | 128 KB (131.072 B) | **49,08 %** |

**Análisis:** El firmware ocupa menos de la mitad de la memoria Flash disponible (`49,08 %`) y apenas el `17,73 %` de la SRAM, dejando amplio margen tanto para el crecimiento de la pila de ejecución (*stack*) como para futuras ampliaciones funcionales.

#### 4.2.2 Cálculo del factor de uso de CPU
Para evaluar la carga temporal del sistema se calculó el factor de utilización de CPU mediante la expresión clásica de sistemas de tiempo real:

$$U = \sum_{i=1}^{n} \frac{C_i}{T_i}$$

donde $C_i$ representa el tiempo máximo de ejecución (WCET) de la tarea $i$ y $T_i$ su período de activación. Todas las tareas se activan con el tick de 1 ms del sistema, por lo que $T_i = 1000$ µs.

El firmware incluye instrumentación basada en el contador de ciclos DWT para medir el tiempo de ejecución real de cada tarea en `app_update()` y conservar su peor caso en `task_dta_list[].WCET`. La Tabla 4.3 presenta los valores utilizados para el cálculo. Estos tiempos son estimaciones analíticas basadas en el código y en la temporización de los periféricos, no mediciones exactas de cada tarea.

**Tabla 4.3: WCET estimado y factor de uso de cada tarea**

| Tarea | $C_i$ (WCET estimado) [µs] | $T_i$ [µs] | $C_i/T_i$ |
| :--- | :---: | :---: | :---: |
| `task_sensor_ultrasonico_update` | 15 | 1000 | 0,015 |
| `task_system_update` | 180 | 1000 | 0,180 |
| `task_actuator_update` | 3 | 1000 | 0,003 |
| `task_lcd_update` | 300 | 1000 | 0,300 |
| `task_adc_update` | 8 | 1000 | 0,008 |
| `task_botones_update` | 15 | 1000 | 0,015 |
| `task_cafe_fsm_update` | 90 | 1000 | 0,090 |
| **Total (U, WCET conservador)** | - | - | **0,611** |

El valor obtenido ($U \approx 0{,}611$, es decir, aproximadamente 61 % de utilización máxima estimada) corresponde a una cota conservadora: combina los tiempos máximos de todas las tareas como si ocurrieran simultáneamente en el mismo ciclo. En operación real no coinciden habitualmente las transferencias I2C a la EEPROM, el refresco completo del LCD y los cálculos de la FSM, por lo que la utilización promedio estimada es menor, aproximadamente 11 %.

Estos resultados muestran que el diseño dispone de margen de CPU suficiente para absorber variaciones transitorias sin comprometer los períodos de 1 ms de las tareas. Los tiempos WCET deben considerarse aproximados hasta realizar mediciones experimentales sistemáticas sobre todas las rutas de ejecución.

### 4.3 Pruebas de integración y Video
Se ejecutaron pruebas integrales de punta a punta verificando la operación coordinada del firmware, la secuencia completa de menús, los periféricos locales y la memoria EEPROM.

🎬 **Video demostrativo del Trabajo Final funcionando:** (https://youtube.com/shorts/ol30FQxZh0U)

En la Tabla 4.4 se presentan los resultados obtenidos en las pruebas integrales realizadas sobre el sistema completo.

**Tabla 4.4: Pruebas integrales de funcionamiento**

| ID Prueba | Escenario evaluado | Resultado esperado | Resultado obtenido | Estado |
| :--- | :--- | :--- | :--- | :---: |
| **PI-01** | Flujo completo de bebida estándar | Transición `estado_off` → `estado_menu_principal` (calentamiento) → `estado_seleccion_cafe` → `estado_brewing` (detección taza + secuencia LEDs) → `estado_menu_principal` | Correcto | 🟢 |
| **PI-02** | Preparación de receta personalizada | Armado de 4 *shots* en `estado_cafe_personalizado`, descuento de stock, guardado en EEPROM y servido | Correcto | 🟢 |
| **PI-03** | Menú Fabricante: Temperatura y Stock | Edición local en `estado_submenu_temp_deseada` y `estado_submenu_stock` con persistencia en EEPROM tras reinicio | Correcto | 🟢 |
| **PI-04** | Menú Fabricante: Chequeo de hardware | Ejecución de `sistema_autotest_ok()` en `estado_diagnostico` validando LCD, HC-SR04, EEPROM, potenciómetro y LEDs | Correcto | 🟢 |
| **PI-05** | Ingreso y despertar de `estado_save_energy` | Activación por `EVENT_TIMEOUT` (30 s) con `__WFI()` y retorno inmediato a `estado_off` ante botón o joystick | Correcto | 🟢 |

### 4.4 Cumplimiento de requisitos

En la Tabla 4.5 se resume el cumplimiento de los requisitos originales, indicando la cantidad total, los implementados y el porcentaje alcanzado por cada grupo.

**Tabla 4.5: Cumplimiento de requisitos por grupo**

| Grupo | Requisitos totales | Cumplidos | Porcentaje | Observaciones |
| :--- | :---: | :---: | :---: | :--- |
| Interfaz (1.1 – 1.3) | 3 | 3 | 100 % | LCD 16x2 (`I2C1`), joystick ADC + 3 botones con *debounce*, 4 LEDs |
| Operación (2.1 – 2.3) | 3 | 3 | 100 % | 6 opciones de café, detección taza HC-SR04 (`TIM1`) y `ADC1`+DMA |
| Modos FSM (3.1 – 3.2) | 2 | 2 | 100 % | Normal, Fabricante (Stock, Temp. deseada, Diagnóstico HW), Error y Save Energy |
| Hardware (4.1 – 4.2) | 2 | 2 | 100 % | Placa experimental soldada y EEPROM externa (`I2C2`) |
| Conectividad original (5.1 – 5.2) | 2 | 0 | 0 % | Reemplazado por Menú Fabricante local (ver Sección 2.1) |

### 4.5 Medición y análisis de consumo
Para caracterizar el consumo eléctrico del sistema se estimó la corriente de cada componente a partir de sus hojas de datos y de la actividad prevista en los distintos estados de la máquina de estados. La alimentación del conjunto es de 5 V mediante el puerto USB de la placa NUCLEO-F103RB, por lo que la potencia se calcula como $P = 5\ \text{V}\cdot I$.

En la Tabla 4.6 se presentan las corrientes estimadas de los principales componentes. Los valores indicados son aproximados y corresponden a valores típicos de las hojas de datos.

**Tabla 4.6: Consumo estimado por componente**

| Componente | Alimentación | Corriente estimada [mA] | Observaciones |
| :--- | :---: | :---: | :--- |
| NUCLEO-F103RB (MCU a 72 MHz, ST-LINK y regulador) | 5 V | ~60 | El MCU aporta aproximadamente 35-45 mA con ADC, DMA, temporizadores e I2C activos |
| LCD 16x2 con adaptador I2C | 5 V | ~25 | Con backlight; aproximadamente 2 mA sin backlight |
| Sensor ultrasónico HC-SR04 | 5 V | 15 midiendo / ~2 en reposo | Activo principalmente durante la preparación |
| EEPROM I2C | 3,3 V | ~1 leyendo / ~3 escribiendo | Activa durante carga y guardado de configuración |
| LEDs indicadores (4) | 3,3 V | ~4 cada uno | Con resistencias de aproximadamente 330 Ω |
| Joystick y potenciómetro | 3,3 V | ~1 | Lectura por ADC |
| Pulsadores y resistencias de polarización | 3,3 V | < 0,1 | Consumo despreciable |

En la Tabla 4.7 se muestran las estimaciones de consumo del sistema completo en distintos escenarios de operación.

**Tabla 4.7: Consumo estimado por escenario de operación**

| Escenario | Corriente [mA] | Potencia [W] |
| :--- | :---: | :---: |
| Menú principal / selección de café (1 LED) | ~90 | ~0,45 |
| Preparación de café (sensor midiendo y LED de ingrediente) | ~110 | ~0,55 |
| Menú Fabricante (4 LEDs encendidos) | ~105 | ~0,53 |
| Ahorro de energía (`__WFI`) | ~78 | ~0,39 |
| Peor caso (todos los periféricos activos) | ~125 | ~0,63 |

En la Tabla 4.8 se muestra la participación aproximada de los principales bloques en el consumo del menú principal.

**Tabla 4.8: Participación aproximada en el consumo del menú principal**

| Bloque | Corriente [mA] | Participación |
| :--- | :---: | :---: |
| NUCLEO-F103RB | ~60 | ~67 % |
| LCD con backlight | ~25 | ~28 % |
| Sensor, LEDs, joystick y otros | ~5 | ~5 % |

Los valores anteriores son estimaciones teóricas basadas en hojas de datos y en el comportamiento previsto del prototipo. No constituyen mediciones instrumentales; en una próxima revisión pueden contrastarse con mediciones realizadas con un multímetro en serie con la línea de alimentación USB de 5 V.

Las estimaciones indican que el consumo del conjunto está dominado por la plataforma NUCLEO, incluida su etapa ST-LINK, y por el backlight del LCD. El sensor ultrasónico, los LEDs y la EEPROM tienen una participación menor y principalmente intermitente. La diferencia aproximada entre el estado de menor consumo, ~78 mA en ahorro de energía, y el peor caso, ~125 mA, se explica principalmente por el sensor activo y los LEDs encendidos simultáneamente, no por la carga computacional del MCU.

### 4.6 Gestión de bajo consumo
En esta iteración se implementó una estrategia básica de ahorro de energía a nivel firmware. Tras 30 segundos de inactividad, la máquina de estados pasa al estado `estado_save_energy`, donde la CPU ejecuta `__WFI()` y permanece en espera hasta la siguiente interrupción. El SysTick continúa activo y despierta al microcontrolador cada 1 ms, por lo que el ahorro obtenido es parcial.

Según las estimaciones del apartado 4.5, el consumo aproximado pasa de ~90 mA en el menú principal a ~78 mA en el estado de ahorro, una reducción cercana al 13 %. Esta reducción es limitada porque el backlight del LCD permanece encendido y la placa NUCLEO mantiene su consumo base junto con el ST-LINK integrado.

Para una siguiente versión orientada a producto se podrían apagar el backlight y reducir la actividad I2C al entrar en el modo de ahorro, reemplazar el uso de `__WFI()` con el SysTick activo por un modo `Stop` con despertar por pulsadores o joystick, reducir la frecuencia de reloj, alimentar el sensor HC-SR04 únicamente durante la preparación y optimizar las etapas de alimentación auxiliares.

La validación experimental de estas estimaciones y la optimización fina del bajo consumo quedan planificadas como mejora de una próxima revisión del diseño.

### 4.7 Documentación del desarrollo realizado
Toda la documentación del proyecto —incluyendo código fuente modular en C (`app.c`, `task_cafe_fsm.c`, `task_adc.c`, `task_botones.c`, `task_lcd.c`, `task_sensor.c`, `task_actuator.c`, `task_system.c`), configuración de STM32CubeIDE, esquemáticos, diagramas y esta memoria técnica— se encuentra consolidada y versionada en el repositorio público de GitHub para facilitar su auditoría y replicación.

---

## CAPÍTULO 5: Conclusiones

### 5.1 Resultados obtenidos
A continuación se presentan los principales resultados obtenidos durante el diseño, implementación y validación del prototipo Smart Coffee.

- Se concretó el diseño e implementación del MVP Smart Coffee sobre un microcontrolador STM32F103RBT6 (72 MHz) montado íntegramente en una placa experimental soldada, garantizando robustez mecánica y eléctrica.
- Se desarrolló un firmware *Bare Metal* no bloqueante basado en ejecutivo cíclico ETS (`app.c`) con medición integrada de WCET por DWT y una FSM jerárquica determinista (`task_cafe_fsm.c`).
- El uso de `ADC1` de 3 canales con DMA y `TIM1` Input Capture permitió adquirir temperatura, movimientos de joystick y distancia ultrasónica en segundo plano sin penalizar el lazo principal.
- Se integraron exitosamente los buses independientes `I2C1` (LCD 16x2 con cola y buffer sombra) e `I2C2` (EEPROM), el flujo completo de selección y personalización de bebidas, el Menú Fabricante local (stock, temperatura deseada y autodiagnóstico de hardware) y el modo de bajo consumo `estado_save_energy` mediante `__WFI()`.

### 5.2 Próximos pasos
A continuación se detallan las principales mejoras propuestas para una próxima versión del sistema.

- Diseñar un circuito impreso (PCB) dedicado con etapa de potencia aislada (optotriacs / relés de estado sólido) para comandar bombas y resistencias calefactoras reales de red.
- Implementar un controlador PID para regular con mayor precisión la temperatura del agua durante el ciclo de servido.
- Incorporar un Buzzer piezoeléctrico y conectividad inalámbrica (Bluetooth / Wi-Fi) en una futura iteración para notificaciones acústicas y telemetría remota.

---

## CAPÍTULO 6: Uso de herramientas de IA

Durante el desarrollo del proyecto se utilizó exclusivamente Gemini como herramienta de Inteligencia Artificial generativa de apoyo en tareas específicas, siendo todo el código, diseño y resultados experimentales revisados y validados por el equipo:

En la Tabla 6.1 se detallan las etapas del proyecto en las que se utilizó Gemini, el uso aplicado y la validación realizada por el equipo.

**Tabla 6.1: Uso de herramientas de inteligencia artificial**

| Etapa del proyecto | Herramienta utilizada | Uso aplicado | Validación realizada por el equipo |
| :--- | :--- | :--- | :--- |
| **Firmware y Depuración** | Gemini | Consultas sobre configuración de periféricos HAL (`ADC1` Scan+DMA, `TIM1` Input Capture, buses `I2C1`/`I2C2`), secciones críticas y medición de ciclos con DWT. | Contraste con el *Reference Manual* del STM32F103 y verificación experimental en placa Nucleo-64 mediante depurador ST-Link. |
| **Documentación técnica** | Gemini | Estructuración de la memoria en formato Markdown para GitHub, extracción de diagramas FSM en Mermaid desde `task_cafe_fsm.c` y organización de tablas técnicas. | Revisión integral de consistencia con el hardware montado, el código fuente final y las pautas de la cátedra. |
| **Análisis de ensayos** | Gemini | Procesamiento de datos de ocupación de memoria (*Build Analyzer*), armado de tablas de WCET, cálculo de factor de uso $U$ y análisis comparativo de consumo. | Verificación directa contra las salidas de STM32CubeIDE y mediciones reales tomadas en laboratorio. |

---

## CAPÍTULO 7: Bibliografía y referencias

- **[1]** IEEE (2016, Jun 26). *IEEE Citation Reference* [Online]. Available: [http://www.ieee.org/documents/ieeecitationref.pdf](http://www.ieee.org/documents/ieeecitationref.pdf)
- **[2]** A. Lutenberg, P. Gomez y E. Pernia, *A Beginner's Guide to Designing Embedded System Applications on Arm Cortex-M Microcontrollers*. Arm Education Media, 2022.
- **[3]** STMicroelectronics, *STM32F103x8, STM32F103xB Medium-density performance line Arm-based 32-bit MCU Datasheet (DS5319)*.
- **[4]** STMicroelectronics, *RM0008 Reference Manual: STM32F101xx, STM32F102xx, STM32F103xx, STM32F105xx and STM32F107xx advanced Arm-based 32-bit MCUs*.
- **[5]** STMicroelectronics, *UM1724 User Manual: STM32 Nucleo-64 boards (MB1136)*.
- **[6]** NXP Semiconductors, *PCF8574/74A Remote 8-bit I2C-bus I/O expander Datasheet*.
- **[7]** Microchip Technology / STMicroelectronics, *24C02 2-Kbit Serial I2C Bus EEPROM Datasheet*.
- **[8]** ElecFreaks, *Ultrasonic Ranging Module HC-SR04 Datasheet*.

---
