# Sistema de Diseño Inspirado en PlayStation

## 1. Tema Visual y Atmósfera

PlayStation.com se presenta como el brazo de marketing de una marca de electrónica de consumo premium que resulta que vende entretenimiento. La página está organizada como un **canal vertical de superficies alternas**: un encabezado y hero casi negros, una secuencia de paneles editoriales de color blanco papel en el centro, y un pie de página azul cobalto profundo que ancla toda la experiencia. Entre esos modos de superficie, el sitio se apoya fuertemente en la fotografía y en renders 3D de productos —la consola PS5, el arte de las portadas de juegos, los controladores DualSense— dejando que el hardware haga el trabajo emocional mientras que el "chrome" se mantiene contenido.

El movimiento tipográfico distintivo es **SST Light (peso 300) en tamaños grandes**. La familia personalizada SST de Sony se utiliza desde 22px hasta 54px en peso 300, lo que otorga a los titulares una calidad elegante y susurrada que se siente más cercana a un anuncio de relojes de lujo que a una tienda de juegos. Esa "autoridad silenciosa" es el polo opuesto al grito de Manuka de The Verge o la densidad de quiosco de Wired: PlayStation quiere que el tipo retroceda y el producto lidere. El cuerpo y la interfaz de usuario se apoyan en pesos 500–700, pero la voz de *visualización* es consistentemente delgada y tranquila.

El único lugar donde se rompe la contención es en la **interacción**. Cada botón principal tiene el mismo movimiento al pasar el ratón: el relleno cambia a un cian eléctrico `#1eaedb`, aparece un borde blanco de 2px, florece un anillo exterior azul PlayStation de 2px detrás de él, y todo el botón **escala 1.2×**. Esa combinación de estallido de color, borde, anillo y escala es un movimiento característico único de Sony entre las grandes marcas —una animación de "encendido" en miniatura que el sitio repite cientos de veces en una sola página.

**Características Clave:**
- Diseño de canal de tres superficies: hero casi negro, contenido blanco papel, pie de página azul cobalto — alternando, nunca mezclándose
- SST peso 300 en 22–54px para visualización — titulares de "autoridad silenciosa" que permiten que la fotografía del producto lidere
- Azul PlayStation `#0070cc` como el ancla de la marca; cian `#1eaedb` reservado exclusivamente para estados de hover/enfoque
- Cada elemento interactivo escala 1.2× al pasar el ratón — un movimiento de "encendido" característico único de PlayStation
- Botones tipo píldora con radio completo de 999px; arte de tarjetas en rectángulos redondeados de 12–24px
- Naranja comercial `#d53b00` utilizado exclusivamente para CTAs de la PlayStation Store / estados de compra
- Amplia cobertura de puntos de interrupción hasta 2120px — el sitio escala hasta contextos de navegación en televisores 4K

## 2. Paleta de Colores y Roles

### Primarios (Ancla de Marca)
- **Azul PlayStation** (`#0070cc`): El color ancla de la marca. Se usa en el pie de página principal, enlaces en línea, rellenos de botones principales en superficies oscuras y cada marcador "oficial". Trátalo como inamovible: es el color con el que más se asocia la marca en la memoria del consumidor.
- **Negro Consola** (`#000000`): Negro puro para el encabezado, fondos del hero y zonas de presentación de productos. PlayStation usa el negro para enmarcar el hardware de la misma manera que un museo usa el negro para enmarcar una escultura.

### Secundarios y Acentos
- **Cian PlayStation** (`#1eaedb`): El color de interacción. Se aplica ÚNICAMENTE a los estados de hover, enfoque y activo de botones y enlaces. Nunca aparece como fondo predeterminado o color de texto en reposo. Combínalo con un borde de 2px `#ffffff` y un anillo exterior de 2px `#0070cc` al pasar el ratón para el tratamiento completo característico.
- **Azul de Hover de Enlace** (`#1883fd`): La variante más brillante utilizada en hovers de enlaces de texto en línea. Distinto del cian: este es el color del enlace, el cian es el color del botón.
- **Azul de Enlace Oscuro** (`#0068bd`): El color del enlace en reposo en superficies claras —un primo ligeramente más saturado del azul de marca.

### Superficie y Fondo
- **Blanco Papel** (`#ffffff`): Lienzo de contenido principal para paneles editoriales entre el encabezado y el pie de página.
- **Niebla de Hielo** (`#f5f7fa`): El tope atmosférico del degradado de sección claro. Se usa sutilmente detrás de ciertos paneles para resaltarlos sobre el blanco puro.
- **Tinte Divisor** (`#f3f3f3`): El color tranquilo de la regla horizontal entre filas de contenido.
- **Negro de Encabezado** (`#000000`): Navegación superior y lienzo del hero —reservado para zonas centradas en el producto.
- **Negro de Sombra** (`#121314`): El ancla inicial del degradado de sección oscuro cuando un panel necesita profundidad atmosférica.
- **Niebla de Filtro** (`rgba(245, 247, 250, 0.3)`): Fondo translúcido utilizado detrás de las barras de filtro fijas —el único momento de "glassmorphism" en el sitio.

