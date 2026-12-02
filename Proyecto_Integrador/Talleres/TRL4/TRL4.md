# TRL 4 – Validación tecnológica en laboratorio

**LIGURA: Sistema de evaluación y clasificación no destructiva de granadillas mediante análisis vibroacústico**

**Equipo 03 – Proyecto Integrador**

## 1. Introducción

LIGURA propone evaluar la calidad interna de la granadilla sin necesidad de abrir el fruto, mediante el análisis de su respuesta vibroacústica y la medición de su masa. El sistema combina una estructura mecánica de posicionamiento, circuitos de excitación y recepción, un microcontrolador ESP32 y una plataforma digital de monitoreo.

En esta etapa se desarrolla la integración de los subsistemas y se documentan las pruebas funcionales disponibles en condiciones de laboratorio.

## 2. Definición del TRL 4

Según la escala de madurez tecnológica de la NASA, el TRL 4 corresponde a la validación de componentes o subsistemas en un entorno de laboratorio. A diferencia del TRL 3, orientado a la prueba de concepto, esta etapa busca comprobar la compatibilidad y el funcionamiento conjunto de los elementos críticos de la tecnología.

## 3. Objetivos

### 3.1. Objetivo general

Integrar y evaluar los subsistemas mecánico, electrónico y computacional de LIGURA en condiciones controladas de laboratorio, con la finalidad de comprobar su funcionamiento conjunto como sistema de evaluación y clasificación no destructiva de granadillas mediante análisis vibroacústico.

### 3.2. Objetivos específicos

- Implementar la estructura mecánica del prototipo, favoreciendo la estabilidad y el adecuado posicionamiento de la granadilla durante el proceso de evaluación.

- Integrar los circuitos electrónicos destinados a la medición de masa, la generación de señales de excitación y la adquisición de la respuesta vibroacústica del fruto.

- Desarrollar e implementar el firmware del ESP32 para gestionar la adquisición de datos, el accionamiento del mecanismo de posicionamiento y el control de los indicadores de estado.

- Evaluar el desempeño de un modelo de aprendizaje automático para la clasificación de granadillas a partir de datos experimentales y características vibroacústicas.

- Implementar una plataforma digital que permita la recepción, visualización y almacenamiento de los resultados obtenidos durante el proceso de evaluación.

- Evaluar el funcionamiento integrado del prototipo en condiciones de laboratorio y documentar las evidencias técnicas y experimentales que permitan sustentar el nivel de madurez tecnológica TRL 4.

## 4. Antecedentes del TRL 3

Durante el TRL 3 se realizaron pruebas de concepto orientadas a comprobar los principios de funcionamiento de los principales componentes electrónicos de LIGURA. Esta etapa permitió evaluar individualmente los elementos responsables de la medición de masa, la generación de señales de excitación y la captación de la respuesta vibroacústica.

Las principales actividades desarrolladas fueron:

- **Celda de carga y módulo HX711:** calibración y evaluación de la respuesta del sistema de pesaje ante diferentes masas de referencia.
- **Sensores piezoeléctricos:** evaluación de su capacidad para generar vibraciones mecánicas y captar señales vibroacústicas.
- **Generador de señales AD9833:** comprobación de la generación de señales eléctricas destinadas a la excitación del piezoeléctrico emisor.

Los resultados obtenidos durante esta etapa proporcionaron una base técnica y experimental para el diseño y la integración de los subsistemas del prototipo.

A partir de estos antecedentes, el TRL 4 se orienta a la implementación física de LIGURA, la integración de sus componentes mecánicos, electrónicos y computacionales, y la evaluación de su funcionamiento conjunto en condiciones controladas de laboratorio.

## 5. Arquitectura del sistema

```mermaid
flowchart TD
 A[Granadilla] --> B[Celda de carga y HX711]
 B --> C[ESP32]
 C --> D[Servomotor y posicionamiento]
 C --> E[AD9833 y amplificación]
 E --> F[Piezoeléctrico emisor]
 F --> G[Respuesta vibroacústica del fruto]
 G --> H[Piezoeléctrico receptor]
 H --> I[Acondicionamiento y adquisición ADC]
 I --> C
 C --> J[Comunicación HTTP por Wi-Fi]
 J --> K[Backend FastAPI]
 K --> L[Dashboard LIGURA]
 K -. Integración .-> M[Modelo Random Forest]
 M -. Clasificación .-> L
 C --> N[Indicadores LED]
```

