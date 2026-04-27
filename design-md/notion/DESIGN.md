# Sistema de Diseño Inspirado en Notion

## 1. Visual Theme & Atmosphere

El sitio web de Notion encarna la filosofía de la propia herramienta: un lienzo en blanco que se aparta de tu camino. El sistema de diseño se basa en neutrales cálidos en lugar de grises fríos, creando un minimalismo distintivamente accesible que se siente como papel de calidad en lugar de vidrio estéril. El lienzo de la página es blanco puro (`#ffffff`), pero el texto no es negro puro; es un casi-negro cálido (`rgba(0,0,0,0.95)`) que suaviza la experiencia de lectura de forma imperceptible. La escala de grises cálidos (`#f6f5f4`, `#31302e`, `#615d59`, `#a39e98`) lleva sutiles matices amarillo-marrones, otorgando a la interfaz una calidez táctil, casi analógica.

La fuente personalizada NotionInter (una modificación de Inter) es la columna vertebral del sistema. En tamaños de visualización (64px), utiliza un espaciado de letras negativo agresivo (-2.125px), creando titulares que se sienten comprimidos y precisos. El rango de pesos es más amplio que el de los sistemas típicos: 400 para el cuerpo, 500 para elementos de UI, 600 para etiquetas seminegritas y 700 para encabezados de visualización. Las características de OpenType `"lnum"` (números de línea) y `"locl"` (formas localizadas) están habilitadas en el texto más grande, añadiendo una sofisticación tipográfica que recompensa la lectura atenta.

Lo que hace distintivo al lenguaje visual de Notion es su filosofía de bordes. En lugar de bordes o sombras pesadas, Notion utiliza bordes ultra-delgados de `1px solid rgba(0,0,0,0.1)`; bordes que existen como susurros, líneas de división apenas perceptibles que crean estructura sin peso. El sistema de sombras es igualmente contenido: pilas de múltiples capas con una opacidad acumulativa que nunca excede el 0.05, creando una profundidad que se siente más de lo que se ve.

**Características Clave:**
- NotionInter (Inter modificado) con espaciado de letras negativo en tamaños de visualización (-2.125px a 64px).
- Paleta neutral cálida: los grises llevan matices amarillo-marrones (`#f6f5f4` blanco cálido, `#31302e` oscuro cálido).
- Texto casi negro mediante `rgba(0,0,0,0.95)` — no es negro puro, creando una micro-calidez.
- Bordes ultra-delgados: `1px solid rgba(0,0,0,0.1)` en todo el diseño — división de peso susurro.
- Pilas de sombras multicapa con opacidad inferior a 0.05 para una profundidad casi inexistente.
- Azul Notion (`#0075de`) como el color de acento único para CTAs y elementos interactivos.
- Distintivos tipo píldora (radio de 9999px) con fondos azules teñidos para indicadores de estado.
- Unidad base de espaciado de 8px con una escala orgánica y no rígida.

## 2. Paleta de Colores y Roles

### Primarios
- **Negro Notion** (`rgba(0,0,0,0.95)` / `#000000f2`): Texto principal, encabezados, cuerpo. La opacidad del 95% suaviza el negro puro sin sacrificar la legibilidad.
- **Blanco Puro** (`#ffffff`): Fondo de página, superficies de tarjetas, texto de botones sobre azul.
- **Azul Notion** (`#0075de`): CTA principal, color de enlaces, acento interactivo — el único color saturado en el "chrome" central de la interfaz.

### Secundarios de Marca
- **Azul Marino Profundo** (`#213183`): Color de marca secundario, usado con moderación para énfasis y secciones de características oscuras.
- **Azul Activo** (`#005bab`): Estado activo/presionado de botones — variante más oscura del Azul Notion.

### Escala Neutral Cálida
- **Blanco Cálido** (`#f6f5f4`): Tinte de superficie de fondo, alternancia de secciones, relleno sutil de tarjetas. El matiz amarillo es clave.
- **Oscuro Cálido** (`#31302e`): Fondo de superficie oscura, texto de sección oscura. Más cálido que los grises estándar.
- **Gris Cálido 500** (`#615d59`): Texto secundario, descripciones, etiquetas atenuadas.
- **Gris Cálido 300** (`#a39e98`): Texto de marcador de posición, estados deshabilitados, texto de leyenda.

