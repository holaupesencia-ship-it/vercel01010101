# TaskFlow v4

Sistema local de gestión de tareas y contraseñas. Inspirado en Asana.

## 🚀 Instalación rápida en Mac

### 1. Requisitos previos

Necesitas tener **Node.js** instalado. Si no lo tienes:

```bash
# Opción A: Con Homebrew (recomendado)
brew install node

# Opción B: Descargar instalador desde https://nodejs.org
# Descarga la versión LTS
```

Para verificar que Node.js está instalado:
```bash
node --version   # debe mostrar v18 o superior
npm --version
```

### 2. Instalar y ejecutar

```bash
# 1. Descomprime el ZIP y entra a la carpeta
cd taskflow

# 2. Instala dependencias (solo la primera vez)
npm install

# 3. Inicia el servidor de desarrollo
npm run dev
```

### 3. Abrir en el navegador

El servidor se abrirá automáticamente en:
```
http://localhost:5173
```

## 📁 Estructura del proyecto

```
taskflow/
├── src/
│   ├── App.jsx       ← Toda la lógica y componentes
│   ├── index.css     ← Sistema de diseño completo
│   └── main.jsx      ← Punto de entrada
├── index.html
├── package.json
└── vite.config.js
```

## 💾 Datos

Los datos se guardan automáticamente en **localStorage** del navegador.
Para hacer backup manual, abre la consola del navegador (F12) y ejecuta:

```js
// Exportar datos
console.log(localStorage.getItem('tf:v4'))

// O copiar al portapapeles
copy(localStorage.getItem('tf:v4'))
```

## ✨ Funcionalidades

- **Dashboard** con KPIs, gráficas de actividad y progreso por espacio
- **4 vistas**: Lista, Tablero Kanban, Calendario, Cronograma Gantt
- **Panel de detalle**: edición completa, subtareas, etiquetas, dependencias
- **Gestor de contraseñas** protegido con PIN (SHA-256)
- **Múltiples espacios** de trabajo
- **Etiquetas** personalizables con colores
- **Filtros** por prioridad, estado y búsqueda de texto

## 🛑 Para detener el servidor

Presiona `Ctrl + C` en la terminal.
