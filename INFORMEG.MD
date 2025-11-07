##  INFORME DE GIT HUB 

  **¿Ques es Git ?**
  * *Es un finchero   que ayuda a tener control de las versiones de un proyecto. 
  Sirve como linea temporal de este, en cual permite a los programadores regresar a 
  versiones pasadas del proyecto. Sirve como una maquina de tiempo controlando las versiones de este.*
  ##

  **CONCEPTOS**
  **Conceptos básicos**

  *  Repositorio: Es el lugar donde Git guarda el historial de tu proyecto. Puede estar en tu computadora (local) o en la nube (por ejemplo, en GitHub).

  *  Commit: Es como una "foto" del estado del proyecto en un momento específico. Cada vez que haces un commit, estás guardando un punto en el tiempo.

  *  Branch (rama): Es una línea paralela de desarrollo. La rama principal suele llamarse main o master.

  * Merge: Es la acción de combinar una rama con otra.

  *  Clone: Copiar un repositorio remoto a tu máquina local.

  *  Push: Enviar tus cambios al repositorio remoto (como GitHub).

  * Pull: Traer los últimos cambios del repositorio remoto a tu copia local.
## 
   ### **Comandos**

  - **Ver los directorios** ls
  **Iniciar n uevos repositorios** git init 
  * git init           **Crear un repositorio Git en una carpeta**
  * git clone URL      **Clonar un repositorio remoto**
  * git status         **Ver qué archivos han cambiado**
  * git add archivo    **Añadir un archivo para incluirlo en el próximo commit**
  * git commit -m "Mensaje"  **Guardar los cambios en el historial**
  * git push           **Subir los cambios al repositorio remoto**
  * git pull           **Obtener los cambios más recientes del repositorio remoto**

1. Iniciar en el repositorio  
```bash
git init 
```
![alt text](<img/imagen1 copy.png>)


 2. Iniciar sesion
 ```bash
  git config --global user.name 
```
  ![alt text](img/Captura2.png)

  ```bash
   git config --global user.email 
   ```
 ![alt text](img/captura3.png)



3. Crear directorio  
```
mkdir. "hello git"
```
![alt text](img/mkd.png)

4. ver directorios creados 
  ```
  ls
  ```
 ![alt text](img/ls.png)

   
 5. crear  un archivo nuevo si no existe 
  ```
  touch work.java --MacOs
  New-Item work.java --windox

  ```
![alt text](img/touch.png)

 6. dirigirse al directorio 
 ```
 cd "hello git" 
 ```
 ![alt text](img/cd.png)

 7. Crear carpeta 
 iniciar git init en la rama master 
 ```bash
git init 
```
 ![alt text](img/branch.png)

##
### **Branches (Ramas) y trabajo en paralelo**

 Las ramas son una de las características más poderosas de Git. Permiten que diferentes líneas de desarrollo convivan sin afectar la rama principal.

 La rama main (antes llamada master) es donde suele estar la versión estable del proyecto.

 Puedes crear una rama para desarrollar una nueva función, corregir un bug, o hacer pruebas sin afectar la rama principal.

 git branch nombre-rama   # Crear una rama
 git checkout nombre-rama # Cambiar a esa rama
 git merge nombre-rama    # Unir una rama con la actual 


* Acceso a la rama 
```bash 
Import-Module posh-git
```
![alt text](img/import-module.png)



 * Creacion de ramma llamada main
 ```bash
git branch -m  main
```

 ![alt text](img/main.png)

 * ver el estado del repositorio o el contenido 
 ```bash
git status
```
![alt text](img/status.png)

## Añadir archivos 

**¿Qué es git add?**
git add es un comando de Git que se usa para preparar archivos para ser confirmados (commiteados). Es parte del flujo de trabajo básico de Git: primero haces cambios en tus archivos, luego los agregas al "staging area" (área de preparación), y finalmente los confirmas con git commit

```bash 
git add work.java
```
![alt text](img/add.png)


**¿Qué es ?** <br>
 es el comando que guarda los cambios preparados (los que agregaste con ) en el historial del repositorio. Es como tomar una “foto” de tu proyecto en ese momento, con una descripción de lo que hiciste.

 ```bash 
 git commit 
 ```
 *Este se utiliza para ingresa a un editor de texto al crear el commit*
 ![alt text](img/commit.png)

 *Una forma mas rapida es *
 ```bash 
 git commit -m "comentraio del cambio que se realizo" 
 ```
 ![alt text](img/commmit-m.png)


**Git Log** <br>
Muestra una lista de los commits realizados, en orden cronológico inverso (el más reciente primero). Cada entrada incluye:
Historial de los cambios con autor y fecha 