### Colores de Acento Semántico
- **Cian** (`#2a9d99`): Estados de éxito, indicadores positivos.
- **Verde** (`#1aae39`): Confirmación, distintivos de finalización.
- **Naranja** (`#dd5b00`): Estados de advertencia, indicadores de atención.
- **Rosa** (`#ff64c8`): Acento decorativo, resaltados de características.
- **Púrpura** (`#391c57`): Funciones premium, acentos profundos.
- **Marrón** (`#523410`): Acento terroso, secciones de características cálidas.

### Interactivos
- **Azul de Enlace** (`#0075de`): Color de enlace principal con subrayado al pasar el ratón (hover).
- **Azul Claro de Enlace** (`#62aef0`): Variante de enlace más clara para fondos oscuros.
- **Azul de Enfoque** (`#097fe8`): Anillo de enfoque en elementos interactivos.
- **Fondo de Distintivo Azul** (`#f2f9ff`): Fondo de distintivo tipo píldora, superficie azul teñida.
- **Texto de Distintivo Azul** (`#097fe8`): Texto de distintivo tipo píldora, azul más oscuro para legibilidad.

### Sombras y Profundidad
- **Sombra de Tarjeta** (`rgba(0,0,0,0.04) 0px 4px 18px, rgba(0,0,0,0.027) 0px 2.025px 7.84688px, rgba(0,0,0,0.02) 0px 0.8px 2.925px, rgba(0,0,0,0.01) 0px 0.175px 1.04062px`): Elevación de tarjeta multicapa.
- **Sombra Profunda** (`rgba(0,0,0,0.01) 0px 1px 3px, rgba(0,0,0,0.02) 0px 3px 7px, rgba(0,0,0,0.02) 0px 7px 15px, rgba(0,0,0,0.04) 0px 14px 28px, rgba(0,0,0,0.05) 0px 23px 52px`): Elevación profunda de cinco capas para modales y contenido destacado.
- **Borde Susurro** (`1px solid rgba(0,0,0,0.1)`): Borde de división estándar — tarjetas, divisores, secciones.

## 3. Reglas de Tipografía

### Familia de Fuentes
- **Principal**: `NotionInter`, con alternativas: `Inter, -apple-system, system-ui, Segoe UI, Helvetica, Apple Color Emoji, Arial, Segoe UI Emoji, Segoe UI Symbol`.
- **Características OpenType**: `"lnum"` (números de línea) y `"locl"` (formas localizadas) habilitadas en el texto de visualización y encabezados.

### Jerarquía

| Rol | Fuente | Tamaño | Peso | Interlineado | Espaciado de Letra | Notas |
|------|------|------|--------|-------------|----------------|-------|
| Visualización Hero | NotionInter | 64px (4.00rem) | 700 | 1.00 (ajustado) | -2.125px | Compresión máxima, titulares de gran impacto |
| Visualización Secundaria | NotionInter | 54px (3.38rem) | 700 | 1.04 (ajustado) | -1.875px | Hero secundario, titulares de características |
| Encabezado de Sección | NotionInter | 48px (3.00rem) | 700 | 1.00 (ajustado) | -1.5px | Títulos de secciones de características, con `"lnum"` |
| Subencabezado Grande | NotionInter | 40px (2.50rem) | 700 | 1.50 | normal | Encabezados de tarjetas, subsecciones de características |
| Subencabezado | NotionInter | 26px (1.63rem) | 700 | 1.23 (ajustado) | -0.625px | Subtítulos de sección, encabezados de contenido |
| Título de Tarjeta | NotionInter | 22px (1.38rem) | 700 | 1.27 (ajustado) | -0.25px | Tarjetas de características, títulos de listas |
| Cuerpo Grande | NotionInter | 20px (1.25rem) | 600 | 1.40 | -0.125px | Introducciones, descripciones de características |
| Cuerpo | NotionInter | 16px (1.00rem) | 400 | 1.50 | normal | Texto de lectura estándar |
| Cuerpo Medio | NotionInter | 16px (1.00rem) | 500 | 1.50 | normal | Navegación, texto de UI enfatizado |
| Cuerpo Seminegrita | NotionInter | 16px (1.00rem) | 600 | 1.50 | normal | Etiquetas fuertes, estados activos |
| Cuerpo Negrita | NotionInter | 16px (1.00rem) | 700 | 1.50 | normal | Titulares a tamaño de cuerpo |
| Nav / Botón | NotionInter | 15px (0.94rem) | 600 | 1.33 | normal | Enlaces de navegación, texto de botones |
| Leyenda | NotionInter | 14px (0.88rem) | 500 | 1.43 | normal | Metadatos, etiquetas secundarias |
| Leyenda Ligera | NotionInter | 14px (0.88rem) | 400 | 1.43 | normal | Leyendas de cuerpo, descripciones |
| Distintivo | NotionInter | 12px (0.75rem) | 600 | 1.33 | 0.125px | Distintivos tipo píldora, etiquetas de estado |
| Micro Etiqueta | NotionInter | 12px (0.75rem) | 400 | 1.33 | 0.125px | Metadatos pequeños, marcas de tiempo |