*Figura 1. Arquitectura funcional del sistema. Las líneas discontinuas indican la integración prevista del modelo de clasificación.*

## 6. Integración tecnológica

Durante el TRL 4 se aborda la integración de los subsistemas mecánico, electrónico y computacional de LIGURA, con el propósito de consolidar una arquitectura funcional que permita realizar la evaluación no destructiva de granadillas. Esta etapa comprende la implementación física de los componentes y la coordinación de sus funciones dentro del proceso de evaluación vibroacústica.

### 6.1. Subsistema mecánico

El subsistema mecánico fue diseñado para proporcionar estabilidad estructural, facilitar el posicionamiento de la granadilla y favorecer el contacto entre los transductores piezoeléctricos y la superficie del fruto durante el proceso de evaluación.

La estructura incorpora un soporte para la granadilla, una celda de carga destinada a la medición de masa y un mecanismo de sujeción accionado mediante un servomotor. La disposición de estos elementos busca reducir los desplazamientos del fruto durante la excitación y adquisición de señales vibroacústicas, sin comprometer su integridad física.

El diseño mecánico se desarrolló mediante herramientas de modelado asistido por computadora (CAD), permitiendo definir la geometría, distribución y ubicación de los componentes antes de su fabricación y ensamblaje.

![Modelado CAD](imagenes/fig02_cad.png)

*Figura 2. Modelado tridimensional de la estructura mecánica del prototipo LIGURA.*

A partir del diseño tridimensional, se realizó la implementación física del prototipo, incorporando los elementos estructurales y los componentes necesarios para el posicionamiento, pesaje y evaluación vibroacústica de la granadilla.

![Prototipo físico](imagenes/fig03_prototipo.jpeg)

*Figura 3. Implementación física y ensamblaje del prototipo LIGURA.*

El sistema de posicionamiento permite establecer una configuración de contacto entre los transductores piezoeléctricos y la granadilla, favoreciendo la transmisión de la excitación mecánica y la captación de la respuesta vibroacústica del fruto. Esta configuración busca mejorar la estabilidad y repetibilidad del proceso de adquisición de señales.

![Posicionamiento de la granadilla](imagenes/fig04_posicionamiento.jpeg)

*Figura 4. Disposición y posicionamiento de la granadilla en el mecanismo de evaluación vibroacústica.*

La implementación del subsistema mecánico constituye un elemento fundamental para la integración tecnológica de LIGURA, al proporcionar las condiciones físicas necesarias para el funcionamiento conjunto de los componentes electrónicos y la adquisición de información del fruto.

### 6.2. Subsistema electrónico

El subsistema electrónico de LIGURA fue diseñado para integrar los circuitos responsables de la medición de masa, la generación de señales de excitación, la adquisición y el acondicionamiento de la respuesta vibroacústica, así como el control de los actuadores y la alimentación eléctrica del prototipo.

La arquitectura electrónica tiene como elemento central el microcontrolador ESP32, encargado de coordinar las operaciones de adquisición de datos, procesamiento de señales, accionamiento del mecanismo de posicionamiento y comunicación inalámbrica con la plataforma digital.

El diseño contempla la integración de diferentes etapas electrónicas que permiten transformar la excitación eléctrica en vibraciones mecánicas, captar la respuesta del fruto y acondicionar la señal obtenida para su posterior procesamiento.

En la siguiente tabla se presentan los principales componentes electrónicos que conforman el sistema y sus respectivas funciones.

| Componente | Función dentro del sistema |
|---|---|
| ESP32 | Gestiona la adquisición de datos, el control de los periféricos y la comunicación inalámbrica con la plataforma digital. |
| Celda de carga de 1 kg y módulo HX711 | Permiten medir la masa de la granadilla mediante la adquisición y digitalización de la señal generada por la celda de carga. |
| AD9833 | Genera señales eléctricas de frecuencia controlada para la excitación vibroacústica del fruto. |
| LM386 | Amplifica la señal eléctrica de excitación suministrada al piezoeléctrico emisor. |
| Piezoeléctrico emisor | Convierte la señal eléctrica de excitación en vibraciones mecánicas transmitidas a la granadilla. |
| Piezoeléctrico receptor | Capta la respuesta vibroacústica del fruto y la convierte en una señal eléctrica. |
| Circuito de acondicionamiento de señales | Amplifica, filtra y adecua la señal recibida para su adquisición mediante el ESP32. |
| Servomotor | Acciona el mecanismo mecánico encargado del posicionamiento y la sujeción del fruto. |
| Pulsador | Permite la interacción del usuario con el sistema mediante una entrada de control manual. |
| Indicadores LED | Proporcionan información visual sobre el estado de funcionamiento y evaluación del prototipo. |
| Circuito de alimentación | Distribuye las tensiones requeridas por los componentes e incorpora elementos de filtrado y protección eléctrica. |

