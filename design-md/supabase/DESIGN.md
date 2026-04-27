# Sistema de Diseño Inspirado en Supabase

## 1. Tema Visual y Atmósfera

El sitio web de Supabase es una plataforma para desarrolladores nativa de modo oscuro que canaliza la estética de un editor de código premium: fondos negros profundos (`#0f0f0f`, `#171717`) con acentos verde esmeralda (`#3ecf8e`, `#00c573`) que hacen referencia a la identidad de marca "verde PostgreSQL" y de código abierto. El sistema de diseño se siente como si hubiera nacido en una ventana de terminal y evolucionado hacia una superficie de marketing sofisticada sin perder su alma de desarrollador.

La tipografía se basa en "Circular", una sans-serif geométrica con terminaciones redondeadas que suaviza el borde técnico. A 72px con un interlineado de 1.00, el texto hero se comprime a su mínimo espacio vertical absoluto, creando declaraciones densas e impactantes que no desperdician nada. Su compañera monoespaciada (Source Code Pro) aparece con moderación para etiquetas técnicas en mayúsculas con un espaciado de letras de 1.2px, creando los marcadores de "consola de desarrollador" que conectan el sitio de marketing con la experiencia del producto.

Lo que hace distintivo a Supabase es su sofisticado sistema de tokens de color basado en HSL. En lugar de valores hexadecimales planos, Supabase utiliza HSL con canales alfa para casi todos los colores (`--colors-crimson4`, `--colors-purple5`, `--colors-slateA12`), permitiendo un sistema de capas matizado donde los colores interactúan a través de la transparencia. Esto crea profundidad mediante la translucidez: bordes en `rgba(46, 46, 46)`, superficies en `rgba(41, 41, 41, 0.84)` y acentos con opacidad parcial, todos se mezclan con el fondo oscuro para crear una paleta rica y dimensional a partir de ingredientes de color mínimos.

El acento verde (`#3ecf8e`) aparece de forma selectiva: en el logotipo de Supabase, en los colores de los enlaces (`#00c573`) y en los resaltados de los bordes (`rgba(62, 207, 142, 0.3)`), siempre como una señal de "esto es Supabase" en lugar de como un elemento decorativo. Los botones en forma de píldora (radio de 9999px) para los CTAs principales contrastan con el radio estándar de 6px para los elementos secundarios, creando una jerarquía visual clara de importancia.

**Características Clave:**
- Nativo de modo oscuro: fondos casi negros (`#0f0f0f`, `#171717`) — nunca negro puro.
- Acento de marca verde esmeralda (`#3ecf8e`, `#00c573`) usado con moderación como marcador de identidad.
- Fuente Circular: sans-serif geométrica con terminaciones redondeadas.
- Source Code Pro para etiquetas técnicas en mayúsculas (espaciado de letras de 1.2px).
- Sistema de tokens de color basado en HSL con canales alfa para capas translúcidas.
- Botones de píldora (9999px) para CTAs primarios, radio de 6px para secundarios.
- Escala de grises neutrales desde `#171717` pasando por `#898989` hasta `#fafafa`.
- Sistema de bordes usando grises oscuros (`#2e2e2e`, `#363636`, `#393939`).
- Sombras mínimas: profundidad a través del contraste de bordes y la transparencia.
- Primitivas de color Radix (carmesí, púrpura, violeta, índigo, amarillo, tomate, naranja, pizarra).

## 2. Paleta de Colores y Roles

### Marca
- **Verde Supabase** (`#3ecf8e`): Color de marca principal, logotipo, bordes de acento.
- **Enlace Verde** (`#00c573`): Verde interactivo para enlaces y acciones.
- **Borde Verde** (`rgba(62, 207, 142, 0.3)`): Acento de borde verde sutil.