### Principios
- **Compresión a escala**: NotionInter en tamaños de visualización usa un espaciado de letras de -2.125px a 64px, relajándose progresivamente a -0.625px a 26px y normal a 16px. La compresión crea densidad en los titulares mientras mantiene la legibilidad en los tamaños de cuerpo.
- **Sistema de cuatro pesos**: 400 (cuerpo/lectura), 500 (UI/interactivo), 600 (énfasis/navegación), 700 (encabezados/visualización). El rango de pesos más amplio permite una jerarquía matizada.
- **Escalado cálido**: El interlineado se ajusta a medida que aumenta el tamaño: 1.50 en el cuerpo (16px), 1.23-1.27 en los subencabezados, 1.00-1.04 en visualización. Esto crea titulares más densos e impactantes.
- **Micro-tracking en distintivos**: El texto de los distintivos de 12px usa un espaciado de letras positivo (0.125px) — el único tracking positivo en el sistema, creando un texto pequeño más ancho y legible.

## 4. Estilos de Componentes

### Botones

**Azul Primario**
- Fondo: `#0075de` (Azul Notion)
- Texto: `#ffffff`
- Relleno: 8px 16px
- Radio: 4px (sutil)
- Borde: `1px solid transparent`
- Hover: el fondo se oscurece a `#005bab`
- Activo: transformación `scale(0.9)`
- Enfoque: contorno de enfoque `2px solid`, sombra `var(--shadow-level-200)`
- Uso: CTA primario ("Get Notion free", "Try it")

**Secundario / Terciario**
- Fondo: `rgba(0,0,0,0.05)` (gris cálido translúcido)
- Texto: `#000000` (casi negro)
- Relleno: 8px 16px
- Radio: 4px
- Hover: el color del texto cambia, `scale(1.05)`
- Activo: transformación `scale(0.9)`
- Uso: Acciones secundarias, envíos de formularios

**Botón Fantasma / Enlace**
- Fondo: transparente
- Texto: `rgba(0,0,0,0.95)`
- Decoración: subrayado al pasar el ratón (hover)
- Uso: Acciones terciarias, enlaces en línea

**Botón de Distintivo tipo Píldora**
- Fondo: `#f2f9ff` (azul teñido)
- Texto: `#097fe8`
- Relleno: 4px 8px
- Radio: 9999px (píldora completa)
- Fuente: 12px peso 600
- Uso: Distintivos de estado, etiquetas de características, etiquetas de "Nuevo"

### Tarjetas y Contenedores
- Fondo: `#ffffff`
- Borde: `1px solid rgba(0,0,0,0.1)` (borde susurro)
- Radio: 12px (tarjetas estándar), 16px (tarjetas destacadas/hero)
- Sombra: `rgba(0,0,0,0.04) 0px 4px 18px, rgba(0,0,0,0.027) 0px 2.025px 7.84688px, rgba(0,0,0,0.02) 0px 0.8px 2.925px, rgba(0,0,0,0.01) 0px 0.175px 1.04062px`
- Hover: intensificación sutil de la sombra
- Tarjetas de imagen: radio superior de 12px, la imagen llena la mitad superior

