## Contexto

Durante una revisión del pack de baterías utilizado en el robot se detectó un comportamiento anómalo reportado por el **BMS**. El sistema indicaba múltiples alarmas relacionadas con el estado de las celdas, lo que sugería un posible **desequilibrio severo dentro del pack**.

Las alarmas reportadas fueron:

- Alarma de **sobretensión de celda (nivel 2)**
- Alarma de **baja tensión de celda (nivel 2)**
- Alarma de **diferencia de tensión entre celdas (nivel 2)**

Esto indica que el BMS estaba detectando simultáneamente **celdas sobrecargadas y celdas excesivamente descargadas**, lo cual es un síntoma claro de **desbalance extremo en el pack**.

---

# Lecturas del BMS

A continuación se muestran las lecturas obtenidas desde la interfaz del BMS.

![Lectura del BMS](https://cdn.discordapp.com/attachments/911947943592996894/1465667719301959868/3f0fcd9f-7db9-4841-8ac2-bcc1d5fddecb.jpg?ex=69ae042f&is=69acb2af&hm=9f1fa7bb2409f480743ab7bba57985343618669653e378724040a6c458fa3413&)

Valores registrados por celda:

| Celda | Voltaje |
|------|--------|
| 1 | 3.360 V |
| 2 | 3.614 V |
| 3 | 3.373 V |
| 4 | 3.349 V |
| 5 | **1.556 V** |
| 6 | 3.360 V |
| 7 | 3.347 V |
| 8 | 3.404 V |

Se observa claramente que la **celda 5 presenta una caída extrema de tensión**, lo que provoca que el BMS active múltiples alarmas de seguridad.

La diferencia de tensión entre celdas supera ampliamente los márgenes aceptables para baterías **LiFePO₄**, donde normalmente el desequilibrio debería mantenerse por debajo de **50–100 mV**.

En este caso el desequilibrio supera **2 V**, lo cual se considera una condición crítica.

---

# Inspección física del pack

Tras detectar el problema se procedió a **abrir el pack de baterías para inspección física**.

![Celdas extraídas](https://cdn.discordapp.com/attachments/911947943592996894/1479443437588582503/IMG_0299.jpg?ex=69ae08d2&is=69acb752&hm=0439ef2293ba1be52f7de589227e462f3d0cf6aac6a39a2a0d890c6d24a584cf&)

Se aislaron las celdas sospechosas para realizar mediciones independientes.

Durante la inspección se detectaron **signos de daño físico en una de las celdas**, probablemente causado por un golpe o deformación en la parte superior del terminal.

![Daño en celda](https://cdn.discordapp.com/attachments/911947943592996894/1479443434778398912/IMG_0306.jpg?ex=69ae08d1&is=69acb751&hm=055af9d73b0adfa46064e07b01c678e29040570c39676c2e35806ebb899d9f11&)

![Daño en celda](https://cdn.discordapp.com/attachments/911947943592996894/1479443437152501802/IMG_0300.jpg?ex=69ae08d2&is=69acb752&hm=0de8d3326e84984f9819757664dc18cf8d76f67a83e75f426400e0b6532346c1&)

Este daño pudo haber provocado:

- Un **cortocircuito interno**
- Una **descarga profunda de la celda**
- El desbalance posterior del pack

---

# Medición individual de celdas

Una vez aisladas, se midieron manualmente las celdas utilizando un **polímetro** para confirmar las lecturas del BMS.

Las celdas afectadas (4.1 – 4.4 en el subgrupo analizado) presentaban valores extremadamente bajos:

- ~0.37 V
- La más afectada: **0.042 V**

Estos valores indican que las celdas estaban **prácticamente en descarga total**, lo que sugiere que la celda dañada pudo haber generado un **efecto de arrastre eléctrico sobre el resto del grupo**.

En estas condiciones la recuperación de las celdas es **incierta**, ya que las LiFePO₄ no deben descargarse por debajo de aproximadamente **2.0 V – 2.5 V**.

---

# Procedimiento de recuperación planteado

Se propuso un procedimiento experimental para intentar recuperar las celdas:

1. **Aislar las celdas afectadas**
2. Realizar una **carga lenta y controlada**
3. Aplicar aproximadamente **300 mA** mediante una **fuente de laboratorio**
4. Monitorizar la subida de tensión

Si la recuperación fuera posible:

- posteriormente se realizaría una **descarga controlada**
- utilizando una **carga resistiva o un motor**
- hasta igualar el estado de las celdas

Este proceso se realizaría de forma **continua y monitorizada** para evitar sobrecargas o calentamientos.

---

# Problemas encontrados durante la reparación

Para reconstruir el pack se intentó **volver a soldar las tiras de níquel mediante soldadura por puntos**, pero el proceso no pudo completarse porque **el soldador de puntos no estaba operativo en ese momento**.

![Pack parcialmente desmontado](https://cdn.discordapp.com/attachments/911947943592996894/1479452375109472306/IMG_0308.jpg?ex=69ae1125&is=69acbfa5&hm=3dd69a7262a4392a0a18edab2757c4d12dc3f6f0c5ef402ad41e82bef4f6b860&)

Por este motivo el proceso de reconstrucción quedó temporalmente detenido.

---

# Plan de acción

Las acciones planificadas son:

1. Conseguir un **soldador de puntos funcional**
2. Obtener **tira de níquel adicional**
3. Evaluar si alguna de las celdas descargadas puede recuperarse
4. En caso contrario:
   - **reemplazar las celdas dañadas**
   - **reconstruir completamente el pack**

Actualmente se dispone de **celdas nuevas de reemplazo**, por lo que en caso de que la recuperación no sea viable se procederá a **reconstruir el pack desde cero**.

---

# Conclusiones

El incidente probablemente fue causado por:

- **Daño mecánico en una celda**
- Posible **cortocircuito interno**
- Descarga profunda de varias celdas del pack

El BMS detectó correctamente el problema al activar múltiples alarmas críticas relacionadas con:

- sobretensión
- subtensión
- diferencia de tensión entre celdas

La reparación queda pendiente de:

- disponer de equipo de soldadura adecuado
- evaluar si las celdas descargadas pueden recuperarse o deben ser reemplazadas.