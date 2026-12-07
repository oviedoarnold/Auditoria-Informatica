# TECNO AUDIT | Sistema de Gestión de Auditoría Informática

Herramienta de trabajo para registrar, evaluar, visualizar y documentar la auditoría informática integral de **Tecno Supplier S.A. de C.V.** (corte: 7 de diciembre de 2026), con COBIT 2019 e ISO/IEC 27001:2022 como marcos orientativos.

## Ejecución

1. Descomprima o copie la carpeta completa (debe conservar la estructura).
2. Abra `index.html` con doble clic en Chrome, Edge o Firefox.
3. No requiere internet, servidor, instalación ni cuentas.

```
index.html
css/styles.css
js/app.js       lógica, vistas, cálculos, reportes
js/data.js      datos base del proyecto y catálogos COBIT/ISO
js/storage.js   localStorage, validación, CSV, JSON
README.md
```

Los cambios se guardan automáticamente en el `localStorage` del navegador (por navegador y por equipo). Para llevarlos a otro equipo use **Evidencias y reportes → Exportar todos los datos (JSON)** y luego **Importar respaldo JSON**.

## Origen de los datos

Los datos iniciales provienen de los archivos del proyecto:

- `TecnoSupplier_Matriz_Rubrica_Integrada.xlsx`: hojas 00_RESUMEN, 01_CONTROLES (C01–C24), 02_HALLAZGOS (H01–H08), 03_PLAN_ACCION, 04_CRITERIOS, 06_COBIT_ISO y 07_EVIDENCIA_TEC.
- `TecnoSupplier_Informe_Final_Unificado.docx`: objetivos, alcance, metodología, escenarios de riesgo (sección 12), dictamen y fuentes.

Se conservan los códigos, resultados, fuentes, prioridades, observaciones y acciones del Excel. Las seis áreas de la aplicación corresponden a los dominios del Excel así: Gobierno → *Gobierno y gestión de TI*; Servicios → *Función de TI y soporte técnico*; Sistemas → *Aplicaciones y sistemas empresariales*; Infraestructura → *Infraestructura y activos tecnológicos*; Continuidad → *Procesamiento de información, respaldos y continuidad*; Acceso → *Seguridad lógica y física*.

Elementos añadidos en la aplicación (editables): el objetivo de cada control y sus referencias COBIT/ISO por control (derivadas de la hoja 06_COBIT_ISO, como correspondencia orientativa), las fichas técnicas y el registro de evidencias (metadatos de los 16 documentos citados en el informe). Las versiones de los documentos figuran como «No registrada» y los títulos de IT-PO-01 e IT-PO-05 como «a confirmar», porque no constan en el expediente.

Los riesgos iniciales tienen solo **prioridad cualitativa** (Alta/Media), como en el informe; quedan **pendientes de calificación P×I** porque no existen probabilidades verificadas.

## Módulos

1. **Dashboard ejecutivo**: indicadores, distribución, índice por área, riesgos, observaciones, plan de acción y resumen ejecutivo generado de los datos.
2. **Planificación y alcance**: información general, objetivos, alcance, metodología, criterios, sistemas, procesos, fuentes, limitaciones y matriz COBIT 2019 (EDM01, EDM03, APO01, APO02, APO09, APO12, APO13, APO14, BAI06, BAI09, BAI10, DSS01, DSS02, DSS04, DSS05, DSS06, MEA01).
3. **Matriz de controles**: buscar, filtrar por área/resultado, consultar el detalle, cambiar el resultado directamente en la tabla, editar, crear, eliminar y exportar a CSV.
4. **Evaluación funcional y técnica**: 12 fichas que separan información documental, declaraciones recibidas y pruebas técnicas realizadas.
5. **Seguridad ISO/IEC 27001:2022**: temas evaluados y tablas de correspondencia con el Anexo A. No es una certificación.
6. **Hallazgos y observaciones**: hallazgos confirmados y observaciones preliminares en tablas separadas. Un hallazgo confirmado exige registrar la evidencia.
7. **Matriz de riesgos**: registro, relación con controles y hallazgos, calificación P×I con justificación obligatoria, mapa de calor 5×5 filtrable, tratamiento, responsable y seguimiento.
8. **Plan de acción**: acciones priorizadas. «Cerrada con evidencia» exige una referencia a la evidencia obtenida, y «Corrección de deficiencia comprobada» exige un hallazgo confirmado.
9. **Dictamen final**: diez secciones. Las secciones 4, 6 y 7 se generan a partir de los datos y las demás se pueden editar. Incluye impresión / Guardar como PDF.
10. **Evidencias y reportes**: registro de metadatos de evidencia, exportación CSV (controles, hallazgos, riesgos, plan, evidencias), exportación e importación JSON validada, restauración del estado previo, reporte completo imprimible y restablecimiento de los datos base.