### Entradas y Formularios
- Fondo: `#ffffff`
- Texto: `rgba(0,0,0,0.9)`
- Borde: `1px solid #dddddd`
- Relleno: 6px
- Radio: 4px
- Enfoque: anillo de contorno azul
- Marcador de posición: gris cálido `#a39e98`

### Navegación
- Navegación horizontal limpia sobre blanco, no fija
- Logotipo de marca alineado a la izquierda (icono de 33x34px + marca denominativa)
- Enlaces: NotionInter 15px peso 500-600, texto casi negro
- Hover: cambio de color a `var(--color-link-primary-text-hover)`
- CTA: botón de píldora azul ("Get Notion free") alineado a la derecha
- Móvil: colapso en menú de hamburguesa
- Menús desplegables de productos con categorías multinivel

### Tratamiento de Imágenes
- Capturas de pantalla del producto con borde de `1px solid rgba(0,0,0,0.1)`
- Imágenes con redondeado superior: radio `12px 12px 0px 0px`
- Las capturas de pantalla de vista previa del panel/espacio de trabajo dominan las secciones de características
- Fondos de degradado cálido detrás de las ilustraciones hero (ilustraciones de personajes decorativos)

### Componentes Distintivos

**Tarjetas de Características con Ilustraciones**
- Cabeceras ilustrativas grandes (La Gran Ola, capturas de pantalla de UI de producto)
- Tarjeta de radio de 12px con borde susurro
- Título a 22px peso 700, descripción a 16px peso 400
- Variante de fondo blanco cálido (`#f6f5f4`) para secciones alternas

**Barra de Confianza / Cuadrícula de Logotipos**
- Logotipos de empresas (sección de equipos que confían) en sus colores de marca
- Diseño de cuadrícula o desplazamiento horizontal con conteo de equipos
- Visualización de métricas: patrón de número grande + descripción

**Tarjetas de Métricas**
- Visualización de números grandes (ej: "$4,200 ROI")
- NotionInter 40px+ peso 700 para la métrica
- Descripción debajo en texto de cuerpo gris cálido
- Contenedor de tarjeta con borde susurro

## 5. Principios de Diseño (Layout)

### Sistema de Espaciado
- Unidad base: 8px
- Escala: 2px, 3px, 4px, 5px, 6px, 7px, 8px, 11px, 12px, 14px, 16px, 24px, 32px
- Escala orgánica no rígida con valores fraccionales (5.6px, 6.4px) para micro-ajustes

### Cuadrícula y Contenedor
- Ancho máximo de contenido: aproximadamente 1200px
- Hero: columna única centrada con relleno superior generoso (80-120px)
- Secciones de características: cuadrículas de 2-3 columnas para tarjetas
- Fondos de sección de blanco cálido (`#f6f5f4`) de ancho completo para alternancia
- Capturas de pantalla de código/panel contenidas con borde susurro

### Filosofía del Espacio en Blanco
- **Ritmo vertical generoso**: 64-120px entre secciones principales. Notion deja que el contenido respire con un amplio relleno vertical.
- **Alternancia cálida**: Las secciones blancas alternan con secciones de blanco cálido (`#f6f5f4`), creando un ritmo visual suave sin saltos de color bruscos.
- **Densidad centrada en el contenido**: Los bloques de texto del cuerpo son compactos (interlineado 1.50) pero están rodeados de un margen amplio, creando islas de contenido legible en un mar de espacio en blanco.

### Escala de Radio de Borde
- Micro (4px): Botones, entradas, elementos interactivos funcionales
- Sutil (5px): Enlaces, elementos de lista, elementos de menú
- Estándar (8px): Tarjetas pequeñas, contenedores, elementos en línea
- Cómodo (12px): Tarjetas estándar, contenedores de características, partes superiores de imágenes
- Grande (16px): Tarjetas hero, bloques promocionales
- Píldora Completa (9999px): Distintivos, píldoras, indicadores de estado
- Círculo (100%): Indicadores de pestañas, avatares

## 6. Profundidad y Elevación