### Neutrales y Texto
- **Tinta de Visualización** (`#000000`): Titulares de visualización principales en superficies blancas.
- **Carbón Profundo** (`#1f1f1f`): Titulares del cuerpo y color de enlaces en reposo —ligeramente más suave que el negro puro para reducir la fatiga visual en bloques grandes.
- **Gris de Cuerpo** (`#6b6b6b`): Texto de cuerpo secundario y metadatos.
- **Gris Atenuado** (`#cccccc`): Etiquetas terciarias, estados deshabilitados.
- **Tinta de Marcador de Posición** (`rgba(0, 0, 0, 0.6)`): Texto de marcador de posición de formulario —60% negro, no un valor de gris separado.
- **Blanco Inverso** (`#ffffff`): Texto principal en superficies oscuras y azules.
- **Azul de Enlace Oscuro** (`#53b1ff`): El color del enlace en reposo en superficies oscuras/negras —una variante más ligera del Azul PlayStation para legibilidad sobre negro.

### Semánticos y Comercio
- **Naranja Comercial** (`#d53b00`): Reservado para CTAs de estado de compra de la PlayStation Store, avisos de precios y distintivos de "en oferta". El único color cálido en el sitio —úsalo con moderación y nunca fuera de un contexto comercial.
- **Naranja Comercial Activo** (`#aa2f00`): El estado presionado/activo de los botones comerciales.
- **Rojo de Advertencia** (`#c81b3a`): Errores de formulario y advertencias de acciones destructivas.
- **Lavado de Sombra 80** (`rgba(0, 0, 0, 0.8)`): El velo dramático utilizado detrás del texto del hero sobre fotografía de producto.
- **Lavado de Sombra 16** (`rgba(0, 0, 0, 0.16)`): Anillo de elevación de bajo peso en tarjetas.
- **Lavado de Sombra 08** (`rgba(0, 0, 0, 0.08)`): Elevación de tarjeta ultraligera —apenas visible pero separa los paneles blancos del fondo blanco.
- **Lavado de Sombra 06** (`rgba(0, 0, 0, 0.06)`): La sombra más ligera del sistema.

### Sistema de Degradados
PlayStation utiliza **dos degradados de sección** y nada más:
- **Degradado de Sección Claro**: de `#ffffff` → `#f5f7fa` —un lavado casi imperceptible que eleva silenciosamente un panel del lienzo.
- **Degradado de Sección Oscuro**: de `#121314` → `#000000` —un lavado vertical corto que da a los paneles hero una viñeta sutil sin introducir ningún cambio de tono.

Ambos degradados se utilizan **solo como fondos de sección**, nunca dentro de componentes. No hay botones con degradado, ni texto con degradado, ni halos brillantes. La marca es azul —no de azul a púrpura, ni de azul a cian.

## 3. Reglas de Tipografía

### Familia de Fuentes
- **SST** / **Playstation SST** (Sony, propiedad de) — alternativa: `Arial`, `Helvetica`. La tipografía global personalizada de Sony, diseñada por Toshi Omagari y Akira Kobayashi. Cubre pesos 300 / 500 / 600 / 700 en toda la página de inicio. El peso **300 en 22–54px** es la firma tipográfica de PlayStation.
- **SST (condensada / alternativa)** — alternativa: `helvetica`, `arial`. Una variante comprimida utilizada en un puñado de módulos de interfaz de usuario donde el ancho es importante.
- **Arial** — alternativa de utilidad para la rara variante de botón que se renderiza en sans de sistema.

### Jerarquía

