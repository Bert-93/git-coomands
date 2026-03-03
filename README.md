# git-commands
Repositorio con los comandos principales de git junto con una breve descripción y ejemplo

--------------

# ¿Qué es Git?

Git es un sistema de control de versiones distribuido que permite gestionar y rastrear los cambios realizados en proyectos de software. Fue diseñado para ofrecer un rendimiento eficiente, seguridad y flexibilidad, y es ampliamente utilizado tanto en proyectos de código abierto como comerciales. Permite trabajar de manera simultánea en diferentes partes de un proyecto, manteniendo un historial de cambios.

-------------

# Comandos
Los 20 comandos base que debemos de aprender son:

| **git init** |
| --- |
|Inicializa un nuevo repositorio Git|
|Ejemplo: git init my-new-project|

| **git config** |
| --- |
| Configura valores como usuario y email |
| Ejemplo: git config --global user.name "user123" | 

| **git clone** |
| --- |
| Crea una copia de un repositorio remoto |
| Ejemplo: git clone remote_url |

|**git remote**|
| --- |
|Administra conexiones a repositorios remotos|
|Ejemplo: git remote add origin remote_url|

|**git status**|
| --- |
|Muestra el estado actual del directorio|
|Ejemplo: git status|

|**git add**|
| --- |
|Agrega archivos al área de staging|
|Ejemplo: git add file.js|

|**git commit**|
| --- |
|Guarda cambios en el repositorio local|
|Ejemplo: git commit -m "Fix navigation bug"|

|**git push**|
| --- |
|Envía commits locales al repositorio remoto|
|Ejemplo: git push origin main|

**git pull**
| --- |
|Descarga y fusiona cambios remotos|
|Ejemplo: git pull origin main|

|**git fetch**|
| --- |
|Descarga cambios sin fusionarlos|
|Ejemplo: git fetch origin|

|**git branch**|
| --- |
|Lista, crea o elimina ramas|
|Ejemplo: git branch feature/login|

|**git checkout**|
| --- |
|Cambia de rama o restaura archivos|
|Ejemplo: git checkout feature/login|

|**git merge**|
| --- |
|Combina cambios entre ramas|
|Ejemplo: git merge feature/login|

|**git rebase**|
| --- |
|Reaplica commits sobre otra base|
|Ejemplo: git rebase main|

|**git log**|
| --- |
|Muestra el historial de commits|
|Ejemplo: git log --oneline --graph|

|**git diff**|
| --- |
|Muestra diferencias entre commits o ramas|
|Ejemplo: git diff HEAD~1 HEAD|

|**git stash**|
| --- |
|Guarda cambios temporales sin commit|
|Ejemplo: git stash save "WIP: feature implementation"|

|**git reset**|
| --- |
|Deshace cambios moviendo el HEAD|
|Ejemplo: git reset --soft HEAD~1|

|**git revert**|
| --- |
|Crea un nuevo commit que revierte uno anterior|
|Ejemplo: git revert abc123f|

|**git cherry-pick**|
| --- |
|Aplica un commit específico de otra rama|
|Ejemplo: git cherry-pick abc123f|

------
------


# Caso práctico:

# gitGuide
Some git command to update branches

# Clonado de repositorios de git

```git clone <url-branch>```

# Verifica en la rama que nos encontramos

```git branch```

# Branches de un proyecto:

### 1. Comprueba las ramas existentes en remoto
```git branch -r```

### 2. Actualizar los braches un proyecto
```git fetch --all```

--------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------

# Caso práctico combinar branches

Tienes dos ramas que queremos combinar:

 - dev → rama principal (la que se desplegará a producción)
 - dev_changes → rama secundaria donde hiciste cambios (por ejemplo, integración con Azure Entra ID)

# Combinar (git merge) los cambios de dev_changes en dev

Objetivo: incorporar los cambios de **dev_changes** dentro de **dev** para llevar todo a producción.

## Pasos a seguir:

## 1. Asegúrate de guardar todos tus cambios
```git status```

### Si hay archivos modificados sin guardar, haz commit o stash
```git add .```
```git commit -m "WIP: guardo cambios antes del merge"```

## 2. Cambia a la rama principal
```git checkout dev```

## 3. Asegúrate de tener la última versión del remoto
```git pull origin dev```

## 4. Fusiona los cambios de tu rama de trabajo
```git merge dev_changes```


## Si hay conflictos
Git te mostrará los archivos en conflicto:

```CONFLICT (content): Merge conflict in <file>```

Debemos abrir los archivos que da error y corregir las secciones.

Una vez resueltos:

```git add .```

```git commit```

## Finalmente, sube la versión combinada

```git push origin dev```
