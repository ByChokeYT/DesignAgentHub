# Sistema de Diseño Inspirado en Spotify

## 1. Tema Visual y Atmósfera

La interfaz web de Spotify es un reproductor de música oscuro e inmersivo que envuelve a los oyentes en un capullo casi negro (`#121212`, `#181818`, `#1f1f1f`) donde el arte del álbum y el contenido se convierten en la fuente principal de color. La filosofía de diseño es "oscuridad centrada en el contenido": la interfaz de usuario retrocede a la sombra para que la música, los podcasts y las listas de reproducción puedan brillar. Cada superficie es un tono de carbón, creando un ambiente similar al de un teatro donde el único color real proviene del icónico Verde Spotify (`#1ed760`) y del propio arte del álbum.

La tipografía utiliza SpotifyMixUI y SpotifyMixUITitle, fuentes patentadas de la familia CircularSp (Circular de Lineto, personalizada para Spotify) con una extensa pila de fuentes de reserva que incluye árabe, hebreo, cirílico, griego, devanagari y fuentes CJK, reflejando el alcance global de Spotify. El sistema tipográfico es compacto y funcional: 700 (negrita) para énfasis y navegación, 600 (seminegrita) para énfasis secundario y 400 (regular) para el cuerpo. Los botones usan mayúsculas con un espaciado de letras positivo (1.4px–2px) para lograr una calidad sistemática similar a la de una etiqueta.

Lo que distingue a Spotify es su geometría de píldoras y círculos. Los botones principales utilizan un radio de 500px–9999px (píldora completa), los botones de reproducción circulares usan un radio del 50% y las entradas de búsqueda son píldoras de 500px. Combinado con sombras pesadas (`rgba(0,0,0,0.5) 0px 8px 24px`) en elementos elevados y una combinación única de borde interior y sombra (`rgb(18,18,18) 0px 1px 0px, rgb(124,124,124) 0px 0px 0px 1px inset`), el resultado es una interfaz que se siente como un dispositivo de audio premium: táctil, redondeada y diseñada para el tacto.

**Características Clave:**
- Tema oscuro inmersivo casi negro (`#121212`–`#1f1f1f`) — la interfaz de usuario desaparece detrás del contenido.
- Verde Spotify (`#1ed760`) como acento singular de la marca — nunca decorativo, siempre funcional.
- Familia de fuentes SpotifyMixUI/CircularSp con soporte de escritura global.
- Botones de píldora (500px–9999px) y controles circulares (50%) — redondeados, optimizados para el tacto.
- Etiquetas de botones en mayúsculas con espaciado de letras amplio (1.4px–2px).
- Sombras pesadas en elementos elevados (`rgba(0,0,0,0.5) 0px 8px 24px`).
- Colores semánticos: rojo negativo (`#f3727f`), naranja de advertencia (`#ffa42b`), azul de anuncio (`#539df5`).
- El arte del álbum como fuente de color principal — la interfaz de usuario es acromática por diseño.

## 2. Paleta de Colores y Roles

### Marca Principal
- **Verde Spotify** (`#1ed760`): Acento principal de la marca — botones de reproducción, estados activos, CTAs.
- **Casi Negro** (`#121212`): Superficie de fondo más profunda.
- **Superficie Oscura** (`#181818`): Tarjetas, contenedores, superficies elevadas.
- **Oscuro Medio** (`#1f1f1f`): Fondos de botones, superficies interactivas.

### Texto
- **Blanco** (`#ffffff`): `--text-base`, texto principal.
- **Plata** (`#b3b3b3`): Texto secundario, etiquetas atenuadas, navegación inactiva.
- **Casi Blanco** (`#cbcbcb`): Texto secundario ligeramente más brillante.
- **Claro** (`#fdfdfd`): Blanco casi puro para el máximo énfasis.

### Semántico
- **Rojo Negativo** (`#f3727f`): `--text-negative`, estados de error.
- **Naranja de Advertencia** (`#ffa42b`): `--text-warning`, estados de advertencia.
- **Azul de Anuncio** (`#539df5`): `--text-announcement`, estados de información.

### Superficie y Borde
- **Tarjeta Oscura** (`#252525`): Superficie de tarjeta elevada.
- **Tarjeta Media** (`#272727`): Superficie de tarjeta alternativa.
- **Gris de Borde** (`#4d4d4d`): Bordes de botones sobre oscuro.
- **Borde Claro** (`#7c7c7c`): Bordes de botones con contorno, enlaces atenuados.
- **Separador** (`#b3b3b3`): Líneas divisorias.
- **Superficie Clara** (`#eeeeee`): Botones de modo claro (raro).
- **Borde Verde Spotify** (`#1db954`): Variante de borde con acento verde.