| Nivel | Tratamiento | Uso |
|-------|-----------|-----|
| Plano (Nivel 0) | Sin sombra, sin borde | Fondo de página, bloques de texto |
| Susurro (Nivel 1) | `1px solid rgba(0,0,0,0.1)` | Bordes estándar, contornos de tarjetas, divisores |
| Tarjeta Suave (Nivel 2) | Pila de sombras de 4 capas (opacidad máx. 0.04) | Tarjetas de contenido, bloques de características |
| Tarjeta Profunda (Nivel 3) | Pila de sombras de 5 capas (opacidad máx. 0.05, desenfoque de 52px) | Modales, paneles destacados, elementos hero |
| Enfoque (Accesibilidad) | Contorno `2px solid var(--focus-color)` | Enfoque de teclado en todos los elementos interactivos |

**Filosofía de Sombras**: El sistema de sombras de Notion utiliza múltiples capas con una opacidad individual extremadamente baja (0.01 a 0.05) que se acumulan en una elevación suave y de aspecto natural. La sombra de tarjeta de 4 capas abarca desde un desenfoque de 1.04px hasta 18px, creando un degradado de profundidad en lugar de una sola sombra dura. La sombra profunda de 5 capas se extiende hasta un desenfoque de 52px con una opacidad de 0.05, produciendo una oclusión ambiental que se siente como luz natural en lugar de profundidad generada por computadora. Este enfoque por capas hace que los elementos se sientan integrados en la página en lugar de flotar sobre ella.

### Profundidad Decorativa
- Sección Hero: ilustraciones de personajes decorativos (estilo divertido, dibujado a mano)
- Alternancia de secciones: cambios de fondo de blanco a blanco cálido (`#f6f5f4`)
- Sin bordes de sección duros — la separación proviene de los cambios de color de fondo y el espaciado

## 7. Comportamiento Responsivo

### Puntos de Interrupción
| Nombre | Ancho | Cambios Clave |
|------|-------|-------------|
| Móvil Pequeño | <400px | Columna única ajustada, relleno mínimo |
| Móvil | 400-600px | Móvil estándar, diseño apilado |
| Tableta Pequeña | 600-768px | Comienzan las cuadrículas de 2 columnas |
| Tableta | 768-1080px | Cuadrículas de tarjetas completas, relleno expandido |
| Escritorio Pequeño | 1080-1200px | Diseño de escritorio estándar |
| Escritorio | 1200-1440px | Diseño completo, ancho máximo de contenido |
| Escritorio Grande | >1440px | Centrado, márgenes generosos |

### Objetivos Táctiles
- Los botones usan un relleno cómodo (8px-16px vertical)
- Enlaces de navegación de 15px con espaciado adecuado
- Los distintivos tipo píldora tienen 8px de relleno horizontal para los objetivos de toque
- El interruptor del menú móvil utiliza el botón de hamburguesa estándar

### Estrategia de Colapso
- Hero: visualización de 64px -> escala a 40px -> 26px en móvil, mantiene el espaciado de letras proporcional
- Navegación: enlaces horizontales + CTA azul -> menú de hamburguesa
- Tarjetas de características: 3 columnas -> 2 columnas -> columna única apilada
- Capturas de pantalla del producto: mantienen la relación de aspecto con imágenes receptivas
- Logotipos de la barra de confianza: cuadrícula -> desplazamiento horizontal en móvil
- Pie de página: multicolumna -> columna única apilada
- Espaciado de sección: 80px+ -> 48px en móvil

### Comportamiento de Imagen
- Las capturas de pantalla del espacio de trabajo mantienen el borde susurro en todos los tamaños
- Las ilustraciones hero escalan proporcionalmente
- Las capturas de pantalla de productos usan imágenes receptivas con un radio de borde consistente
- Las secciones de blanco cálido de ancho completo mantienen el tratamiento de borde a borde

## 8. Accesibilidad y Estados

### Sistema de Enfoque
- Todos los elementos interactivos reciben indicadores de enfoque visibles
- Contorno de enfoque: `2px solid` con color de enfoque + nivel de sombra 200
- Navegación por pestañas compatible con todos los componentes interactivos
- Texto de alto contraste: casi negro sobre blanco excede WCAG AAA (relación >14:1)

### Estados Interactivos
- **Predeterminado**: Apariencia estándar con bordes susurro
- **Hover**: Cambio de color en el texto, `scale(1.05)` en botones, subrayado en enlaces
- **Activo/Presionado**: Transformación `scale(0.9)`, variante de fondo más oscura
- **Enfoque**: Anillo de contorno azul con refuerzo de sombra
- **Deshabilitado**: Texto gris cálido (`#a39e98`), opacidad reducida

