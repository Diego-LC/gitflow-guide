# Guía de Git Flow

Git Flow es un modelo de ramificación para Git que establece un flujo de trabajo robusto para el desarrollo colaborativo. Esta guía proporciona comandos básicos y avanzados con ejemplos prácticos.

## 📋 Tabla de Contenidos

- [Mas ocupados y útiles comandos de Git](#mas-ocupados-y-útiles-comandos-de-git)
  - [Commits](#commits)
  - [Visualización e Historial](#visualización-e-historial)
  - [Gestión de Ramas](#gestión-de-ramas)
  - [Staging Area y Working Tree](#staging-area-y-working-tree)
  - [Commits y Merges](#commits-y-merges)
- [Introducción](#-introducción)
- [Instalación](#-instalación)
- [Inicialización](#-inicialización)
- [Flujo de Desarrollo](#-flujo-de-desarrollo)
  - [Nueva Funcionalidad (Feature)](#1-nueva-funcionalidad-feature)
  - [Preparación de Release](#2-preparación-de-release)
  - [Corrección Crítica (Hotfix)](#3-corrección-crítica-hotfix)
- [Comandos Básicos](#-comandos-básicos)
  - [Gestión de Features](#gestión-de-features)
  - [Gestión de Releases](#gestión-de-releases)
  - [Gestión de Hotfixes](#gestión-de-hotfixes)
- [Comandos Avanzados](#-comandos-avanzados)
  - [Configuración Personalizada](#configuración-personalizada)
  - [Gestión de Ramas Remotas](#gestión-de-ramas-remotas)
  - [Resolución de Conflictos](#resolución-de-conflictos)
  - [Verificar PR hacia develop u otra rama antes de aceptarlo](#verificar-pr-hacia-develop-u-otra-rama-antes-de-aceptarlo)
- [Ejemplos Prácticos](#-ejemplos-prácticos)
  - [Ejemplo 1: Desarrollo de Nueva Funcionalidad](#ejemplo-1-desarrollo-de-nueva-funcionalidad)
  - [Ejemplo 2: Preparación de Release](#ejemplo-2-preparación-de-release)
  - [Ejemplo 3: Corrección de Emergencia](#ejemplo-3-corrección-de-emergencia)
- [Mejores Prácticas](#-mejores-prácticas)
  - [Convenciones de Nombres](#convenciones-de-nombres)
  - [Flujo de Trabajo Recomendado](#flujo-de-trabajo-recomendado)
  - [Mensajes de Commit](#mensajes-de-commit)
- [Comandos de Utilidad](#-comandos-de-utilidad)
- [Solución de Problemas](#-solución-de-problemas)
  - [Rama Bloqueada](#rama-bloqueada)
  - [Conflictos de Fusión](#conflictos-de-fusión)
  - [Recuperar Trabajo Perdido](#recuperar-trabajo-perdido)
  - [Corregir el autor de un Commit](#corregir-el-autor-de-un-commit)

## Mas ocupados y útiles comandos de Git

### Commits

```ps
# Editar el mensaje del último commit local (sin cambiar contenido)
git commit --amend -m "Nuevo mensaje del commit"
```

### Visualización e Historial

```ps
# Ver historial de ramas de forma gráfica y compacta
git log --oneline --graph --all
```

### Gestión de Ramas

```ps
# Cambiar nombre de la rama actual
git branch -m nuevo-nombre-rama

# Subir la rama con el nuevo nombre y establecer tracking
git push -u origin feature/rama

# Borrar la rama en el repositorio remoto
git push origin --delete NOMBRE_ANTERIOR

# Limpiar referencias locales a ramas remotas eliminadas
git fetch --prune
```

### Staging Area y Working Tree

```ps
# --- Quitar del Staging Area (Deshacer git add) ---

# Para archivos nuevos: quita del staging y mantiene el archivo físicamente
git rm --cached archivo.txt

# Para archivos modificados: quita del staging pero mantiene los cambios locales
git reset HEAD archivo.txt
git restore --staged archivo.txt

# --- Descartar Cambios Locales (Working Tree) ---

# Restaura el archivo a su estado en el último commit
git checkout -- archivo.txt
git restore archivo.txt
```

### Commits y Merges

```ps
# Deshacer el último commit manteniendo los cambios en el staging area
git reset --soft HEAD^

# Configurar que los merges siempre generen un commit (evitar fast-forward globalmente)
git config merge.ff false

# Realizar un merge forzando la creación de un commit de unión
git merge --no-ff nombre-de-rama
```

## 🎯 Introducción

Git Flow utiliza las siguientes ramas principales:

- **main/master**: Rama principal con código en producción
- **develop**: Rama de desarrollo principal
- **feature/**: Ramas para nuevas funcionalidades
- **release/**: Ramas para preparación de versiones
- **hotfix/**: Ramas para correcciones críticas en producción
- **bugfix/**: Ramas para correcciones en producción/develop

## 📦 Instalación

```bash
# Instalar git-flow
sudo apt-get install git-flow  # Ubuntu/Debian
brew install git-flow          # macOS
wget -q -O - --no-check-certificate https://raw.githubusercontent.com/petervanderdoes/gitflow/develop/contrib/gitflow-installer.sh | sudo bash  # Universal
```

## 🚀 Inicialización

```bash
# Inicializar git-flow en un repositorio existente
git flow init

# Inicializar con configuración personalizada
git flow init -d  # Usar configuración por defecto
```

## 🌊 Flujo de Desarrollo

### 1. Nueva Funcionalidad (Feature)

```bash
# Crear nueva rama de funcionalidad a partir de rama [base]
git flow feature start nueva-funcionalidad [base]

# Trabajar en la funcionalidad...
git add .
git commit -m "Agregar nueva funcionalidad"

# Finalizar funcionalidad fusionando rama actual a su rama padre
git flow feature finish nueva-funcionalidad
```

### 2. Preparación de Release

```bash
# Crear rama de release
git flow release start v1.2.0

# Trabajar en ajustes finales...
git add .
git commit -m "Preparar versión 1.2.0"

# Finalizar release (fusiona a main y develop)
git flow release finish v1.2.0
```

### 3. Corrección Crítica (Hotfix)

```bash
# Crear rama de hotfix
git flow hotfix start v1.2.1

# Aplicar corrección...
git add .
git commit -m "Corregir error crítico"

# Finalizar hotfix (fusiona a main y develop)
git flow hotfix finish v1.2.1
```

## ⚡ Comandos Básicos

### Gestión de Features

```bash
# Listar features activas
git flow feature

# Publicar feature en remoto
git flow feature publish nueva-funcionalidad

# Obtener feature publicada por otro desarrollador
git flow feature pull origin nueva-funcionalidad

# Eliminar feature sin finalizar
git flow feature delete nueva-funcionalidad
```

### Gestión de Releases

```bash
# Listar releases activas
git flow release

# Publicar release
git flow release publish v1.2.0

# Eliminar release
git flow release delete v1.2.0
```

### Gestión de Hotfixes

```bash
# Listar hotfixes activos
git flow hotfix

# Publicar hotfix
git flow hotfix publish v1.2.1

# Eliminar hotfix
git flow hotfix delete v1.2.1
```

## 🔧 Comandos Avanzados

### Configuración Personalizada

```bash
# Ver configuración actual
git flow config

# Cambiar prefijo de ramas
git config gitflow.prefix.feature funcionalidades-
git config gitflow.prefix.release versiones-
git config gitflow.prefix.hotfix correcciones-

# Cambiar ramas base
git config gitflow.branch.master main
git config gitflow.branch.develop desarrollo
```

### Gestión de Ramas Remotas

```bash
# Sincronizar ramas remotas
git fetch origin

# Limpiar ramas locales eliminadas en remoto
git remote prune origin

# Ver estado de todas las ramas
git branch -a
```

### Resolución de Conflictos

```bash
# Abortar operación actual
git flow feature finish --abort nueva-funcionalidad

# Forzar finalización (¡cuidado!)
git flow feature finish --force nueva-funcionalidad

# Ver diferencias antes de fusionar
git flow feature finish --showcommands nueva-funcionalidad
```

### Verificar PR hacia develop u otra rama antes de aceptarlo

Antes de aceptar un pull request hacia `develop` u otra rama, puedes probar localmente si la rama del PR genera conflictos. La idea es crear una rama temporal basada en la rama remota actualizada y simular el merge desde la rama que se quiere aceptar. Como ejemplo se usa `develop` como rama base y `nombre-rama-del-pr` como rama del PR.

```bash
# 1. Actualizar referencias remotas sin modificar tu rama actual
git fetch origin

# 2. Crear una rama temporal basada en la rama remota actualizada
git switch -c prueba-pr origin/develop

# 3. Intentar fusionar la rama del PR sin crear el commit de merge
git merge --no-commit --no-ff origin/nombre-rama-del-pr
```

Si el merge no muestra conflictos, Git pudo combinar ambas ramas automáticamente. Si aparecen conflictos, puedes revisar qué archivos los tienen:

```bash
# Ver estado general del merge
git status

# Listar solo archivos con conflictos
git diff --name-only --diff-filter=U
```

Cuando termines la prueba, limpia la rama temporal:

```bash
# Si el merge quedó en curso, abortarlo
git merge --abort

# Volver a develop y borrar la rama temporal
git switch develop
git branch -D prueba-pr
```

Si el PR se aceptará usando rebase en lugar de merge commit, prueba el escenario con `rebase`:

```bash
git fetch origin
git switch -c prueba-pr origin/nombre-rama-del-pr
git rebase origin/develop
```

> Importante: que no existan conflictos de merge no garantiza que el código funcione correctamente. Después de esta prueba, revisa los cambios y ejecuta los tests del proyecto si existen.

## 💡 Ejemplos Prácticos

### Ejemplo 1: Desarrollo de Nueva Funcionalidad

```bash
# 1. Crear y cambiar a nueva funcionalidad
git flow feature start login-usuario

# 2. Desarrollar la funcionalidad
echo "Nueva pantalla de login" >> login.html
git add login.html
git commit -m "Agregar pantalla de login"

# 3. Agregar más cambios
git add .
git commit -m "Implementar validación de formulario"

# 4. Publicar para revisión
git flow feature publish login-usuario

# 5. Finalizar funcionalidad
git flow feature finish login-usuario
```

### Ejemplo 2: Preparación de Release

```bash
# 1. Crear rama de release
git flow release start v2.0.0

# 2. Actualizar versión en archivos de configuración
sed -i 's/1.9.9/2.0.0/g' package.json
git add package.json
git commit -m "Actualizar versión a 2.0.0"

# 3. Crear tag de versión
git tag -a v2.0.0 -m "Versión 2.0.0 estable"

# 4. Finalizar release
git flow release finish v2.0.0
```

### Ejemplo 3: Corrección de Emergencia

```bash
# 1. Crear hotfix desde main
git flow hotfix start seguridad-critica

# 2. Aplicar corrección de seguridad
git add archivo-seguridad.js
git commit -m "Corregir vulnerabilidad de seguridad"

# 3. Publicar inmediatamente
git flow hotfix publish seguridad-critica

# 4. Desplegar rápidamente
git flow hotfix finish seguridad-critica
```

## ✅ Mejores Prácticas

### Convenciones de Nombres

- **Features**: `feature/nombre-descriptivo`
- **Releases**: `release/v1.2.3`
- **Hotfixes**: `hotfix/v1.2.4`

### Flujo de Trabajo Recomendado

1. **Siempre** hacer `git pull` antes de empezar
2. **Crear** ramas específicas para cada tarea
3. **Commitear** frecuentemente con mensajes claros
4. **Probar** cambios antes de finalizar ramas
5. **Eliminar** ramas locales después de fusionar
6. **Mantener** ramas remotas sincronizadas

### Mensajes de Commit

```md
[Tipo] Descripción corta

Descripción detallada del cambio
- Punto 1
- Punto 2
```

**Tipos comunes:**

- `feat:` Nueva funcionalidad
- `fix:` Corrección de bug
- `docs:` Cambios en documentación
- `style:` Cambios de formato
- `refactor:` Refactorización de código
- `test:` Agregar tests
- `chore:` Tareas de mantenimiento

## 🔍 Comandos de Utilidad

```bash
# Ver historial de ramas
git log --oneline --graph --all

# Ver ramas remotas
git branch -r

# Limpiar ramas fusionadas
git branch --merged | grep -v "\*" | xargs -n 1 git branch -d

# Ver diferencias con rama remota
git diff origin/develop

# Revertir último commit (¡cuidado!)
git reset --soft HEAD~1

# Cambiar a otra rama
git checkout nombre-rama
# O
git switch nombre-rama

# Cambiar nombre de rama actual
git branch -m nuevo-nombre-rama

# subir cambios de la rama renombrada
git push origin HEAD:nombre-rama

# Configurar usuario y email
git config user.name "Tu Nombre"
git config user.email "tu.email@dominio"

# o globalmente
git config --global user.name "Tu Nombre"
git config --global user.email "tu.email@dominio"

# configura el editor global para commits
git config --global core.editor "code --wait"
```

## ⚠️ Solución de Problemas

### Rama Bloqueada

```bash
# Si una rama queda en estado inconsistente
git flow feature finish --force nombre-feature
```

### Conflictos de Fusión

```bash
# Resolver conflictos manualmente
git mergetool

# Después de resolver
git add .
git commit
```

### Recuperar Trabajo Perdido

```bash
# Ver reflog para encontrar commits perdidos
git reflog

# Recuperar commit específico
git checkout <commit-hash>
```

### Corregir el autor de un Commit

Configura el autor correcto si fue mal asignado.

```bash
git config user.name "Tu Nombre"
git config user.email "tu.email@dominio"

# o globalmente
git config --global user.name "Tu Nombre"
git config --global user.email "tu.email@dominio"
```

Reescribe el último commit con tu autor (sin cambiar el contenido):

```bash
git commit --amend --reset-author --no-edit
```

- `--reset-author` toma el nombre/email actuales de la configuración.
- Si quieres editar el mensaje, quita `--no-edit`.

Sube los cambios forzadamente:

```bash
git push --force-with-lease
```

`-- force-with-lease` es más seguro que `--force`, ya que evita sobrescribir cambios remotos inesperados.

---

*Esta guía fue creada para servir como referencia rápida. Para documentación oficial, visita: [Git Flow en GitHub](https://github.com/nvie/gitflow)*
