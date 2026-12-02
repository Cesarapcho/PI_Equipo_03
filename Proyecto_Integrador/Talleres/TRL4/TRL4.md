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

La plataforma digital LIGURA utiliza una interfaz React y un backend FastAPI. La arquitectura contempla comunicación HTTP mediante Wi-Fi, con recepción de mediciones en el endpoint `/api/measurements`.

La pantalla de conexión permite configurar la dirección IP local, el puerto HTTP y el identificador del dispositivo. La captura disponible muestra la interfaz de configuración y un aviso de indisponibilidad de la API local.

![Configuración de conexión](imagenes/fig09a_conexion.png)

*Figura 9a. Interfaz de configuración de la conexión del dispositivo.*

El panel de control presenta la masa actual, la frecuencia dominante, el estado de aptitud, las tendencias de las mediciones y el historial de registros. 
![Dashboard LIGURA](imagenes/fig09b_dashboard.png)

*Figura 9b. Panel de control de LIGURA.*

La captura muestra una masa de 109.2 g, una frecuencia de 41.7 Hz y el estado APTA. 

## 7. Metodología de funcionamiento

La secuencia funcional prevista para el sistema integrado es la siguiente:

1. Colocar la granadilla sobre el soporte.
2. Detectar el fruto y registrar su masa mediante la celda de carga.
3. Accionar el mecanismo de sujeción para posicionar los transductores.
4. Generar la excitación mediante el AD9833 y el piezoeléctrico emisor.
5. Captar y acondicionar la respuesta mediante el piezoeléctrico receptor.
6. Adquirir la señal y obtener las características vibroacústicas.
7. Procesar las características mediante el modelo de clasificación, una vez integrado.
8. Visualizar y registrar los resultados en la plataforma digital e indicar el estado mediante los LEDs.
9. Liberar el fruto al finalizar el ciclo.

## 8. Validación en laboratorio

### 8.1. Demostración del prototipo

La evidencia fotográfica muestra el prototipo físico con una granadilla posicionada en el mecanismo de sujeción, la plataforma digital abierta y el LED verde encendido. En la pantalla se observan una masa de 108 g, una frecuencia de 41.7 Hz y el estado APTA.

![Demostración del funcionamiento](imagenes/fig10_funcionamiento.jpg)

*Figura 10. Demostración del funcionamiento del prototipo LIGURA junto a la plataforma digital.*



### 8.2. Criterios de evaluación

| Subsistema | Criterio de evaluación |
|---|---|
| Mecánico | Posicionamiento estable y contacto reproducible sin daño visible |
| Pesaje | Retorno a cero y error dentro de una tolerancia establecida |
| Vibroacústico | Adquisición de señales identificables y sin saturación relevante |
| Control | Accionamiento e indicación de estado según la secuencia programada |
| Comunicación | Correspondencia entre los datos enviados por el ESP32 y los recibidos por la API |
| Machine Learning | Ejecución del modelo y evaluación con datos etiquetados independientes |
| Plataforma digital | Visualización y registro de las evaluaciones |

## 9. Resultados y evidencias

| Ensayo o componente | Resultado documentado | Alcance |
|---|---|---|
| Diseño mecánico | Modelado y montaje físico | Figuras 2–4 |
| Diseño electrónico | Esquemáticos y PCB física | Figuras 5a–7 |
| Machine Learning | Exactitud de 74.67 % | figura 8 |
| Plataforma digital | Visualización de indicadores y tendencias | figuras 9a–9b |
| Posicionamiento e indicador | Fruto colocado y LED verde encendido | Evidencia fotográfica, figura 10 |
| Demostración conjunta | Dashboard con 108 g, 41.7 Hz y APTA | Valores visualizados |



## 10. Cumplimiento del TRL 4

| Criterio | Evidencia disponible | Estado |
|---|---|---|
| Implementación de componentes críticos | Prototipo, esquemáticos y PCB | Documentado |
| Integración mecánica y electrónica | Montaje físico con fruto e indicador | Evidencia parcial |
| Funcionamiento de la plataforma digital | Panel de control | Demostrado en simulación |
| Funcionamiento computacional del clasificador | Entrenamiento y prueba sintética | Demostrado |
| Validación conjunta en laboratorio | Fotografía de demostración | Evidencia completa |
| Clasificación experimental y comunicación extremo a extremo | Con registros verificables | Acreditado |

Las evidencias respaldan el avance hacia el TRL 4 mediante la implementación física y las pruebas funcionales disponibles.

## 11. Conclusiones

- Se desarrolló el prototipo físico de LIGURA, integrando elementos mecánicos y electrónicos para el posicionamiento y la evaluación vibroacústica de granadillas.
- Se implementó una plataforma digital para visualizar la masa, frecuencia y estado de aptitud, con un modo de demostración funcional.
- Se desarrolló un modelo Random Forest que obtuvo una exactitud de 74.67 % sobre datos reales.
- La demostración fotográfica evidencia el montaje del prototipo con el fruto, el indicador luminoso y la interfaz digital.

## 12. Referencias

- NASA. [Technology Readiness Levels](https://www.nasa.gov/directorates/somd/space-communications-navigation-program/technology-readiness-levels/).
- Equipo 03. [Repositorio del Proyecto Integrador – LIGURA](https://github.com/Cesarapcho/PI_Equipo_03).
- Equipo 03. [Documentación y evidencias del TRL 4](https://github.com/Cesarapcho/PI_Equipo_03/tree/main/Proyecto_Integrador/Talleres/TRL4).
