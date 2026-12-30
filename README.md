# Verificador de tempestividad · RI y Queja (Ley 402 CABA)

Herramienta para controlar si un **recurso de inconstitucionalidad** o un **recurso de queja** ante el Tribunal Superior de Justicia de la Ciudad de Buenos Aires se presentó en plazo. Calcula la fecha de notificación, cuenta los días hábiles con el calendario judicial cargado, aplica el plazo de gracia y muestra el cómputo día por día.

Un solo archivo que se abre con doble clic en el navegador. No hay que instalar nada, no pide cuenta y no envía datos a ningún lado: todo el cálculo se hace en tu computadora.

**[Usarla en línea](https://derechoconia.ar/verificador-tempestividad)** · **[Descargar el archivo](https://github.com/derechoconia/verificador-tempestividad/raw/main/verificador-tempestividad.html)** para usarla sin conexión

> **Avisos importantes**
>
> - **Sin garantía.** La comparto tal cual, sin garantizar de ninguna manera que el resultado sea correcto. Puede tener errores en el calendario, en las reglas o en el código. Quien la usa lo hace sabiendo eso y bajo su propia responsabilidad.
> - **Siempre con control humano posterior.** El resultado es una referencia para orientar la revisión, no un cómputo para firmar. Hay que controlar las fechas contra las piezas del expediente y contra las acordadas y resoluciones vigentes.
> - **Proyecto personal, no institucional.** Es un desarrollo propio del autor. No es una herramienta oficial de ningún organismo, ni está avalada o revisada por ninguno. No es asesoramiento jurídico.
> - **Una muestra de lo que se puede hacer con IA sin saber programar.** La herramienta se hizo conversando con un modelo de inteligencia artificial, sin conocimientos de programación. Sirve como ejemplo de lo que se puede construir así, con las limitaciones que eso implica.

---

## Cómo se abre

- **En línea:** desde [derechoconia.ar/verificador-tempestividad](https://derechoconia.ar/verificador-tempestividad).
- **Sin conexión:** descargá `verificador-tempestividad.html` y abrilo con doble clic. Funciona igual, sin internet.

---

## Qué reglas aplica

| | Recurso de inconstitucionalidad | Recurso de queja |
|---|---|---|
| Qué se recurre | La sentencia de la Sala | La resolución de la Sala que denegó el RI |
| Plazo | 10 días hábiles | 5 días hábiles (art. 33, ley 402) |
| Plazo de gracia | Hasta las 09:30 del día hábil siguiente al vencimiento | Hasta las 11:00 del día hábil siguiente al vencimiento |

**Notificación ministerio legis (art. 133 CPCCN).** La resolución queda notificada el primer martes o viernes hábil posterior a su firma. Si ese día es inhábil, pasa al siguiente martes o viernes hábil. La fecha que cuenta es la de la firma digital del segundo juez (la del secretario no se computa). Se presume esta forma de notificación si la resolución no dice «Notifíquese» y no hay cédula con constancia de recepción.

**Notificación por cédula.** El plazo empieza a correr el día hábil siguiente a la fecha en que quedó notificada la cédula.

**Días inhábiles.** Sábados, domingos, feriados nacionales y de la Ciudad, ferias judiciales de verano e invierno, y asuetos y suspensiones cargados en la herramienta.

---

## Cómo se usa

Cada recurso tiene su bloque y se calcula por separado.

### 1. Elegí cómo se notificó

- **Ministerio legis (nota):** cargá la **fecha de firma** de la resolución (la del segundo juez, tomada de la leyenda «Digitally signed by … Date: …»).
- **Cédula:** cargá la **fecha en que quedó notificada** la cédula.

### 2. Cargá la interposición del recurso

La fecha y la hora de la **firma digital del letrado** en el escrito. Se toman de la leyenda «Digitally signed by … Date: AAAA.MM.DD HH:MM:SS» de la página de cierre (petitorio o «Será Justicia»).

La hora importa cuando el escrito se firmó el día del plazo de gracia. Si no se carga, la herramienta asume las 00:00 y lo avisa.

### 3. Tocá «Verificar»

El resultado muestra:

- **TEMPESTIVO**, **TEMPESTIVO (plazo de gracia)** o **EXTEMPORÁNEO**.
- La fecha de notificación, los días de nota que se saltearon y por qué, el vencimiento y el plazo de gracia.
- Avisos cuando algo merece revisión: un escrito firmado antes de la notificación, una cédula notificada en día inhábil, una fecha fuera del calendario cargado.
- El **cómputo día por día**, desplegable, con cada día inhábil y su motivo.

---

## Caso especial: publicación tardía en Lex100 y nota del letrado

Es un caso **excepcional** y por eso está plegado: solo se abre si hace falta.

Se usa cuando la Sala firmó la resolución pero la publicó en el sistema días después. La demora en la publicación **no desplaza** la notificación. A la parte solo la salva haber **dejado nota** en cada día de nota hasta la publicación, en el libro de asistencia digital (acordadas CSJN 8/2012 y 3/2015, punto 11; nota remota hasta las 20 h, acordada CSJN 5/2020). Si dejó nota, queda notificada el primer martes o viernes hábil **posterior** a la publicación.

### Dónde están los datos

En la [consulta pública del Poder Judicial de la Nación](https://scw.pjn.gov.ar/scw/home.seam), buscando por el número de expediente de la Cámara (no el del Tribunal Superior):

- **Pestaña Actuaciones:** la fecha de publicación figura como «FIRMA DESPACHO».
- **Pestaña Notas:** la fecha, el letrado y la hora de cada nota.

### Cómo se carga

1. Abrí «Caso especial: publicación tardía en Lex100 y nota del letrado».
2. Cargá la **fecha de publicación** («FIRMA DESPACHO»).
3. **Pegá el panel de Notas tal cual**, seleccionándolo con el mouse y copiándolo. La herramienta lee la fecha, el letrado y la hora de cada fila e ignora el encabezado, los números de página y el total. También acepta fechas sueltas, una por línea (`2025-11-04` o `04/11/2025`).
4. Si el panel tiene notas de más de un letrado, aparece el selector **Letrado del recurrente**: elegí el que corresponde, para no contar notas de la contraparte.

Debajo del cuadro se ve cuántas notas se leyeron y entre qué fechas.

### Qué controla

- Saltea un martes o viernes anterior o igual a la publicación **solo si ese día hay nota**. Si no hay nota, la publicación tardía no cambia nada, y la herramienta lo advierte.
- **No hubo nota:** avisa si no hay nota del letrado en ningún día de nota entre la firma y la publicación, y lista esos días.
- **Paginación:** el panel de Notas muestra 15 por página. Si lo pegado empieza después del primer día de nota del período, pide pegar también la página anterior. Si termina antes, avisa que puede haber notas más nuevas. Se pueden pegar varias páginas juntas.
- **Hora:** una nota dejada después de las 20 h no se computa.
- **Datos incompletos:** si se cargan notas sin fecha de publicación, avisa que no se computan.

### Ejemplo (datos inventados)

Denegatoria del RI firmada el viernes 31/10/2025 y publicada el jueves 06/11/2025. Queja firmada el viernes 14/11/2025 a las 10:29.

| Notas del letrado del recurrente | Notificación | Resultado |
|---|---|---|
| No se abre el caso especial | martes 04/11/2025 | Extemporánea (vencía el 11/11) |
| Nota el martes 04/11 | viernes 07/11/2025 | En plazo (vencía el 14/11) |
| Sin nota el 04/11 | martes 04/11/2025 | Extemporánea, con aviso de «no hubo nota» |

---

## El calendario

- Cubre del **01/10/2024 al 31/01/2027**. Si alguna fecha queda afuera, la herramienta lo avisa.
- La lista completa se ve en «Calendario de días inhábiles cargado».
- El **20/10/2026** está cargado como inhábil (Acordada CSJN 26/2026 y Res. Presidencia CM CABA 1127/2026). Como no se encontró una acordada del TSJ para ese día, en el recurso de queja la herramienta avisa cuando el plazo lo atraviesa y muestra el vencimiento que resultaría de contarlo como hábil.
- El **17/11/2026** (Res. Presidencia CM CABA 1258/2026) es inhábil solo en la Ciudad. Se descuenta únicamente del plazo de la queja, con el mismo aviso. No modifica el recurso de inconstitucionalidad ni la notificación de la denegatoria, que tramitan ante la Cámara Nacional.
- El **21 y 22/04/2026** son inhábiles solo en la justicia nacional y federal (Res. CSJN 926/2026). Rigen para el recurso de inconstitucionalidad y para la notificación de la denegatoria. No se descuentan del plazo de la queja, porque la Res. Presidencia CM CABA 425/2026 excluye al TSJ; si el plazo los atraviesa, la herramienta lo avisa.
- En **Días agregados por el usuario** se pueden sumar días inhábiles para un cálculo: uno por línea (`2026-12-24 Asueto`) o un rango (`2027-02-08..2027-02-09 Carnaval`). **No se guardan:** se pierden al recargar o cerrar la página, y no los ve nadie más.
- Los días cargados de base no se pueden quitar desde la página. Para corregir el calendario hay que modificar el archivo.

---

## Limitaciones

- El calendario puede estar incompleto o tener errores, sobre todo con asuetos y suspensiones dispuestos sobre la marcha. Controlalo contra las acordadas y resoluciones vigentes.
- No lee el expediente: trabaja solo con las fechas que se cargan. Si una fecha está mal, el resultado está mal.
- No contempla suspensiones de plazos dispuestas en la causa, interrupciones por pedidos de aclaratoria ni otras situaciones particulares.
- El caso especial depende de que el panel de Notas pegado esté completo para el período.
- Aplica las reglas descriptas arriba. Si en un caso corresponde otro criterio, el resultado no sirve.

---

## Créditos y licencia

El código se distribuye con **licencia MIT** (ver [LICENSE](LICENSE)): se puede usar, copiar y modificar libremente, sin garantía de ningún tipo.

## Versión publicada

| Archivo | Fecha | Huella SHA-256 |
|---|---|---|
| `verificador-tempestividad.html` | 10/12/2026 | `e2edc6d3376511524ff4f9bc644dc866ecbbc45445185517e339ca08078a74f7` |

Para comprobar que el archivo es el original, en Windows abrí PowerShell en la carpeta del archivo y escribí `Get-FileHash verificador-tempestividad.html`. El código tiene que coincidir con el publicado.

Desarrollada por **@derechoconia** (Instagram, X, TikTok) · [derechoconia.ar](https://derechoconia.ar), con la asistencia de **Claude Opus 5.5** ([Anthropic](https://www.anthropic.com)) en el código y la documentación.
