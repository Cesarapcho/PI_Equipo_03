# TRL 5. Validación del prototipo en un entorno relevante

> **Proyecto:** Sistema no destructivo para clasificar granadillas  
> **Salida del sistema:** APTA / NO APTA  
> **Nivel de madurez tecnológica:** TRL 5 — Tecnología validada en un entorno relevante

---

## 1. Objetivo de la validación

Validar el funcionamiento del prototipo integrado —estructura mecánica, sensores y software con panel de control— mediante pruebas con granadillas reales procedentes de un lote seleccionado.

El sistema evalúa cada fruta sin abrirla y genera una clasificación automática (**APTA** o **NO APTA**) a partir de las mediciones obtenidas. Después de registrar el resultado, cada muestra se abre para contrastar la clasificación del prototipo con su condición interna observable.

La prueba se desarrolla aplicando medidas básicas de higiene y manipulación de alimentos: bata, guantes, gorro y mascarilla.

## 2. Alcance: diferencia entre TRL 4 y TRL 5

| Criterio | TRL 4: laboratorio | TRL 5: entorno relevante |
|---|---|---|
| Muestras | Componentes o muestras controladas. | Granadillas reales seleccionadas de un lote. |
| Sistema | Componentes evaluados individualmente. | Prototipo integrado: estructura, sensores y software. |
| Procesamiento | Lectura y revisión de señales. | Medición y clasificación automática APTA / NO APTA. |
| Visualización | Datos de sensores. | Panel con mediciones, resultado e historial. |
| Verificación | Comprobación de componentes. | Apertura de las frutas para contrastar la clasificación con su estado interno. |

## 3. Materiales y equipos

### 3.1. Muestras y elementos de manipulación
- Lote de granadillas con diferentes condiciones de madurez y calidad.
- Bandeja roja para colocar las frutas seleccionadas.
- Caja transparente para mantener separadas las frutas restantes.
- Utensilio de corte para la verificación interna de las muestras.

### 3.2. Prototipo de medición
- Base con celda de carga para registrar el peso.
- Soporte central para posicionar la granadilla.
- Dos sensores laterales para registrar la respuesta vibratoria de la fruta.

### 3.3. Software y visualización
Laptop con el **panel de control**, que permite visualizar:
- Peso actual de la muestra.
- Frecuencia actual.
- Gráfica de frecuencia dominante.
- Clasificación obtenida: APTA o NO APTA.
- Historial de mediciones.

### 3.4. Protección e higiene
- Bata.
- Guantes.
- Gorro.
- Mascarilla.

---

## 4. Procedimiento experimental

### Etapa 1. Selección de las granadillas

Se dispone el lote sobre una mesa de trabajo y se seleccionan las granadillas que serán evaluadas. Las muestras seleccionadas se colocan en la bandeja roja, mientras que las demás se mantienen separadas en la caja transparente.

Esta etapa permite organizar las muestras antes de realizar las mediciones con el prototipo.

![Selección de las granadillas](imagenes/01_seleccion_granadillas.jpg)

**Evidencia audiovisual 1. Selección y preparación de las granadillas**

El video documenta la selección y preparación de las frutas que serán evaluadas.

https://github.com/user-attachments/assets/8793012c-f4b7-49ea-a879-10f22e0e8e08

---

### Etapa 2. Medición de las muestras con el prototipo

Se coloca cada granadilla en el soporte central del prototipo, procurando mantenerla correctamente posicionada entre los dos sensores laterales.

El sistema registra el peso mediante la celda de carga y obtiene la respuesta vibratoria de la fruta. Las señales capturadas son procesadas por el software para determinar la frecuencia de respuesta y generar una clasificación automática.

![Prototipo realizando la medición de una granadilla](imagenes/02_dispositivo_medicion.jpg)

**Evidencia audiovisual 2. Evaluación de granadillas mediante el prototipo**

El registro muestra el procedimiento de medición de las muestras con el prototipo integrado.

https://github.com/user-attachments/assets/d96d9734-e2b5-4346-a377-499a0cea9426

---

### Etapa 3. Visualización de los resultados en el panel de control

Una vez procesadas las mediciones, el panel de control presenta los valores registrados y la clasificación asignada a cada muestra.

**Muestra 1 — Clasificación: APTA**

![Panel de control con clasificación APTA](imagenes/03_panel_resultado_apta.jpg)

**Muestra 2 — Clasificación: NO APTA**

![Panel de control con clasificación NO APTA](imagenes/04_panel_resultado_no_apta.jpg)

La interfaz permite consultar las mediciones y revisar el historial de registros, facilitando el seguimiento de las evaluaciones realizadas.

---

### Etapa 4. Verificación del estado interno de las granadillas

Después de registrar la clasificación del prototipo, se abre cada fruta para observar su condición interna. Esta inspección se utiliza como referencia para comprobar si el resultado emitido por el sistema coincide con el estado observado.

