# Guía de Configuración de GitFlow para Terminal Warp

## ¿Qué es GitFlow?

GitFlow es un modelo de ramificación para Git que define una estructura estricta de ramas diseñada alrededor de las versiones del proyecto. Proporciona un marco sólido para gestionar proyectos más grandes y fue creado por Vincent Driessen.

### Principios Fundamentales
- **main/master**: Código listo para producción únicamente
- **develop**: Rama de integración para características
- **ramas feature**: Las nuevas características se ramifican desde develop
- **ramas release**: Preparan para el lanzamiento a producción
- **ramas hotfix**: Arreglos rápidos para problemas de producción

---

## Instalación en macOS

### Método 1: Usando Homebrew (Recomendado)

```bash
# Instala Homebrew si no lo tienes
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Instala git-flow-avh (fork mantenido)
brew install git-flow-avh
```

### Método 2: Usando MacPorts

```bash
sudo port install git-flow-avh
```

### Verificación

```bash
# Verifica la instalación
git flow version

# Salida esperada: algo como "1.12.3 (AVH Edition)"
```

---

## Instalación en Linux

### Ubuntu/Debian

```bash
# Actualiza la lista de paquetes
sudo apt-get update

# Instala git-flow
sudo apt-get install git-flow
```

### Fedora/RHEL/CentOS

```bash
# Usando DNF
sudo dnf install gitflow

# O usando YUM (sistemas más antiguos)
sudo yum install gitflow
```

### Arch Linux

```bash
sudo pacman -S gitflow-avh
```

### Instalación Manual (Todas las Distribuciones de Linux)

```bash
# Clona el repositorio
git clone --recursive https://github.com/petervanderdoes/gitflow-avh.git

# Navega al directorio
cd gitflow-avh

# Instala
sudo make install

# Verifica la instalación
git flow version
```

---

## Configuración de Terminal Warp

Warp es una terminal moderna construida para velocidad y colaboración. Así es como optimizarla para las demostraciones de GitFlow:

### Habilitar Historial de Comandos

```bash
# Warp automáticamente guarda el historial de comandos
# Accede con Ctrl+R o flecha arriba
```

### Configurar Aliases de Git (Opcional pero Recomendado)

Agrega estos a tu `~/.gitconfig`:

```ini
[alias]
    # Atajos de GitFlow
    fs = flow feature start
    ff = flow feature finish
    fp = flow feature publish
    rs = flow release start
    rf = flow release finish
    hs = flow hotfix start
    hf = flow hotfix finish
    
    # Atajos útiles de git
    st = status
    co = checkout
    br = branch
    cm = commit -m
    lg = log --oneline --graph --decorate --all
    last = log -1 HEAD
```

### Configurar Git

```bash
# Establece tu nombre y email
git config --global user.name "Tu Nombre"
git config --global user.email "tu.email@ejemplo.com"

# Establece el nombre de rama por defecto
git config --global init.defaultBranch main

# Habilita salida con colores
git config --global color.ui auto

# Establece editor por defecto (opcional)
git config --global core.editor "nano"  # o "vim" o "code"
```

---

## Inicializar GitFlow en tu Proyecto

### Para el Proyecto Café Pura Vida

```bash
# Navega a tu proyecto
cd cafe-pura-vida

# Inicializa git si aún no está hecho
git init

# Inicializa GitFlow con valores por defecto
git flow init -d

# Esto crea:
# - rama main (producción)
# - rama develop (integración)
```

### Inicialización Personalizada de GitFlow

Si quieres personalizar los nombres de las ramas:

```bash
git flow init

# Se te preguntará por:
# - Nombre de rama de producción [main]
# - Nombre de rama de desarrollo [develop]
# - Prefijo de rama feature [feature/]
# - Prefijo de rama release [release/]
# - Prefijo de rama hotfix [hotfix/]
# - Prefijo de rama support [support/]
# - Prefijo de etiqueta de versión []
```

---

## Convenciones de Nomenclatura de Ramas GitFlow

### Ramas Feature
```
feature/recoleccion-granos
feature/perfiles-tostado
feature/inventario-bodega
feature/ordenes-ventas
```

### Ramas Release
```
release/1.0.0
release/1.1.0
release/2.0.0
```

### Ramas Hotfix
```
hotfix/arreglo-critico-bug
hotfix/parche-seguridad
hotfix/validacion-temperatura-tostado
```

---

## Commits Convencionales

Usa estos prefijos de mensajes de commit para mayor claridad:

```
feat:     Nueva característica
fix:      Corrección de error
docs:     Cambios en documentación
style:    Cambios de estilo de código (formato, etc.)
refactor: Refactorización de código
test:     Agregar o actualizar pruebas
chore:    Tareas de mantenimiento
```

### Ejemplos del Café Pura Vida:
```bash
git commit -m "feat(productores): añadir funcionalidad de registro de cosecha"
git commit -m "fix(tostado): agregar validación de temperatura para control de calidad"
git commit -m "docs: añadir documentación completa del proyecto"
git commit -m "feat(bodega): añadir sistema de gestión de inventario"
```

---

## Solución de Problemas

### GitFlow no encontrado después de la instalación

```bash
# Verifica si git-flow está en PATH
which git-flow

# Si no se encuentra, agrega al PATH (macOS)
echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### Problemas de Permisos (Linux)

```bash
# Si obtienes errores de permisos, usa sudo
sudo apt-get install git-flow
```

### Problemas con Homebrew (macOS)

```bash
# Actualiza Homebrew
brew update

# Reinstala si es necesario
brew reinstall git-flow-avh
```

---

## Comandos de Referencia Rápida

### Iniciando Características

```bash
git flow feature start nombre-caracteristica
# Trabaja en la característica...
git flow feature finish nombre-caracteristica
```

### Creando Lanzamientos

```bash
git flow release start 1.0.0
# Prepara el lanzamiento...
git flow release finish 1.0.0
```

### Hotfixes de Emergencia

```bash
git flow hotfix start nombre-hotfix
# Arregla el problema...
git flow hotfix finish nombre-hotfix
```

---

## Recursos Adicionales

- **Artículo Original de GitFlow**: https://nvie.com/posts/a-successful-git-branching-model/
- **Documentación git-flow-avh**: https://github.com/petervanderdoes/gitflow-avh
- **Documentación de Warp Terminal**: https://docs.warp.dev/
- **Commits Convencionales**: https://www.conventionalcommits.org/

---

## Lista de Verificación

Antes de empezar los tutoriales en video, asegúrate de que:

- [ ] Git está instalado (`git --version`)
- [ ] GitFlow está instalado (`git flow version`)
- [ ] Terminal Warp está configurado
- [ ] Nombre de usuario y email de Git están configurados
- [ ] Entiendes los conceptos básicos de GitFlow
- [ ] Tienes el proyecto Café Pura Vida listo
