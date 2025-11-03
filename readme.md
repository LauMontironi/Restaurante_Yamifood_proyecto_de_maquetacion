# 🍜 Restaurante Yamifood (Proyecto de Maquetación)

Este es un proyecto de maquetación estática (HTML y CSS puro) para la landing page de un restaurante ficticio llamado "Yamifood".

El objetivo principal de este proyecto fue poner en práctica una amplia variedad de técnicas de CSS moderno y estructuración de HTML semántico.

> **Nota:** Este proyecto se enfoca puramente en el **frontend (HTML/CSS)** y no tiene un backend funcional.

---

## 🚀 Demo en Vivo

Puedes ver el proyecto desplegado y en funcionamiento aquí:

**[➡️ Ver Demo en Netlify](httpsimanes-del-proyecto/captura-yamifood.gif)**

---

## 📸 Vistazo del Proyecto

![Yamifood Gif](./images/Captura%20de%20pantalla%202025-11-03%20162345.jpg)

---

## ✨ Características del Sitio

- **Header y Navegación:** Menú de navegación responsive con un botón de hamburguesa para móviles.
- **Sección Hero:** Imagen de bienvenida a pantalla completa con el "call to action" principal.
- **Sección "Sobre Nosotros":** Layout de dos columnas (imagen y texto).
- **Galería de Menú:** Una galería de platos maquetada con CSS Grid.
- **Sección de Contacto:** Incluye información de contacto con iconos y un mapa de Google Maps integrado (`iframe`).

---

## 🛠️ Conceptos y Técnicas Aplicadas

Este proyecto me sirvió para practicar y afianzar los siguientes conceptos:

### Estructura y CSS

- **CSS Modular:** La estructura de CSS está organizada en múltiples archivos (uno por cada sección: `header.css`, `hero.css`, `menu.css`, etc.) e importados en un `style.css` principal usando `@import`.
- **Variables CSS (Custom Properties):** Uso extensivo de variables para definir la paleta de colores, tipografías y espaciados, facilitando el mantenimiento.
- **CSS Reset:** Implementación de un reseteo de estilos básico para asegurar consistencia visual entre navegadores.
- **Responsive Design:** El sitio es completamente adaptable a dispositivos móviles (Mobile First) usando Media Queries.

### Efectos Visuales y Maquetación

- **Efecto Parallax:** La sección "Hero" y el banner de cita utilizan `background-attachment: fixed` para crear el efecto de profundidad (parallax) durante el scroll.
- **CSS Grid:** La galería del menú está construida con CSS Grid para un control total sobre el layout.
- **Posicionamiento Avanzado:** Uso de `position: relative` y `position: absolute` (combinado con `opacity`) para crear efectos _hover_ sobre las imágenes de la galería.
- **Micro-interacciones:** Efectos `hover` en botones y enlaces para mejorar la retroalimentación al usuario.

### Recursos Externos

- **Google Fonts:** Importación de tipografías personalizadas desde Google Fonts.
- **Font Awesome:** Integración de iconos para la información de contacto y detalles visuales.

---

### 👩‍💻 Autor

- **Laura Montironi**
- [Tu GitHub](https://github.com/tu-usuario)
- [Tu LinkedIn](https://www.linkedin.com/laura-montironi)