| Rol | Fuente | Tamaño | Peso | Interlineado | Espaciado de Letra | Notas |
|---|---|---|---|---|---|---|
| Visualización Hero (XL) | SST | 54px / 3.38rem | 300 | 1.25 | -0.1px | El momento SST más grande de la página — titular de lujo de peso ligero |
| Visualización Hero (L) | SST | 44px / 2.75rem | 300 | 1.25 | 0.1px | Titulares hero secundarios |
| Visualización Grande | SST | 35px / 2.20rem | 300 | 1.25 | — | Titulares de paneles de características |
| Visualización Media | SST | 28px / 1.75rem | 300 | 1.25 | 0.1px | Encabezados de sección |
| Visualización Compacta | SST | 22px / 1.38rem | 300 | 1.25 | 0.1px | Títulos de módulos — todavía en peso ligero 300 |
| Subtitular Playstation SST | Playstation SST | 22.5px / 1.41rem | 400 | 1.30 | — | Subencabezado promocional |
| Encabezado UI Pequeño | SST | 18px / 1.13rem | 600 | 1.00 | — | Encabezados de UI ajustados |
| Botón / CTA | SST | 18px / 1.13rem | 500 | 1.25 | 0.4px | Etiqueta de botón principal |
| Botón / Enfatizado | SST | 18px / 1.13rem | 700 | 1.25 | 0.45px | CTAs de mayor énfasis (comprar, suscribirse) |
| Botón Serif | SST | 18px / 1.13rem | 600 | 1.50 | — | Etiqueta de botón secundario |
| Cuerpo Relajado | SST | 18px / 1.13rem | 400 | 1.50 | 0.1px | Cuerpo de lectura estándar |
| Enlace de Cuerpo | SST | 18px / 1.13rem | 400 | 1.50 | — | Texto de enlace en línea |
| Botón Compacto | SST | 14px / 0.88rem | 700 | 1.25 | 0.324px | Mini CTAs en tarjetas |
| Leyenda de Utilidad | SST | 14px / 0.88rem | 500 | 1.50 | — | Leyendas, etiquetas de tags |
| Cuerpo de Leyenda | SST | 14px / 0.88rem | 400 | 1.50 | — | Metadatos estándar |
| Leyenda Playstation Negrita | Playstation SST | 14px / 0.88rem | 700 | 1.40 | — | Leyenda enfatizada |
| Leyenda Playstation Media | Playstation SST | 14px / 0.88rem | 600 | 1.40 | — | Leyenda seminegrita |
| Botón Playstation | Playstation SST | 14.4px / 0.90rem | 700 | 1.00 | 0.144px | Botón de UI con interlineado ajustado |
| Pestaña Playstation | Playstation SST | 14px / 0.88rem | 400 | 1.10 | 0.14px | Etiqueta de pestaña/píldora |
| Leyenda Playstation Compacta | Playstation SST | 12.8px / 0.80rem | 400 | 1.10 | — | Leyenda de UI más pequeña |
| Micro Leyenda | SST | 12px / 0.75rem | 500 | 1.50 | — | Microtexto del pie de página, texto legal |
| Leyenda Compacta Negrita | SST | 12.06px / 0.75rem | 700 | 1.50 | — | Microtexto enfatizado |

### Principios
- **El peso 300 en tamaños grandes es la voz.** PlayStation es la única gran marca de consolas que utiliza una visualización de peso ligero para sus titulares hero. Resiste la tentación de "subir" el tipo de visualización a 500 o 700 —la tranquilidad es la personalidad.
- **Saltos de peso en la capa de UI.** Por debajo de 18px, el sistema cambia a 500–700 para mejorar la legibilidad. El degradado de peso de 300 (visualización) → 400 (cuerpo) → 500 (leyendas) → 700 (botones) constituye la jerarquía.
- **El espaciado de letras es apenas perceptible.** La mayoría de los valores son de 0.1–0.45px, ya sea positivos o ligeramente negativos. El `-0.1px` en el hero de 54px ajusta el tipo de visualización lo justo para que se lea como "diseñado" sin convertirse en una declaración tipográfica.
- **Dos variantes de SST.** "SST" y "Playstation SST" son funcionalmente la misma familia con conjuntos de métricas ligeramente diferentes (Playstation SST es más ajustada en tamaños pequeños). Trátalas como intercambiables para propósitos fuera de las licencias internas de Sony.
- **Sin mayúsculas sostenidas.** A diferencia de The Verge o Wired, PlayStation rara vez usa etiquetas en MAYÚSCULAS. Los kickers y tags se mantienen en mayúsculas y minúsculas (Title Case o Sentence Case) —otro movimiento de "autoridad silenciosa".
- **Sin serifas en ningún lugar.** Todo el sistema es sans. No hay contrapunto de voz de impresión.

## 4. Estilos de Componentes

### Botones

**Principal — Píldora Azul PlayStation**
- Fondo: `#0070cc` (Azul PlayStation)
- Texto: `#ffffff`, SST 18px / 500 / 0.4px de espaciado
- Borde: ninguno en reposo
- Radio de borde: `999px` — píldora completa
- Relleno (Padding): ~`12px 24px` (variable según la clase de tamaño)
- Contorno: `rgb(255, 255, 255) none 0px` en reposo
- **Hover (movimiento característico)**:
  - El fondo se llena de `#1eaedb` (Cian PlayStation)
  - El texto se mantiene en `#ffffff`
  - Aparece un borde de 2px `#ffffff`
  - Florece una sombra de anillo exterior de 2px `#0070cc` (`0 0 0 2px #0070cc`)
  - `transform: scale(1.2)` — el botón realmente crece un 20%
