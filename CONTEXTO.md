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
- `ProyectoFinalDatos.csv`: **archivo final**, 40 filas y 29 columnas. Encabezado:
  `id, Proveedor, L_Med1_1, L_Med1_2, L_Med1_3, L_Med1_prom, L_Med2_1, L_Med2_2, L_Med2_3, L_Med2_prom, D_Med1_1, D_Med1_2, D_Med1_3, D_Med1_prom, D_Med2_1, D_Med2_2, D_Med2_3, D_Med2_prom, e_Med1_1, e_Med1_2, e_Med1_3, e_Med1_prom, e_Med2_1, e_Med2_2, e_Med2_3, e_Med2_prom, L_prom, D_prom, e_prom`
  - Los dos medidores están en la misma fila; `L_prom`, `D_prom`, `e_prom` son el promedio de los dos promedios de medidor.
  - Todas las columnas `_prom` tienen exactamente 2 decimales (redondeo half-up calculado desde las 3 lecturas, sin doble redondeo). Las lecturas individuales conservan su precisión original.
  - Verificado contra el .xlsx: 0 errores.
- `ProyectoFinalDatos.csv.bak`: copia del CSV original en formato largo (`Medidor, Parametro, Proveedor, Nuez, Medida`, 240 filas). No borrar.
- `oppie proyecto - Hoja 1.csv`: exportación plana del Excel con la estructura original (útil como referencia).
- `ProyectoFinalDatos.jasp`: el usuario ya guardó los análisis (`analyses.json` tiene ~70 KB; entre otros, `TTestPairedSamples`). Los valores del reporte se copian de aquí.

## Estado del reporte (`reporte.tex`)

El archivo antes se llamaba `presentacion.tex`; ahora es **`reporte.tex`**. Formato ya implementado: carta, márgenes 2.5 cm, 12 pt, interlineado 1.15, portada separada con `\newpage`, máximo 5 cuartillas sin contar portada (actualmente **6 páginas contando portada = 5 de contenido**, justo en el límite). Paquetes: babel spanish, geometry, setspace, amsmath, graphicx, booktabs, array, caption, url. Decimales siempre con punto, nunca con coma: `babel` se carga como `\usepackage[spanish,es-nodecimaldot]{babel}`; sin esa opción, babel convierte `.` seguido de dígito en coma en el PDF aunque el `.tex` tenga puntos.

- **Introducción**: ya escrita, con nombre científico en `\emph{}`, preguntas, objetivos, muestreo, repetibilidad, definición de variables con unidades, ecuación del modelo (`eq:modelo`) y contraste global (`eq:hipotesis`). Sin afirmaciones causales. Coherencia corregida: ahora dice que dos integrantes midieron **las tres variables en las 40 nueces**, acorde con las 3 parejas y $gl=39$ de la tabla (antes decía solo $L$ en 20 nueces). El contraste se introduce con «El contraste global correspondiente es».
- **Materiales y método**: ya redactado siguiendo los comentarios del usuario en el propio `.tex`: compra de medio kg por vendedor el lunes 23 de noviembre de 2026 (150 $/kg el primero, 200 $/kg el segundo), 20 nueces aleatorias de cada bolsa, vernier digital (0.01 mm), Python para CSV y promedios, JASP para el análisis, tres lecturas por variable promediadas por nuez y por medidor, repetibilidad y fotografías. Incluye un entorno `figure` reservado para las fotos (`fig:fotos`).
- **Promedios para el análisis**: después de la $t$ pareada se indica que para el resto del estudio se usaron los promedios de ambos medidores, denotados $L_{\text{prom}}$, $D_{\text{prom}}$ y $e_{\text{prom}}$ (comentario del usuario implementado en el segundo commit).
- **Redacción y flujo**: se unificó el hilo introducción → método → resultados: la tabla se anuncia en el texto con `tabla~\ref{tab:pairedSamplesT-Test}`, la conclusión de la $t$ pareada conduce al uso de los promedios de ambos medidores («En virtud de este resultado...») y las fotografías se presentan como documentación complementaria. Se tradujeron caption y encabezados de la tabla al español (valores intactos) y se eliminó un `\usepackage{booktabs}` duplicado.
- **Prueba $t$ pareada**: el usuario insertó la tabla correcta (`tab:pairedSamplesT-Test`, `df = 39`, 3 parejas `L_Med1_prom`/`L_Med2_prom`, `D_Med1_prom`/`D_Med2_prom`, `e_Med1_prom`/`e_Med2_prom`). Solo se le añadió la fuente (JASP + promedios en Python) y se completó la conclusión: $L$: $t=-1.053$, $p=0.299$; $D$: $t=1.678$, $p=0.101$; $e$: $t=1.578$, $p=0.123$. Con nivel de confianza del 95 \% ($\alpha=0.05$), como $p>0.05$, no se rechaza $H_0:\mu_d=0$: no hay evidencia estadísticamente significativa de diferencias entre ambos medidores; repetibilidad aceptable. La tabla del usuario se conserva tal cual.
- **Pendiente**: resultados (tablas de descriptiva, t, Pearson y regresión; figura de diagramas de caja), discusión (con limitaciones, sin causalidad ni extrapolación), conclusiones y referencias APA (artículo del chiltepín, guía de JASP). Esas secciones tienen marcadores `[ ]` y comentarios `% TODO:` que indican qué va en cada una.
- Las tablas y figuras ya están numeradas con `\caption`, título, unidades (mm) y línea `_Fuente:_`. Las dos figuras (fotos y diagramas de caja) usan recuadros temporales: reemplazar por `\includegraphics`.
- `babel-spanish` llama “Cuadro” a las tablas por defecto; se corrigió con `\renewcommand{\tablename}{Tabla}` justo después de `\begin{document}` (en el preámbulo no funciona, porque babel lo sobrescribe). El PDF ya muestra “Tabla 1” a “Tabla 5”.
- **Límite de edición**: el usuario colocó `%no modifiques nada de aqui en adelante` (actualmente línea 193), después de la tabla y conclusión de la $t$ pareada. No cambiar nada desde esa marca en adelante sin autorización explícita.
- Compilación verificada con `pdflatex -interaction=nonstopmode -halt-on-error reporte.tex`.

## Reglas importantes

- No inventar valores: todo número del reporte debe salir del `.jasp`.
- No afirmaciones causales ni extrapolaciones fuera del rango medido (rúbrica).
- Referencias en APA 7 con el artículo del chiltepín (Eng. Res. Express, 2026) y la guía de JASP; completar datos bibliográficos reales.
- Los entregables van en un ZIP: `.csv`, `.jasp`, fotografías, reporte y presentación.
