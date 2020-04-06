## Guía para manejo de repositorio Github
Esta guía contiene una guía para configurar el repositorio local y enviar las contribuciones desarrolladas al repositorio remoto.
### Requerimientos
* Node.js
* npm
* Git
### Configuración de en repositorio local
1. Clonar repositorio en carpeta de nuestro equipo local<br/>
`git clone https://github.com/svconectado/website.git`

2. Instalar dependencias de Proyecto<br/>
`npm install`

3. Corrección de vulnerabilidades<br/>
`npm audit fix `

4. Crear branch de trabajo local **feature/ nombre-de-lo-que-vas-a-hacer**<br/>
`git checkout -b feature/nombre-de-lo-que-vas-a-hacer`

5. Realización de commits en branch local<br/>
`git add files-changes`<br/>
`git commit -m “Mensaje de cambio”`

### Publicar cambios en repositorio remoto
1. Revisar si está configurado repositorio remoto<br/>
`git remote –v`

2. Realizar push a branch **feature/nombre-de-lo-que-vas-a-hacer** en repositorio remoto<br/>
`git push -u origin feature/nombre-de-lo-que-vas-a-hacer`

3. Crear pull request de cambios de push anterior<br/>

Cambiamos a branch: **feature/nombre-de-lo-que-vas-a-hacer** en repositorio remoto.<br/>

Llenamos todo el formato solicitado del pull request  y lo creamos.<br/>

### Cuando cambios son aceptados e incluidos en branch master de repositorio remoto
1. Eliminamos la branch local<br/>
`git checkout master`<br/>
`git branch -d feature/nombre-de-lo-que-vas-a-hacer`
2. Realizamos pull del repositorio remoto al local<br/>
`git pull origin master`