### Sombras
- **Pesada** (`rgba(0,0,0,0.5) 0px 8px 24px`): Diálogos, menús, paneles elevados.
- **Media** (`rgba(0,0,0,0.3) 0px 8px 8px`): Tarjetas, menús desplegables.
- **Borde Interior** (`rgb(18,18,18) 0px 1px 0px, rgb(124,124,124) 0px 0px 0px 1px inset`): Combinación de borde y sombra para entradas.

## 3. Reglas de Tipografía

### Familias de Fuentes
- **Título**: `SpotifyMixUITitle`, alternativas: `CircularSp-Arab, CircularSp-Hebr, CircularSp-Cyrl, CircularSp-Grek, CircularSp-Deva, Helvetica Neue, helvetica, arial, Hiragino Sans, Hiragino Kaku Gothic ProN, Meiryo, MS Gothic`.
- **UI / Cuerpo**: `SpotifyMixUI`, misma pila de alternativas.

### Jerarquía

| Rol | Fuente | Tamaño | Peso | Interlineado | Espaciado de Letra | Notas |
|------|------|------|--------|-------------|----------------|-------|
| Título de Sección | SpotifyMixUITitle | 24px (1.50rem) | 700 | normal | normal | Peso de título en negrita |
| Encabezado de Características | SpotifyMixUI | 18px (1.13rem) | 600 | 1.30 (ajustado) | normal | Cabeceras de sección en seminegrita |
| Cuerpo en Negrita | SpotifyMixUI | 16px (1.00rem) | 700 | normal | normal | Texto enfatizado |
| Cuerpo | SpotifyMixUI | 16px (1.00rem) | 400 | normal | normal | Cuerpo estándar |
| Botón en Mayúsculas | SpotifyMixUI | 14px (0.88rem) | 600–700 | 1.00 (ajustado) | 1.4px–2px | `text-transform: uppercase` |
| Botón | SpotifyMixUI | 14px (0.88rem) | 700 | normal | 0.14px | Botón estándar |
| Enlace de Nav en Negrita | SpotifyMixUI | 14px (0.88rem) | 700 | normal | normal | Navegación |
| Enlace de Nav | SpotifyMixUI | 14px (0.88rem) | 400 | normal | normal | Nav inactiva |
| Leyenda en Negrita | SpotifyMixUI | 14px (0.88rem) | 700 | 1.50–1.54 | normal | Metadatos en negrita |
| Leyenda | SpotifyMixUI | 14px (0.88rem) | 400 | normal | normal | Metadatos |
| Negrita Pequeña | SpotifyMixUI | 12px (0.75rem) | 700 | 1.50 | normal | Etiquetas, conteos |
| Pequeña | SpotifyMixUI | 12px (0.75rem) | 400 | normal | normal | Letra pequeña |
| Distintivo | SpotifyMixUI | 10.5px (0.66rem) | 600 | 1.33 | normal | `text-transform: capitalize` |
| Micro | SpotifyMixUI | 10px (0.63rem) | 400 | normal | normal | Texto más pequeño |

### Principios
- **Binario negrita/regular**: La mayor parte del texto es 700 (negrita) o 400 (regular), con el 600 usado con moderación. Esto crea una jerarquía visual clara a través del contraste de peso en lugar de la variación de tamaño.
- **Botones en mayúsculas como sistema**: Las etiquetas de los botones usan mayúsculas + espaciado de letras amplio (1.4px–2px), creando una voz de "etiqueta" sistemática distinta del texto del contenido.
- **Tamaño compacto**: El rango es de 10px a 24px, más estrecho que en la mayoría de los sistemas. La tipografía de Spotify es compacta y funcional, diseñada para escanear listas de reproducción, no para leer artículos.
- **Soporte de escritura global**: La extensa pila de fuentes de reserva (árabe, hebreo, cirílico, griego, devanagari, CJK) refleja el alcance de Spotify en más de 180 mercados.

## 4. Estilos de Componentes

### Botones

**Píldora Oscura**
- Fondo: `#1f1f1f`
- Texto: `#ffffff` o `#b3b3b3`
- Relleno: 8px 16px
- Radio: 9999px (píldora completa)
- Uso: Píldoras de navegación, acciones secundarias

**Píldora Oscura Grande**
- Fondo: `#181818`
- Texto: `#ffffff`
- Relleno: 0px 43px
- Radio: 500px
- Uso: Botones de navegación principales de la aplicación

