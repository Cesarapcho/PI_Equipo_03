# TRL 4 – Validación tecnológica en laboratorio

**LIGURA: Sistema de evaluación y clasificación no destructiva de granadillas mediante análisis vibroacústico**

**Equipo 03 – Proyecto Integrador**

## 1. Introducción

LIGURA propone evaluar la calidad interna de la granadilla sin necesidad de abrir el fruto, mediante el análisis de su respuesta vibroacústica y la medición de su masa. El sistema combina una estructura mecánica de posicionamiento, circuitos de excitación y recepción, un microcontrolador ESP32 y una plataforma digital de monitoreo.

En esta etapa se desarrolla la integración de los subsistemas y se documentan las pruebas funcionales disponibles en condiciones de laboratorio. La configuración actual no utiliza el sensor FSR.

## 2. Definición del TRL 4

Según la escala de madurez tecnológica de la NASA, el TRL 4 corresponde a la validación de componentes o subsistemas en un entorno de laboratorio. A diferencia del TRL 3, orientado a la prueba de concepto, esta etapa busca comprobar la compatibilidad y el funcionamiento conjunto de los elementos críticos de la tecnología.

## 3. Objetivos

### 3.1. Objetivo general

Integrar los subsistemas mecánico, electrónico y computacional de LIGURA y evaluar su funcionamiento en laboratorio.

### 3.2. Objetivos específicos

- Implementar la estructura de soporte y posicionamiento de la granadilla.
- Integrar los circuitos de pesaje, excitación y recepción vibroacústica.
- Implementar el control de sensores, actuadores e indicadores mediante el ESP32.
- Evaluar un modelo de aprendizaje automático mediante datos sintéticos.
- Implementar una plataforma digital para visualizar y registrar las evaluaciones.
- Documentar las evidencias y limitaciones de la integración tecnológica.

## 4. Antecedentes del TRL 3

Las pruebas de concepto realizadas durante el TRL 3 comprenden la calibración de la celda de carga con el módulo HX711 y las pruebas de los piezoeléctricos y del generador AD9833. Estos antecedentes sirven como base para la integración de los componentes en el prototipo físico.

La configuración de TRL 4 prescinde del FSR; por tanto, no se considera su medición como entrada del sistema ni como mecanismo de control de la fuerza de contacto.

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
 K -. Integración prevista .-> M[Modelo Random Forest]
 M -. Clasificación prevista .-> L
 C --> N[Indicadores LED]