![Proceso de apertura y verificación de las granadillas](imagenes/05_verificacion_corte.jpg)

**Evidencia audiovisual 3. Verificación interna de las granadillas**

El video muestra la apertura de las muestras y la observación de su estado interno para contrastarlo con la clasificación realizada por el prototipo.

https://github.com/user-attachments/assets/f975b9eb-901e-4fbf-815c-d8308e3b6015

#### Comparación del estado interno observado

| **Granadilla clasificada como APTA** | **Granadilla clasificada como NO APTA** |
|:---:|:---:|
| ![Interior de una granadilla en buen estado](imagenes/06_granadilla_buena.jpg) | ![Interior de una granadilla en mal estado](imagenes/07_granadilla_mala.jpg) |
| Cáscara firme y entera, pulpa gelatinosa, semillas bien formadas y arilos íntegros. | Cáscara blanda y rota, pulpa desintegrada, zonas oscuras y tejido interno deteriorado. |

---

## 5. Resultados obtenidos

Se presentan los resultados correspondientes a las dos muestras evaluadas durante esta prueba.

| Muestra | Peso | Frecuencia registrada | Clasificación del prototipo | Estado observado al abrirla | Coincidencia |
|:---:|---:|---:|:---:|:---:|:---:|
| 1 | 106.4 g | 43.1 Hz | **APTA** | Buena | Sí |
| 2 | 104.7 g | 53.3 Hz | **NO APTA** | Mala | Sí |

### 5.1. Análisis de los resultados

**Peso.** Las muestras presentaron pesos muy similares (106.4 g y 104.7 g). Por ello, en esta prueba, el peso por sí solo no permitió diferenciar claramente una fruta en buen estado de otra deteriorada.

**Respuesta vibratoria.** Se registraron frecuencias de 43.1 Hz para la muestra clasificada como APTA y 53.3 Hz para la muestra clasificada como NO APTA. Esta diferencia muestra el potencial de la respuesta vibratoria como parámetro complementario para distinguir las condiciones internas de las frutas.

**Contraste de resultados.** En las dos muestras evaluadas, la clasificación emitida por el prototipo coincidió con la condición observada después de abrir cada granadilla.

> **Alcance de los resultados:** Esta prueba constituye una validación funcional inicial con dos muestras. Los resultados son evidencia preliminar de funcionamiento y no permiten establecer todavía una tasa general de precisión ni un umbral de clasificación definitivo. Para ello será necesario evaluar una cantidad mayor y más representativa de granadillas.

## 6. Conclusiones

La prueba permitió verificar el funcionamiento del prototipo integrado con granadillas reales y bajo un procedimiento de manipulación controlado. El sistema registró el peso, capturó la respuesta vibratoria de cada fruta, procesó las señales y presentó una clasificación automática (**APTA / NO APTA**) en el panel de control.

En las dos muestras evaluadas, los resultados del prototipo coincidieron con la condición interna observada mediante la apertura de las frutas. Asimismo, se identificó que el peso fue muy similar entre ambas muestras, mientras que sus frecuencias registradas fueron diferentes.

Por tanto, la experiencia aporta evidencia de que el prototipo puede operar en un entorno relevante y realizar la evaluación no destructiva planteada. Esta validación constituye un avance correspondiente al **TRL 5**. Sin embargo, se requiere ampliar el número de muestras y las condiciones de prueba para fortalecer estadísticamente los resultados.

## 7. Actividades siguientes para avanzar hacia TRL 6

1. **Ampliar el conjunto de muestras:** evaluar un número mayor de granadillas, incluyendo distintos tamaños, pesos, grados de madurez y condiciones de deterioro.
2. **Cuantificar el desempeño:** comparar sistemáticamente la clasificación del prototipo con la inspección interna y calcular métricas como exactitud, sensibilidad, especificidad y matriz de confusión.
3. **Ajustar el criterio de clasificación:** determinar y validar el umbral de frecuencia con un conjunto de datos más amplio, evitando definirlo a partir de solo dos observaciones.
4. **Evaluar la repetibilidad:** realizar varias mediciones por muestra y comprobar la estabilidad de las lecturas bajo condiciones controladas.
5. **Probar en un entorno operativo:** evaluar el prototipo en un centro de acopio o una línea de selección, considerando el ritmo de trabajo, la manipulación y las condiciones reales de operación.

---

## 8. Registro de evidencias

Las fotografías utilizadas en este documento se encuentran en la carpeta `imagenes/` y los archivos de video originales en `videos/`, dentro del directorio TRL5.

Los tres videos de las etapas experimentales se insertan mediante enlaces de archivos adjuntos de GitHub para que se visualicen con el reproductor integrado al abrir este documento en la plataforma.

**Directorio del proyecto:** `Proyecto_Integrador/Talleres/TRL5/`