### Contraste de Color
- Texto primario (rgba(0,0,0,0.95)) sobre blanco: relación ~18:1
- Texto secundario (#615d59) sobre blanco: relación ~5.5:1 (WCAG AA)
- CTA Azul (#0075de) sobre blanco: relación ~4.6:1 (WCAG AA para texto grande)
- Texto de distintivo (#097fe8) sobre fondo de distintivo (#f2f9ff): relación ~4.5:1 (WCAG AA para texto grande)

## 9. Guía de Prompts para Agentes

### Referencia Rápida de Colores
- CTA Primario: Azul Notion (`#0075de`)
- Fondo: Blanco Puro (`#ffffff`)
- Fondo Alternativo: Blanco Cálido (`#f6f5f4`)
- Texto de encabezado: Casi Negro (`rgba(0,0,0,0.95)`)
- Texto de cuerpo: Casi Negro (`rgba(0,0,0,0.95)`)
- Texto secundario: Gris Cálido 500 (`#615d59`)
- Texto atenuado: Gris Cálido 300 (`#a39e98`)
- Borde: `1px solid rgba(0,0,0,0.1)`
- Enlace: Azul Notion (`#0075de`)
- Anillo de enfoque: Azul de Enfoque (`#097fe8`)

### Ejemplos de Prompts de Componentes
- *"Crea una sección hero sobre fondo blanco. Titular a 64px NotionInter peso 700, interlineado 1.00, espaciado de letras -2.125px, color rgba(0,0,0,0.95). Subtítulo a 20px peso 600, interlineado 1.40, color #615d59. Botón CTA azul (#0075de, radio de 4px, relleno de 8px 16px, texto blanco) y botón fantasma (fondo transparente, texto casi negro, subrayado al pasar el ratón)."*
- *"Diseña una tarjeta: fondo blanco, borde 1px solid rgba(0,0,0,0.1), radio de 12px. Usa una pila de sombras: rgba(0,0,0,0.04) 0px 4px 18px, rgba(0,0,0,0.027) 0px 2.025px 7.85px, rgba(0,0,0,0.02) 0px 0.8px 2.93px, rgba(0,0,0,0.01) 0px 0.175px 1.04px. Título a 22px NotionInter peso 700, espaciado de letras -0.25px. Cuerpo a 16px peso 400, color #615d59."*
- *"Construye un distintivo tipo píldora: fondo #f2f9ff, texto #097fe8, radio de 9999px, relleno de 4px 8px, 12px NotionInter peso 600, espaciado de letras 0.125px."*
- *"Crea la navegación: cabecera blanca. NotionInter 15px peso 600 para enlaces, texto casi negro. CTA de píldora azul 'Get Notion free' alineado a la derecha (#0075de de fondo, texto blanco, radio de 4px)."*
- *"Diseña un diseño de secciones alternas: las secciones blancas alternan con secciones de blanco cálido (#f6f5f4). Cada sección tiene 64-80px de relleno vertical, ancho máximo de 1200px centrado. Encabezado de sección a 48px peso 700, interlineado 1.00, espaciado de letras -1.5px."*

### Guía de Iteración
1. Usa siempre neutrales cálidos — los grises de Notion tienen matices amarillo-marrones (#f6f5f4, #31302e, #615d59, #a39e98), nunca gris-azulado.
2. El espaciado de letras escala con el tamaño de la fuente: -2.125px a 64px, -1.875px a 54px, -0.625px a 26px, normal a 16px.
3. Cuatro pesos: 400 (leer), 500 (interactuar), 600 (enfatizar), 700 (anunciar).
4. Los bordes son susurros: 1px solid rgba(0,0,0,0.1) — nunca más pesados.
5. Las sombras usan 4-5 capas con opacidad individual que nunca excede el 0.05.
6. El fondo de sección blanco cálido (#f6f5f4) es esencial para el ritmo visual.
7. Distintivos tipo píldora (9999px) para estados/etiquetas, radio de 4px para botones y entradas.
8. El Azul Notion (#0075de) es el único color saturado en la UI central — úsalo con moderación para CTAs y enlaces.