### Escala Neutral (Modo Oscuro)
- **Casi Negro** (`#0f0f0f`): Fondo de botón primario, superficie más profunda.
- **Oscuro** (`#171717`): Fondo de página, lienzo principal.
- **Borde Oscuro** (`#242424`): Regla horizontal, divisores de sección.
- **Borde Oscuro 2** (`#2e2e2e`): Bordes de tarjetas, bordes de pestañas.
- **Borde Medio** (`#363636`): Bordes de botones, divisores.
- **Borde Claro** (`#393939`): Bordes secundarios.
- **Carbón** (`#434343`): Bordes terciarios, acentos oscuros.
- **Gris Oscuro** (`#4d4d4d`): Texto secundario pesado.
- **Gris Medio** (`#898989`): Texto atenuado, color de enlace.
- **Gris Claro** (`#b4b4b4`): Texto de enlace secundario.
- **Casi Blanco** (`#efefef`): Borde claro, superficie sutil.
- **Blanco Hueso** (`#fafafa`): Texto principal, texto de botones.

### Tokens de Color Radix (Basados en HSL)
- **Escala Pizarra (Slate)**: `--colors-slate5` hasta `--colors-slateA12` — progresión neutral.
- **Púrpura**: `--colors-purple4`, `--colors-purple5`, `--colors-purpleA7` — espectro de acento.
- **Violeta**: `--colors-violet10` (`hsl(251, 63.2%, 63.2%)`) — acento vibrante.
- **Carmesí**: `--colors-crimson4`, `--colors-crimsonA9` — acento cálido / alerta.
- **Índigo**: `--colors-indigoA2` — baño azul sutil.
- **Amarillo**: `--colors-yellowA7` — atención/advertencia.
- **Tomate**: `--colors-tomatoA4` — acento de error.
- **Naranja**: `--colors-orange6` — acento cálido.

### Superficie y Capas superpuestas (Overlays)
- **Cristal Oscuro** (`rgba(41, 41, 41, 0.84)`): Capa oscura translúcida.
- **Pizarra Alfa** (`hsla(210, 87.8%, 16.1%, 0.031)`): Baño azul ultra-sutil.
- **Escala Fija Alfa** (`hsla(200, 90.3%, 93.4%, 0.109)`): Capa de escarcha ligera.

### Sombras
- Supabase **casi no usa sombras** en su tema oscuro. La profundidad se crea a través del contraste de bordes y las diferencias de color de superficie en lugar de box-shadows. Los estados de enfoque usan `rgba(0, 0, 0, 0.1) 0px 4px 12px` — mínimo, funcional.

## 3. Reglas de Tipografía

### Familias de Fuentes
- **Principal**: `Circular`, con alternativas: `custom-font, Helvetica Neue, Helvetica, Arial`.
- **Monoespaciada**: `Source Code Pro`, con alternativas: `Office Code Pro, Menlo`.

### Jerarquía

| Rol | Fuente | Tamaño | Peso | Interlineado | Espaciado de Letra | Notas |
|------|------|------|--------|-------------|----------------|-------|
| Visualización Hero | Circular | 72px (4.50rem) | 400 | 1.00 (ajustado) | normal | Densidad máxima, desperdicio cero |
| Encabezado de Sección | Circular | 36px (2.25rem) | 400 | 1.25 (ajustado) | normal | Títulos de secciones de características |
| Título de Tarjeta | Circular | 24px (1.50rem) | 400 | 1.33 | -0.16px | Ligero tracking negativo |
| Subencabezado | Circular | 18px (1.13rem) | 400 | 1.56 | normal | Encabezados secundarios |
| Cuerpo | Circular | 16px (1.00rem) | 400 | 1.50 | normal | Texto de cuerpo estándar |
| Enlace de Nav | Circular | 14px (0.88rem) | 500 | 1.00–1.43 | normal | Elementos de navegación |
| Botón | Circular | 14px (0.88rem) | 500 | 1.14 (ajustado) | normal | Etiquetas de botones |
| Leyenda | Circular | 14px (0.88rem) | 400–500 | 1.43 | normal | Metadatos, etiquetas |
| Pequeña | Circular | 12px (0.75rem) | 400 | 1.33 | normal | Letra pequeña, enlaces de pie de página |
| Etiqueta de Código | Source Code Pro | 12px (0.75rem) | 400 | 1.33 | 1.2px | `text-transform: uppercase` |