- Activo: `opacity: 0.6` — un oscurecimiento rápido para señalar la pulsación
- Enfoque: Igual que el hover, pero el anillo se convierte en una sombra de enfoque `rgb(0, 114, 206) 0px 0px 0px 2px`
- Transición: ~180ms ease en el fondo, transformación y sombra

**Secundario — Contorno Blanco sobre Oscuro**
- Fondo: `#ffffff`
- Texto: `#0172ce` (variante del Azul PlayStation)
- Borde: `2px outset #000000` — un borde `outset` genuino, algo extremadamente raro en el CSS moderno
- Radio: varía (a menudo `999px` o `36px`)
- Relleno: `16px 20px`
- Hover: mismo tratamiento característico de relleno cian + scale(1.2) + anillo
- Enfoque: mismo tratamiento de anillo

**Naranja Comercial**
- Fondo: `#d53b00` (Naranja Comercial)
- Texto: `#ffffff`, SST 18px / 700 / 0.45px de espaciado
- Radio de borde: `999px` — píldora
- Usado solo en CTAs de la PS Store / Comprar / Suscribirse a Plus
- Activo: el fondo se oscurece a `#aa2f00`
- Hover: sigue la regla de inversión cian como todos los demás botones (NO un hover específico de naranja)

**Fantasma Transparente**
- Fondo: transparente
- Texto: `#1f1f1f` (Carbón Profundo)
- Borde: `1px solid #dedede`
- Relleno: `0 10px` (ajustado, optimizado para navegación)
- Hover: relleno cian, texto blanco, borde blanco de 2px, escala(1.2)
- Activo: el texto cambia a `#0072ce`, opacidad 0.6

**Icono Circular**
- Fondo: `rgba(0, 0, 0, 0.2)` sobre fotografía; `#ffffff` en superficies claras
- Radio de borde: `100%` — círculo perfecto
- Usado para las flechas anterior/siguiente del carrusel y botones de compartir
- Hover: se aclara a `var(--color-role-backgrounds-primary-link-hover)` (aproximadamente `#e5e5e5` en claro)

**Mini CTA (Dentro de tarjeta)**
- SST 14px / 700 / 0.324px de espaciado
- Relleno ~8px 16px
- Radio: `999px`
- Usado dentro de tarjetas de juegos para mini CTAs de "Comprar ahora" / "Añadir al carrito"

### Tarjetas y Contenedores

**Tarjeta Hero (Destacado de Juego)**
- Fondo: fotografía/render — usualmente anclado en negro
- Radio de borde: `24px` o `19px` para tarjetas de características
- Relleno: 32–48px interior
- Sombra: `rgba(0, 0, 0, 0.8) 0px 5px 9px 0px` — una sombra paralela dramática que solo se usa cuando una tarjeta se superpone a la fotografía del hero
- Hover: transformación de escala sutil, aparece un contorno cian en el CTA principal

**Mosaico de Portada de Juego**
- Fondo: arte de la portada del juego, sin relleno
- Radio de borde: `12px` o `13px` (imágenes) / `19px` (marco de tarjeta)
- Sombra: `rgba(0, 0, 0, 0.08) 0px 5px 9px 0px` — elevación ligera
- Hover: el CTA principal de la tarjeta se ilumina en cian, la tarjeta misma puede escalar 1.02×
- Transición: 200ms ease en la transformación

**Panel de Contenido (Blanco)**
- Fondo: `#ffffff` o el degradado de sección claro `#ffffff → #f5f7fa`
- Borde: típicamente ninguno; separado de los vecinos por espaciado y sombras sutiles
- Radio: `12px`–`24px` dependiendo de la jerarquía del panel
- Sombra: `rgba(0, 0, 0, 0.06) 0px 5px 9px 0px` — la más ligera del sistema

**Tarjeta Oscura sobre Oscuro**
- Fondo: `rgba(0, 0, 0, 0.2)` sobre fotografía
- Radio de borde: `6px` (compacto) o `24px` (característica)
- Usado para incrustaciones de "kit de prensa" o "bloque de estadísticas" sobre el video del hero

### Entradas y Formularios
- **Predeterminado**: fondo `#ffffff`, borde `1px solid #cccccc`, radio de borde de `3px` (más ajustado que el resto del sistema — las entradas son el único lugar donde PlayStation se vuelve genuinamente compacto), texto SST 16px en `#1f1f1f`, marcador de posición `rgba(0, 0, 0, 0.6)`.
- **Enfoque**: anillo de enfoque de 2px `#0070cc` mediante `box-shadow: 0 0 0 2px #0070cc`. Sin cambio de color de borde: el anillo hace el trabajo.
- **Error**: el borde y el texto cambian a `#c81b3a` (Rojo de Advertencia), texto de error en línea debajo en el mismo rojo.
- **Transición**: ~180ms ease en el borde y la sombra.

