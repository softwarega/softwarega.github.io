# SoftwareGA Studio — exploración de marca (Gate A)

**Estado:** propuesta para revisión, NO aprobada. **Fecha:** 01-12-2026. **Issue:** [#1](https://github.com/softwarega/softwarega.github.io/issues/1). Base auditada: `a52554cda5f15cdcbced0dadb250778c2cab60e0`. La rama de propuestas no cambia la web publicada.

## 1. Brief

SoftwareGA Studio es la marca paraguas del estudio independiente, no la identidad de un juego específico. Debe representar juegos, arte digital y herramientas sin asociarse a una temática particular. Nombre exacto aprobado: **SoftwareGA Studio**. El nombre comercial de los productos es independiente y puede cambiar. Se conserva el sitio en inglés. No se presupone que la marca sea una sociedad constituida o esté registrada.

Objetivos: signo propio reconocible, editable y legible; tipografía limpia; contraste y consistencia; fácil reproducción en web, favicon, perfiles de distribución y material promocional; sin licencias de recursos innecesarias.

## 2. Auditoría del sitio actual

| Recurso | Hallazgo | Acción tras Gate A |
|---|---|---|
| index.html, games/merge-turrets-defense/index.html, legal/index.html, 404.html | Las cuatro páginas tienen el mismo nombre y enlace accesible a inicio, pero duplican el SVG inline de marca en cabecera y pie (ocho copias). | Centralizar el símbolo aprobado en assets/brand, mantener nombre accesible y la navegación actual. |
| assets/site.css | Tokens de color base, tipografía system-ui y breakpoints 850/540 px; varios colores fijos adicionales fuera de los tokens. | Mapear roles, revisar colores por contexto y conservar la estructura responsive; no reemplazar colores de gameplay indiscriminadamente. |
| assets/favicon.svg | Variante gráfica distinta de la cabecera; coincide en colores, no en geometría exacta. | Derivar favicon y avatar del mismo maestro, con variante óptica si se necesita. |
| assets/studio-art.svg | Ilustración abstracta del estudio, no logotipo oficial. | Revisar su compatibilidad cromática; conservar o adaptar solo tras aprobación. |
| assets/merge-art.svg y assets/props-art.svg | Ilustraciones conceptuales de producto, independientes de la marca de estudio. | No alterar en este encargo; coordinar issues #2 y #3. |
| README.md | Identidad provisional; sin fuentes web externas ni scripts propios en el corte inicial. | Actualizar ubicación de maestros, exportación y guía definitiva tras la aprobación. |

No se ha efectuado rediseño ni prueba visual en navegador en este corte; la auditoría es estática de archivos versionados.

## 3. Conceptos para decisión

### A — INTERLOCK

Dos piezas geométricas opuestas, una S abstracta y un gesto de unión. Mantiene la continuidad cromática de la web v0.1. El contraste entre dos piezas representa la unión de desarrollo y creación visual; evita iconos literales de armas o mandos. Es la opción más versátil para un estudio multidisciplinar.

![INTERLOCK — lockups oscuro y claro, monocromo, tamaños nominales y paleta](a-interlock-board.svg)

[Ver lámina a tamaño completo](a-interlock-board.svg) · [Símbolo vectorial candidato](a-interlock-mark.svg)

**Riesgo a evaluar:** Las formas de cinta o eslabón son una familia gráfica frecuente; realizar búsqueda figurativa del diseño seleccionado y revisar que las dos piezas sigan distinguiéndose a 16 px.

### B — FOUNDRY

Tres planos escalonados, construcción, volumen y progresión. Paleta ámbar y azul pizarra, vinculada a artesanía digital y materiales. La forma escalonada evoca modelado 3D y construcción sin reproducir un cubo cerrado, una plataforma o un icono de motor.

![FOUNDRY — lockups oscuro y claro, monocromo, tamaños nominales y paleta](b-foundry-board.svg)

[Ver lámina a tamaño completo](b-foundry-board.svg) · [Símbolo vectorial candidato](b-foundry-mark.svg)

**Riesgo a evaluar:** Las capas isométricas son habituales en software 3D. Conviene verificar que no se confunda con un producto de infraestructura o una marca de herramientas y que los huecos sean legibles a 16 px.

### C — MONOGRAM

Iniciales GA construidas sobre una cuadrícula angular. La firma GA conecta de manera directa el símbolo con el nombre SoftwareGA. La paleta violeta y pizarra transmite una identidad de estudio contemporánea, digital y de autor.

![MONOGRAM — lockups oscuro y claro, monocromo, tamaños nominales y paleta](c-monogram-board.svg)

[Ver lámina a tamaño completo](c-monogram-board.svg) · [Símbolo vectorial candidato](c-monogram-mark.svg)

**Riesgo a evaluar:** GA es una combinación de iniciales común. El hueco interior de A puede perder definición en favicon; será necesaria una variante óptica si la prueba raster lo confirma. No afirmar unicidad por usar iniciales.

**Recomendación de trabajo (no decisión):** A / Interlock por la continuidad con el sitio y su equilibrio entre software, arte y juegos. B prioriza la asociación con artesanía 3D. C prioriza la firma nominal.

## 4. Sistema visual candidato

| Rol | A / Interlock | B / Foundry | C / Monogram |
|---|---|---|---|
| Fondo | #0B1417 | #151A24 | #131525 |
| Superficie | #111F23 | #202838 | #202337 |
| Texto principal | #EFF7F5 | #F2F4F7 | #F5F4FB |
| Texto secundario | #A9BFBD | #ABB8CD | #BABED4 |
| Acento / acción primaria | #70E1C7 | #FFBC7A | #B6A8FF |
| Segundo plano del signo | #C2F3E7 | #FFE0B6 | #E0DAFF |
| Focus / destacado | #F1B675 | #8CD4F3 | #F6CB80 |
| Borde de control | #607B7F | #74839A | #777B98 |
| Fondo claro | #F1F7F5 | #FBF5ED | #F5F3FA |
| Texto claro | #112A2C | #2D2924 | #232038 |
| Acento sobre fondo claro | #12695C | #8A4B18 | #6046A8 |
| Segundo plano sobre claro | #365F5A | #6E5035 | #4E426F |
El texto sobre botón primario utiliza el color de fondo oscuro del concepto (no blanco). El color de acento para fondo claro no es intercambiable con el acento oscuro. Los bordes decorativos pueden usar otros tokens; los componentes necesarios deben mantener contraste. Estados de error, warning y success deben definirse/validarse por función y no depender solo de color. No confundir la paleta con la del videojuego.

**Tipografía:** mantener stack del sitio `system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Arial, sans-serif`. Usar peso 700–750 en nombre y titulares, 400–500 en texto, interlineado 1.5–1.6; Studio en versales espaciadas como jerarquía secundaria. En las láminas el texto usa system-ui/Arial y permanece editable; su aspecto puede variar según la plataforma. No se han importado ni redistribuido fuentes. Tras aprobación, si se requiere lockup idéntico en todos los entornos, validar tipografía y licencia para conversión a contornos y conservar maestro editable; no compartir archivos de fuente.

**Geometría y uso (propuesta):** cuadrícula de signo 64×64; área libre externa mínima de 8 unidades (1/8 del lado); no estirar, rotar, recolorear arbitrariamente ni poner sobre fondos con bajo contraste. Composición horizontal: símbolo y texto con separación mínima aproximada de 12 unidades; nombre legible, Studio secundario. Para espacio cuadrado usar signo centrado, no comprimir el texto. Mínimos iniciales propuestos: símbolo 24 CSS px, lockup horizontal 176 CSS px de ancho, favicon 16 px sujeto a inspección raster/variante óptica. Las láminas muestran 16/24/32/48 unidades a escala nativa SVG; el visor puede escalarlas. No afirmar legibilidad efectiva a 16 px hasta comprobar exportaciones reales. Usar monocromo sobre fondos complejos con espacio y contraste adecuados.

**Espaciado web:** conservar base de 4 px/escala 4, 8, 12, 16, 24, 32, 48, 64. Cabecera y pie con el mismo maestro y altura de signo aproximada de 32–42 CSS px, foco visible, texto accesible. Iconos de tienda de la aplicación pertenecen a cada producto; no sustituirlos por el símbolo del estudio.

## 5. Contraste calculado (diseño, no auditoría WCAG integral)

Método: luminancia relativa sRGB, ratio (L mayor + 0.05)/(L menor + 0.05); umbral 4.5:1 para texto normal y 3:1 para elementos no textuales relevantes. PASS si el valor **sin redondear** alcanza el mínimo. Solo se calculan los pares explícitos de esta propuesta, no todos los estados de la web ni fondos con gradientes.

| Par | Mínimo | A | B | C |
|---|---:|---:|---:|---:|
| Dark text / background | 4.5 | 17.12 PASS | 15.81 PASS | 16.54 PASS |
| Dark text / surface | 4.5 | 15.51 PASS | 13.40 PASS | 14.16 PASS |
| Muted text / background | 4.5 | 9.65 PASS | 8.69 PASS | 9.82 PASS |
| Muted text / surface | 4.5 | 8.74 PASS | 7.36 PASS | 8.40 PASS |
| Accent text / background | 4.5 | 11.79 PASS | 10.56 PASS | 8.64 PASS |
| Accent text / surface | 4.5 | 10.68 PASS | 8.95 PASS | 7.39 PASS |
| Primary button text / accent | 4.5 | 11.79 PASS | 10.56 PASS | 8.64 PASS |
| Light text / background | 4.5 | 13.92 PASS | 13.33 PASS | 14.29 PASS |
| Light accent / background | 4.5 | 6.05 PASS | 6.25 PASS | 6.49 PASS |
| Light second mark / background | 3.0 | 6.58 PASS | 6.77 PASS | 8.18 PASS |
| Focus / background | 3.0 | 10.37 PASS | 10.64 PASS | 11.86 PASS |
| Focus / surface | 3.0 | 9.39 PASS | 9.02 PASS | 10.15 PASS |
| Control outline / background | 3.0 | 4.12 PASS | 4.53 PASS | 4.37 PASS |
| Control outline / surface | 3.0 | 3.73 PASS | 3.84 PASS | 3.74 PASS |

Resultado: todos los pares propuestos superan su umbral. No sustituye comprobación de contraste sobre componentes reales, focus, hover, disabled, zoom, teclado y dispositivos.

## 6. Referencias y similitud preliminar

- Referencia autorizada: la propia identidad provisional y materiales del sitio SoftwareGA Studio. Los signos de esta entrega son geometrías vectoriales creadas para la propuesta, no trazados de marcas ni copias de logotipos o recursos descargados. No hay fuentes redistribuidas ni recursos de terceros.
- Búsqueda textual abierta del 01-12-2026: consultas `"SoftwareGA Studio" -site:softwarega.github.io` y `"SoftwareGA" software developer games studio`. En los resultados devueltos no se identificó un estudio de videojuegos claramente coincidente con la cadena exacta. Apareció una referencia histórica de un agregador a softwarega.com fechada en septiembre de 2020 (https://softwarega.com.cutestat.com/); no acredita identidad, dominio disponible, titularidad ni uso actual.
- Comparación conceptual: A usa cintas/segmentos enfrentados, B planos escalonados y C iniciales GA. Son familias geométricas frecuentes; revisar el riesgo indicado en cada concepto. No se ha ejecutado una búsqueda figurativa de marcas con estas imágenes.
- Antes de adoptar comercialmente el signo elegido, comprobar similitud denominativa, fonética y figurativa en mercados relevantes y clases de bienes/servicios que correspondan (p. ej. software/juegos descargables, entretenimiento o servicios de desarrollo si aplican; no asignar clases sin revisar alcance). Recursos oficiales: [EUIPO — disponibilidad](https://www.euipo.europa.eu/en/trade-marks/before-applying/availability), [TMview](https://www.tmdn.org/tmview/), [WIPO — búsqueda de marcas](https://ipportal.wipo.int/home/tools/trademarks), [INPI Portugal](https://inpi.justica.gov.pt/). No se declara disponibilidad jurídica ni registro; la búsqueda abierta no sustituye búsqueda registral/figurativa ni revisión competente. No registrar ni contratar nada sin permiso.

## 7. Gate A — decisión del responsable

Elegir A, B o C (o indicar cambios), confirmar sistema visual asociado o pedir ajustes. Documentar decisión explícita en issue/PR. Esta rama no modifica producción; no fusionarla como si fuera identidad aprobada. Seleccionar una dirección no equivale a validación jurídica del signo.

Tras aprobación: refinar maestro, comprobar similitud y licencias según alcance, generar variantes y exportaciones PNG transparentes 512/1024, verificar raster a tamaños pequeños y aplicar solo la identidad aprobada a los cuatro HTML, CSS y favicon. Crear guía definitiva en docs/brand/README.md y maestros en assets/brand/. Revisar con #6 la matriz responsive/accesibilidad; preparar PR con capturas reales de desktop/móvil y comprobar despliegue una vez aceptado. Mantener el issue abierto hasta aceptación completa.

## 8. Evidencia y límites de esta entrega

- PASS: auditoría de las rutas y archivos citados; coherencia del nombre; detección de ocho duplicaciones del signo y divergencia del favicon.
- PASS: tres láminas con variantes claro/oscuro, monocromo, muestras nominales y paletas; tres signos SVG independientes y propuesta de reglas.
- PASS: cálculo de los pares de contraste de paleta indicados.
- NOT RUN: render comparativo en navegador/dispositivo, inspección de favicon raster, prueba de navegación/zoom y auditoría integral de accesibilidad (se realizarán con la dirección aprobada).
- PENDIENTE: búsqueda registral/figurativa, selección/aprobación del responsable, maestros definitivos, exportaciones, integración, PR final y validación del despliegue. Ninguna decisión de producto, ningún cambio en el repositorio del juego.

## 9. Direction selected — B / Foundry

The owner selected B / Foundry and requested refinement. The original comparison above is retained as historical evidence, not final approval. See [Foundry refinement, alternatives, application study and raster verification](foundry-refinement/README.md) for the current review. Final geometry and production integration remain pending approval.

## 10. Gate A design selection accepted

The owner explicitly approved **B1 / Sculpted** and the Foundry palette and authorized master assets, guide and web integration. See the [current brand guide](../README.md) and [integration evidence](../qa/FOUNDry-B1-validation.md). This exploration is historical; production merge and trademark review remain separate pending checks.