### Principios
- **Restricción de peso**: Casi todo el texto utiliza el peso 400 (regular/book). El peso 500 aparece solo para los enlaces de navegación y las etiquetas de los botones. No hay negrita (700) en el sistema detectado; la jerarquía se crea a través del tamaño, no del peso.
- **Interlineado de 1.00 en hero**: El texto hero se comprime a un interlineado cero absoluto. Este es el gesto tipográfico definitorio: texto que se siente como un comando de terminal: denso, eficiente, sin espacio vertical desperdiciado.
- **Tracking negativo en tarjetas**: Los títulos de las tarjetas usan un espaciado de letras de -0.16px, un ajuste sutil que los diferencia del texto del cuerpo sin ser obvio.
- **Monoespaciada como ritual**: Source Code Pro en mayúsculas con un espaciado de letras de 1.2px es la voz de la "consola de desarrollador", usada con moderación para etiquetas técnicas que conectan con la experiencia del producto.
- **Personalidad geométrica**: Las terminaciones redondeadas de Circular crean calidez en lo que de otro modo podría ser una interfaz técnica y fría. La fuente es el elemento humanizador.

## 4. Estilos de Componentes

### Botones

**Píldora Primaria (Oscura)**
- Fondo: `#0f0f0f`
- Texto: `#fafafa`
- Relleno: 8px 32px
- Radio: 9999px (píldora completa)
- Borde: `1px solid #fafafa` (borde blanco sobre oscuro)
- Sombra de enfoque: `rgba(0, 0, 0, 0.1) 0px 4px 12px`
- Uso: CTA primario ("Start your project")

**Píldora Secundaria (Oscura, Atenuada)**
- Fondo: `#0f0f0f`
- Texto: `#fafafa`
- Relleno: 8px 32px
- Radio: 9999px
- Borde: `1px solid #2e2e2e` (borde oscuro)
- Opacidad: 0.8
- Uso: CTA secundario junto al primario

**Botón Fantasma**
- Fondo: transparente
- Texto: `#fafafa`
- Relleno: 8px
- Radio: 6px
- Borde: `1px solid transparent`
- Uso: Acciones terciarias, botones de icono

### Tarjetas y Contenedores
- Fondo: superficies oscuras (`#171717` o ligeramente más claras)
- Borde: `1px solid #2e2e2e` o `#363636`
- Radio: 8px–16px
- Sin sombras visibles — los bordes definen los límites
- Relleno interno: 16px–24px

### Pestañas (Tabs)
- Borde: `1px solid #2e2e2e`
- Radio: 9999px (pestañas de píldora)
- Activa: acento verde o superficie más clara
- Inactiva: oscura, atenuada

### Enlaces
- **Verde**: `#00c573` — enlaces con la marca Supabase.
- **Claro Primario**: `#fafafa` — enlaces estándar sobre oscuro.
- **Secundario**: `#b4b4b4` — enlaces atenuados.
- **Atenuado**: `#898989` — enlaces terciarios, pie de página.

### Navegación
- Fondo oscuro a juego con la página (`#171717`).
- Logotipo de Supabase con icono verde.
- Circular 14px peso 500 para enlaces de nav.
- Diseño horizontal limpio con menú desplegable de productos.
- Botón de píldora CTA verde "Start your project".
- Comportamiento de cabecera fija (sticky).

## 5. Principios de Diseño (Layout)

### Sistema de Espaciado
- Unidad base: 8px
- Escala: 1px, 4px, 6px, 8px, 12px, 16px, 20px, 24px, 32px, 40px, 48px, 90px, 96px, 128px
- Saltos notables grandes: 48px → 90px → 96px → 128px para el espaciado de secciones principales.