### Navegación

- **Navegación superior**: franja negra (`#000000`) a sangre con el logotipo de PlayStation (blanco) alineado a la izquierda, enlaces de categoría centrados en SST 14–16px / 500, y un pequeño CTA de "Iniciar sesión" alineado a la derecha.
- **Hover en enlace de nav**: el color cambia de `#ffffff` a `#1883fd` (Azul de Hover de Enlace), sin subrayado.
- **Sección activa**: marcada por un subrayado sutil de 2px en `#0070cc`.
- **Móvil**: la navegación colapsa en un cajón de hamburguesa. Dentro del cajón, los enlaces se apilan verticalmente con espacios de 16px y relleno horizontal de 20px.
- **Comportamiento fijo**: la navegación se mantiene fija en la parte superior al desplazarse; cuando entra en una zona de superficie clara **no se invierte** —se mantiene con fondo negro en todo momento.

### Tratamiento de Imágenes

- **Relaciones de aspecto**: video/fotografía hero 16:9, renders de consola 1:1, arte de portada de juego 3:4, imágenes de estilo de vida 4:3.
- **Esquinas**: redondeadas a `12px`, `13px` o `24px` según el contexto de la tarjeta. Las portadas de juegos tienen `6–12px`, las imágenes hero tienen `24px`.
- **A sangre (Full-bleed)**: solo en el hero del encabezado y los banners promocionales del pie de página. Todo lo demás se sitúa dentro de una columna de contenido con relleno.
- **Sombra**: caída dramática `rgba(0, 0, 0, 0.8) 0 5px 9px 0` en heroes, ligera `rgba(0, 0, 0, 0.06) 0 5px 9px 0` en mosaicos de cuadrícula.
- **Hover**: la imagen se mantiene estática, el marco de la tarjeta y el CTA principal responden.
- **Carga diferida**: `loading="lazy"` en todo lo que esté por debajo del primer pantallazo, `eager` en el hero del encabezado.

### Píldora de Tienda de Juegos (Distintiva)
- Fondo: `#ffffff`
- Texto: `#000000`, SST 14px / 500
- Relleno: `14px 18px`
- Radio: `9999px` — píldora completa
- Una etiqueta de píldora neutral que se sitúa junto a las portadas de juegos para etiquetar la plataforma ("PS5", "PS4", "PSVR2"). Contraste blanco sobre oscuro.

## 5. Principios de Diseño (Layout)

### Sistema de Espaciado
- **Unidad base**: 8px.
- **Escala**: 1, 2, 3, 4.5, 5, 8, 9, 10, 12, 14, 15, 16, 18, 20, 21px.
- **Relleno de sección**: 48–96px vertical entre los paneles principales. Las transiciones de hero a contenido utilizan el extremo mayor.
- **Relleno de tarjeta**: 20–32px interior. Las tarjetas hero de características pueden expandirse a 48px.
- **Espaciado en línea**: 8–12px entre el titular y el subtítulo, 12–16px entre el subtítulo y el CTA.
- **Microescala**: Los valores 1/2/3/4.5/5/9/10/12 se utilizan para el relleno de píldoras, el espaciado de leyendas y los desplazamientos de bordes, no para el ritmo editorial.

### Cuadrícula y Contenedor
- **Ancho máximo**: ~1920px (se detectaron puntos de interrupción hasta 2120px). Los límites del contenedor suelen estar alrededor de `1280–1920px` dependiendo del panel.
- **Patrones de columnas**: Cuadrícula receptiva de 12 columnas que se resuelve en filas de mosaicos de juegos de 3/4/6 columnas según la jerarquía. Las zonas hero a menudo abarcan 12 columnas; los mosaicos destacados se sitúan en configuraciones de 6+3+3 o 4+4+4.
- **Relleno exterior**: 16px móvil → 48px tableta → 64–96px escritorio.
- **Canales (Gutters)**: 16–24px entre columnas, más ajustados (8–12px) dentro de los grupos de mosaicos.

### Filosofía del Espacio en Blanco
PlayStation trata el espacio en blanco como una marca de lujo trata la iluminación de sus tiendas: como una señal premium. Hay notablemente más espacio para respirar verticalmente entre módulos que en cualquier otro sitio de venta importante, y los paneles editoriales blancos a menudo contienen solo un titular + una imagen + un CTA con un relleno a escala hero. El efecto es un "ritmo de galería" donde cada producto obtiene su propia habitación en lugar de competir en una cuadrícula de miniaturas.

