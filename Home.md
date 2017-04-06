### GIT Cheatsheet


>Staging index: 	Es una carpeta especial donde se guardan los archivos que estan listos para ser
		subidos al repositorio.

>"texto" se deben incluir las comillas.  
>\<texto> solo se debe introducir el texto.

>Si hay un: || al final de una linea, significa que todas las lineas con la misma señal, son equivalentes.

>Rama (o branch) = en git podemos tener distintas "versiones" de nuestro programa, cada una de estas lineas 
		  independientes de programacion se llama branch o rama.


Configurar tu usario

	git config --global user.name "tu nombre"
	git config --global user.email "tu mail"


Crear un repositorio (_Es mas recomendable crearlo on-line y bajarlo con git clone_)

	git init
	git add README.md
	git commit -m "mensaje de primer commit"
	git remote add origin https://github.com/<nombreDeUsuario>/<nombreDelRepositorio>.git
	git push -u origin master

Bajar un repositorio existente

	git clone <direccion del repositorio> (Web o en tu pc)


Subir un cambio

	git add <nombre del archivo> || 	           -> Agrega el archivo al staging index
	git add .                    ||                -> Agrega **todos **los cambios al staging index
	git commit -m "mensaje explicando los cambios" -> Confirma y prepara los cambios
	git push -> Lo sube al repositorio remoto


Bajar los cambios

	git pull -> Agarra todos los datos del repositorio global y los escribe en nuestro repositorio local 

Conocer el status de tu git (_Si estas actualizado, en que branch estas, el estado del staging index_)

	git status


Pisar lo que sea que modificaste y escribir lo que esta en el repositorio (_Usar con cuidado_)

	git fetch origin               -> Baja lo que esta en el repositorio al staging index
	git reset --hard origin/master -> Pisa todo lo que exista con lo que se bajo previamente


Borrar un archivo del repositorio

	git rm <archivo a eliminar>    || -> Se elimina de tu repositorio local, y pone en el staging index que se borre del repositorio remoto
	git rm -r <carpeta a eliminar> || -> Elimina la carpeta y todos los archivos que contenga
	git commit -m "msj"
	git push                          -> Se elimino del repositorio


Borrar archivo del staging index

	git reset HEAD <nombre del archivo>	


Deshacer los cambios a un archivo y volverlo a como estaba en el ultimo commit

	git checkout -- <nombre del archivo>


Ver el historial de commits

	git log           		|| (Presionar 'Q' para dejar de ver commits) 				
	git log --oneline 		||								
	git log --oneline --decorate	|| (Este te da mas info de una manera bastante comoda)


Crear una rama

	git branch <nombre de la rama nueva> 	  ||   -> Aca seguis en la rama que estabas antes
	git checkout -b <nombre de la rama nueva> ||   -> Aca te deja parado en la rama nueva
	git push origin <nombre de la rama nueva>      -> aca subimos la rama al repositorio remoto


Cambiar a otra rama

	git checkout <rama a utilizar>


Ver las ramas existentes

	git branch    ||  -> Aca solo ves las locales
	git branch -a ||  -> Aca ves tambien las remotas


Borrar una rama

	git branch -d <rama a borrar> ||
	git branch -D <rama a borrar> || -> Si no se pudo borrar con el comando anterior este la borra si o si
	git push origin :<rama a borrar> -> Ahi la borramos del repositorio remoto


Fusionar (mergear) dos ramas (_se debe estar posicionado en la rama que va a quedar la union_)

	git merge <rama a unir con la actual> ||
	git merge --squash                    ||        -> Añade los cambios en un solo commit
	git status                                      -> Vemos si en algun archivo hay algun problema
	(Vamos al archivo problematico, si existe, y vamos a encontrar señales en 
	las areas conflictivas, elegimos que dejar y borramos las señales)
	git add <nombre del archivo problematico>       -> Solo si lo hubo
	git diff <rama en la que estas> <rama objetivo> -> Sirve para asegurarse que todo quedo bien, es opcional
	git commit -m "mensaje sobre el la union de las ramas"
	git push


Abortar mergeo

	git merge --abort


Regresar a un commit anterior (_Podemos crear una rama a partir de dicho commit_)

	git log --oneline                       -> Nos aparecen los codigos de los commits
	git checkout <codigo de commit a revisar>
	git checkout <rama en la que estabamos> -> Regresamos a la normalidad



Ponerle un tag annotated a un commit (_un tag annotated es como un puntero a un commit, podes acceder a este mas facil_)

	git tag <nombre nuevo> <codigo de comit a cambiar> (Si no ponemos el segundo parametro es el commit actual por defecto)
	git push origin <tagname> || -> subis el tag al respositorio remoto
	git push origin --tags    || -> subis todos los tags

Ponerle un tag lightweight a un commit (_un tag lightweight tiene mucha mas informacion que un tag annotated_)

	git tag -a <nombre nuevo> -m "msj con info sobre el comit"
	git push origin <tagname> || -> subis el tag al respositorio remoto
	git push origin --tags    || -> subis todos los tags

Ver los tags que se han creado

	git tag

Ver info sobre un commit

	git show <tag o hash>

---
NOTA:	
En lugar de hacer: 

	git add .
	git commit -m "msj"  

se puede usar el comando:

	git commit -a -m "msj"

que hace todo en uno, si uno agrega un archivo previamente inexistente, no va a entrar al commit,
si en cambio, se modifico un archivo previamente existente, si entra.


Podemos crear atajos, para usar comandos mas comodos

	git config --global alias."aliasNvo" "aliasViejo"

ej:


	git config --global alias.ci commit (git ci -m "msj")

	git config --global alias.unstage 'reset HEAD --'

(-- seria el parametro, si es mas de una palabra se usan comillas)


Mensaje mas detallado del commit

	git add .
	git commit
	git push

Al hacer "git commit" nos abre una ventana para escibir,
la primera linea es el nombre del commit, la de abajo son aclaraciones.
Para escribir se apreta la 'i', para salir guardando es :wq y para salir sin guardar es :!q.



Manejando ramas:


Si cambias algo y quere guardarlo en otra rama, tenes que commitear antes para que los cambios pasen
a la rama nueva, no es encesario pushear los cambios. Si no commiteas git ignora los cambios y solo
se ocupa del codigo que estaba en el ultimo commit.

Si alguien pushea antes que vos, tenes que hacer un commit **añadiendo** tus cambios, hacer git pull y mergear a mano.
Una vez resueltos todos los conflictos, hace un commit con añadiendo los cambios y pushea en paz


