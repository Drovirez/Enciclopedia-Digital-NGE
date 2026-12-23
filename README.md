# NERV // Classified Personnel Database

> **NEON GENESIS EVANGELION** — Enciclopedia digital interactiva de personajes con interfaz inspirada en los sistemas informáticos **MAGI** de la organización **NERV**.

---

## Descripción

**NERV // Classified Personnel Database** es una aplicación web autocontenida que funciona como un diccionario y base de datos interactiva de los personajes del universo de *Neon Genesis Evangelion*. Diseñada para ofrecer una experiencia inmersiva de terminal militar clasificada, permite explorar, buscar, filtrar, comparar y consultar expedientes detallados de forma rápida e intuitiva en cualquier dispositivo.

---

## Características Principales

### 1. Estética e Interfaz NERV / MAGI
- Pantalla inicial de acceso con logotipo SVG inspirado en **NERV**, indicador de nivel de autorización y animación de arranque de las supercomputadoras **MELCHIOR-01**, **BALTHASAR-02** y **CASPER-03**.
- Paleta de colores oficial: negro profundo, gris oscuro, naranja de advertencia, rojo NERV, blanco, gris metálico y verde de interfaz.
- Efectos visuales sutiles: líneas de escaneo CRT, franjas de peligro, bordes geométricos angulares y tipografías futuristas (`Orbitron`, `Rajdhani` y `Share Tech Mono`).
- Diseño **100% responsivo** adaptado a computadoras, tablets y teléfonos móviles.

### 2. Catálogo de Personajes y Fidelidad al Canon
Incluye fichas estructuradas de las siguientes categorías:
- **Pilotos de EVA** (Shinji Ikari, Rei Ayanami, Asuka Langley Soryu, Kaworu Nagisa, Toji Suzuhara).
- **Personal de NERV** (Misato Katsuragi, Ritsuko Akagi, Gendo Ikari, Kōzō Fuyutsuki, Maya Ibuki, Makoto Hyuga, Shigeru Aoba, Ryoji Kaji).
- **Miembros de SEELE** (Keel Lorenz).
- **Ángeles** (Adam, Lilith, Sachiel, Shamshel, Ramiel, Leliel, Zeruel, Arael, Armisael).
- **Familiares y relacionados** (Yui Ikari, Naoko Akagi, Kyoko Zeppelin Soryu, Pen Pen).
- **Personajes secundarios** (Kensuke Aida, Hikari Horaki).
- **Rebuild of Evangelion** (Mari Makinami Illustrious, Sakura Suzuhara).

Cada expediente diferencia claramente entre:
- **Serie Original (1995)**
- **The End of Evangelion (1997)**
- **Rebuild of Evangelion (2007–2021)**

Además, los acontecimientos críticos de la trama están protegidos bajo un botón de **advertencia de spoilers**.

### 3. Funcionalidades Interactivas
- **Buscador inteligente:** Búsqueda en tiempo real por nombre, alias o código de identificación, insensible a mayúsculas y minúsculas.
- **Filtros dinámicos:** Filtrado combinado por categoría, afiliación, continuidad, pilotos EVA, Ángeles y clasificación (humanos / no humanos).
- **Mapa de relaciones:** Grafo SVG interactivo para visualizar y filtrar conexiones (*Familiar*, *Aliado*, *Enemigo*, *Compañero*).
- **Comparador táctico:** Permite seleccionar hasta **3 personajes** y comparar sus atributos lado a lado.
- **Favoritos:** Guardado persistente en el navegador mediante `localStorage`.
- **Retratos SVG locales:** Cada personaje cuenta con un emblema/retrato geométrico generado dinámicamente en SVG, evitando enlaces rotos o dependencias externas de pago.

---

## Estructura del Proyecto

```text
/
├── index.html    # Aplicación web completa (HTML5, Tailwind CSS CDN, estilos NERV y JavaScript)
└── README.md     # Documentación del proyecto
```

---

## Cómo Usar la Aplicación

No requiere instalación, servidores ni conocimientos de programación:

1. Descarga o abre el archivo `index.html` en cualquier navegador web moderno (Chrome, Firefox, Edge, Safari).
2. Espera a que finalice la breve secuencia de inicialización del sistema **MAGI**.
3. Haz clic en **`ACCESS DATABASE`** para entrar al panel principal.
4. Utiliza la barra de navegación superior para moverte entre **Inicio**, **Directorio**, **Categorías**, **Relaciones**, **Comparador**, **Favoritos** y **Acerca**.

---

## Tecnologías Utilizadas

- **HTML5 & CSS3** (animaciones, efectos CRT, `clip-path` geométricos y variables CSS).
- **Tailwind CSS** (vía CDN para maquetación rápida y diseño responsivo).
- **JavaScript (ES6+)** (lógica de búsqueda, filtros, renderizado dinámico, modal de expedientes y `localStorage`).
- **SVG dinámico** (logotipo NERV, retratos/emblemas de personajes y grafo de relaciones).
- **Google Fonts** (`Orbitron`, `Rajdhani`, `Share Tech Mono`).

---

## Aviso Legal

Este proyecto es una obra de carácter informativo y de tributo realizada por y para fans. *Neon Genesis Evangelion*, sus personajes, nombres y conceptos pertenecen a **Khara / Gainax** y sus respectivos titulares de derechos.