### Escala de Radio de Borde
- **2px** — botones de banner de cookies y pequeña interfaz administrativa
- **3px** — entradas de formulario, paneles de pestañas (más ajustados que todo lo demás —una señal de "interfaz funcional" deliberada)
- **6px** — botones compactos e imágenes en línea
- **12px** — imágenes estándar de portadas de juegos e imágenes de contenido
- **13px** — ciertos envoltorios de figuras (un desplazamiento de 1px desde 12px para anidamiento)
- **19px** — tarjetas de características
- **20px** — tramos de etiquetas en línea
- **24px** — tarjetas hero, marcos de características principales
- **36px** — navegación de píldora completa y variantes de botones secundarios
- **48px** — botones de características grandes
- **999px / 100%** — botones principales de píldora completa y botones de iconos circulares

Once valores de radio discretos: uno de los sistemas de radio más ricos de cualquier sitio en este catálogo. La gama existe porque PlayStation utiliza deliberadamente diferentes radios para diferentes *jerarquías*: 3px para utilidad, 12px para medios, 24px para características, 999px para CTAs.

## 6. Profundidad y Elevación

| Nivel | Tratamiento | Uso |
|---|---|---|
| 0 | Sin sombra | Contenido predeterminado sobre `#ffffff` |
| 1 | `rgba(0, 0, 0, 0.06) 0 5px 9px 0` | Elevación de panel editorial muy ligera |
| 2 | `rgba(0, 0, 0, 0.08) 0 5px 9px 0` | Elevación estándar de mosaico de cuadrícula |
| 3 | `rgba(0, 0, 0, 0.16) 0 5px 9px 0` | Tarjeta enfatizada (hover o activo) |
| 4 | `rgba(0, 0, 0, 0.8) 0 5px 9px 0` | Sombra superpuesta del hero — caída dramática usada sobre fotografía |
| 5 | `0 0 0 2px #0070cc` (anillo de enfoque) | Estado de enfoque de botón principal |
| 6 | `0 0 0 2px #000000` (anillo de hover) | Anillo de hover de botón secundario |
| 7 | Degradado de sección `#121314 → #000000` | Profundidad atmosférica en paneles hero oscuros |

La filosofía de profundidad de PlayStation es **estratificada pero contenida**. La escala de sombras va de 0.06 a 0.16 para los estados normales, luego salta a 0.8 para las caídas del hero —no hay un término medio de 0.2, 0.3 o 0.4. El efecto es que la mayor parte de la página se siente casi plana, pero cuando una tarjeta hero necesita flotar sobre la fotografía, realmente *flota*. La elevación es o un susurro o un grito, nunca un murmullo.

### Profundidad Decorativa
- **Degradados de sección** (oscuro y claro, ambos descritos arriba) — usados solo como fondos de sección.
- **Anillos de enfoque/hover** a 2px, siempre azules o cian según el estado.
- **Sin brillos, desenfoques o efectos atmosféricos** más allá de los dos degradados de sección.
- **Sin botones ni texto con degradado** —el sistema visual consiste en bloques de color sólido en todas partes, excepto en las transiciones de sección.

## 7. Qué hacer y Qué no hacer

### Hacer
- **Hacer**: usar el Azul PlayStation (`#0070cc`) como el relleno del CTA principal y el ancla del pie de página. Es el color ancla de la marca.
- **Hacer**: usar el peso 300 de SST para cada titular de visualización de 22px y superior. El titular de peso ligero es la voz.
- **Hacer**: aplicar el tratamiento característico de hover a cada botón principal: relleno cian + borde blanco de 2px + anillo exterior azul de 2px + `scale(1.2)`.
- **Hacer**: usar el radio de píldora completa (`999px`) en botones principales y comerciales.
- **Hacer**: reservar el Cian PlayStation (`#1eaedb`) exclusivamente para los estados de hover, enfoque y activo; nunca como fondo en reposo.
- **Hacer**: usar el Naranja Comercial (`#d53b00`) solo en CTAs de la PlayStation Store / compra y avisos de precios.
- **Hacer**: alternar paneles hero oscuros con paneles de contenido blancos y anclar con un pie de página azul profundo —el diseño de canal de tres superficies constituye el ritmo de la página.
- **Hacer**: usar sombras de caída hero dramáticas `rgba(0, 0, 0, 0.8)` cuando una tarjeta se superpone a la fotografía del producto.
- **Hacer**: mantener la navegación superior en negro en cada posición de desplazamiento; no se invierte a blanco sobre paneles claros.

