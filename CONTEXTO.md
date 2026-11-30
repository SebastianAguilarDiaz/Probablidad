# Contexto del proyecto — Nuez pecana y su cáscara

Asignatura: Probabilidad y Estadística (Universidad Panamericana).
Profesor: Alejandro Esteban Rodríguez Sánchez. Entrega: 2 de diciembre de 2026.

## Objetivo del proyecto

Responder dos preguntas:

1. ¿Se puede predecir el espesor de la cáscara de una nuez pecana (*Carya illinoinensis*) con su largo y su diámetro?
2. ¿DIFIEREN las nueces de dos vendedores (A y B)?

Modelo: `e_i = β0 + β1 L_i + β2 D_i + ε_i`, con L = largo (mm), D = diámetro ecuatorial (mm), e = espesor de cáscara (mm).

Diseño: 20 nueces por vendedor elegidas aleatoriamente (n = 40), tres lecturas por variable con vernier y promedio para el análisis. L = máximo de punta a punta; D = máximo en el ecuador, perpendicular a L; e = promedio de 3 puntos del ecuador lejos de la costura. Dos integrantes miden L en las mismas 20 nueces: prueba t pareada, H0: μd = 0. Fotografías: 4–5 nueces por vendedor y una cáscara, fondo negro, toma cenital, luz uniforme, regla como escala (guía: artículo del chiltepín, Eng. Res. Express, 2026).

Análisis requeridos en JASP: descriptiva por vendedor (media, mediana, DE, mín., máx. y diagrama de caja); t independientes para L, D, e (gl = 38, H0: μA = μB); matriz de Pearson con r, p e IC 95 % (H0: ρ = 0); regresión múltiple (e como dependiente, L y D como covariables) con F(2, 37), p, R², R²aj, coeficientes con EE, t(37), p e IC 95 %, interpretación con la otra variable fija y predicción para la nuez mediana de cada vendedor sin extrapolar.

## Estado de los archivos de datos

- `oppie proyecto.xlsx`: archivo original. Hoja «Hoja 1», 84 filas × 16 columnas. Proveedor 1 = nueces 1–20 (cols. B–H), proveedor 2 = nueces 21–40 (cols. J–P). Cada nuez ocupa 4 filas: 3 lecturas + fila «promedio». El usuario corrigió las 3 celdas que estaban como texto (`'38.46'`, `'38.45'`, `'40-56'` → 40.56) y los 2 promedios inconsistentes (nuez 1, L Med1 → 38.46; nuez 15, L Med1 → 40.53666667). Ya no hay discrepancias.
- `ProyectoFinalDatos.csv`: **archivo final**, 40 filas y **18 columnas** (se borraron 11 columnas por instrucción del usuario: `D_Med2_*`, `e_Med2_*`, `L_prom`, `D_prom` y `e_prom`). Encabezado:
  `id,Proveedor,L_Med1_1,L_Med1_2,L_Med1_3,L_Med1_prom,L_Med2_1,L_Med2_2,L_Med2_3,L_Med2_prom,D_Med1_1,D_Med1_2,D_Med1_3,D_Med1_prom,e_Med1_1,e_Med1_2,e_Med1_3,e_Med1_prom`
  - Solo $L$ tiene mediciones del segundo integrante (`L_Med2_*`), que se usan únicamente en la prueba de repetibilidad: están llenas en las 20 primeras filas (ids 1--20) y **vacías** (celdas vacías, no ceros) en las últimas 20 (ids 21--40). $D$ y $e$ se midieron una sola vez, con tres lecturas promediadas (`D_Med1_prom`, `e_Med1_prom`). El usuario se encarga de ajustar el `.jasp`.
  - Todas las columnas `_prom` tienen exactamente 2 decimales (redondeo half-up calculado desde las 3 lecturas, sin doble redondeo). Las lecturas individuales conservan su precisión original.
  - **Atención**: el `.jasp` todavía referencia `D_prom`, `e_prom`, `D_Med2_prom` y `e_Med2_prom`; habrá que rehacer los análisis en JASP con las columnas nuevas.
