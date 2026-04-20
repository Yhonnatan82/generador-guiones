# 📚 Generador de Guiones Instruccionales

Sistema web para generar guiones instruccionales pedagógicos con IA para **Pregrado** y **Postgrado**.

## 🚀 Despliegue en Vercel (Recomendado)

### Paso 1: Subir a GitHub

1. Crea una cuenta en [GitHub](https://github.com) si no tienes
2. Crea un nuevo repositorio (ej: `generador-guiones`)
3. Sube estos archivos al repositorio:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/generador-guiones.git
git push -u origin main
```

### Paso 2: Desplegar en Vercel

1. Ve a [vercel.com](https://vercel.com) y crea una cuenta (puedes usar tu cuenta de GitHub)
2. Haz clic en **"Add New Project"**
3. Importa tu repositorio de GitHub
4. **IMPORTANTE**: Antes de desplegar, configura la variable de entorno:
   - Ve a **Settings → Environment Variables**
   - Agrega: `ANTHROPIC_API_KEY` = `tu-api-key-de-anthropic`
5. Haz clic en **"Deploy"**

### Paso 3: Obtener tu API Key de Anthropic

1. Ve a [console.anthropic.com](https://console.anthropic.com)
2. Crea una cuenta o inicia sesión
3. Ve a **API Keys** → **Create Key**
4. Copia la key y pégala en Vercel

---

## 💻 Desarrollo Local

### Requisitos
- Node.js 18 o superior
- npm o yarn

### Instalación

```bash
# Clonar el repositorio
git clone https://github.com/TU-USUARIO/generador-guiones.git
cd generador-guiones

# Instalar dependencias
npm install

# Crear archivo de variables de entorno
cp .env.example .env.local
# Editar .env.local y agregar tu ANTHROPIC_API_KEY

# Iniciar servidor de desarrollo
npm run dev
```

La aplicación estará disponible en `http://localhost:5173`

---

## 📁 Estructura del Proyecto

```
generador-guiones/
├── api/
│   └── generate.js      # API route (serverless function)
├── src/
│   ├── App.jsx          # Componente principal
│   ├── main.jsx         # Punto de entrada
│   └── index.css        # Estilos (Tailwind)
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── vercel.json
└── README.md
```

---

## ✨ Características

- **Dos niveles académicos**: Pregrado y Postgrado
- **Estructura diferenciada**:
  - Pregrado: Didáctica, accesible, con ejemplos cotidianos
  - Postgrado: Académica, rigurosa, con citas APA
- **Múltiples PDFs**: Sube varios archivos a la vez
- **Descarga Word**: Exporta el guion completo
- **7 secciones**: Bienvenida, Enganche, Subtemas, Consolida, Resumen, Referencias, Notas

---

## 🔐 Seguridad

- La API key de Anthropic **nunca** se expone al cliente
- Todas las llamadas pasan por la API route del servidor
- Las variables de entorno se manejan de forma segura en Vercel

---

## 📝 Licencia

MIT License - Libre para uso personal y comercial.
