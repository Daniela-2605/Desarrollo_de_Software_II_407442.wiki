# Comandos Git Básicos

## Configuración Básica

| **Comando** | **Descripción** |
|------------|----------------|
| `git config --global user.name "TuNombre"` | Configurar nombre en los commits. |
| `git config --global user.email tuemail@gmail.com` | Configurar email para los commits. |
| `git config --global color.ui true` | Habilitar colores en la interfaz de Git. |

## Iniciando un Repositorio

| **Comando** | **Descripción** |
|------------|----------------|
| `git init` | Inicializar un repositorio en una carpeta. |
| `git clone <url>` | Clonar un repositorio. |
| `git clone <url> git-demo` | Clonar un repositorio en una carpeta específica. |

## GIT ADD (Agregar Archivos)

| **Comando** | **Descripción** |
|------------|----------------|
| `git add .` | Añadir todos los archivos para commit. |
| `git add <archivo>` | Añadir un archivo en particular. |
| `git add --all` | Añadir todos los archivos omitiendo los nuevos. |
| `git add *.txt` | Añadir archivos por extensión. |
| `git add docs/` | Añadir archivos dentro de un directorio. |

## GIT COMMIT (Guardar Cambios)

| **Comando** | **Descripción** |
|------------|----------------|
| `git commit -m "Mensaje del commit"` | Crear un commit con mensaje. |
| `git commit -a -m "Mensaje del commit"` | Agregar y hacer commit directamente. |
| `git commit --amend -m "Nuevo mensaje"` | Modificar el último commit sin crear uno nuevo. |

## GIT PUSH (Subir Cambios)

| **Comando** | **Descripción** |
|------------|----------------|
| `git push origin <branch>` | Subir cambios al repositorio remoto. |
| `git push --tags` | Subir un tag al repositorio remoto. |
| `git push -f origin main` | Forzar la subida de cambios a la rama principal. |

## GIT LOG (Ver Historial de Cambios)

| **Comando** | **Descripción** |
|------------|----------------|
| `git log` | Mostrar historial de commits. |
| `git log --oneline --stat` | Mostrar historial resumido. |
| `git log --oneline --graph` | Mostrar historial en forma de gráfico. |

## GIT DIFF (Comparación de Cambios)

| **Comando** | **Descripción** |
|------------|----------------|
| `git diff` | Ver diferencias en archivos modificados. |
| `git diff --staged` | Ver diferencias en archivos ya añadidos. |

## GIT RESET (Revertir Cambios)

| **Comando** | **Descripción** |
|------------|----------------|
| `git reset HEAD <archivo>` | Sacar un archivo del commit. |
| `git reset --soft HEAD^` | Revertir el último commit manteniendo cambios en staging. |
| `git reset --hard HEAD^` | Revertir el último commit eliminando cambios. |
| `git reset --hard HEAD^^` | Revertir los dos últimos commits eliminando cambios. |

## GIT REMOTE (Repositorios Remotos)

| **Comando** | **Descripción** |
|------------|----------------|
| `git remote add origin <url>` | Añadir un repositorio remoto. |
| `git remote set-url origin <url>` | Cambiar la URL del repositorio remoto. |
| `git remote rm <nombre/origin>` | Eliminar un repositorio remoto. |
| `git remote -v` | Mostrar los repositorios remotos. |
| `git remote show origin` | Mostrar los branches remotos. |
| `git remote prune origin` | Limpiar branches eliminados. |

## GIT BRANCH (Manejo de Ramas)

| **Comando** | **Descripción** |
|------------|----------------|
| `git branch <nombreRama>` | Crear una nueva rama. |
| `git branch` | Listar las ramas. |
| `git branch -d <nombreRama>` | Eliminar una rama local. |
| `git branch -M <nuevoNombre>` | Renombrar una rama. |

## GIT MERGE (Unir Ramas)

| **Comando** | **Descripción** |
|------------|----------------|
| `git merge <nombreRama>` | Unir una rama con otra. |
| `:wq!` | Salir del editor de merge en caso de conflictos. |

## GIT CHECKOUT (Cambiar de Rama)

| **Comando** | **Descripción** |
|------------|----------------|
| `git checkout <nombreRama>` | Cambiar a una rama específica. |
| `git checkout -b <nuevaRama>` | Crear una nueva rama y moverse a ella. |
| `git checkout -- <archivo>` | Descartar cambios en un archivo. |

## GIT REBASE (Actualizar Ramas)

| **Comando** | **Descripción** |
|------------|----------------|
| `git rebase <nombreRama>` | Actualizar la rama actual con otra. |
| `git rebase --continue` | Continuar el rebase después de resolver conflictos. |
| `git rebase --skip` | Omitir un commit en el rebase. |
| `git rebase --abort` | Cancelar el rebase y volver al estado inicial. |

## Otros Comandos Útiles

| **Comando** | **Descripción** |
|------------|----------------|
| `git status` | Ver estado del repositorio. |
| `git pull origin <nombreRama>` | Actualizar el repositorio con cambios remotos. |
| `git fetch` | Descargar cambios sin fusionarlos automáticamente. |
| `git reset .` | Eliminar lo que se ha añadido con `git add .`. |




