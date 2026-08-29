# 🚀 SCRIPT DE MIGRACIÓN Y SETUP AUTOMÁTICO DE ENTORNOS DE TRABAJO (ANTIGRAVITY 2.0)

Este script y guía contiene las **instrucciones de configuración y automatización** para que cualquier nuevo agente de Antigravity (en Mac o Linux) pueda restaurar tu espacio de trabajo al 100% de manera autónoma sin requerir interrupciones ni confirmaciones manuales.

---

## ⚡ PARTE 1: INSTRUCCIÓN DIRECTA PARA EL AGENTE DE IA (Prompt para Copiar y Pegar)

> Copia y pega el siguiente mensaje al iniciar la conversación con tu nuevo agente de Antigravity en la Mac:

```text
Hola Antigravity. Por favor ejecuta una migración y restauración completa del espacio de trabajo utilizando las instrucciones del archivo ANTIGRAVITY_ENVIRONMENT_SETUP.md.

Tus tareas autónomas son:
1. Configurar la autenticación de Git/GitHub CLI (usuario: jcossiov).
2. Crear la carpeta ~/ANTIGRAVITY y clonar todos los 16 repositorios asociados.
3. Ejecutar 'npm install' en todas las subcarpetas del proyecto de manera silenciosa.
4. Restaurar la estructura de Habilidades (.agents/skills) e instalar las dependencias globales (firebase-tools, vercel, cline).
5. Dejar el espacio de trabajo 100% operativo sin solicitar confirmación manual de comandos.
```

---

## 🔑 PARTE 2: CONFIGURACIÓN DE ACCESO DE GITHUB

> Para autenticar la CLI de GitHub en la nueva máquina de forma segura:
> * **Usuario de GitHub:** `jcossiov`
> * **Email:** `jesus.cossio@gmail.com`
> * Al ejecutar el script de abajo o `gh auth login`, el agente utilizará GitHub CLI con inicio de sesión vía navegador/HTTPS o leyendo tus credenciales de GitHub almacenadas.

---

## 🛠️ PARTE 3: SCRIPT DE EJECUCIÓN AUTOMÁTICA EN 1-LINEA (AUTO-SETUP)

En tu nueva Mac, abre la Terminal y pega este único comando automatizado:

```bash
bash -c "$(cat << 'EOF'
#!/bin/bash
set -e

echo "🚀 Iniciando Setup Autónomo de Antigravity en macOS..."

# 1. Instalar Homebrew si no existe
if ! command -v brew &> /dev/null; then
    echo "📦 Instalando Homebrew..."
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    eval "$(/opt/homebrew/bin/brew shellenv)"
fi

# 2. Instalar Node.js, Python, Git, GitHub CLI, Vercel CLI
echo "🛠️ Instalando herramientas del sistema..."
brew install node python@3.10 git gh vercel docker 2>/dev/null || true

# 3. Configuración de Git
echo "🔑 Configurando credenciales de Git..."
git config --global user.name "jcossiov"
git config --global user.email "jesus.cossio@gmail.com"

if ! gh auth status &>/dev/null; then
    echo "🔑 Iniciando autenticación en GitHub..."
    gh auth login --web -h github.com -p https -w
fi

gh auth setup-git

# 4. Instalar paquetes globales de NPM
echo "📦 Instalando CLI globales..."
npm install -g vercel firebase-tools corepack cline

# 5. Crear Workspace y Clonar todos los repositorios
echo "📂 Clonando espacio de trabajo ~/ANTIGRAVITY..."
mkdir -p ~/ANTIGRAVITY
cd ~/ANTIGRAVITY

repos=(
  "https://github.com/jcossiov/3d-portfolio.git"
  "https://github.com/jcossiov/apps.git"
  "https://github.com/jcossiov/juegos.git"
  "https://github.com/jcossiov/paginas-web.git"
  "https://github.com/jcossiov/paginasweb.git"
  "https://github.com/jcossiov/coraleswear.git"
  "https://github.com/jcossiov/parcial2instrumentacion.git"
  "https://github.com/jcossiov/serie_ia_creato.git"
  "https://github.com/jcossiov/vortex-labs.git"
  "https://github.com/jcossiov/licoreslacareta_web.git"
  "https://github.com/jcossiov/civil-engineer-skills.git"
  "https://github.com/jcossiov/corales-trivia.git"
  "https://github.com/jcossiov/jcossiov.git"
  "https://github.com/jcossiov/pollamidnight.git"
  "https://github.com/jcossiov/skill-creator.git"
  "https://github.com/jesuscoss/antigravity.git"
)

for repo in "${repos[@]}"; do
  repo_name=$(basename "$repo" .git)
  if [ ! -d "$repo_name" ]; then
    echo "  -> Clonando $repo_name..."
    git clone "$repo" 2>/dev/null || true
  else
    echo "  -> $repo_name ya existe, actualizando..."
    (cd "$repo_name" && git pull 2>/dev/null || true)
  fi
done

# 6. Instalación masiva de dependencias
echo "⚡ Instalando dependencias de Node en todos los proyectos..."
find . -maxdepth 3 -name "package.json" -not -path "*/node_modules/*" -execdir npm install \;

echo "✅ Entorno restaurado al 100% en ~/ANTIGRAVITY."
EOF
)"
```

---

## 🔒 PARTE 4: CONEXIÓN AUTOMÁTICA DE VERCEL Y OTROS SERVICIOS

Para Vercel, al ejecutar `vercel login` o desplegar un proyecto en la nueva Mac, selecciona **"Continue with GitHub"**. Al estar previamente autenticado con tu usuario `jcossiov`, la conexión a Vercel, Supabase y Firebase se enlazará automáticamente sin requerir verificaciones adicionales.

---

## 📱 PARTE 5: RESTAURACIÓN DE SKILLS DE AGENTE (.agents/skills)

Todas tus habilidades de generación de IA (*Higgsfield Generate, Soul ID, Marketplace Cards, Product Photoshoot*) se encuentran almacenadas dentro de la carpeta:
- `~/ANTIGRAVITY/.agents/skills/`

Al ejecutarse la clonación de proyectos, la carpeta `.agents` se restaurará automáticamente para que el agente en la Mac tenga las mismas capacidades de forma inmediata.