### Cuadrícula y Contenedor
- Contenido centrado con un ancho máximo generoso.
- Secciones oscuras de ancho completo con contenido interno restringido.
- Cuadrículas de características: cuadrículas basadas en iconos con tamaños de tarjeta consistentes.
- Cuadrículas de logotipos para secciones de "Trusted by".
- Pie de página: multicolumna sobre fondo oscuro.

### Puntos de Interrupción
| Nombre | Ancho | Cambios Clave |
|------|-------|-------------|
| Móvil | <600px | Columna única, diseño apilado |
| Escritorio | >600px | Cuadrículas multicolumna, diseño expandido |

*Nota: Supabase utiliza un sistema de puntos de interrupción notablemente mínimo — principalmente un único punto de 600px, lo que sugiere un enfoque de "móvil primero" con mejora progresiva.*

### Filosofía del Espacio en Blanco
- **Espaciado de sección dramático**: 90px–128px entre secciones principales crea un ritmo cinematográfico — cada sección es su propia escena en el vacío oscuro.
- **Bloques de contenido densos**: Dentro de las secciones, el espaciado es estrecho (16px–24px), creando grupos de información concentrados.
- **Espacio definido por bordes**: En lugar de espacio en blanco + sombras para la separación, Supabase utiliza bordes finos sobre fondos oscuros — separación a través de la línea, no del hueco.

### Escala de Radio de Borde
- Estándar (6px): Botones fantasma, elementos pequeños.
- Cómodo (8px): Tarjetas, contenedores.
- Medio (11px–12px): Paneles de tamaño medio.
- Grande (16px): Tarjetas de características, contenedores principales.
- Píldora (9999px): Botones principales, indicadores de pestañas.

## 6. Profundidad y Elevación

| Nivel | Tratamiento | Uso |
|-------|-----------|-----|
| Plano (Nivel 0) | Sin sombra, borde `#2e2e2e` | Estado por defecto, la mayoría de las superficies |
| Borde Sutil (Nivel 1) | Borde `#363636` o `#393939` | Elementos interactivos, hover |
| Enfoque (Nivel 2) | `rgba(0, 0, 0, 0.1) 0px 4px 12px` | Solo estados de enfoque |
| Acento Verde (Nivel 3) | Borde `rgba(62, 207, 142, 0.3)` | Elementos resaltados por la marca |

**Filosofía de Sombras**: Supabase evita deliberadamente las sombras. En un diseño nativo de modo oscuro, las sombras son casi invisibles y no sirven de nada. En su lugar, la profundidad se comunica a través de una sofisticada jerarquía de bordes — desde `#242424` (apenas visible) pasando por `#2e2e2e` (estándar) hasta `#393939` (prominente). El borde de acento verde (`rgba(62, 207, 142, 0.3)`) al 30% de opacidad es el estado "elevado" — el propio color de la marca se convierte en la señal de profundidad.

## 7. Qué hacer y Qué no hacer

### Hacer
- **Hacer**: usar fondos casi negros (`#0f0f0f`, `#171717`) — la profundidad proviene de la jerarquía de bordes grises.
- **Hacer**: aplicar el verde Supabase (`#3ecf8e`, `#00c573`) con moderación — es un marcador de identidad, no una decoración.
- **Hacer**: usar Circular con el peso 400 para casi todo — 500 solo para botones y nav.
- **Hacer**: establecer el texto hero a un interlineado de 1.00 — el interlineado cero es la firma tipográfica.
- **Hacer**: crear profundidad a través de las diferencias de color de los bordes (`#242424` → `#2e2e2e` → `#363636`).
- **Hacer**: usar la forma de píldora (9999px) exclusivamente para los CTAs principales y las pestañas.
- **Hacer**: emplear colores basados en HSL con alfa para efectos de capas translúcidas.
- **Hacer**: usar etiquetas en mayúsculas de Source Code Pro para marcadores de contexto de desarrollador.