La integración de estos componentes en una placa de circuito impreso (PCB) permite centralizar las conexiones eléctricas, reducir el cableado externo y facilitar el ensamblaje del subsistema electrónico dentro de la estructura mecánica.

Esta arquitectura constituye la base para la adquisición de información física y vibroacústica de la granadilla, proporcionando los datos necesarios para su posterior procesamiento y clasificación mediante técnicas de aprendizaje automático.

#### 6.2.1. Emisión y recepción vibroacústica

El AD9833 genera la señal de excitación que, tras su amplificación, alimenta el piezoeléctrico emisor. El piezoeléctrico receptor convierte la respuesta mecánica del fruto en una señal eléctrica. El circuito de acondicionamiento adapta esta señal para su adquisición por el ESP32.

![Esquemático de piezoeléctricos](imagenes/fig05a_piezoelectricos.png)

*Figura 5a. Esquemático del circuito de emisión y recepción vibroacústica.*

#### 6.2.2. Pesaje, control y accionamiento

El módulo HX711 permite adquirir la señal de la celda de carga. El ESP32 coordina las funciones de control, mientras que el servomotor acciona el mecanismo de sujeción. El pulsador y los indicadores luminosos constituyen la interfaz física del prototipo.

![Esquemático de control](imagenes/fig05b_control.png)

*Figura 5b. Esquemático de pesaje, control, indicadores y accionamiento.*

#### 6.2.3. Alimentación

El circuito de alimentación distribuye las tensiones requeridas por los componentes e incorpora elementos de filtrado y protección. La rama FSR del diseño original queda fuera del alcance funcional de la configuración actual.

![Esquemático de alimentación](imagenes/fig05c_alimentacion.png)

*Figura 5c. Esquemático de alimentación del sistema.*

#### 6.2.4. Diseño e implementación de la PCB

La placa de circuito impreso reúne los circuitos electrónicos y facilita el montaje y la interconexión de los componentes del prototipo.

![Diseño PCB](imagenes/fig06_pcb.jpeg)

*Figura 6. Diseño de la placa de circuito impreso.*

![PCB física](imagenes/fig07_pcb_fisica.jpeg)

*Figura 7. Implementación física de la PCB.*

### 6.3. Firmware

El firmware del ESP32 se orienta a la lectura de la celda de carga, el accionamiento del servomotor, el control de los indicadores LED, la generación de la excitación y la adquisición de la respuesta vibroacústica. La arquitectura contempla el envío de los resultados a la plataforma digital mediante HTTP sobre Wi-Fi.

El mecanismo utiliza un servomotor de rotación continua cuyo desplazamiento se controla por tiempo y sentido de giro. Sin el FSR, el control temporal no equivale a una medición directa de la fuerza aplicada al fruto. La repetibilidad y seguridad del contacto requieren comprobación experimental.

### 6.4. Machine Learning

Para el desarrollo del subsistema de clasificación de LIGURA, se implementó un modelo de aprendizaje automático supervisado basado en el algoritmo Random Forest, seleccionado por su capacidad para identificar relaciones no lineales entre las características físicas y vibroacústicas del fruto.

Para evaluar el funcionamiento del modelo, se utilizó una base de datos sintética conformada por 1200 registros, considerando características asociadas a la masa y la respuesta vibroacústica de la granadilla.

Las variables consideradas para el entrenamiento del modelo se presentan en la siguiente tabla:

| Variable | Unidad |
|---|---|
| Masa | g |
| Frecuencia dominante | Hz |
| Amplitud RMS | V |
| Amplitud máxima | V |
| Centroide espectral | Hz |
| Ancho de banda | Hz |
| Tiempo de decaimiento | ms |

El modelo Random Forest se configuró con 200 árboles de decisión. Para su entrenamiento y evaluación, se realizó una partición estratificada de la base de datos, destinando el 75 % de los registros al entrenamiento y el 25 % a las pruebas, utilizando una semilla aleatoria de 42 para garantizar la reproducibilidad del procedimiento.

