# Sistema de Diseño Inspirado por Webflow

## 1. Tema Visual y Atmósfera

El sitio web de Webflow es una plataforma visualmente rica y centrada en herramientas que comunica "diseño sin código" a través de superficies blancas limpias, el azul característico de Webflow (`#146ef5`) y una rica paleta de colores secundarios (púrpura, rosa, verde, naranja, amarillo, rojo). La fuente personalizada WF Visual Sans Variable crea un sistema tipográfico preciso y seguro con un peso de 600 para titulares y 500 para el cuerpo.

**Características Clave:**
- Lienzo blanco con texto casi negro (`#080808`)
- Azul Webflow (`#146ef5`) como color principal de marca e interactivo
- WF Visual Sans Variable — fuente variable personalizada con pesos entre 500 y 600
- Paleta secundaria rica: púrpura `#7a3dff`, rosa `#ed52cb`, verde `#00d722`, naranja `#ff6b00`, amarillo `#ffae13`, rojo `#ee1d36`
- Radio de borde conservador de 4px a 8px — nítido, no redondeado
- Pilas de sombras multicapa (sombras en cascada de 5 capas)
- Etiquetas en mayúsculas: 10px–15px, peso 500–600, espaciado de letras ancho (0.6px–1.5px)
- Animación de hover `translate(6px)` en botones

## 2. Paleta de Colores y Roles

### Primarios
- **Casi Negro** (`#080808`): Texto principal
- **Azul Webflow** (`#146ef5`): `--_color---primary--webflow-blue`, CTA principal y enlaces
- **Azul 400** (`#3b89ff`): `--_color---primary--blue-400`, azul interactivo más claro
- **Azul 300** (`#006acc`): `--_color---blue-300`, variante de azul más oscuro
- **Azul Hover de Botón** (`#0055d4`): `--mkto-embed-color-button-hover`

### Acentos Secundarios
- **Púrpura** (`#7a3dff`): `--_color---secondary--purple`
- **Rosa** (`#ed52cb`): `--_color---secondary--pink`
- **Verde** (`#00d722`): `--_color---secondary--green`
- **Naranja** (`#ff6b00`): `--_color---secondary--orange`
- **Amarillo** (`#ffae13`): `--_color---secondary--yellow`
- **Rojo** (`#ee1d36`): `--_color---secondary--red`

### Neutrales
- **Gris 800** (`#222222`): Texto secundario oscuro
- **Gris 700** (`#363636`): Texto medio
- **Gris 300** (`#ababab`): Texto atenuado, marcadores de posición (placeholders)
- **Gris Medio** (`#5a5a5a`): Texto de enlaces
- **Gris de Borde** (`#d8d8d8`): Bordes, divisores
- **Borde en Hover** (`#898989`): Borde al pasar el ratón

### Sombras
- **Cascada de 5 capas**: `rgba(0,0,0,0) 0px 84px 24px, rgba(0,0,0,0.01) 0px 54px 22px, rgba(0,0,0,0.04) 0px 30px 18px, rgba(0,0,0,0.08) 0px 13px 13px, rgba(0,0,0,0.09) 0px 3px 7px`

## 3. Reglas de Tipografía

### Fuente: `WF Visual Sans Variable`, alternativa: `Arial`

| Rol | Tamaño | Peso | Interlineado | Espaciado de Letra | Notas |
|------|------|--------|-------------|----------------|-------|
| Hero de Pantalla | 80px | 600 | 1.04 | -0.8px | |
| Encabezado de Sección | 56px | 600 | 1.04 | normal | |
| Subencabezado | 32px | 500 | 1.30 | normal | |
| Título de Característica | 24px | 500–600 | 1.30 | normal | |
| Cuerpo | 20px | 400–500 | 1.40–1.50 | normal | |
| Cuerpo Estándar | 16px | 400–500 | 1.60 | -0.16px | |
| Botón | 16px | 500 | 1.60 | -0.16px | |
| Etiqueta en Mayúsculas | 15px | 500 | 1.30 | 1.5px | uppercase |
| Leyenda (Caption) | 14px | 400–500 | 1.40–1.60 | normal | |
| Distintivo en Mayúsculas | 12.8px | 550 | 1.20 | normal | uppercase |
| Micro Mayúsculas | 10px | 500–600 | 1.30 | 1px | uppercase |
| Código: Inconsolata (fuente monoespaciada complementaria)

## 4. Estilos de Componentes

### Botones
- Transparente: texto `#080808`, `translate(6px)` en hover
- Círculo blanco: radio del 50%, fondo blanco
- Distintivo azul: fondo `#146ef5`, radio de 4px, peso 550

### Tarjetas: `1px solid #d8d8d8`, radio de 4px–8px
### Distintivos (Badges): Fondo teñido de azul al 10% de opacidad, radio de 4px

## 5. Diseño (Layout)
- Espaciado: escala fraccionaria (1px, 2.4px, 3.2px, 4px, 5.6px, 6px, 7.2px, 8px, 9.6px, 12px, 16px, 24px)
- Radio: 2px, 4px, 8px, 50% — conservador, nítido
- Puntos de interrupción (Breakpoints): 479px, 768px, 992px

## 6. Profundidad: Sistema de sombras en cascada de 5 capas

## 7. Qué hacer y Qué no hacer
- Hacer: Usar WF Visual Sans Variable en 500–600. Azul (`#146ef5`) para CTAs. Radio de 4px. Hover con `translate(6px)`.
- No hacer: Redondear más allá de 8px para elementos funcionales. Usar colores secundarios en CTAs primarios.

## 8. Responsivo: 479px, 768px, 992px

## 9. Guía de Prompts para Agentes
- Texto: Casi Negro (`#080808`)
- CTA: Azul Webflow (`#146ef5`)
- Fondo: Blanco (`#ffffff`)
- Borde: `#d8d8d8`
- Secundarios: Púrpura `#7a3dff`, Rosa `#ed52cb`, Verde `#00d722`