```

*Figura 1. Arquitectura funcional del sistema. Las líneas discontinuas indican la integración prevista del modelo de clasificación.*

## 6. Integración tecnológica

### 6.1. Subsistema mecánico

La estructura mecánica permite sostener la granadilla y posicionar los elementos de excitación y recepción. El diseño incorpora un soporte para el fruto, una celda de carga y un mecanismo de sujeción accionado mediante un servomotor. El posicionamiento busca favorecer el contacto entre los transductores y la superficie del fruto sin recurrir a métodos destructivos.

![Modelado CAD](imagenes/fig02_cad.png)

*Figura 2. Modelado tridimensional del prototipo.*

![Prototipo físico](imagenes/fig03_prototipo.jpeg)

*Figura 3. Prototipo físico de LIGURA.*

![Posicionamiento de la granadilla](imagenes/fig04_posicionamiento.jpeg)

*Figura 4. Configuración de posicionamiento de la granadilla.*

### 6.2. Subsistema electrónico

El diseño electrónico reúne los circuitos de excitación, recepción, pesaje, accionamiento, control y alimentación.

| Componente | Función de diseño |
|---|---|
| ESP32 | Control, adquisición y comunicación inalámbrica |
| Celda de carga de 1 kg y HX711 | Medición de masa |
| AD9833 | Generación de señales de excitación |
| LM386 | Amplificación de la señal de excitación |
| Piezoeléctrico emisor | Conversión de la señal eléctrica en vibraciones |
| Piezoeléctrico receptor | Captación de la respuesta vibroacústica |
| Circuito de acondicionamiento | Amplificación, filtrado y adecuación de la señal recibida |
| Servomotor | Accionamiento del mecanismo de sujeción |
| Pulsador y LEDs | Interacción e indicación visual del estado |
| Circuito de alimentación | Distribución y protección de la alimentación eléctrica |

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

Se desarrolló una prueba computacional de clasificación supervisada mediante Random Forest. Ante la ausencia de una base de datos experimental etiquetada, se generaron 1200 registros sintéticos, con 400 ejemplos por categoría: inmadura, madura y sobremadura.

| Variable simulada | Unidad |
|---|---|
| Masa | g |
| Frecuencia dominante | Hz |
| Amplitud RMS | V |
| Amplitud máxima | V |
| Centroide espectral | Hz |
| Ancho de banda | Hz |
| Tiempo de decaimiento | ms |

El modelo utiliza 200 árboles. Se empleó una partición estratificada de 900 registros para entrenamiento y 300 para prueba, con semilla 42. Las características se simularon directamente mediante distribuciones estadísticas hipotéticas; no se extrajeron de señales físicas.

| Indicador | Resultado de simulación |
|---|---:|
| Registros totales | 1200 |
| Entrenamiento | 75 % |
| Prueba | 25 % |
| Exactitud | 74.67 % |
| Predicciones correctas | 224 de 300 |

![Evaluación del modelo](imagenes/fig08_ml.png)

*Figura 8. Evaluación del modelo de Machine Learning con datos sintéticos.*

La prueba demuestra la ejecución del flujo computacional de entrenamiento y predicción. La exactitud obtenida no representa el desempeño con granadillas reales. El modelo de tres clases de madurez aún debe integrarse con el criterio binario APTA/NO APTA de la plataforma digital, mediante una definición de aptitud sustentada experimentalmente.

### 6.5. Plataforma digital

La plataforma digital LIGURA utiliza una interfaz React y un backend FastAPI. La arquitectura contempla comunicación HTTP mediante Wi-Fi, con recepción de mediciones en el endpoint `/api/measurements`.

La pantalla de conexión permite configurar la dirección IP local, el puerto HTTP y el identificador del dispositivo. La captura disponible muestra la interfaz de configuración y un aviso de indisponibilidad de la API local.

![Configuración de conexión](imagenes/fig09a_conexion.png)

*Figura 9a. Interfaz de configuración de la conexión del dispositivo.*

El panel de control presenta la masa actual, la frecuencia dominante, el estado de aptitud, las tendencias de las mediciones y el historial de registros. Dispone de un modo DEMO para comprobar la interfaz con datos sintéticos, diferenciados de las mediciones experimentales.

![Dashboard LIGURA](imagenes/fig09b_dashboard.png)

*Figura 9b. Panel de control de LIGURA en modo DEMO.*

La captura del modo DEMO muestra una masa de 109.2 g, una frecuencia de 41.7 Hz y el estado APTA. Estos valores son de demostración y no constituyen resultados experimentales ni predicciones verificadas del Random Forest.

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

La fotografía documenta la coexistencia del montaje físico y la interfaz digital durante la demostración. No permite establecer por sí sola el origen de las lecturas, la exactitud del pesaje ni la ejecución de una clasificación automática con datos reales.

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
| Machine Learning | Exactitud de 74.67 % | Simulación, figura 8 |
| Plataforma digital | Visualización de indicadores y tendencias | Modo DEMO, figuras 9a–9b |
| Posicionamiento e indicador | Fruto colocado y LED verde encendido | Evidencia fotográfica, figura 10 |
| Demostración conjunta | Dashboard con 108 g, 41.7 Hz y APTA | Valores visualizados, origen no confirmado |

No se dispone en este documento de series temporales de señales adquiridas, espectros experimentales, registros de transmisión HTTP del ESP32 ni resultados de ensayos repetidos con frutos etiquetados. Por ello, no se atribuyen métricas de precisión experimental al sistema integrado.

## 10. Cumplimiento del TRL 4

| Criterio | Evidencia disponible | Estado |
|---|---|---|
| Implementación de componentes críticos | Prototipo, esquemáticos y PCB | Documentado |
| Integración mecánica y electrónica | Montaje físico con fruto e indicador | Evidencia parcial |
| Funcionamiento de la plataforma digital | Panel de control en modo DEMO | Demostrado en simulación |
| Funcionamiento computacional del clasificador | Entrenamiento y prueba sintética | Demostrado en simulación |
| Validación conjunta en laboratorio | Fotografía de demostración | Evidencia parcial |
| Clasificación experimental y comunicación extremo a extremo | Requiere registros verificables | No acreditado |

Las evidencias respaldan el avance hacia el TRL 4 mediante la implementación física y las pruebas funcionales disponibles. La acreditación completa del nivel requiere comprobar y registrar el funcionamiento conjunto de los componentes críticos en laboratorio.

## 11. Conclusiones

- Se desarrolló el prototipo físico de LIGURA, integrando elementos mecánicos y electrónicos para el posicionamiento y la evaluación vibroacústica de granadillas.
- Se implementó una plataforma digital para visualizar la masa, frecuencia y estado de aptitud, con un modo de demostración funcional.
- Se desarrolló un modelo Random Forest que obtuvo una exactitud de 74.67 % sobre datos sintéticos, como prueba de viabilidad computacional.
- La demostración fotográfica evidencia el montaje del prototipo con el fruto, el indicador luminoso y la interfaz digital. La validación experimental integral permanece pendiente de registros verificables.

## 12. Limitaciones y próximos pasos

- Comprobar la repetibilidad del pesaje y del contacto mecánico sin FSR.
- Registrar señales vibroacústicas reales y documentar las condiciones de adquisición.
- Construir una base de datos etiquetada de granadillas y evaluar el modelo con frutos independientes.
- Unificar los criterios de madurez y aptitud e integrar el modelo con el backend.
- Verificar la comunicación HTTP entre el ESP32 y la plataforma mediante registros de transmisión y recepción.
- Consolidar las pruebas de funcionamiento conjunto antes de avanzar al TRL 5.

## 13. Referencias

- NASA. [Technology Readiness Levels](https://www.nasa.gov/directorates/somd/space-communications-navigation-program/technology-readiness-levels/).
- Equipo 03. [Repositorio del Proyecto Integrador – LIGURA](https://github.com/Cesarapcho/PI_Equipo_03).
- Equipo 03. [Documentación y evidencias del TRL 4](https://github.com/Cesarapcho/PI_Equipo_03/tree/main/Proyecto_Integrador/Talleres/TRL4).
