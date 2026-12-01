# TRL 4 – Validación tecnológica en laboratorio

**LIGURA: Sistema de evaluación y clasificación no destructiva de granadillas mediante análisis vibroacústico.**

## 1. Introducción
LIGURA integra componentes mecánicos, electrónicos y computacionales para evaluar la respuesta vibroacústica de granadillas. Esta etapa se centra en la integración y validación en laboratorio. La configuración actual prescinde del FSR.

## 2. Definición del TRL 4
Según la escala de madurez tecnológica de la NASA, el TRL 4 corresponde a la validación de componentes o subsistemas en laboratorio.

## 3. Objetivos
Integrar la estructura mecánica, los sensores, actuadores, firmware, modelo de Machine Learning y plataforma digital, y evaluar su funcionamiento conjunto.

## 4. Antecedentes del TRL 3
Las calibraciones y pruebas de la celda de carga con HX711, piezoeléctricos y AD9833 constituyen la base de esta etapa. Incorporar enlaces a los experimentos originales.

## 5. Arquitectura del sistema
```mermaid
flowchart TD
 A[Granadilla] --> B[Celda de carga y HX711]
 B --> C[ESP32 y posicionamiento mediante servomotor]
 C --> D[AD9833 y piezoeléctrico emisor]
 D --> E[Respuesta vibroacústica]
 E --> F[Piezoeléctrico receptor]
 F --> G[Acondicionamiento y adquisición]
 G --> H[Procesamiento y Machine Learning]
 H --> I[Dashboard LIGURA]
```
*Figura 1. Arquitectura funcional propuesta.*

## 6. Integración tecnológica
### 6.1. Subsistema mecánico
La estructura sostiene el fruto y los componentes de excitación y recepción. El servomotor participa en el posicionamiento.

![CAD](Imagenes/fig02_cad.png)

*Figura 2. Modelado tridimensional final.*

![Prototipo](Imagenes/fig03_prototipo.jpg)

*Figura 3. Prototipo físico ensamblado.*

![Posicionamiento](Imagenes/fig04_posicionamiento.jpg)

*Figura 4. Posicionamiento de la granadilla y los piezoeléctricos.*

### 6.2. Subsistema electrónico
| Componente | Función prevista |
|---|---|
| ESP32 | Control, adquisición y comunicación |
| Celda de carga y HX711 | Detección y pesaje |
| AD9833 | Generación de señales |
| Piezoeléctrico emisor | Excitación |
| Piezoeléctrico receptor | Captación de respuesta |
| Acondicionamiento | Adecuación de señal |
| Servomotor | Posicionamiento |

![Esquemático](Imagenes/fig05_esquematico.png)

*Figura 5. Esquemático actualizado.*

![PCB](Imagenes/fig06_pcb.png)

*Figura 6. Diseño de PCB.*

![PCB física](Imagenes/fig07_pcb_fisica.jpg)

*Figura 7. PCB ensamblada.*

### 6.3. Firmware
Documentar la secuencia implementada de pesaje, accionamiento, excitación, adquisición y comunicación Wi-Fi. Incorporar enlace al código.

### 6.4. Machine Learning
Documentar el modelo desarrollado, origen de los datos, características, entrenamiento y métricas reales.

![ML](Imagenes/fig08_ml.png)

*Figura 8. Evaluación del modelo.*

### 6.5. Plataforma digital
Documentar la interfaz, protocolo de comunicación y datos transmitidos.

![Dashboard](Imagenes/fig09_dashboard.png)

*Figura 9. Dashboard LIGURA.*

## 7. Metodología de funcionamiento
1. Colocar y detectar la granadilla.
2. Registrar su masa.
3. Posicionar mecánicamente los componentes.
4. Generar la excitación vibroacústica.
5. Captar y acondicionar la respuesta.
6. Adquirir y procesar la señal.
7. Aplicar el modelo de clasificación.
8. Visualizar los resultados.

Documentar el método real de limitación del contacto mecánico sin atribuir a la celda de carga funciones de medición de fuerza de contacto no demostradas.

## 8. Validación en laboratorio
### 8.1. Condiciones y procedimiento
Registrar número de frutos, configuración de excitación, frecuencia de muestreo y repeticiones. Verificar conexiones, ejecutar la secuencia completa y registrar los resultados.

![Montaje](Imagenes/fig10_montaje.jpg)

*Figura 10. Montaje experimental.*

### 8.2. Criterios de aceptación propuestos
| Prueba | Criterio |
|---|---|
| Pesaje | Error dentro de tolerancia definida |
| Posicionamiento | Contacto reproducible sin daño visible |
| Adquisición | Señal identificable sin saturación relevante |
| Clasificación | Ejecución y métricas documentadas |
| Comunicación | Correspondencia de datos enviados y recibidos |
| Integración | Ejecución completa de la secuencia |

Definir umbrales cuantitativos antes de evaluar el cumplimiento.

## 9. Resultados y evidencias

![Señal](Imagenes/fig11_senal.png)

*Figura 11. Señal temporal adquirida.*

![Espectro](Imagenes/fig12_espectro.png)

*Figura 12. Espectro de la señal, si corresponde al procesamiento.*

![Resultado](Imagenes/fig13_resultado.png)

*Figura 13. Resultado de una prueba integrada en el dashboard.*

| Ensayo | Resultado medido | Cumplimiento |
|---|---|---|
| Pesaje | Por documentar | Por verificar |
| Posicionamiento | Por documentar | Por verificar |
| Excitación y adquisición | Por documentar | Por verificar |
| Clasificación | Por documentar | Por verificar |
| Comunicación | Por documentar | Por verificar |
| Secuencia completa | Por documentar | Por verificar |

## 10. Cumplimiento del TRL 4
| Criterio | Evidencia | Estado |
|---|---|---|
| Integración de componentes críticos | Prototipo y firmware | Por verificar |
| Evaluación en laboratorio | Registros de ensayo | Por verificar |
| Funcionamiento conjunto | Resultados integrados | Por verificar |

## 11. Conclusiones
Las calibraciones previas y el desarrollo del modelo constituyen antecedentes de la integración. El cumplimiento del TRL 4 queda sujeto a las evidencias reales de funcionamiento conjunto.

## 12. Limitaciones y próximos pasos
Documentar la repetibilidad del contacto mecánico, consolidar los resultados integrados y evaluar la generalización del modelo antes de avanzar al TRL 5.

## 13. Referencias
- NASA. Technology Readiness Levels.
- Documentación TRL 3 y repositorio LIGURA (incorporar enlaces).

<!-- Guía: guardar imágenes reales en Imagenes/ junto a TRL4.md. La figura 1 se renderiza con Mermaid. Figuras 2–4: CAD y fotos propias; 5–7: esquemático y PCB; 8: métricas reales o matriz de confusión; 9: captura dashboard; 10: montaje de ensayo; 11–12: gráficas reales con unidades; 13: resultado integrado real. Completar resultados y enlaces antes de presentar. -->