**Píldora Clara**
- Fondo: `#eeeeee`
- Texto: `#181818`
- Radio: 500px
- Uso: CTAs de modo claro (consentimiento de cookies, marketing)

**Píldora con Contorno**
- Fondo: transparente
- Texto: `#ffffff`
- Borde: `1px solid #7c7c7c`
- Relleno: 4px 16px 4px 36px (asimétrico para icono)
- Radio: 9999px
- Uso: Botones de seguir, acciones secundarias

**Reproducción Circular**
- Fondo: `#1f1f1f`
- Texto: `#ffffff`
- Relleno: 12px
- Radio: 50% (círculo)
- Uso: Controles de reproducción/pausa

### Tarjetas y Contenedores
- Fondo: `#181818` o `#1f1f1f`
- Radio: 6px–8px
- Sin bordes visibles en la mayoría de las tarjetas
- Hover: ligero aclaramiento del fondo
- Sombra: `rgba(0,0,0,0.3) 0px 8px 8px` en elementos elevados

### Entradas (Inputs)
- Entrada de búsqueda: fondo `#1f1f1f`, texto `#ffffff`
- Radio: 500px (píldora)
- Relleno: 12px 96px 12px 48px (considerando el icono)
- Enfoque: el borde se vuelve `#000000`, contorno `1px solid`

### Navegación
- Barra lateral oscura con SpotifyMixUI 14px peso 700 para activos, 400 para inactivos
- Color atenuado `#b3b3b3` para elementos inactivos, `#ffffff` para activos
- Botones de icono circulares (radio del 50%)
- Logotipo de Spotify arriba a la izquierda en verde

## 5. Principios de Diseño (Layout)

### Sistema de Espaciado
- Unidad base: 8px
- Escala: 1px, 2px, 3px, 4px, 5px, 6px, 8px, 10px, 12px, 14px, 15px, 16px, 20px

### Cuadrícula y Contenedor
- Barra lateral (fija) + área de contenido principal
- Tarjetas de álbum/lista de reproducción basadas en cuadrícula
- Barra de reproducción actual de ancho completo en la parte inferior
- El área de contenido receptiva llena el espacio restante

### Filosofía del Espacio en Blanco
- **Compresión oscura**: Spotify empaqueta el contenido de forma densa: las cuadrículas de listas de reproducción, las listas de pistas y la navegación están muy juntas. El fondo oscuro proporciona un descanso visual entre los elementos sin necesidad de grandes espacios.
- **Densidad de contenido sobre el espacio para respirar**: Esta es una aplicación, no un sitio de marketing. Cada píxel sirve a la experiencia de escucha.

### Escala de Radio de Borde
- Mínimo (2px): Distintivos, etiquetas explícitas
- Sutil (4px): Entradas, elementos pequeños
- Estándar (6px): Contenedores de arte de álbum, tarjetas
- Cómodo (8px): Secciones, diálogos
- Medio (10px–20px): Paneles, elementos superpuestos
- Grande (100px): Botones de píldora grandes
- Píldora (500px): Botones principales, entrada de búsqueda
- Píldora Completa (9999px): Píldoras de navegación, búsqueda
- Círculo (50%): Botones de reproducción, avatares, iconos

## 6. Profundidad y Elevación

| Nivel | Tratamiento | Uso |
|-------|-----------|-----|
| Base (Nivel 0) | Fondo `#121212` | Capa más profunda, fondo de página |
| Superficie (Nivel 1) | `#181818` o `#1f1f1f` | Tarjetas, barra lateral, contenedores |
| Elevado (Nivel 2) | `rgba(0,0,0,0.3) 0px 8px 8px` | Menús desplegables, tarjetas en hover |
| Diálogo (Nivel 3) | `rgba(0,0,0,0.5) 0px 8px 24px` | Modales, superposiciones, menús |
| Interior (Borde) | `rgb(18,18,18) 0px 1px 0px, rgb(124,124,124) 0px 0px 0px 1px inset` | Bordes de entradas |

**Filosofía de Sombras**: Spotify utiliza sombras notablemente pesadas para ser una aplicación de tema oscuro. La sombra de opacidad 0.5 con desenfoque de 24px crea un efecto dramático de "flotando en la oscuridad" para diálogos y menús, mientras que la opacidad 0.3 a 8px de desenfoque proporciona una elevación de tarjeta más sutil. La combinación única de borde interior y sombra en las entradas crea una calidad táctil y hundida.

## 7. Qué hacer y Qué no hacer

