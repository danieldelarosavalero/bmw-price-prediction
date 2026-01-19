# 🚀 Guía Completa para Desplegar tu Proyecto BMW en Vercel

## 📋 Requisitos Previos

1. ✅ Cuenta en GitHub (gratis): https://github.com/signup
2. ✅ Cuenta en Vercel (gratis): https://vercel.com/signup
3. ✅ Los archivos de este proyecto

---

## 🎯 MÉTODO 1: Despliegue Directo desde Vercel (MÁS FÁCIL)

### Paso 1: Preparar los Archivos
Asegúrate de tener estos archivos en una carpeta:
```
bmw-ml-project/
├── index.html          ✅ (tu notebook convertido)
├── vercel.json         ✅ (configuración)
├── package.json        ✅ (metadatos)
├── README.md           ✅ (documentación)
└── .gitignore          ✅ (archivos a ignorar)
```

### Paso 2: Acceder a Vercel
1. Ve a: https://vercel.com/new
2. Inicia sesión con GitHub (recomendado) o email

### Paso 3: Subir el Proyecto
**Opción A - Drag & Drop (Arrastrar y Soltar):**
1. En Vercel, verás un área que dice "Drop your project files here"
2. Arrastra toda la carpeta `bmw-ml-project` a esa área
3. Vercel automáticamente detectará el proyecto
4. Click en **"Deploy"**
5. ¡Espera 30-60 segundos y listo! 🎉

**Opción B - Seleccionar Archivos:**
1. Click en "Browse" o "Seleccionar archivos"
2. Selecciona todos los archivos de la carpeta
3. Click en **"Deploy"**

### Paso 4: Ver tu Proyecto
- Vercel te dará una URL automática: `https://bmw-ml-project-xxxxx.vercel.app`
- Comparte este enlace con quien quieras
- El proyecto es público y accesible 24/7

---

## 🎯 MÉTODO 2: Despliegue desde GitHub (RECOMENDADO PARA ACTUALIZACIONES)

### Ventajas:
- Cada vez que actualices GitHub, Vercel se actualiza automáticamente
- Mejor control de versiones
- Más profesional

### Paso 1: Crear Repositorio en GitHub

1. Ve a: https://github.com/new
2. Nombre del repositorio: `bmw-price-prediction`
3. Descripción: "BMW Price Prediction ML Project"
4. Selecciona: **Public**
5. NO marques "Add a README" (ya tienes uno)
6. Click en **"Create repository"**

### Paso 2: Subir los Archivos a GitHub

**Opción A - Interfaz Web (Más Fácil):**

1. En tu repositorio nuevo, click en "uploading an existing file"
2. Arrastra todos los archivos de tu proyecto
3. Scroll hasta abajo
4. En "Commit changes" escribe: "Initial commit: BMW ML Project"
5. Click en **"Commit changes"**

**Opción B - Git desde Terminal:**

Abre la terminal en la carpeta de tu proyecto y ejecuta:

```bash
# Inicializar git
git init

# Añadir todos los archivos
git add .

# Hacer commit
git commit -m "Initial commit: BMW ML Project"

# Cambiar a rama main
git branch -M main

# Conectar con GitHub (REEMPLAZA TU-USUARIO)
git remote add origin https://github.com/TU-USUARIO/bmw-price-prediction.git

# Subir a GitHub
git push -u origin main
```

### Paso 3: Conectar Vercel con GitHub

1. Ve a: https://vercel.com/new
2. Verás "Import Git Repository"
3. Click en **"Continue with GitHub"**
4. Autoriza a Vercel a acceder a tus repositorios
5. Busca `bmw-price-prediction` en la lista
6. Click en **"Import"**

### Paso 4: Configurar el Proyecto

1. **Project Name:** bmw-price-prediction (o el que quieras)
2. **Framework Preset:** Other (o déjalo automático)
3. **Root Directory:** ./ (dejar por defecto)
4. **Build Settings:** No cambiar nada
5. Click en **"Deploy"**

### Paso 5: ¡Listo!

- Espera 30-60 segundos
- Vercel te mostrará: ✅ Deployment Complete
- Tu URL: `https://bmw-price-prediction.vercel.app`

---

## 🎯 MÉTODO 3: Vercel CLI (Para Desarrolladores)

### Instalación:

```bash
# Instalar Node.js primero (si no lo tienes)
# Descargar desde: https://nodejs.org

# Instalar Vercel CLI
npm install -g vercel
```

### Despliegue:

```bash
# Navegar a tu carpeta
cd ruta/a/tu/carpeta/bmw-ml-project

# Desplegar
vercel

# Seguir las instrucciones:
# 1. Login con GitHub
# 2. Set up and deploy? Yes
# 3. Which scope? Tu usuario
# 4. Link to existing project? No
# 5. Project name? bmw-ml-project
# 6. Directory? ./
# 7. Override settings? No
```

---

## 🔧 Solución de Problemas

### Problema 1: "No index.html found"
**Solución:** Asegúrate de que el archivo se llama exactamente `index.html` (no `index__1_.html`)

### Problema 2: El sitio no carga
**Solución:** 
- Verifica que `vercel.json` esté en la raíz
- Espera 2-3 minutos después del deploy
- Refresca la página con Ctrl+F5

### Problema 3: Error 404
**Solución:** El archivo `vercel.json` debe tener esta configuración:
```json
{
  "version": 2,
  "public": true,
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

### Problema 4: GitHub pide autenticación
**Solución:**
```bash
# Configurar usuario (una sola vez)
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"

# Usar HTTPS y token en lugar de contraseña
# O configurar SSH keys: https://docs.github.com/es/authentication/connecting-to-github-with-ssh
```

---

## 🎨 Personalizar tu Dominio (Opcional)

### Cambiar URL de Vercel:
1. En Vercel, ve a tu proyecto
2. Settings → Domains
3. Añade un dominio personalizado o cambia el subdominio

### Dominio propio (.com):
1. Compra un dominio (ej: Namecheap, GoDaddy)
2. En Vercel: Settings → Domains → Add
3. Escribe tu dominio
4. Sigue las instrucciones para configurar DNS

---

## 📊 Verificar que Todo Funciona

### Checklist Post-Despliegue:

- [ ] ¿La página carga correctamente?
- [ ] ¿Se ven todas las gráficas del notebook?
- [ ] ¿Funciona en móvil?
- [ ] ¿El código Python se ve formateado?
- [ ] ¿Las tablas se ven bien?

### URLs a Probar:

1. **Tu sitio principal:** `https://tu-proyecto.vercel.app`
2. **Dashboard de Vercel:** https://vercel.com/dashboard
3. **Analytics:** https://vercel.com/dashboard → Tu proyecto → Analytics

---

## 🚀 Actualizar tu Proyecto

### Si usaste GitHub:
```bash
# Hacer cambios en tu proyecto
# Luego:
git add .
git commit -m "Descripción de cambios"
git push
```
✅ Vercel detecta el cambio y redespliega automáticamente

### Si usaste Drag & Drop:
1. Haz los cambios en tus archivos
2. Ve a Vercel → Tu proyecto → Deployments
3. Click en "Redeploy" o sube los archivos nuevamente

---

## 🎓 Recursos Adicionales

- **Documentación Vercel:** https://vercel.com/docs
- **Vercel CLI:** https://vercel.com/docs/cli
- **GitHub Guides:** https://guides.github.com
- **Soporte Vercel:** https://vercel.com/support

---

## ✅ Checklist Final

Antes de compartir tu proyecto:

- [ ] Proyecto desplegado en Vercel
- [ ] URL funciona correctamente
- [ ] README.md actualizado con tu URL
- [ ] Notebook se ve bien en desktop y móvil
- [ ] Has probado en diferentes navegadores
- [ ] Compartiste el link con alguien para probar

---

## 💡 Consejos Finales

1. **Comparte tu trabajo:** El link es público, ponlo en tu CV o LinkedIn
2. **Mantén GitHub actualizado:** Es tu portafolio
3. **Monitorea las visitas:** Vercel Analytics te muestra cuántas personas ven tu proyecto
4. **Mejora continua:** Puedes actualizar el proyecto cuando quieras

---

## 🎉 ¡Felicidades!

Has desplegado exitosamente tu proyecto de Machine Learning en la web.

**Siguiente paso:** Comparte tu URL en LinkedIn, Twitter, o con tu profesor.

**URL de tu proyecto:** `https://tu-proyecto.vercel.app` 🚀

---

**¿Problemas? ¿Preguntas?**
- Vercel Status: https://www.vercel-status.com
- Soporte: support@vercel.com
