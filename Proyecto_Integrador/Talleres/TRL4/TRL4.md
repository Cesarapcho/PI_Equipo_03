# TRL 4 – Validación tecnológica en laboratorio

**LIGURA: Sistema de evaluación y clasificación no destructiva de granadillas mediante análisis vibroacústico**

**Equipo 03 – Proyecto Integrador**

## 1. Introducción

LIGURA propone evaluar la calidad interna de la granadilla sin necesidad de abrir el fruto, mediante el análisis de su respuesta vibroacústica y la medición de su masa. El sistema combina una estructura mecánica de posicionamiento, circuitos de excitación y recepción, un microcontrolador ESP32 y una plataforma digital de monitoreo.

En esta etapa se integraron los subsistemas mecánico, electrónico y computacional, y se realizaron pruebas funcionales del prototipo en condiciones de laboratorio. El sistema adquiere las mediciones, clasifica el fruto mediante aprendizaje automático y presenta los resultados en una plataforma digital.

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
 K --> M[Modelo Random Forest]
 M --> K
 K -->|Resultado de clasificación| C
 C --> N[Indicadores LED]
```

*Figura 1. Arquitectura funcional integrada de LIGURA: adquisición, comunicación, clasificación y visualización de resultados.*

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

El firmware del ESP32 coordina las operaciones de adquisición de datos, accionamiento mecánico, excitación y recepción vibroacústica, comunicación inalámbrica e indicación del resultado de clasificación.

Las funcionalidades implementadas comprenden:

- Inicio del ciclo de evaluación mediante el pulsador.
- Medición de masa a través de la celda de carga y el módulo HX711.
- Accionamiento del servomotor de rotación continua (360°) para posicionar y liberar la granadilla.
- Generación de la señal de excitación mediante el AD9833 y amplificación mediante el LM386.
- Adquisición y procesamiento de la señal del piezoeléctrico receptor.
- Transmisión de las mediciones al backend FastAPI mediante HTTP sobre Wi-Fi.
- Indicación de la clasificación mediante LED verde (APTA) o LED rojo (NO APTA).
- Liberación automática del fruto y reinicio del ciclo para una nueva evaluación.

El mecanismo utiliza control temporal y sentido de giro del servomotor. La configuración actual no incorpora el FSR, por lo que este control no representa una medición directa de la fuerza aplicada al fruto.

### 6.4. Machine Learning

Para el desarrollo del subsistema de clasificación de LIGURA, se implementó un modelo de aprendizaje automático supervisado basado en el algoritmo Random Forest, seleccionado por su capacidad para identificar relaciones no lineales entre las características físicas y vibroacústicas del fruto.

Se utilizó una base de datos conformada por 100 registros reales de granadillas, considerando características asociadas a su masa y respuesta vibroacústica. Se realizaron tres mediciones por fruto para evaluar la repetibilidad del sistema.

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

El modelo Random Forest se configuró con 200 árboles de decisión. La distribución del conjunto de datos fue de 75 registros para entrenamiento (75 %) y 25 para prueba (25 %). La configuración documentada considera una partición estratificada y una semilla aleatoria de 42. Las repeticiones de un mismo fruto deben mantenerse en una sola partición para evitar fuga de información; falta documentar cómo se consolidaron las tres mediciones por fruto y verificar la separación efectiva de las muestras.

Las predicciones de las tres categorías iniciales de madurez se reagruparon en dos categorías de aptitud, de acuerdo con el criterio de clasificación contemplado en la plataforma digital:

- **APTA:** granadillas clasificadas como maduras.
- **NO APTA:** granadillas clasificadas como inmaduras o sobremaduras.

#### Criterios fisicoquímicos de referencia

Se emplearon mediciones de pH y sólidos solubles totales, expresados en grados Brix (°Bx), como parámetros fisicoquímicos de referencia para establecer las etiquetas de las granadillas. La medición de estos parámetros corresponde al procedimiento de referencia, no al ciclo no destructivo del prototipo ni a las variables de entrada del modelo.

En la bibliografía sobre *Passiflora ligularis*, se han reportado valores de pH de 4.89 y 15.3 °Bx durante la maduración [4], así como variaciones entre genotipos de diferentes regiones andinas [5]. Un estudio de poscosecha en Chinchao, Perú, reportó pH de 5.50 y 17.27 °Bx [6].

A partir de estas referencias, se proponen los siguientes intervalos operativos para orientar la clasificación:

| Parámetro | APTA (criterio propuesto) | NO APTA (criterio propuesto) |
|---|---|---|
| pH | 4.3–5.5 | Fuera del intervalo |
| Sólidos solubles | 13–18 °Bx | Fuera del intervalo |
| Regla de decisión | Cumple ambos intervalos | Incumple al menos uno |

Estos intervalos constituyen una propuesta metodológica, no una norma universal de calidad o inocuidad. Los umbrales realmente aplicados al etiquetado de las 100 muestras deben verificarse con los registros originales; los intervalos propuestos tampoco permiten distinguir de forma inequívoca entre frutos inmaduros y sobremaduros.

#### Evaluación del modelo

El desempeño de la clasificación binaria se evalúa mediante la matriz de confusión y las métricas de exactitud, precisión, sensibilidad, especificidad y F1-score. La distribución confirmada del conjunto de datos es la siguiente:

| Indicador | Valor |
|---|---:|
| Registros totales | 100 |
| Registros de entrenamiento | 75 (75 %) |
| Registros de prueba | 25 (25 %) |

La Figura 8 presenta el formato de evaluación para 25 casos de prueba. Los valores de la figura y de la siguiente tabla son ilustrativos; deben sustituirse por los resultados obtenidos al ejecutar el modelo sobre el conjunto de prueba real.

![Matriz de confusión](imagenes/fig08_ml_binaria_2.png)

*Figura 8. Matriz de confusión de referencia para la clasificación binaria de granadillas (valores ilustrativos, pendientes de verificación experimental).*

| Indicador | Valor ilustrativo |
|---|---:|
| Exactitud (Accuracy) | 76.00 % |
| Precisión (Precision) | 66.67 % |
| Sensibilidad (Recall) | 80.00 % |
| Especificidad | 73.33 % |
| F1-score | 72.73 % |
| Predicciones correctas | 19 de 25 |
| Predicciones incorrectas | 6 de 25 |

Las métricas corresponden a la clase positiva APTA. La matriz de referencia contiene 8 verdaderos positivos, 2 falsos negativos, 4 falsos positivos y 11 verdaderos negativos. Estos valores no constituyen evidencia del rendimiento medido del modelo.

El modelo está integrado con el backend FastAPI y procesa las mediciones del ESP32 para determinar automáticamente la categoría APTA o NO APTA. La evaluación cuantitativa definitiva requiere conservar las etiquetas de referencia y las predicciones de los 25 registros de prueba.

### 6.5. Plataforma digital

La plataforma digital de LIGURA fue desarrollada con el propósito de facilitar la recepción, visualización y registro de la información obtenida durante el proceso de evaluación de granadillas.

Su arquitectura está conformada por una interfaz de usuario desarrollada en React y un backend implementado mediante FastAPI. La comunicación entre el prototipo físico y la plataforma digital utiliza HTTP sobre Wi-Fi mediante el endpoint `/api/measurements`. El backend recibe las mediciones del ESP32, ejecuta la clasificación mediante Random Forest y presenta automáticamente los resultados en el dashboard.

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

2. **Inicio y medición de masa:** el usuario presiona el pulsador para iniciar la evaluación. La celda de carga, junto con el módulo HX711, registra la masa del fruto.

3. **Posicionamiento mecánico:** el servomotor acciona el mecanismo de sujeción para establecer el contacto entre los transductores piezoeléctricos y la superficie de la granadilla.

4. **Generación de la excitación vibroacústica:** el módulo AD9833 genera una señal eléctrica que es amplificada y suministrada al piezoeléctrico emisor, produciendo vibraciones mecánicas en el fruto.

5. **Recepción y acondicionamiento de la señal:** el piezoeléctrico receptor capta la respuesta vibroacústica de la granadilla y la convierte en una señal eléctrica, que posteriormente es acondicionada para su adquisición.

6. **Adquisición y procesamiento de datos:** el ESP32 adquiere la señal acondicionada para obtener las características físicas y vibroacústicas consideradas en el proceso de evaluación.

7. **Transmisión y clasificación del fruto:** el ESP32 transmite las mediciones al backend FastAPI mediante Wi-Fi; el modelo Random Forest procesa las características y determina automáticamente la categoría APTA o NO APTA.

8. **Visualización de resultados:** el dashboard presenta automáticamente los parámetros y la clasificación; el prototipo indica el resultado mediante el LED verde (APTA) o rojo (NO APTA).

9. **Liberación del fruto:** una vez finalizado el ciclo de evaluación, el mecanismo de sujeción retorna a su posición inicial, permitiendo retirar la granadilla. El sistema queda preparado para iniciar una nueva evaluación mediante el pulsador.

Esta secuencia corresponde al funcionamiento integrado del prototipo LIGURA en laboratorio.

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

Durante las pruebas, el ESP32 transmitió las mediciones al backend y los resultados se visualizaron en el dashboard. Los valores de las Figuras 9b y 10 corresponden a las capturas respectivas; la primera está identificada como una captura del modo de demostración y la segunda como una demostración del prototipo. Para una verificación cuantitativa de la correspondencia entre señales y datos digitales deben conservarse los registros de cada medición.

#### 8.1.1. Video demostrativo del prototipo

Como evidencia audiovisual complementaria de las pruebas funcionales desarrolladas durante el TRL 4, se presenta el video demostrativo del prototipo LIGURA en condiciones de laboratorio. El video muestra la colocación del fruto, pulsación del botón, sujeción, medición, clasificación, encendido del indicador LED, visualización en el dashboard y liberación automática de la granadilla.



https://github.com/user-attachments/assets/553bca50-db2a-4d88-976f-d9a48608048d



*Video 1. Demostración funcional del prototipo LIGURA en condiciones de laboratorio.*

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

### 8.3. Procedimiento experimental y repetibilidad

Se trabajó con 100 registros reales de granadillas. Se realizaron tres mediciones por fruto bajo condiciones de laboratorio para evaluar la repetibilidad del sistema, y se utilizaron el pH y los grados Brix como parámetros de referencia para el etiquetado.

La evaluación comprende el posicionamiento del fruto, la medición de masa, la excitación y adquisición vibroacústica, la extracción de características, la clasificación automática y la visualización de resultados. La referencia fisicoquímica se obtiene por separado del procedimiento no destructivo de LIGURA.

Para cuantificar la repetibilidad, se requiere conservar los resultados individuales de las tres mediciones y calcular la dispersión de las variables medidas. No se dispone en este documento de los registros individuales necesarios para informar valores de desviación estándar o coeficiente de variación.

### 8.4. Resultados de las pruebas funcionales

La siguiente tabla resume las funciones operativas reportadas por el equipo. La evidencia audiovisual documenta el ciclo integrado; los resultados cuantitativos específicos de cada subsistema requieren registros complementarios.

| Prueba | Resultado funcional reportado | Estado |
|---|---|---|
| Inicio por pulsador | Inicio del ciclo de evaluación. | Operativo |
| Medición de masa | Lectura mediante la celda de carga y HX711. | Operativo |
| Posicionamiento | Accionamiento del servomotor y sujeción del fruto. | Operativo |
| Excitación | Generación con AD9833 y amplificación con LM386. | Operativo |
| Recepción vibroacústica | Captación, acondicionamiento y procesamiento de la señal. | Operativo |
| Comunicación | Transmisión de datos por Wi-Fi al backend FastAPI. | Operativo |
| Clasificación | Procesamiento automático mediante Random Forest. | Operativo; métricas por verificar |
| Indicadores LED | Indicación visual APTA o NO APTA. | Operativo |
| Plataforma digital | Visualización automática de las mediciones y clasificación. | Operativo |
| Liberación y reinicio | Liberación automática y preparación de un nuevo ciclo. | Operativo |
| Repetibilidad | Tres mediciones por fruto. | Procedimiento realizado; análisis cuantitativo pendiente |

## 9. Resultados y evidencias

Como resultado de las actividades desarrolladas durante el TRL 4, se documentaron los avances correspondientes a la implementación física, electrónica y computacional de LIGURA.

En la siguiente tabla se presentan los principales resultados y sus respectivas evidencias.

| Subsistema o actividad | Resultado documentado | Evidencia |
|---|---|---|
| Diseño mecánico | Modelado tridimensional, fabricación y ensamblaje de la estructura. | Figuras 2–4 |
| Diseño electrónico | Desarrollo de los esquemáticos electrónicos y fabricación de la PCB. | Figuras 5a–7 |
| Machine Learning | Modelo Random Forest integrado; conjunto de 100 registros reales y 25 casos de prueba. | Sección 6.4; Figura 8 como referencia ilustrativa, métricas pendientes de verificación. |
| Plataforma digital | Implementación de las interfaces de conexión, visualización de parámetros e historial de evaluaciones. | Figuras 9a–9b |
| Posicionamiento del fruto | Implementación del mecanismo de soporte y sujeción de la granadilla. | Figura 10 |
| Indicadores de funcionamiento | Visualización del indicador LED verde durante la demostración. | Figura 10 |
| Demostración conjunta | Visualización de una masa de 108 g, frecuencia dominante de 41.7 Hz y estado APTA. | Figura 10 |
| Demostración audiovisual | Registro audiovisual del ciclo completo de evaluación en laboratorio. | [Video 1](https://drive.google.com/file/d/1jD3nl0zt6RdPu5VfHx-Z-Lf-g6rIVJ8l/view?usp=sharing) |

Los resultados obtenidos evidencian avances en la implementación de los componentes críticos del sistema y en la integración de sus funcionalidades.

## 10. Cumplimiento del TRL 4

De acuerdo con los criterios de madurez tecnológica correspondientes al TRL 4, la evaluación de LIGURA se orienta a determinar el grado de implementación, integración y validación de sus componentes críticos en condiciones controladas de laboratorio.

| Criterio de evaluación | Evidencia disponible | Estado |
|---|---|---|
| Implementación de los componentes críticos | Prototipo físico, esquemáticos electrónicos y PCB. | Documentado |
| Integración mecánica y electrónica | Ensamblaje del prototipo y posicionamiento del fruto. | Evidencia funcional |
| Implementación de la plataforma digital | Interfaces de conexión, panel de control e historial. | Operativo en laboratorio |
| Funcionamiento computacional del clasificador | Random Forest integrado en el flujo de evaluación. | Funcionamiento reportado; métricas pendientes de verificación |
| Demostración conjunta en laboratorio | Evidencia fotográfica del prototipo y la plataforma digital (Figura 10) y [video demostrativo](https://drive.google.com/file/d/1jD3nl0zt6RdPu5VfHx-Z-Lf-g6rIVJ8l/view?usp=sharing). | Documentado |
| Comunicación extremo a extremo | Transmisión ESP32–FastAPI y visualización automática de resultados. | Operativo en laboratorio |
| Validación experimental de la clasificación | 100 registros reales, referencias fisicoquímicas y partición de prueba. | Procedimiento reportado; verificación cuantitativa pendiente |

Las evidencias recopiladas sustentan el funcionamiento integrado del prototipo en condiciones de laboratorio, correspondiente al alcance funcional del TRL 4. La verificación cuantitativa del desempeño del clasificador y de la repetibilidad permitirá fortalecer el sustento experimental de esta etapa.

### 10.1. Limitaciones actuales

- **Tamaño del conjunto de datos:** los 100 registros reales limitan la capacidad de generalización del modelo ante una mayor diversidad de granadillas.
- **Entorno de validación:** las pruebas se realizaron en laboratorio; todavía no se ha evaluado el desempeño del prototipo en entornos de producción agrícola.

### 10.2. Proyección hacia el TRL 5

- Ampliar el conjunto de datos mediante la incorporación de una mayor cantidad de granadillas reales.
- Validar el prototipo en entornos agrícolas y centros de selección de frutas, considerando condiciones representativas de su aplicación.
- Evaluar la viabilidad de una implementación a escala comercial, considerando las necesidades operativas y los recursos requeridos para su adopción.


## 11. Conclusiones

- Se desarrolló e implementó la estructura mecánica de LIGURA, incorporando los elementos necesarios para el soporte, posicionamiento y evaluación no destructiva de granadillas.

- Se diseñó e implementó el subsistema electrónico, integrando los circuitos destinados a la medición de masa, generación de excitación, recepción vibroacústica y control del prototipo.

- Se desarrolló e integró un modelo Random Forest para la clasificación automática de granadillas, con un conjunto de 100 registros reales, distribuidos en 75 registros de entrenamiento y 25 de prueba. La confirmación de las métricas de desempeño requiere las predicciones del conjunto de prueba real.

- Se implementó la comunicación inalámbrica entre el ESP32 y FastAPI, junto con una plataforma digital que permite visualizar automáticamente los parámetros y la clasificación, representar tendencias y consultar el historial.

- La demostración del prototipo en laboratorio permitió documentar el ciclo integrado, desde la colocación del fruto hasta su clasificación y liberación automática. Se realizaron tres mediciones por fruto y se emplearon pH y grados Brix como referencias fisicoquímicas; el análisis cuantitativo de repetibilidad queda por documentar.

- El funcionamiento integrado en laboratorio sustenta el avance tecnológico del sistema en el TRL 4. La transición al TRL 5 se orientará a ampliar el dataset, validar el prototipo en entornos agrícolas y centros de selección, y evaluar su viabilidad comercial.

## 12. Referencias

1. NASA. [Technology Readiness Levels](https://www.nasa.gov/directorates/somd/space-communications-navigation-program/technology-readiness-levels/).
2. Equipo 03. [Repositorio del Proyecto Integrador – LIGURA](https://github.com/Cesarapcho/PI_Equipo_03).
3. Equipo 03. [Documentación y evidencias del TRL 4](https://github.com/Cesarapcho/PI_Equipo_03/tree/main/Proyecto_Integrador/Talleres/TRL4).
4. [Evaluación preliminar sobre la caracterización fisicoquímica y bioquímica de frutos de granadilla (*Passiflora ligularis* Juss.) en diferentes estados de madurez](https://dialnet.unirioja.es/servlet/articulo?codigo=8855651).
5. [Fruit Characterization of *Passiflora ligularis* in Different Andean Regions of Ecuador](https://doi.org/10.3390/horticulturae11091058). *Horticulturae*, 11(9), 1058 (2025).
6. [Propuesta de mejoramiento de manejo post cosecha de la granadilla (*Passiflora ligularis* Juss.) en el distrito de Chinchao 2016](https://alicia.concytec.gob.pe/vufind/index.php/Record/UNHE_d0258224dd43802ae6ec250a8ca97d8f).