Las predicciones de las tres categorías iniciales de madurez se reagruparon en dos categorías de aptitud, de acuerdo con el criterio de clasificación contemplado en la plataforma digital:

- **APTA:** granadillas clasificadas como maduras.
- **NO APTA:** granadillas clasificadas como inmaduras o sobremaduras.

Este criterio constituye un supuesto de evaluación que requiere validación experimental.

#### Resultados del modelo

El desempeño de la clasificación binaria se evaluó mediante una matriz de confusión y diferentes métricas de clasificación.

| Indicador | Resultado |
|---|---:|
| Registros totales | 1200 |
| Registros de entrenamiento | 900 (75 %) |
| Registros de prueba | 300 (25 %) |
| Exactitud (Accuracy) | 75.33 % |
| Precisión (Precision) | 61.61 % |
| Sensibilidad (Recall) | 69.00 % |
| Especificidad | 78.50 % |
| F1-score | 65.09 % |
| Predicciones correctas | 226 de 300 |
| Predicciones incorrectas | 74 de 300 |

![Matriz de confusión](imagenes/fig08_ml_binaria_2.png)

*Figura 8. Matriz de confusión del modelo Random Forest para la clasificación binaria de granadillas mediante datos sintéticos.*

La matriz de confusión muestra que el modelo clasificó correctamente 69 registros correspondientes a la categoría APTA y 157 registros correspondientes a la categoría NO APTA, alcanzando una exactitud global del 75.33 %.

Los resultados obtenidos permiten comprobar el funcionamiento del flujo computacional de entrenamiento, predicción y clasificación, y constituyen una base para la posterior integración del modelo con la plataforma digital LIGURA.

La validación con mediciones experimentales permitirá determinar la capacidad de generalización del modelo y su desempeño frente a las variaciones naturales de las granadillas.

### 6.5. Plataforma digital

La plataforma digital de LIGURA fue desarrollada con el propósito de facilitar la recepción, visualización y registro de la información obtenida durante el proceso de evaluación de granadillas.

Su arquitectura está conformada por una interfaz de usuario desarrollada en React y un backend implementado mediante FastAPI. La comunicación entre el prototipo físico y la plataforma digital contempla el protocolo HTTP sobre una red Wi-Fi, utilizando el endpoint `/api/measurements` para la recepción de las mediciones.

#### 6.5.1. Configuración de la conexión

La interfaz de conexión permite configurar los parámetros necesarios para establecer la comunicación entre el dispositivo electrónico y la plataforma digital, incluyendo la dirección IP local, el puerto HTTP y el identificador del dispositivo.

Asimismo, incorpora indicadores y mensajes relacionados con la disponibilidad del servicio de comunicación.

![Configuración de conexión](imagenes/fig09a_conexion.png)

*Figura 9a. Interfaz de configuración de la comunicación entre el dispositivo y la plataforma digital LIGURA.*

#### 6.5.2. Panel de control

El panel de control o dashboard permite centralizar la información correspondiente a las evaluaciones realizadas. Entre sus principales funcionalidades se encuentran:

- Visualización de la masa de la granadilla.
- Visualización de la frecuencia dominante.
- Presentación del estado de clasificación: APTA o NO APTA.
- Representación gráfica de las tendencias de las mediciones.
- Visualización del historial de evaluaciones.
- Seguimiento del estado de funcionamiento del sistema.

![Dashboard LIGURA](imagenes/fig09b_dashboard.png)

*Figura 9b. Panel de control para la visualización y seguimiento de las evaluaciones de granadillas.*

En la evaluación mostrada en la Figura 9b, la interfaz presenta una masa de 109.2 g, una frecuencia dominante de 41.7 Hz y un estado de clasificación APTA.

La implementación de esta plataforma constituye el componente de interacción entre el usuario y el sistema de evaluación, facilitando la interpretación y el seguimiento de los resultados. La captura corresponde al modo de demostración de la plataforma.

## 7. Metodología de funcionamiento

La metodología de funcionamiento de LIGURA comprende una secuencia de operaciones mecánicas, electrónicas y computacionales orientadas a la evaluación no destructiva de granadillas mediante el análisis de su respuesta vibroacústica.

La secuencia funcional del sistema se describe a continuación:

1. **Colocación del fruto:** se posiciona la granadilla sobre el soporte mecánico del prototipo.