- `ProyectoFinalDatos.csv.bak`: copia del CSV original en formato largo (`Medidor, Parametro, Proveedor, Nuez, Medida`, 240 filas). No borrar.
- `oppie proyecto - Hoja 1.csv`: exportación plana del Excel con la estructura original (útil como referencia).
- `ProyectoFinalDatos.jasp`: el usuario ya guardó los análisis (`analyses.json` tiene ~70 KB; entre otros, `TTestPairedSamples`). Los valores del reporte se copian de aquí.

## Estado del reporte (`reporte.tex`)

El archivo antes se llamaba `presentacion.tex`; ahora es **`reporte.tex`**. Formato ya implementado: carta, márgenes 2.5 cm, 12 pt, interlineado 1.15, portada separada con `\newpage`, máximo 5 cuartillas sin contar portada (actualmente **6 páginas contando portada = 5 de contenido**, justo en el límite). Paquetes: babel spanish, geometry, setspace, amsmath, graphicx, booktabs, array, caption, url. Decimales siempre con punto, nunca con coma: `babel` se carga como `\usepackage[spanish,es-nodecimaldot]{babel}`; sin esa opción, babel convierte `.` seguido de dígito en coma en el PDF aunque el `.tex` tenga puntos.

- **Introducción**: ya escrita, con nombre científico en `\emph{}`, preguntas, objetivos, muestreo, repetibilidad, definición de variables con unidades, ecuación del modelo (`eq:modelo`) y contraste global (`eq:hipotesis`). Sin afirmaciones causales. Según el comentario nuevo del usuario, acorde con la especificación, **solo se repitió $L$ en las mismas 20 nueces** (no las tres variables en 40). La ecuación se introduce como «La hipótesis nula del modelo es» (el usuario pidió manejarlo como hipótesis nula, no como "contraste global").
- **Materiales y método**: ya redactado siguiendo los comentarios del usuario en el propio `.tex`: compra de medio kg por vendedor el lunes 23 de noviembre de 2026 (150 $/kg el primero, 200 $/kg el segundo), 20 nueces aleatorias de cada bolsa, vernier digital (0.01 mm), Python para CSV y promedios, JASP para el análisis, tres lecturas por variable promediadas por nuez y por medidor, repetibilidad y fotografías. Incluye un entorno `figure` reservado para las fotos (`fig:fotos`).
- **Promedios para el análisis**: para el resto del estudio se usan los promedios de las tres lecturas de cada variable, denotados en el texto como $L_{\text{prom}}$, $D_{\text{prom}}$ y $e_{\text{prom}}$; en el CSV esos valores corresponden a `L_Med1_prom`, `D_Med1_prom` y `e_Med1_prom` (las columnas `L_prom`, `D_prom`, `e_prom` se borraron). La segunda medición de $L$ solo se usa en la prueba de repetibilidad.
- **Redacción y flujo**: se unificó el hilo introducción → método → resultados: la tabla se anuncia en el texto con `tabla~\ref{tab:pairedSamplesT-Test}`, después de la conclusión se aclara qué promedios se usan en el estudio y las fotografías se presentan diciendo únicamente que están en la figura~\ref{fig:fotos} (el usuario pidió quitar «complementó las mediciones»). Se tradujeron caption y encabezados de la tabla al español (valores intactos) y se eliminó un `\usepackage{booktabs}` duplicado.
- **Prueba $t$ pareada**: el usuario ya reemplazó la tabla por una sola fila (`L_prom` vs `L_Med2_prom`, $t=1.406$, $gl=19$, $p=.176$), acorde con que solo se repitió $L$ en 20 nueces. Yo solo ajusté la conclusión: «Para $L$, $t(19)=1.406$ con $p=0.176$... no se rechaza $H_0:\mu_d=0$» con nivel de confianza del 95 \% ($\alpha=0.05$). La tabla es del usuario: caption y encabezados en inglés y $p$ sin cero inicial (`.176`) se conservan tal cual.
- **Resultados**: el usuario ya agregó la tabla de descriptiva (`tab:descriptiveStatistics`, caption «Descriptive Statistics», columnas `L_prom`, `D_prom`, `e_prom` divididas en 1 y 2). Yo añadí `Vendedor` en la celda vacía del encabezado para indicar que 1 y 2 son los vendedores. Borré la tabla vieja con marcadores `[ ]` (`tab:descriptiva`) y puse al inicio de Resultados: «Todas las mediciones se expresan en milímetros (mm)». También añadí la línea de fuente a la tabla nueva (JASP + mediciones con vernier). El usuario quitó el marcador `%no modifiques nada de aqui en adelante`, así que ahora se puede trabajar en Resultados.
- **Pendiente**: tablas de t independientes, Pearson y regresión; discusión (con limitaciones, sin causalidad ni extrapolación), conclusiones y referencias APA (artículo del chiltepín, guía de JASP).
- Las tablas y figuras ya están numeradas con `\caption`, título, unidades (mm) y línea `_Fuente:_`. La figura de fotos sigue con recuadro temporal. La de boxplots ya usa `\includegraphics`: el usuario había pegado HTML de JASP (con etiquetas `<img>` que LaTeX no renderiza); se copiaron los 3 PNG desde `C:\Users\USER\Documents\JASP_Sandbox\Clipboard\resources\9` a `imagenes/boxplot_L.png`, `boxplot_D.png`, `boxplot_e.png` y se incluyeron con `\includegraphics`. El usuario pidió primero que se vieran grandes y en vertical (`.55\linewidth` apilados) y después cambió la disposición: **dos arriba en horizontal** (`L` y `D` a `.48\linewidth`, separados con `\hfill`) y **el tercero abajo** (`e` a `.55\linewidth`, centrado). Se mantiene una sola figura (`fig:cajas`) con caption común. PDF en 6 páginas contando portada (5 de contenido, en el límite). El usuario pegó después un HTML con **seis** imágenes: los tres originales (`_42`, `_44`, `_46`) y tres reexportados (`_48`, `_50`, `_52`). Verifiqué que cada imagen ya contiene **los dos vendedores** (el eje x es `Vendedor` con categorías 1 y 2; blob rojo y azul en cada una) y que los dos bloques difieren solo en las etiquetas del eje y, así que los seis no son seis variables sino dos exportaciones de las mismas tres gráficas. **Actualicé** `imagenes/boxplot_{L,D,e}.png` con el bloque nuevo (`_48`, `_50`, `_52`) y conservé una sola figura. Además agregué `(mm)` junto a los nombres de variables en la tabla de $t$ pareada, la descriptiva (`L_prom (mm)`, `D_prom (mm)`, `e_prom (mm)`), el caption de boxplots, el de correlaciones y el de regresión. Queda el texto general «Todas las mediciones se expresan en milímetros (mm)» al inicio de Resultados.
- `babel-spanish` llama “Cuadro” a las tablas por defecto; se corrigió con `\renewcommand{\tablename}{Tabla}` justo después de `\begin{document}` (en el preámbulo no funciona, porque babel lo sobrescribe). El PDF ya muestra “Tabla 1” a “Tabla 5”.
- **Límite de edición**: el usuario colocó `%no modifiques nada de aqui en adelante` (actualmente línea 193), después de la tabla y conclusión de la $t$ pareada. No cambiar nada desde esa marca en adelante sin autorización explícita.
- Compilación verificada con `pdflatex -interaction=nonstopmode -halt-on-error reporte.tex`.

## Reglas importantes

- No inventar valores: todo número del reporte debe salir del `.jasp`.
- No afirmaciones causales ni extrapolaciones fuera del rango medido (rúbrica).
- Referencias en APA 7 con el artículo del chiltepín (Eng. Res. Express, 2026) y la guía de JASP; completar datos bibliográficos reales.
- Los entregables van en un ZIP: `.csv`, `.jasp`, fotografías, reporte y presentación.
