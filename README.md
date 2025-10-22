# Blog Personal Interactivo

Un blog personal moderno y responsivo construido con React, con sistema de autenticación, gestión de posts y modo oscuro.

## 🚀 Características

- **Diseño moderno y responsivo** - Optimizado para todos los dispositivos
- **Sistema de autenticación** - Login y registro de usuarios
- **Gestión de posts** - Crear, editar y eliminar artículos
- **Categorías y etiquetas** - Organización del contenido
- **Buscador avanzado** - Filtros por categoría, fecha y popularidad
- **Sistema de comentarios** - Interacción entre usuarios
- **Modo oscuro** - Tema claro y oscuro
- **Panel de administración** - Gestión completa del blog
- **Animaciones suaves** - Transiciones y efectos visuales

## 🛠️ Tecnologías

- **React 18** - Framework principal
- **React Router** - Navegación
- **Vite** - Build tool y dev server
- **Lucide React** - Iconos
- **CSS moderno** - Flexbox, Grid, Variables CSS
- **LocalStorage** - Persistencia de datos

## 📦 Instalación

1. Clona el repositorio:
```bash
git clone <tu-repositorio>
cd blog-personal-interactivo
```

2. Instala las dependencias:
```bash
npm install
```

3. Inicia el servidor de desarrollo:
```bash
npm run dev
```

4. Abre tu navegador en `http://localhost:3000`

## 🎯 Uso

### Cuenta Demo
- **Email:** admin@blog.com
- **Contraseña:** admin123

### Funcionalidades principales:
- **Inicio:** Página principal con posts destacados
- **Explorar:** Búsqueda y filtrado de artículos
- **Perfil:** Gestión de perfil de usuario
- **Admin:** Panel de administración (solo admin)

## 🏗️ Estructura del proyecto

```
src/
├── components/          # Componentes reutilizables
├── context/            # Context providers (Auth, Theme, Blog)
├── pages/              # Páginas principales
├── App.jsx             # Componente principal
├── main.jsx           # Punto de entrada
└── index.css          # Estilos globales
```

## 🚀 Despliegue

Para construir el proyecto para producción:

```bash
npm run build
```

Los archivos se generarán en la carpeta `dist/`.

## 📱 Responsive Design

El blog está optimizado para:
- 📱 Móviles (320px+)
- 📱 Tablets (768px+)
- 💻 Desktop (1024px+)

## 🎨 Personalización

### Colores
Los colores se pueden personalizar en `src/index.css` modificando las variables CSS:

```css
:root {
  --primary-color: #6366f1;
  --secondary-color: #f1f5f9;
  /* ... más variables */
}
```

### Temas
El blog incluye modo claro y oscuro que se puede alternar desde la navegación.

## 📄 Licencia

Este proyecto está bajo la Licencia MIT.