2. **Detección y medición de masa:** la celda de carga, en conjunto con el módulo HX711, permite detectar la presencia del fruto y registrar su masa.

3. **Posicionamiento mecánico:** el servomotor acciona el mecanismo de sujeción para establecer el contacto entre los transductores piezoeléctricos y la superficie de la granadilla.

4. **Generación de la excitación vibroacústica:** el módulo AD9833 genera una señal eléctrica que es amplificada y suministrada al piezoeléctrico emisor, produciendo vibraciones mecánicas en el fruto.

5. **Recepción y acondicionamiento de la señal:** el piezoeléctrico receptor capta la respuesta vibroacústica de la granadilla y la convierte en una señal eléctrica, que posteriormente es acondicionada para su adquisición.

6. **Adquisición y procesamiento de datos:** el ESP32 adquiere la señal acondicionada para obtener las características físicas y vibroacústicas consideradas en el proceso de evaluación.

7. **Clasificación del fruto:** el modelo de aprendizaje automático constituye la etapa computacional destinada a determinar la categoría de aptitud de la granadilla, cuya integración con el sistema físico debe verificarse.

8. **Visualización de resultados:** la plataforma digital presenta los parámetros de evaluación y el estado de clasificación. Los indicadores LED proporcionan información visual sobre el estado del proceso.

9. **Liberación del fruto:** una vez finalizado el ciclo de evaluación, el mecanismo de sujeción retorna a su posición inicial, permitiendo retirar la granadilla.

Esta secuencia describe la arquitectura funcional propuesta para coordinar los diferentes subsistemas que conforman LIGURA.

## 8. Validación en laboratorio

La evaluación en laboratorio tiene como finalidad comprobar el funcionamiento de los componentes críticos de LIGURA y verificar su capacidad de integración dentro de una misma arquitectura tecnológica.

Esta etapa comprende la evaluación del montaje físico, el posicionamiento del fruto, la adquisición de información, el procesamiento computacional y la visualización de los resultados.

### 8.1. Demostración del prototipo

Se realizó una demostración funcional del prototipo LIGURA en condiciones de laboratorio, considerando la disposición de los componentes mecánicos y electrónicos y la visualización de información mediante la plataforma digital.

La evidencia fotográfica muestra una granadilla posicionada en el mecanismo de sujeción, el indicador LED verde encendido y la interfaz digital del sistema.

![Demostración del funcionamiento](imagenes/fig10_funcionamiento.jpg)

*Figura 10. Demostración del prototipo físico LIGURA y su plataforma digital en condiciones de laboratorio.*

Durante la demostración, la plataforma digital presenta los siguientes valores:

| Parámetro | Valor visualizado |
|---|---:|
| Masa | 108 g |
| Frecuencia dominante | 41.7 Hz |
| Estado de clasificación | APTA |
| Indicador luminoso | LED verde |

La evidencia permite documentar la implementación física del prototipo y la visualización de información mediante la plataforma digital.

La correspondencia entre los valores visualizados y las señales adquiridas directamente por el prototipo debe sustentarse mediante los registros de las mediciones.

### 8.2. Criterios de evaluación

Para evaluar el funcionamiento de los subsistemas de LIGURA, se establecieron los siguientes criterios técnicos:

| Subsistema | Criterio de evaluación |
|---|---|
| Mecánico | Estabilidad del fruto, posicionamiento reproducible y ausencia de daños visibles durante la evaluación. |
| Medición de masa | Capacidad de medición, retorno al valor de referencia y error dentro de la tolerancia establecida. |
| Vibroacústico | Generación y adquisición de señales identificables, con niveles adecuados de amplitud y sin saturación significativa. |
| Control electrónico | Coordinación del accionamiento mecánico, adquisición de datos e indicadores de funcionamiento. |
| Comunicación | Correspondencia entre los datos transmitidos por el ESP32 y los recibidos por la plataforma digital. |
| Machine Learning | Capacidad de procesamiento y clasificación mediante la evaluación de métricas de desempeño. |
| Plataforma digital | Recepción, visualización y registro de la información correspondiente a las evaluaciones. |

Estos criterios permiten establecer una base técnica para evaluar el desempeño individual e integrado de los componentes del prototipo.

## 9. Resultados y evidencias

Como resultado de las actividades desarrolladas durante el TRL 4, se documentaron los avances correspondientes a la implementación física, electrónica y computacional de LIGURA.

En la siguiente tabla se presentan los principales resultados y sus respectivas evidencias.