### Hacer
- **Hacer**: usar fondos casi negros (`#121212`–`#1f1f1f`) — profundidad a través de la variación de tonos.
- **Hacer**: aplicar el Verde Spotify (`#1ed760`) solo para controles de reproducción, estados activos y CTAs principales.
- **Hacer**: usar forma de píldora (500px–9999px) para todos los botones — circular (50%) para controles de reproducción.
- **Hacer**: aplicar mayúsculas + espaciado de letras amplio (1.4px–2px) en las etiquetas de los botones.
- **Hacer**: mantener la tipografía compacta (rango de 10px–24px) — esta es una aplicación, no una revista.
- **Hacer**: usar sombras pesadas (`opacidad 0.3–0.5`) para elementos elevados sobre fondos oscuros.
- **Hacer**: dejar que el arte del álbum proporcione el color — la interfaz de usuario en sí es acromática.

### No hacer
- **No hacer**: no uses el Verde Spotify de forma decorativa o en fondos — es solo funcional.
- **No hacer**: no uses fondos claros para las superficies principales — la inmersión oscura es fundamental.
- **No hacer**: no omitas la geometría de píldora/círculo en los botones — los botones cuadrados rompen la identidad.
- **No hacer**: no uses sombras delgadas o sutiles — en fondos oscuros, las sombras deben ser pesadas para ser visibles.
- **No hacer**: no añadas colores de marca adicionales — el verde + grises acromáticos es la paleta completa.
- **No hacer**: no uses interlineados relajados — la tipografía de Spotify es compacta y densa.
- **No hacer**: no expongas bordes grises puros — usa bordes basados en sombras o interiores en su lugar.

## 2. Comportamiento Responsivo

### Puntos de Interrupción
| Nombre | Ancho | Cambios Clave |
|------|-------|-------------|
| Móvil Pequeño | <425px | Diseño móvil compacto |
| Móvil | 425–576px | Móvil estándar |
| Tableta | 576–768px | Cuadrícula de 2 columnas |
| Tableta Grande | 768–896px | Diseño expandido |
| Escritorio Pequeño | 896–1024px | Barra lateral visible |
| Escritorio | 1024–1280px | Diseño de escritorio completo |
| Escritorio Grande | >1280px | Cuadrícula expandida |

### Estrategia de Colapso
- Barra lateral: completa → colapsada → oculta.
- Cuadrícula de álbumes: 5 columnas → 3 → 2 → 1.
- Barra de reproducción actual: se mantiene en todos los tamaños.
- Búsqueda: se mantiene la entrada de píldora, el ancho se ajusta.
- Navegación: barra lateral → barra inferior en móvil.

## 9. Guía de Prompts para Agentes

### Referencia Rápida de Colores
- Fondo: Casi Negro (`#121212`)
- Superficie: Tarjeta Oscura (`#181818`)
- Texto: Blanco (`#ffffff`)
- Texto secundario: Plata (`#b3b3b3`)
- Acento: Verde Spotify (`#1ed760`)
- Borde: `#4d4d4d`
- Error: Rojo Negativo (`#f3727f`)

### Ejemplos de Prompts de Componentes
- *"Crea una tarjeta oscura: fondo #181818, radio de 8px. Título en 16px SpotifyMixUI peso 700, texto blanco. Subtítulo en 14px peso 400, #b3b3b3. Sombra rgba(0,0,0,0.3) 0px 8px 8px al pasar el ratón."*
- *"Diseña un botón de píldora: fondo #1f1f1f, texto blanco, radio de 9999px, relleno de 8px 16px. 14px SpotifyMixUI peso 700, mayúsculas, espaciado de letras 1.4px."*
- *"Construye un botón de reproducción circular: fondo Verde Spotify (#1ed760), icono #000000, radio del 50%, relleno de 12px."*
- *"Crea una entrada de búsqueda: fondo #1f1f1f, texto blanco, radio de 500px, relleno de 12px 48px. Borde interior: rgb(124,124,124) 0px 0px 0px 1px inset."*
- *"Diseña la barra lateral de navegación: fondo #121212. Elementos activos: 14px peso 700, blanco. Inactivos: 14px peso 400, #b3b3b3."*

### Guía de Iteración
1. Empieza con #121212 — todo vive en una oscuridad casi negra.
2. Verde Spotify solo para resaltados funcionales (reproducir, activo, CTA).
3. Todo en píldora — 500px para lo grande, 9999px para lo pequeño, 50% para lo circular.
4. Mayúsculas + tracking amplio en botones — la voz sistemática de etiquetas.
5. Sombras pesadas (opacidad 0.3–0.5) para elevación — las sombras ligeras son invisibles en lo oscuro.
6. El arte del álbum proporciona todo el color — la interfaz de usuario se mantiene acromática.
