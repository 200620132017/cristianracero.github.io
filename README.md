# Portafolio Web Personal — Cristian Racero Romero

Sitio web personal y portafolio técnico desplegado de forma estática en **GitHub Pages**.  
🔗 **Producción:** [https://cristianracero.github.io](https://200620132017.github.io/cristianracero.github.io/index.html)

> *«Siempre aprendiendo, siempre construyendo.»*

---

## 🛠️ Stack Tecnológico

* **Frontend:** HTML5 semántico, CSS3 moderno (Variables CSS, Flexbox, CSS Grid, Glassmorphism).
* **Interactividad y Cliente:** Vanilla JavaScript ES6+ (Buscador global en tiempo real).
* **Exportación de Documentos:** `html2canvas` y `jsPDF` con algoritmo de paginación automática A4 multipágina en cliente.
* **Hosting e Infraestructura:** GitHub Pages con control de versiones en Git.

---

## 📁 Estructura del Proyecto

```text
cristianracero.github.io/
├── index.html                   # Página de inicio (Presentación, Buscador, Destacados)
├── README.md                    # Documentación del repositorio
│
├── css/
│   ├── base.css                 # Variables globales, navbar flotante, botones y footer
│   ├── index.css                # Estilos específicos de la portada y buscador
│   ├── cv.css                   # Estilos limpios y semánticos para el CV en pantalla
│   ├── proyectos.css            # Estilos del catálogo general de proyectos
│   ├── articulos.css            # Estilos de la sección de artículos y notas
│   ├── redes.css                # Estilos de canales de contacto
│   └── proyectos/
│       └── proyecto-individual.css # Estilos de las páginas de detalle de proyectos
│
├── html/
│   ├── cv.html                  # CV completo optimizado para ATS + Generador PDF
│   ├── proyectos.html           # Catálogo completo de proyectos técnicos
│   ├── articulos.html           # Notas y artículos de ingeniería
│   ├── redes.html               # Enlaces de contacto verificados (Email, GitHub, LinkedIn)
│   └── proyectos/
│       ├── proyecto-iptv.html             # Detalle técnico de Linux IPTV Player
│       ├── proyecto-parking.html          # Detalle y vídeo del Sistema de Parking
│       └── proyecto-simuladorMundial.html # Detalle del Simulador ML con XGBoost
│
└── img/
    ├── logo.png                 # Isotipo del sitio
    ├── index/
    │   ├── chip.png             # Gráficos PCB / Microchips
    │   └── miFoto.jpg           # Fotografía de perfil principal
    └── proyectos/
        ├── Mundial 2026.png     # Gráfico del simulador estocástico
        ├── parking1.jpeg        # Foto del montaje físico Arduino
        ├── parking2.jpeg        # Foto del montaje físico de barrera
        └── videoParking.mp4     # Demostración en vídeo del parking