| Subsistema o actividad | Resultado documentado | Evidencia |
|---|---|---|
| Diseño mecánico | Modelado tridimensional, fabricación y ensamblaje de la estructura. | Figuras 2–4 |
| Diseño electrónico | Desarrollo de los esquemáticos electrónicos y fabricación de la PCB. | Figuras 5a–7 |
| Machine Learning | Exactitud del 75.33 % en la clasificación binaria de los datos sintéticos evaluados. | Figura 8 |
| Plataforma digital | Implementación de las interfaces de conexión, visualización de parámetros e historial de evaluaciones. | Figuras 9a–9b |
| Posicionamiento del fruto | Implementación del mecanismo de soporte y sujeción de la granadilla. | Figura 10 |
| Indicadores de funcionamiento | Visualización del indicador LED verde durante la demostración. | Figura 10 |
| Demostración conjunta | Visualización de una masa de 108 g, frecuencia dominante de 41.7 Hz y estado APTA. | Figura 10 |

Los resultados obtenidos evidencian avances en la implementación de los componentes críticos del sistema y en la integración de sus funcionalidades.

## 10. Cumplimiento del TRL 4

De acuerdo con los criterios de madurez tecnológica correspondientes al TRL 4, la evaluación de LIGURA se orienta a determinar el grado de implementación, integración y validación de sus componentes críticos en condiciones controladas de laboratorio.

| Criterio de evaluación | Evidencia disponible | Estado |
|---|---|---|
| Implementación de los componentes críticos | Prototipo físico, esquemáticos electrónicos y PCB. | Documentado |
| Integración mecánica y electrónica | Ensamblaje del prototipo y posicionamiento del fruto. | Evidencia funcional |
| Implementación de la plataforma digital | Interfaces de conexión, panel de control e historial. | Demostrado en modo de prueba |
| Funcionamiento computacional del clasificador | Entrenamiento, matriz de confusión y métricas de desempeño sobre datos sintéticos. | Demostrado |
| Demostración conjunta en laboratorio | Evidencia fotográfica del prototipo y la plataforma digital. | Documentado |
| Comunicación extremo a extremo | Correspondencia entre las mediciones físicas y los registros digitales. | Pendiente de verificación documental |
| Validación experimental de la clasificación | Evaluación del modelo mediante mediciones de granadillas reales y etiquetas independientes. | Pendiente de acreditación |

Las evidencias recopiladas respaldan el avance tecnológico de LIGURA hacia el TRL 4, al documentar la implementación de sus componentes críticos y las pruebas funcionales desarrolladas en laboratorio.

La acreditación integral de este nivel de madurez requiere complementar las evidencias disponibles con registros verificables del funcionamiento conjunto de los subsistemas y de la clasificación experimental.

## 11. Conclusiones

- Se desarrolló e implementó la estructura mecánica de LIGURA, incorporando los elementos necesarios para el soporte, posicionamiento y evaluación no destructiva de granadillas.

- Se diseñó e implementó el subsistema electrónico, integrando los circuitos destinados a la medición de masa, generación de excitación, recepción vibroacústica y control del prototipo.

- Se desarrolló un modelo de aprendizaje automático basado en Random Forest, cuya evaluación binaria con datos sintéticos alcanzó una exactitud del 75.33 %, permitiendo comprobar el funcionamiento del proceso computacional de clasificación.

- Se implementó una plataforma digital que permite visualizar los parámetros de evaluación, representar tendencias y consultar el historial de registros mediante una interfaz centralizada.

- La demostración del prototipo en condiciones de laboratorio permitió documentar la implementación física de los componentes, el posicionamiento de la granadilla y la visualización de información mediante la plataforma digital.

- Los resultados obtenidos constituyen una base tecnológica para sustentar el avance hacia el TRL 4 y continuar con la validación experimental, la optimización del sistema y su posterior evaluación en entornos relevantes.

## 12. Referencias

- NASA. [Technology Readiness Levels](https://www.nasa.gov/directorates/somd/space-communications-navigation-program/technology-readiness-levels/).
- Equipo 03. [Repositorio del Proyecto Integrador – LIGURA](https://github.com/Cesarapcho/PI_Equipo_03).
- Equipo 03. [Documentación y evidencias del TRL 4](https://github.com/Cesarapcho/PI_Equipo_03/tree/main/Proyecto_Integrador/Talleres/TRL4).
