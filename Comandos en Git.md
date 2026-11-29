# Comandos en Git

> ### Cree un alias en MacOS para ir directo a la carpeta donde está mi proyecto de practica git
> 
>nano ~/.zshrc (Abrir el archivo de configuración de la terminal)

>alias iragit="cd /Users/realpex/Desktop/Hello\ Git" (Añadir alias)

>Presionar "Control + O" para guardar

>Presionar "Enter" para confirmar el nombre del archivo

>Presiona "Control + X" para salir del editor "nano"

>source ~/.zshrc (Aplicar los cambios sin reiniciar la terminal)




### 1. Saber que hay en carpeta

~~~
	ls
~~~

### 2. Cambiar de directorio

~~~
	cd
~~~

### 3. Limpiar la vista en terminal

~~~
	clear
~~~

### 4. Crear carpeta

~~~
	mkdir "Nombre"
~~~

### 5. Retroceder de carpeta 

~~~
	cd ..
~~~

### 6. Incluir todo lo de la carpeta (Se usa punto)

~~~
	. 
Ejemplo (Abrir todo lo que hay en la carpeta:
	open .
~~~

### 7. Comando para abrir VS Code desde terminal 

~~~
	code .
~~~

### 8. Establecer configuración a nivel global de nombre

~~~
	git config --global user.name "Nombre"
~~~

### 9. Establecer configuración a nivel global de nombre
~~~
	git config --global user.name "Nombre"
~~~

### 10. Establecer email a nivel global

~~~
	git config --global user-email "Nombre@dominio.com"
~~~

### 11. Inicializar el contexto de un control de versiones en la raíz del proyecto
	
~~~
	git init
~~~

### 12. Cambiar nombre de rama principal de master a main

~~~
	git branch -m main
~~~

### 13. Ver el estado de git

~~~
	git status
~~~

### 14. Agregar los ficheros a git

~~~
	git add nombre_del_ficher.extension
~~~

### 15. Crear un commit 
	
~~~
	git commit -m "Mensaje"
~~~

### 16. Ver los commits 
	
~~~
	git log
~~~

### 17. Situarnos en un punto concreto
	
~~~
	git checkout nombre_del_ficher.extension

	git checkout 844939c (hash del commit ej: 844939c...)

    git checkout HEEAD 
~~~

### 18. Volver a la última 
	
~~~
	git reset
~~~

### 19. Ver como rama los commits
	
~~~
	git log --graph
~~~

### 20. Que se vea más bonito
	
~~~
	git log --graph --pretty=oneline

	git log --graph --decorate --all --oneline
~~~

### 21. Poner un alias a comandos para ejecutar con un alias

~~~
	git configuración --globañ alias.tree "log --graph --decorate --oneline"
	
	(Con el alias tree se hace todo lo que esta entre comillas)
~~~

### 22. Como crear un fichero git ignore para ignorar cosas que no queremos 
	
~~~	
	touch .gitignore (crea un fichero .gitignore)

	Adentro ponemos los ficheros que no queremos tener en cuenta

	**/(nombre del fichero)
	**/.DS_Store (Fichero del sistema MacOS)
~~~

### 23. Para ver las diferencias que hemos hecho con referencia al commit

~~~
	git diff
~~~

### 24. Para resetear cambios o situarnos n un punto concreto de nuestra linea de tiempo
	
~~~	
	git reset --hard 844939c (-- porque es un parámetro)

	(funciona tanto adelante como atrás)
~~~

### 25. Para revisar el historial completo de interacciones que hemos hecho en git

~~~
	git reflog

	(Es el log completo)
~~~

### 26. Crear un tag (versiones o puntos importantes) ej la V 1.0 o la V 1.2
	
~~~	
	git tag dia_1

	(por buenas practicas los tags deben ser todos en minúscula y
	cuanto mucho con guiones bajos)
~~~

### 27. Agregar al área de stage todo lo que este pendiente
	
~~~	
	git add . 

	(El punto "." significativo todo lo que está en la carpeta)
~~~

### 28. Para desplazarse entre tags
	
~~~	
	git checkout tags/dia_1

	(Esto mueve el HEAD al tag)
~~~

### 29. Moverse al final

~~~	
	git checkout main
~~~

### 30. Comando para eliminar un commit en concreto de la línea de tiempo
	
~~~	
	git revert e4f5g6h

	(Este comando puede ser algo peligroso y no se usa a menudo)
	(Hacer revert con el HEAD puede ser peligroso y borrar en lo que has estado trabajando)
~~~

### 31. Crear ramas (branch)
	
~~~	
	git branch nombre_de_la_rama
~~~

### 32. Moverse a una rama
	
~~~	
	git switch nombre_de_la_rama	

	git switch main (rama main)
~~~

### 33. Comando para emerger o combinar los cambios entre ramas 
	
~~~	
	git merge main (fusionar)
~~~

> ### Conflicto en GIT es cuando personas de dos ramas cambian la misma linea de código, si cambiarán el mismo fichero pero no la misma línea igual deja emerger ambas.


### 34.Guardar temporalmente para continuar más tarde sin hacer un commit con stash
	
~~~	
	git stash (No genera un nuevo commit) 
~~~

### 35.Ver los stash - proyectos sin terminar 

~~~	
	git stash list
~~~

### 36. Recuperar todo lo que dejé para trabajar más tarde 
	
~~~	
	git stash pop
~~~

### 37. Eliminar un stash
	
~~~	
	git stash drop

	git stash drop . (Elimina todos los stash)
~~~

### 38. Ver diferencias entre ramas con git diff 
	
~~~	
	git diff nombre_de_rama
~~~

> ### Dejar ramas suele crear problemas con el paso del tiempo porque se acumulan y es un caos. Por lo que se eliminan una vez que ya emergen en la rama main.


### 39. Eliminar ramas

~~~	
	git branch -d nombre_de_rama (-d es el comando para eliminar)
~~~

> ###Las ramas en git son consideradas áreas de trabajo temporales, de cosas en las que se trabaja. Con algo en concreto pero en la que luego todo emergerá en la rama main


> ### Todos los commit y las ramas no se eliminan del todo pero si las eliminan de un área de trabajo para que no estorben. Pero se pueden acceder luego de ellos de una forma de ser necesario.

  








