## Configuración Básica | git config

Configurar Nombre de Github
```ssh
     git config --global user.name "elo329"
```
Configurar Email de Github
```ssh	
     git config --global user.email elo329@usm.cl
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

## Recomendaciones
1. Mantenga una comunicación constante con su equipo de trabajo, esto permitirá y agilizará el desarrollo de sus proyectos.
2. Pónganse de acuerdo con su equipo para trabajar en distintos archivos o en distintas partes del mismo. Si trabajan en un mismo archivo, podrían experimentar conflictos a la hora de subir o bajar cambios del repositorio de github.
3. Hagan commits o compromisos constantemente (git commit), comentando los cambios que hagan. Los commits deberían partir siempre con alguna de las siguientes palabras: Agrega/Modifica/Arregla/Remueve.
4. Suban los cambios a github (git push origin master/main) constantemente, esto hará que, si se presenta un conflicto en su código, lo detecten y resuelvan rápidamente, perdiendo menos tiempo solucionando los conflictos o, en el peor de los casos, reescribiendo el código.
5. Bajen los cambios hechos por sus compañeros (git pull) inmediatamente después de subir sus propios cambios, esto permitirá que su repositorio local esté actualizado y hará que los conflictos en el código sean menos frecuentes (o no ocurran).