### No hacer
- **No hacer**: no añadas box-shadows — son invisibles sobre fondos oscuros y rompen el sistema de profundidad definido por bordes.
- **No hacer**: no uses el peso de texto negrita (700) — el sistema solo usa 400 y 500.
- **No hacer**: no apliques el verde a fondos o superficies grandes — es para bordes, enlaces y pequeños acentos.
- **No hacer**: no uses colores cálidos (carmesí, naranja) como elementos de diseño principales — existen como tokens semánticos para estados.
- **No hacer**: no aumentes el interlineado del hero por encima de 1.00 — la densidad es intencionada.
- **No hacer**: no uses un radio de borde grande (16px+) en los botones — píldoras (9999px) o estándar (6px), nada intermedio.
- **No hacer**: no aclares el fondo por encima de `#171717` para las superficies principales — la oscuridad es estructural.
- **No hacer**: no olvides los bordes translúcidos — los colores de borde `rgba` son el mecanismo de capas.

## 8. Comportamiento Responsivo

### Puntos de Interrupción
| Nombre | Ancho | Cambios Clave |
|------|-------|-------------|
| Móvil | <600px | Columna única, características apiladas, nav condensada |
| Escritorio | >600px | Cuadrículas multicolumna, nav completa, secciones expandidas |

### Estrategia de Colapso
- Hero: 72px -> escala proporcionalmente hacia abajo.
- Cuadrículas de características: multicolumna -> columna única apilada.
- Fila de logotipos: horizontal -> cuadrícula envuelta.
- Navegación: completa -> hamburguesa.
- Espaciado de sección: 90–128px -> 48–64px.
- Botones: en línea -> ancho completo apilados.

## 9. Guía de Prompts para Agentes

### Referencia Rápida de Colores
- Fondo: `#0f0f0f` (botón), `#171717` (página).
- Texto: `#fafafa` (primario), `#b4b4b4` (secundario), `#898989` (atenuado).
- Verde de marca: `#3ecf8e` (marca), `#00c573` (enlaces).
- Bordes: `#242424` (sutil), `#2e2e2e` (estándar), `#363636` (prominente).
- Borde verde: `rgba(62, 207, 142, 0.3)` (acento).

### Ejemplos de Prompts de Componentes
- *"Crea una sección hero sobre fondo #171717. Titular a 72px Circular peso 400, interlineado 1.00, texto #fafafa. Subtexto a 16px Circular peso 400, interlineado 1.50, #b4b4b4. Botón CTA de píldora (fondo #0f0f0f, texto #fafafa, radio de 9999px, relleno de 8px 32px, borde 1px solid #fafafa)."*
- *"Diseña una tarjeta de características: fondo #171717, borde 1px solid #2e2e2e, radio de 16px. Título a 24px Circular peso 400, espaciado de letras -0.16px. Cuerpo a 14px peso 400, texto #898989."*
- *"Construye una barra de navegación: fondo #171717. Circular 14px peso 500 para enlaces, texto #fafafa. Logotipo de Supabase con icono verde alineado a la izquierda. CTA de píldora verde 'Start your project' alineado a la derecha."*
- *"Crea una etiqueta técnica: Source Code Pro 12px, mayúsculas, espaciado de letras 1.2px, texto #898989."*
- *"Diseña una cuadrícula de logotipos de frameworks: diseño de 6 columnas sobre oscuro, logotipos en escala de grises con opacidad del 60%, borde 1px solid #2e2e2e entre secciones."*

### Guía de Iteración
1. Empieza con fondo #171717 — todo es nativo de modo oscuro.
2. El verde es el marcador de identidad de marca — úsalo solo para enlaces, logotipos y bordes de acento.
3. La profundidad proviene de los bordes (#242424 → #2e2e2e → #363636), no de las sombras.
4. El peso 400 es el predeterminado para todo — 500 solo para elementos interactivos.
5. El interlineado de 1.00 en el hero es el movimiento tipográfico característico.
6. Píldora (9999px) para acciones primarias, 6px para secundarias, 8-16px para tarjetas.
7. HSL con canales alfa crea el sofisticado sistema de capas translúcidas.
