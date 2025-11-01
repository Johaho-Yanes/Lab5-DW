# CV para Netlify - Despliegue Inmediato

## 📁 Archivos incluidos

- `index.html` - Página principal del CV
- `styles.css` - Estilos profesionales y responsive
- `profile.jpg` - Tu foto de perfil

## 🚀 Desplegar en Netlify (súper fácil)

### Opción 1: Arrastrar y soltar (la más rápida)

1. Ve a [netlify.com](https://www.netlify.com/) y crea una cuenta (gratis)
2. En el dashboard, busca la zona que dice **"Want to deploy a new site without connecting to Git? Drag and drop your site output folder here"**
3. **Arrastra la carpeta completa** `netlify-cv` a esa zona
4. Netlify subirá automáticamente los archivos
5. ¡Listo! Tu CV estará en línea en segundos
6. Netlify te dará una URL tipo: `https://random-name-123456.netlify.app`

### Opción 2: Desde la interfaz web

1. Inicia sesión en [netlify.com](https://www.netlify.com/)
2. Haz clic en **"Add new site"** → **"Deploy manually"**
3. Arrastra la carpeta `netlify-cv` o selecciónala
4. Netlify procesará y publicará tu sitio
5. Recibirás una URL automática

### Personalizar la URL (opcional)

1. Una vez desplegado, ve a **Site settings** → **Change site name**
2. Cambia el nombre a algo como: `johaho-cv` 
3. Tu URL será: `https://johaho-cv.netlify.app`

### Dominio personalizado (opcional)

Si tienes un dominio propio:
1. Ve a **Domain settings** → **Add custom domain**
2. Sigue las instrucciones para conectar tu dominio

## 🔄 Actualizar el CV

Si haces cambios en el futuro:

1. Edita los archivos localmente (`index.html` o `styles.css`)
2. Ve a tu sitio en Netlify → **Deploys**
3. Arrastra la carpeta actualizada a la zona de **"Need to update your site?"**
4. Netlify actualizará automáticamente

## ✏️ Personalizar el contenido

### Editar texto
Abre `index.html` en cualquier editor de texto y busca las secciones que quieres modificar:
- Información personal
- Formación académica
- Referencias
- Competencias

### Cambiar colores
Abre `styles.css` y modifica las variables en la parte superior:
```css
:root {
    --navy: #173651;      /* Color principal del sidebar */
    --accent: #0d3b56;    /* Color de títulos y acentos */
    --muted: #6b7280;     /* Color de texto secundario */
}
```

### Cambiar la foto
Reemplaza el archivo `profile.jpg` por tu nueva imagen (manteniendo el mismo nombre).

## 📱 Características

- ✅ Diseño responsive (se ve bien en móvil, tablet y desktop)
- ✅ Optimizado para impresión
- ✅ Rápido y ligero (solo HTML/CSS)
- ✅ Sin necesidad de base de datos ni servidor
- ✅ Totalmente gratis en Netlify
- ✅ HTTPS automático
- ✅ CDN global (carga rápida en todo el mundo)

## 🎨 Vista previa local

Para ver cómo se ve antes de subir a Netlify:

1. Abre `index.html` directamente en tu navegador (doble clic)
2. O usa Live Server en VS Code (clic derecho → "Open with Live Server")

## 📊 Ventajas vs WordPress

| Característica | Netlify (HTML) | WordPress |
|----------------|----------------|-----------|
| Costo | Gratis | Requiere hosting |
| Velocidad | Muy rápido | Más lento |
| Mantenimiento | Cero | Actualizaciones constantes |
| Seguridad | Muy seguro | Requiere plugins de seguridad |
| Personalización | Editar HTML/CSS | Editor visual |
| Base de datos | No necesita | Requiere MySQL |

## 🆘 Solución de problemas

**La imagen no se muestra**
- Verifica que `profile.jpg` esté en la misma carpeta que `index.html`
- Asegúrate de subir los 3 archivos (index.html, styles.css, profile.jpg)

**Los estilos no se aplican**
- Verifica que `styles.css` esté en la misma carpeta
- Revisa la consola del navegador (F12) para ver errores

**Quiero cambiar algo y no sé HTML/CSS**
- Avísame qué quieres cambiar y te ayudo con el código exacto

## 🎯 Próximos pasos sugeridos

Una vez desplegado, puedes:
- Añadir un formulario de contacto (usando Netlify Forms)
- Conectar Google Analytics
- Añadir un botón de descarga del CV en PDF
- Crear versiones en otros idiomas

¿Necesitas ayuda con alguna de estas mejoras? ¡Avísame!
