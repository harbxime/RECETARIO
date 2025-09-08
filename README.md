# Recetario Ximena

Recetario con recetas argentinas, italianas y francesas.

## 📱 Como convertir en Aplicación Móvil (PWA)

### 1. Subir a un servidor web
- Sube todos los archivos a un hosting (GitHub Pages, Netlify, Vercel, etc.)
- Ejemplo con GitHub Pages:
  ```bash
  git init
  git add .
  git commit -m "Primer commit"
  git remote add origin https://github.com/tu-usuario/recetario.git
  git push -u origin main
  ```

### 2. Instalar en el celular
- Abre la página web en Chrome/Safari
- En Chrome: Menú → "Instalar aplicación"
- En Safari: Compartir → "Agregar a pantalla de inicio"

## 💻 Como convertir en Aplicación de Escritorio

### 1. Instalar Node.js
Descarga e instala Node.js desde: https://nodejs.org/

### 2. Instalar dependencias
```bash
npm install
```

### 3. Ejecutar la aplicación
```bash
npm start
```

### 4. Crear ejecutable
```bash
npm run build
```

## 🎨 Personalizar iconos

### Para PWA:
- Crea iconos de 192x192 y 512x512 píxeles
- Nombra como `icon-192.png` e `icon-512.png`

### Para aplicación de escritorio:
- Crea un icono de 256x256 píxeles
- Nombra como `icon.png`

## 📋 Características

- ✅ 27 recetas organizadas por categorías
- ✅ Búsqueda por voz
- ✅ Sistema de favoritos
- ✅ Calificaciones y comentarios
- ✅ Compartir recetas
- ✅ Imprimir recetas
- ✅ Diseño responsive
- ✅ Funciona offline (PWA)

## 🚀 Tecnologías usadas

- HTML5
- CSS3
- JavaScript
- PWA (Progressive Web App)
- Electron (para aplicación de escritorio)
