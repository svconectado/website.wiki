## Requerimientos:
- [Git](https://git-scm.com/downloads)
- [Node.js](https://nodejs.org/es/download/)
- [PHP](https://www.php.net/)
  - [GNU/Linux](https://www.atlantic.net/vps-hosting/como-instalar-de-linux-apache-mysql-php-lamp-con-debian-8/)
  - [Windows](https://www.how2shout.com/how-to/install-wamp-server-windows-10-step-by-step-tutorial-guide.html)
- [Wordpress](https://wordpress.org/download/)

## Pasos:

Luego de haber instalado los requerimientos listados, hay que seguir ciertos pasos de configuración.


#### Configurar Wordpress

***

**1. Agregar carpeta del proyecto `wordpress` al servidor `PHP`**

Para poder proseguir hay que descomprimir el archivo de `Wordpress` que fué descargado. Ahora se procede con mover la carpeta descomprimida hacia la ruta donde se almacenan nuestros proyectos `PHP`. Seguir las instrucciones según el S.O (Sistema Operativo) que se esté utilizando.

- [Windows](https://www.santiagobarrionuevo.com/ejecutar-codigo-php-en-nuestra-pc-con-wamp/)
- GNU/Linux

  - Abrir consola y entrar con permisos de `super usuario(root)`
  - Brindar permisos de escritura a la ruta `/var/www/html` con el comando
    ```bash
      chmod 755 /var/www/html
    ```
  - Mover la carpeta de `wordpress` a la ruta `/var/www/html`

**2. Instalar plugins de `Wordpress` necesarios**

Se necesitan instalar cuatro plugins:

- [wp-graphql](https://github.com/wp-graphql/wp-graphql)
- [wp-graphiql](https://github.com/wp-graphql/wp-graphiql)
- [Advanced Custom Fields](https://www.advancedcustomfields.com/)
- [WPGraphQL for Advanced Custom Fields](https://www.wpgraphql.com/acf/)

**Proceso de instalación - Plugins**

  - Ingresar a la carpeta que contiene el proyecto de `Wordpress`
  - Ingresar a la carpeta `wp-content/plugins`
  - Abrir la consola del S.O en la ruta de la carpeta `wp-content/plugins`
  - Clonar [wp-graphql](https://github.com/wp-graphql/wp-graphql) con el comando
```git
git clone https://github.com/wp-graphql/wp-graphql
```

- Clonar [wp-graphiql](https://github.com/wp-graphql/wp-graphiql) con el comando
```git
git clone https://github.com/wp-graphql/wp-graphiql
```

- Descargar el archivo que contiene el plugin [Advanced Custom Fields](https://www.advancedcustomfields.com/)
- Descargar el archivo que contiene el plugin [WPGraphQL for Advanced Custom Fields](https://www.wpgraphql.com/acf/)
- Entrar a tu carpeta de `Descargas` y descomprimir los archivos recién descargados, dentro de cada una de las dos carpetas extraídas hay otra que contiene el plugin, estas carpetas tienen como nombre `advanced-custom-fields` y `wp-graphql-acf` respectivamente.
- Ingresar a la carpeta que contiene el proyecto de `Wordpress`
- Ingresar a la carpeta `wp-content/plugins`
- Pegar las carpetas `advanced-custom-fields` y `wp-graphql-acf` recién extraídas de los plugins descargados.

**Activación de los plugins**

Ahora se procede con activar los plugins, para ello hay que abrir nuestro navegador e ingresar al servidor local de `PHP`, normalmente es `http://localhost`, además de agregar el nombre de la carpeta que contiene nuestro proyecto de `Wordpress`, dando como resultado algo parecido a `http://localhost/wordpress`

Si es primera vez que entras a esa dirección del navegador, `Wordpress` te mostrará instrucciones para poder completar el proceso de configuración, recuerda bien las credenciales que asignaste en la configuración.

Posteriormente entrar a la dirección `http://localhost/wordpress/wp-admin` para iniciar sesión en `Wordpress` y configurar los plugins.

- **Pasos**
   - Entrar al menú de configuración de `Wordpress`, seleccionar `Plugins` -> `Plugins instalados`

        ![Plugins instalados](https://user-images.githubusercontent.com/13499566/78510891-c76daa80-7755-11ea-9f92-227d1bca6ffc.png)

   - Activar los plugins

     ![Activar plugins](https://user-images.githubusercontent.com/13499566/78510927-fab03980-7755-11ea-9898-0e0fad45077d.png)
     ![Activar plugins](https://user-images.githubusercontent.com/13499566/79944186-1db23d00-8428-11ea-8f70-59c8511c7715.png)
     ![Activar plugins](https://user-images.githubusercontent.com/13499566/79944185-1d19a680-8428-11ea-90b9-ca692c374bf7.png)



  - Una vez activados se mostrará los siguientes iconos;
 
    ![Plugin Instalado](https://user-images.githubusercontent.com/13499566/79944416-b052dc00-8428-11ea-997c-5b9efe5b356f.png)



  - Configurar [`permalinks`](https://wordpress.org/support/article/using-permalinks/) de `Wordpress`
    - Entrar al menú de configuración de `Wordpress`, seleccionar `Configuraciones` -> `Permalinks`, seleccionar `Post name` y guardar los cambios

      ![Permalinks](https://user-images.githubusercontent.com/13499566/78511089-3992bf00-7757-11ea-8030-8acab2e71568.png)

  - Verificar que el endpoint de `graphql` está configurado correctamente y que podremos hacer uso de el.
    Entrar a la ruta donde se encuentra el proyecto de `Wordpress` http://localhost/wordpress/graphql, se tendrá que mostrar un mensaje como el siguiente el cual confirma que está bien configurado nuestro endpoint

    ```json
    {
    "errors":
       [
         {"message":"GraphQL Request must include at least one of those two parameters: \"query\" or \"queryId\"","category":"request"}
       ]
    }
    ```

#### Configurar Gatsby

***

**1. Instalar [`gatsby`](https://www.gatsbyjs.org/tutorial/part-zero/#using-the-gatsby-cli) de manera global**

Abrir la consola del S.O(Sistema Operativo), digitar
```bash
npm install -g gatsby-cli
```

**2. Clonar el repositorio del website de `El Salvador Conectado`**

- **Pasos**

  - Debes de entrar a la dirección de archivos donde gustar tener el proyecto del website
  - Abrir la consola del S.O en la dirección ya escogida
  - Clonar el repositorio con el siguiente comando
  ```git
  git clone https://github.com/svconectado/website
  ```

**3. Configurar el proyecto del `website`**

- **Pasos**

  - Entrar a la carpeta del `website`
  - Abrir con un editor de texto el archivo llamado `gatsby-config.js`
  - Modificar donde encuentres el atributo `url:` ya que tienes que colocar la ruta donde se encuentra el endpoint de `Wordpress` que hace uso de `graphql`, el cual en éste ejemplo fué http://localhost/wordpress/graphql
  - Guardar el archivo `gatsby-config.js`
  - En la misma ruta raiz donde se encuentra el proyecto de `website` abrir la consola del S.O y digitar el comando
  ```bash
  npm install
  ```

  - Para empezar el funcionamiento del website, digitar el comando
  ```bash
  npm run develop
  ```

    Al terminar de hacer los procesos necesarios te dará la instrucción que ya puedes acceder a el sitio desde la ruta [http://localhost:8000/](http://localhost:8000/) y con ese dar por finalizado el proceso de configuración local del sitio web de `El Salvador Conectado`

<br>

**[Errores] Posibles errores a la hora de compilar el proyecto con el comando `npm run develop`:**

Si se muestra en consola o en el navegador un mensaje como el siguiente, quiere decir que nuestro `Wordpress` no tiene contenido para mostrar, por tal motivo trata de agregar contenido básico desde la ruta de administración de `Wordpess` http://localhost/wordpress/wp-admin y con eso debería de bastar para que el error no se siga mostrando.

![Errores](https://user-images.githubusercontent.com/13499566/78511801-ad839600-775c-11ea-80b6-aabc90ee9979.png)