## Cálculo de indicadores

| Indicador | Cálculo |
|---|---|
| Puntaje de un control | Sustentado = 2 · Parcial = 1 · Sin soporte suficiente = 0 · Pendiente de evaluación = no se califica |
| **Índice de sustento de la evaluación** | Σ puntos ÷ (2 × controles evaluados) × 100. Inicial: (14×2 + 8×1 + 2×0) ÷ 48 × 100 = **75 %** |
| Índice por área / por objetivo COBIT / por tema ISO | La misma fórmula aplicada solo a los controles relacionados |
| Controles sustentados, parciales y sin sustento | Conteo de controles por resultado |
| Observaciones | Total de registros. Se distingue entre confirmados y preliminares, y se clasifican por prioridad y estado |
| Nivel de riesgo | Probabilidad (1–5) × Impacto (1–5): 1–4 Bajo, 5–9 Medio, 10–14 Alto, 15–25 Crítico. Solo se calcula si hay P, I y justificación |
| Riesgos por prioridad | Conteo según la prioridad cualitativa (Alta/Media/Baja) |
| Avance del plan | Acciones «Cerradas con evidencia» ÷ acciones no descartadas × 100 |

Los indicadores se recalculan cada vez que se guarda un cambio.

> El índice expresa el soporte de información disponible (documentos y declaraciones). **No** es un porcentaje de cumplimiento, ni una medida de eficacia operativa, ni una certificación COBIT o ISO/IEC 27001.

## Impresión / PDF

En **Dictamen final → Imprimir / Guardar PDF**, o **Imprimir informe** en la barra superior (informe completo con anexos A–E), elija «Guardar como PDF» en el diálogo del navegador. Se recomienda activar «Gráficos de fondo» para que se vean los colores del mapa de calor.

## Formato de archivos

- **CSV**: separador `;`, codificación UTF-8 con BOM (se abre directamente en Excel con configuración regional en español). Los valores que empiezan con `=`, `+`, `-` o `@` llevan un apóstrofo delante para evitar la inyección de fórmulas.
- **JSON**: esquema `tecno-audit/1`. Antes de reemplazar los datos se valida la estructura, los códigos únicos, los resultados y las escalas. Se conserva una copia del estado anterior, que puede restaurarse.

## Alcance y limitaciones de la herramienta

- No se conecta a SAP, Freshservice, Active Directory, ITMA ni a ningún servidor. No tiene autenticación.
- Registra metadatos de evidencias: no adjunta ni envía documentos corporativos.
- Los datos dependen del navegador: borrar los datos de navegación elimina la información no exportada.

## Pruebas realizadas

Se probó con Chromium (Playwright) abriendo el archivo con `file://`: navegación de los 10 módulos sin errores de consola; índice inicial de 75 % y valores por área iguales a la hoja 00_RESUMEN (8, 6, 6, 3, 5 y 8 de 8 puntos); filtros y búsqueda; edición en la tabla y en el formulario con recálculo; creación de controles; persistencia tras recargar; exportación CSV y JSON; restablecimiento e importación del respaldo; rechazo de un JSON inválido sin alterar los datos; validaciones de riesgo y de cierre de acciones; edición y guardado del dictamen; generación del reporte imprimible; diseño móvil de 390 px sin desbordamiento horizontal.