```bas 
git log 
```
![alt text](img/log.png)

*Relice una modificacion al archivo work1 y al momento de preguntar su estado aparecio que habia sido modificado* 

```
git status
```
![alt text](img/loga.png)

**Como se ve el codigo con las modificacione o lo que no se ha subido**

![alt text](img/codigo.png)

<span style= "color:yellow">*M* = Modified </span>: Indica que un archivo ha sido modificado desde el último commit.
Git lo detecta como cambiado, pero aún no lo has agregado al staging area con . <BR>

 <span style="color:green">*U* = Untracked </span> : Significa que Git no está siguiendo ese archivo. Es un archivo nuevo que nunca ha sido agregado al repositorio. No se incluirá en ningún commit a menos que lo agregues con .


**El reset muestra los arcivos que he modificado y si quiero volver a lo que era ese archivo original**

```
git reset
```
![alt text](img/reset.png)

*Desaparecer todos lo que hemos hecho hasta ahora desplazandonos en la rama. Funcionan hacia atras como hacia delante*
```
git reset ---hard 6fcab15 
```
![alt text](img/resethard.png)

*Verificamos que no hay mas commits*
```
git log
```
![alt text](img/loghard.png)


**si modificaste work.java y quieres deshacer esos cambios**

```
git checkout --work3.java
```
![alt text](img/out.png)


## Mejorar la visualizacion del historial 

```
git log --graph 
git log --graph --pretty=oneline
git log --graph --decorate --al --oneline
```
![alt text](img/graph.png)
![alt text](img/pretty.png)

## Creacion alias 
Un alias en Git es una forma de crear comandos personalizados o abreviados para que no tengas que escribir comandos largos o repetitivos todo el tiempo.
Es como ponerle un apodo a un comando.

```
git config --global alias.tree "log --graph --decorate --al --oneline"
```
![alt text](img/alias.png)

**Ignorar ficheros**
El .gitignore es un archivo que le dice a Git qué archivos o carpetas debe ignorar, es decir, no seguir ni subir al repositorio.

```
 new-item .gitignore
```
![alt text](img/ignroreccreate.png)

*Confirmacion*
![alt text](img/ignore.png)

## Ver cambios en las lineas de codigo 
```
git diff
```
![alt text](img/diff.png)

*Guardar cambios*
```
git checkout work.java
```
![alt text](img/check.png)

*Desplazamiento en la rama*
```
git checkout  460fe63b0490e166641a8bc887186abf864ce830 ---Identificador commit o pantalla
```
![alt text](img/gitche.png)

*Me desplce al final del proyecto*
```
git checkout y el identificador del commit
```
![alt text](img/final.png)

*Indico cual es el punto en la rama en el que estoy, con HEAD y me mostrar donde estoy con el git tree (El alias creado anteriormente)*
```
git HEAD
```
![alt text](img/head.png)

**Historial de interaciones**
```
git reflog
```
![alt text](img/reflog.png)

### Versiones 
*marcar un punto en la rama, como una version*
```
git tag
```
![alt text](img/tag.png)

*Desplzarse en tags*
```
git checkout tag/clase_1
```
![alt text](img/tagcheck.png)
![alt text](img/tage.png)

**GIT BRANCH - SWITCH**
*creacion de ramas*
```
git branch medium
```
![alt text](img/branchc.png)

*cambiar de ramma*
```
git switch medium
```
![alt text](img/medium.png)

*combinar los cambios*
![alt text](img/merge.png)

*Los commit generalmente se hacen cuando el cambio que se añadio esta completamente realizado, cuando el cosdigo funciona. Pero si esstas trabajando a medio codigo y tienes que salirte de esas rama y no puedes hacer commit, la mejor opcion * 
```bash
git strash
````
![Comando stash](img/stash.png)

*Ver lista de stash*
````
bash
Git stash list
````
![alt text](img/listStash.png)

*Recuperar los cambios guardados*
```
git stash pop
````
![alt text](img/pop.png)

*Elimina una entrada del stash (una lista de cambios guardados temporalmente).
*
```
git stash drop
```
![alt text](img/drops.png)


*Borrar una rama*
```
git branch -n 
```
![alt text](img/-d.png)

*Ver las ramas*
````
git branch
````
![alt text](img/saw.png)

*El comando git reflog es una herramienta poderosa y poco conocida que te permite ver el historial de movimientos del puntero HEAD, incluyendo commits, cambios de rama, rebase, merge, y más.
*

```
git reflog
```
![alt text](img/reflog1.png)