### No hacer
- **No hacer**: poner en negrita los titulares de visualización. El peso 300 en 22–54px es la voz de PlayStation. El tipo de visualización de peso 700 se lee como "otro vendedor de juegos".
- **No hacer**: usar etiquetas o kickers en MAYÚSCULAS sostenidas. PlayStation rara vez usa mayúsculas —es una marca de autoridad silenciosa, no una de cinta de advertencia.
- **No hacer**: usar botones, texto o fondos con degradado fuera de los dos degradados de sección declarados.
- **No hacer**: introducir colores cálidos fuera del Naranja Comercial. No uses CTAs rojos, ni resaltados amarillos, ni píldoras de éxito verdes.
- **No hacer**: usar esquinas cuadradas en botones o medios. El sistema tiene once radios —elige uno, pero nunca el `0`.
- **No hacer**: omitir el movimiento de hover `scale(1.2)` en los botones principales. La escala de elevación es una firma de interacción de marca.
- **No hacer**: usar tipos de letra con serifa. El sistema es 100% SST sans.
- **No hacer**: permitir que el cian `#1eaedb` aparezca como color de texto o fondo en reposo. Solo existe en movimiento.
- **No hacer**: diseñar paneles que compitan por la atención. El ritmo de espacio en blanco de PlayStation otorga a cada módulo su propia "habitación de galería".

## 8. Comportamiento Responsivo

### Puntos de Interrupción

| Nombre | Ancho | Cambios Clave |
|---|---|---|
| Móvil Pequeño | <400px | Columna única, navegación colapsa a hamburguesa, hero SST escala a ~28px |
| Móvil | 400–599px | Columna única, mosaicos se apilan a ancho completo, el relleno se abre a 16px |
| Móvil Grande | 600–767px | Sigue siendo columna única pero con opción de mosaico de 2 columnas en módulos selectos |
| Tableta Retrato | 768–1023px | Cuadrícula de juegos de 2 columnas, navegación aún condensada |
| Tableta Paisaje | 1024–1279px | Cuadrícula de 3–4 columnas, navegación completa restaurada |
| Escritorio | 1280–1599px | Cuadrícula editorial completa, escala máxima de visualización hero (44–54px) |
| Escritorio Grande | 1600–1919px | El contenedor se limita a 1600px, los márgenes se expanden |
| 4K / Pantalla Grande | ≥1920px | El contenedor se expande a 1920px máx., el contenido hero escala para coincidir con la distancia de visualización de la TV |
| Ultraancho | ≥2120px | Punto de interrupción extremo —la página se mantiene anclada, los márgenes exteriores absorben el ancho extra |

El barrido detectó 30 puntos de interrupción entre 320px y 2120px —un rango responsivo inusualmente amplio. PlayStation se ajusta específicamente para **contextos de pantalla grande** (1920–2120px) porque los propietarios de PS5 frecuentemente navegan por el sitio en televisores a través del navegador de la consola o mediante el envío a la TV desde un teléfono. La mayoría de los sitios de venta dejan de ajustarse a los 1440px; PlayStation sigue ajustándose hasta el 4K.

### Objetivos Táctiles
- Los botones de píldora principales miden ~48–56px de alto (texto SST 18px + relleno vertical de ~12–16px) —cumpliendo cómodamente con WCAG AAA.
- Los enlaces de navegación son más pequeños (~32–40px de alto) en escritorio; en móvil se expanden a más de 48px dentro del cajón.
- Los botones de iconos circulares miden 40–48px —aptos para el tacto.

### Estrategia de Colapso
- **Navegación**: nav completa → condensada → cajón de hamburguesa a medida que la ventana gráfica se estrecha. El logotipo se mantiene fijo a la izquierda; el CTA se mantiene fijo a la derecha.
- **Cuadrícula**: 6 col → 4 col → 3 col → 2 col → 1 col. Las tarjetas de mosaicos de juegos se reorganizan sin recortar el arte de la portada.
- **Espaciado**: el relleno de sección se ajusta de 96px → 64px → 48px → 32px → 24px a medida que la ventana gráfica se estrecha.
- **Tipografía**: el hero SST escala de 54px → 44px → 35px → 28px → 22px. El peso ligero 300 se preserva en cada tamaño.
- **Fotografía hero**: cambio de dirección de arte: el escritorio usa recortes anchos 16:9, el móvil usa recortes 4:3 o 1:1 con el producto centrado.

### Comportamiento de Imagen
- Ráster receptivo (`srcset` + `<picture>` con dirección de arte), relaciones de aspecto preservadas por punto de interrupción.
- Listo para 4K: el sitio sirve imágenes de alta densidad a partir de 1920px para evitar el escalado en la navegación por TV.
- `loading="lazy"` en todo lo que esté por debajo del primer pantallazo; el hero es `eager` con una pista de precarga.

## 9. Guía de Prompts para Agentes

