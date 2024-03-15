## Configuración Básica | git config

Configurar Nombre de Github
```ssh
     git config --global user.name "dasdo"
```
Configurar Email de Github
```ssh	
     git config --global user.email dasdo1@gmail.com
```
Comprobar Configuraciones Actuales
```ssh
     git config --list
```

## Iniciando repositorio | git init

Iniciar GIT en la carpeta del proyecto
```ssh
     git init
```

## Clonando el repositorio | git clone
Clonar el repositorio de github
```ssh
     git clone <url>
```

## Añadiendo archivos | git add
Añadir un único archivo para el commit
```ssh
     git add <archivo>
```
Añadir todos los archivos dentro de un directorio
```ssh
	git add docs/
```
Añadir todos los archivos para el commit
```ssh
     git add .
```

## Haciendo compromisos | git commit
Hacer el primer commit
```ssh
     git commit -m "Texto que identifique por que se hizo el commit (Agrega/Modifica/Arregla/Remueve)"
```
Mostrar conflictos para el commit
```ssh
	git commit -a 
```

## Subiendo cambios a github | git push
Subir al repositorio
```ssh
     git push origin master/main
```
Subir un tag 
```ssh
     git push --tags
```

## Revisando el historial de versiones del proyecto | GIT LOG

Mostrar el historial de versiones
```ssh
     git log
```
Mostrar el historial de versiones resumido
```ssh
	git log --oneline --stat
```
Mostrar un gráfico del historial de versiones resumido
```ssh
	git log --oneline --graph
```

## Revisando los cambios hechos en un archivo desde el último commit| GIT DIFF
Mostrar los cambios realizados a un archivo
```ssh
	git diff
```