# Aprendiendo Git & GitHub
## 1. Inicializar el repositorio git
```
git init
```
- este comando permite inicializar el repositorio
## 2. Enviar archivos al area de preparacion
```
git add .
```
- enviar todos los archivos modificados o

```
git add .
```
git add index.html README.md
- seleccionar los archivos
## 3. Asignar una descripcion
```
git commit -m "archivos modificados"
```
# publicacion en github
- crear un repositorio en gituhb 
## Asociar el repositorio local con el repositorio remoto
```
git remote add origin https://github.com/CanaviriGG/ramas-Git-Fullstsck.git
```
## verificar si ya esta asociado el repositorio local con el repositorio remoto
```
git remote -v
```
## publicar todos los cambios en github
```
git push origin master
```
## Crear una nueva rama 
```
git branch
git branch desarrollo
```
## cambiar a la nueva rama 
```
git switch desarrollo
git checkout desarrollo
```