### Referencia Rápida de Colores
- **CTA Principal**: "Azul PlayStation (`#0070cc`)"
- **Acento de Hover / Enfoque**: "Cian PlayStation (`#1eaedb`)"
- **Fondo (Superficie Blanca)**: "Blanco Papel (`#ffffff`)"
- **Fondo (Superficie Oscura)**: "Negro Consola (`#000000`)"
- **Texto de Encabezado sobre Blanco**: "Tinta de Visualización (`#000000`)"
- **Texto de Cuerpo sobre Blanco**: "Carbón Profundo (`#1f1f1f`)"
- **Texto de Cuerpo sobre Negro**: "Blanco Inverso (`#ffffff`)"
- **Acento de Comercio / Compra**: "Naranja Comercial (`#d53b00`)"
- **Ancla del Pie de Página**: "Azul PlayStation (`#0070cc`)"

### Ejemplos de Prompts de Componentes
1. *"Crea un botón CTA principal con un relleno Azul PlayStation `#0070cc`, texto blanco en SST 18px / 500 / 0.4px de espaciado, radio de borde de 999px, relleno de 12px × 24px. Al pasar el ratón, el fondo cambia a Cian PlayStation `#1eaedb`, aparece un borde `#ffffff` de 2px, florece un anillo exterior `#0070cc` de 2px mediante box-shadow y todo el botón escala 1.2× —todo en una transición ease de 180ms."*
2. *"Diseña un panel hero sobre un lienzo Negro Consola `#000000` con un titular de 54px SST peso 300 en `#ffffff` con -0.1px de espaciado de letras y 1.25 de interlineado. Coloca un único CTA principal debajo con el tratamiento estándar de hover de PlayStation. Sin etiquetas en MAYÚSCULAS sostenidas en ningún lugar."*
3. *"Construye un mosaico de portada de juego: imagen con relación de aspecto 3:4 con radio de borde de 12px, sombra de caída ligera `rgba(0, 0, 0, 0.08) 0 5px 9px 0`, un título SST 700 de 14px debajo, una etiqueta de plataforma SST 500 de 12px y un mini CTA principal de 14px / 700 / 0.324px de espaciado en Azul PlayStation."*
4. *"Crea un botón de píldora comercial para una compra en la PlayStation Store: relleno Naranja Comercial `#d53b00`, texto `#ffffff` en SST 18px / 700 / 0.45px de espaciado, radio de 999px, relleno de 12px × 28px. El estado activo se oscurece a `#aa2f00`. El hover sigue la regla estándar de inversión cian con escala 1.2×."*
5. *"Diseña un panel de contenido blanco entre secciones hero oscuras: fondo `#ffffff` con el degradado sutil de sección claro `#ffffff → #f5f7fa`, radio de borde de 24px, relleno interior de 48px, elevación ligera `rgba(0, 0, 0, 0.06) 0 5px 9px 0`, un titular de 35px SST 300, un párrafo de cuerpo de 18px y un único CTA principal."*

### Guía de Iteración
Al refinar pantallas existentes generadas con este sistema de diseño:
1. **Audita el peso de visualización.** Cada titular de 22px o más debe ser SST peso 300. Si ves pesos 500 o 700 a escala hero, has perdido la voz de PlayStation.
2. **Audita el tratamiento de hover.** Cada botón principal debe escalar 1.2× al pasar el ratón con la combinación de relleno cian + borde blanco + anillo azul. Si falta alguno de esos cuatro elementos, la firma de interacción se rompe.
3. **Audita las esquinas.** Cada contenedor y botón debe aterrizar en 2, 3, 6, 12, 13, 19, 20, 24, 36, 48 o 999px / 100%. Las esquinas cuadradas rompen la voz.
4. **Audita la dispersión del color.** Solo el Azul PlayStation (`#0070cc`), el Cian (`#1eaedb`), el Naranja Comercial (`#d53b00`) y los grises/negros/blancos declarados deben aparecer en el "chrome". Si ves cualquier otro tono, corrígelo.
5. **Audita la alternancia de superficies.** La página debe alternar hero oscuro → contenido blanco → hero oscuro → contenido blanco → pie de página azul. Si dos paneles de la misma superficie son adyacentes, inserta una transición.
6. **Audita el uso de mayúsculas.** Solo Sentence Case y Title Case. Sin etiquetas, botones o kickers en MAYÚSCULAS sostenidas. Si ves mayúsculas sostenidas, conviértelas.
7. **Audita el peso de las sombras.** La opacidad de la sombra debe aterrizar en 0.06 / 0.08 / 0.16 / 0.8 —nada intermedio. Si ves sombras paralelas de 0.1, 0.2, 0.3 o 0.5, corrígelas al nivel declarado más cercano.
8. **Audita el espacio en blanco.** Si dos módulos se sienten "competitivos" (luchando por la atención), añade 48–96px de espacio vertical para respirar. El ritmo de galería de PlayStation no es negociable.
