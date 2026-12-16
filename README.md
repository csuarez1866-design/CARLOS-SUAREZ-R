# 🐾 UI Kit — Sistema de Gestión de Rescates

Biblioteca de componentes de interfaz de usuario (Design System) reutilizables desarrollada con **HTML5 semántico** y **CSS3 puro**, enfocada en accesibilidad, consistencia visual y diseño adaptable (*Responsive Design*).

**Autor:** Carlos Alejandro Suarez Rodriguez  
**Asignatura:** Desarrollo de Sistemas Informáticos — Universidad Técnica de Manabí

## 📁 Estructura del Proyecto
- `index.html`: Página de demostración interactiva de todos los componentes del UI Kit.
- `style.css`: Hoja de estilos con variables `:root`, reset de modelo de cajas, selectores avanzados, pseudoclases y media queries.
- `README.md`: Guía técnica de uso e implementación de componentes.

## 🎨 Design System (Variables CSS)
Definidas en el selector `:root` dentro de `style.css`:
- `--color-primary`: `#1D4ED8` (Acciones principales y encabezados)
- `--color-secondary`: `#475569` (Acciones secundarias)
- `--color-success`: `#15803D` (Urgencia baja / Estados favorables)
- `--color-warning`: `#B45309` (Urgencia media / Observación)
- `--color-danger`: `#DC2626` (Urgencia alta / Alertas críticas)

## 🧩 Guía de Uso de Componentes

### 1. Botones
```html
<button class="btn btn-primary">Registrar Rescate</button>
<button class="btn btn-secondary">Consultar Historial</button>
<button class="btn btn-danger">Reportar Emergencia</button>