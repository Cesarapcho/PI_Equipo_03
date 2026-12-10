# TRL5 – Validación del prototipo en entorno relevante

**Proyecto:** Sistema no destructivo para clasificar granadillas en **APTA / NO APTA**
**Nivel de madurez tecnológica:** TRL 5 – *Tecnología validada en un entorno relevante*

---

## 1. Objetivo del TRL5

Validar que el prototipo integrado (estructura + sensores + software con panel de control) es capaz de clasificar granadillas reales como **APTA** o **NO APTA** sin abrirlas, trabajando con fruta seleccionada de un lote real y bajo condiciones de manipulación de alimentos (bata, guantes, gorro y mascarilla). El resultado del equipo se contrasta después abriendo cada fruta para comprobar su estado interno.

## 2. ¿Qué se valida en esta etapa?

| Aspecto | TRL4 (laboratorio) | TRL5 (esta etapa) |
|---|---|---|
| Muestras | Pruebas puntuales de componentes | Granadillas reales tomadas de un lote |
| Sistema | Componentes probados por separado | Prototipo integrado: estructura, sensores y software |
| Resultado | Lecturas de sensores | Clasificación automática **APTA / NO APTA** en el panel |
| Verificación | — | Corte de la fruta para confirmar el estado interno |

## 3. Materiales y equipo

- Lote de granadillas (fruta de distintos estados de madurez y calidad).
- Bandeja roja para las frutas a evaluar y caja transparente para las frutas descartadas.
- **Prototipo de medición**: base con celda de carga (peso), soporte central para la fruta y dos sensores laterales que registran la respuesta de vibración de la granadilla.
- Laptop con el **Panel de control** que muestra en tiempo real el *peso actual*, la *frecuencia actual*, la gráfica de *frecuencia dominante*, el resultado (**APTA / NO APTA**) y el *historial de registros*.
- Equipo de protección e higiene: bata, guantes, gorro y mascarilla.

---

## 4. Procedimiento de la prueba

### Paso 1 – Selección de las granadillas

Se separa el lote sobre la mesa: las granadillas a evaluar se colocan en la bandeja roja y el resto se guarda en la caja transparente.

![Selección de las granadillas](imagenes/01_seleccion_granadillas.jpg)

**Video 1 – Selección de las granadillas**

<video src="videos/01_SELECCION_DE_LAS_GRANADILLAS.mp4" controls width="360"></video>

[▶ Abrir video 1](videos/01_SELECCION_DE_LAS_GRANADILLAS.mp4)

---

### Paso 2 – Medición con el prototipo

Cada granadilla se coloca en el soporte del prototipo, entre los dos sensores laterales. El sistema registra el peso y la frecuencia de respuesta de la fruta, y el software clasifica la muestra automáticamente.

![Prototipo midiendo una granadilla](imagenes/02_dispositivo_medicion.jpg)

**Video 2 – Prueba de granadilla buena y mala con el prototipo**

<video src="videos/02_PROBAR_GRANADILLA_BUENA_MALA.mp4" controls width="360"></video>

[▶ Abrir video 2](videos/02_PROBAR_GRANADILLA_BUENA_MALA.mp4)

---

### Paso 3 – Resultado en el panel de control

El panel muestra el resultado de cada fruta medida.

**Muestra 1 – Resultado: APTA**

![Panel de control con resultado APTA](imagenes/03_panel_resultado_apta.jpg)

**Muestra 2 – Resultado: NO APTA**

![Panel de control con resultado NO APTA](imagenes/04_panel_resultado_no_apta.jpg)

---

### Paso 4 – Verificación: abrir la fruta

Para comprobar que la clasificación del prototipo es correcta, se abre cada granadilla y se observa su interior.

![Verificación abriendo la granadilla](imagenes/05_verificacion_corte.jpg)

**Video 3 – Ver si la granadilla estaba buena o mala**

<video src="videos/03_VER_SI_ESTABA_BUENA_MALA.mp4" controls width="360"></video>

[▶ Abrir video 3](videos/03_VER_SI_ESTABA_BUENA_MALA.mp4)

| Granadilla clasificada como **APTA** | Granadilla clasificada como **NO APTA** |
|:---:|:---:|
| ![Granadilla buena](imagenes/06_granadilla_buena.jpg) | ![Granadilla mala](imagenes/07_granadilla_mala.jpg) |
| Cáscara firme y entera, pulpa gelatinosa con semillas bien formadas y arilo íntegro. | Cáscara blanda y rota, pulpa desintegrada, zonas oscuras y tejido interno deteriorado. |

---

## 5. Resultados

| Muestra | Peso | Frecuencia | Clasificación del prototipo | Estado real al abrirla | ¿Coincide? |
|---|---|---|---|---|---|
| 1 | 106.4 g | 43.1 Hz | **APTA** | Buena | ✅ Sí |
| 2 | 104.7 g | 53.3 Hz | **NO APTA** | Mala | ✅ Sí |

**Observaciones:**

- Las dos frutas tienen un peso casi igual (106.4 g y 104.7 g), así que **el peso por sí solo no permite distinguir** una granadilla buena de una mala.
- La diferencia está en la **frecuencia de respuesta**: 43.1 Hz en la fruta buena y 53.3 Hz en la mala. Este es el parámetro que permite al sistema detectar el deterioro interno sin abrir la fruta.
- En ambos casos, la clasificación del prototipo coincidió con el estado real observado al cortar la fruta.

## 6. Conclusión

El prototipo integrado funcionó correctamente con granadillas reales, fuera de una prueba aislada de componentes y siguiendo un procedimiento de manipulación de alimentos. El sistema pesó cada fruta, midió su frecuencia de respuesta y mostró en el panel de control una clasificación **APTA / NO APTA** que se confirmó al abrir las frutas.

Con esto se cumple el **TRL 5: la tecnología queda validada en un entorno relevante.**

## 7. Siguientes pasos (hacia TRL6)

- Probar un número mayor de granadillas para calcular la tasa de acierto del sistema.
- Ajustar el umbral de frecuencia que separa APTA de NO APTA con más datos.
- Probar el prototipo en un entorno operativo real (centro de acopio o línea de selección).

---

#