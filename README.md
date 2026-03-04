# 🛠️ Guía Maestra de Git: De Cero a Experto

Este repositorio es una guía paso a paso para dominar Git. Sigue los módulos en orden para configurar tu entorno y empezar a colaborar.

---

## 📦 Módulo 1: Configuración Inicial
Antes de empezar, Git debe saber quién eres y cómo prefieres trabajar.

### 👤 1.1 Identidad del Usuario
Configura tu nombre y correo electrónico de forma global (para todos los proyectos de tu equipo):
```bash
git config --global user.name "Tu Nombre Real"
git config --global user.email "tu.email@ejemplo.com"
```


### 🔍 1.2 Verificar Configuración
```bash
git config --list
```


## 🚀 Módulo 2: Tu Primer Proyecto con Git

Aquí es donde empieza la magia. Veremos cómo crear un repositorio, clonar uno existente y preparar tus primeros cambios.


### 🆕 2.1 Inicializar un Nuevo Repositorio
Si tienes una carpeta con un proyecto y quieres empezar a versionarlo:

``` bash
# Navega a la carpeta de tu proyecto
cd ruta/de/mi/proyecto
# Inicializa Git
git init
```

### 📥 2.2 Clonar un Repositorio Existente

Si el proyecto ya existe en Internet (GitHub, GitLab, etc.), te traes una copia a tu máquina local:

``` bash
git clone https://github.com/lazaro13251/java-dev-repo.git
```

Esto crea una carpeta llamada java-dev-repo con todo el historial y archivos.

### 📝 2.3 El Área de Preparación (Staging Area)

Git tiene un paso intermedio antes de guardar un cambio. Primero, agregas los archivos al "escenario" (staging) y luego confirmas el cambio (commit).

Ver el Estado Actual

Es el comando que más usarás. Te dice qué archivos han cambiado y cuáles están listos para guardarse.

``` bash
git status
```

**Agregar Archivos al Staging**

Preparas los archivos que quieres incluir en el siguiente commit.

``` bash
# Agregar un archivo específico
git add nombre-del-archivo.js

# Agregar todos los archivos modificados y nuevos (ten cuidado)
git add .
# o
git add -A
```

### 💾 2.4 Confirmar los Cambios (Commit)

Una vez que tienes tus archivos en el área de staging, los guardas en el historial del repositorio con un mensaje descriptivo.

``` bash
git commit -m "Mensaje descriptivo: Añadida la funcionalidad de inicio de sesión"
```

### ☁️ 2.5 Subir Cambios al Repositorio Remoto (Push)

Si trabajas con un repositorio en la nube (GitHub), debes subir tus commits locales para que otros puedan verlos o para tener una copia de seguridad. Normalmente, la rama principal se llama main o master.

``` bash
# La primera vez que subes una rama nueva, usa -u para vincularla
git push -u origin main

# En adelante, basta con
git push
```

## 🌿 Módulo 3: Trabajo Diario y Sincronización

Una vez que el proyecto está en marcha, este es el ciclo de vida normal.

### 🔄 3.1 Actualizar tu Repositorio Local

Antes de empezar a trabajar, asegúrate de tener la última versión del proyecto.

``` bash
git pull origin main
```

### 📋 3.2 El Ciclo Completo (Status -> Add -> Commit -> Push)
1.  Modifica tus archivos.
2.  `git status` (ves los archivos en rojo, sin seguimiento).
3.  `git add .` (pasas los archivos a verde, en staging).
4.  `git status` (verificas que los cambios correctos están en staging).
5.  `git commit -m "Descripción del cambio"` (los guardas localmente).
6.  `git pull` (por si hubo cambios en la nube mientras trabajabas).
7.  `git push` (subes tus cambios a la nube).

## 🔀 Módulo 4: Ramas (Branches)

Las ramas te permiten trabajar en nuevas funcionalidades sin romper el código principal.

### 🌱 4.1 Crear y Cambiar de Rama

``` bash
# Crear una nueva rama
git branch nombre-de-la-rama

# Moverse a esa rama
git checkout nombre-de-la-rama

# O crear y moverse en un solo paso
git checkout -b nombre-de-la-rama
```

### 🔗 4.2 Unir Cambios (Merge)
Cuando terminas tu funcionalidad en la rama, la integras de vuelta a la principal (main).

``` bash
# Primero, asegúrate de estar en la rama que va a recibir los cambios
git checkout main

# Luego, fusionas la otra rama
git merge nombre-de-la-rama
```

---
### 🏁 Conclusión
Con estos comandos y flujos de trabajo, ya tienes lo esencial para manejar tus proyectos con Git. Recuerda que `git status` y `git log` (para ver el historial) son tus mejores aliados.

``` bash
# Ver el historial de commits
git log --oneline
```

# ¡A programar!

git config --list
