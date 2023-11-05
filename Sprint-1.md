# Checklist entrega
|check|atributo|valor|
|--|--|--
|X|Se puede acceder al repositorio | 2
|X|El APK está disponible en el repositorio | 2
|X|La versión a entregar aparece etiquetada como release | 2
|X|Todos los estudiantes contribuyen al uso del esquema GitFlow, y el código del release se encuentra en la rama principal | 2
|X|Hay evidencia de la reunión de equipo de la semana 3 y 4. Puede ser un acta, una bitácora, un video, etc. | 4
|X|La retrospectiva del inception cumple los criterios solicitados

# Releases:
- APK Release 2 Semana 4: [Release 2](https://uniandes-my.sharepoint.com/:u:/g/personal/ia_rojas2_uniandes_edu_co/EWspVSiK7NNPkQNvPsbfEuYBBR3Q8ilkUpgoMNRDOk0KEw?e=lkxZsm)
- APK Release 1 Semana 3: [Release 1](https://uniandes-my.sharepoint.com/:u:/g/personal/ia_rojas2_uniandes_edu_co/EcGwi9MYNSNIlArAiWZA4CoBiMEO2tUxzP9jySrM0JBZAA?e=gUmjQO)

# Arquitectura
## Patrón arquitectónico 
El proyecto tiene un patron arquitectonico en capas, con 3 capas principales:
- UI: muestra los datos en la interfaz.
- Domain: simplifica las interacciones de las capas de UI y Data.
- Data: contiene la logica del negocio y expone los datos de la aplicación.
![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/6ff95363-4094-426d-af7b-cccd138dd03c)

## Estilos arquitectonico
- Cliente-Servidor
- Proveedor-Consumidor
- MVVVM
- Repositorio
- DAO
- Adaptador de servicio

Adicionalmente estamos usando los patrones MVVM para manejar los datos en la interfaz y Repository para mapear los datos desde los diferentes origenes de datos.
<img width="1094" alt="Screenshot 2023-10-28 at 1 09 07 AM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/c10790dd-15ce-4a7a-8966-3e9ae04f45aa">

## Diagrama de clases
![diagrama-de-clases](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/111260034/cf4094d5-b031-4630-88ef-b082afb7d52c)


## Estrategia de pruebas

La estrategia de pruebas que utilizaremos combina pruebas exploratorias y e2e manuales, y pruebas e2e automatizadas con Expresso, en conjunto con pruebas de estres automaticas con monkeys, con una distribución de esfuerzo tipo cono de helado. A continuación explicamos a detalle las pruebas a implementar, donde podremos ver que hay mucho más esfuerzo en pruebas manuales:

<img width="288" alt="Screenshot 2023-10-29 at 6 31 50 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/c33a4b64-7343-41e5-a2d3-f307cbc30f8e">

1. Pruebas E2E automatizadas con Espresso:

- Álbumes: 
  1. Abrir la app y verificar que se cargan álbumes.
  2. Hacer click en el boton de crear y verificar que se carga la pantalla de creacion de álbum.
  3. Hacer click en crear álbum y verificar que se muestra error en los campos vacios.
  4. Completar los campos de creación, hacer click en crear álbum y verificar el mensaje de creación exitosa.
  5. Se debe navegar automaticamente a la lista de álbunes, y verificar que el nuevo álbum se creo exitosamente.
  6. Ir al detalle del álbum creado y verificar que los datos coinciden con los datos ingresados.  
- Artistas:
  1. Abrir la app, navegar al tab de artistas y verificar que se cargan los artistas.
  2. Hacer click en el boton de crear y verificar que se carga la pantalla de creacion de artista.
  3. Hacer click en crear artista y verificar que se muestra error en los campos vacios.
  4. Completar los campos de creación, hacer click en crear artista y verificar el mensaje de creación exitosa.
  5. Se debe navegar automaticamente a la lista de artistas, y verificar que el nuevo artista se creo exitosamente.
  6. Ir al detalle del artista creado y verificar que los datos coinciden con los datos ingresados. 
- Coleccionistas:
  1. Abrir la app, navegar al tab de Coleccionistas y verificar que se cargan los coleccionistas.
  2. Hacer click en el boton de crear y verificar que se carga la pantalla de creacion de coleccionista.
  3. Hacer click en crear coleccionista y verificar que se muestra error en los campos vacios.
  4. Completar los campos de creación, hacer click en crear coleccionista y verificar el mensaje de creación exitosa.
  5. Se debe navegar automaticamente a la lista de coleccionista, y verificar que el nuevo coleccionista se creo exitosamente.
  6. Ir al detalle del coleccionista creado y verificar que los datos coinciden con los datos ingresados. 

2. Pruebas manuales:

- Álbumes: 
  1. Abrir la app y verificar que se cargan álbumes.
  2. Hacer click en el boton de crear y verificar que se carga la pantalla de creacion de álbum.
  3. Hacer click en crear álbum y verificar que se muestra error en los campos vacios.
  4. Completar los campos de creación, hacer click en crear álbum y verificar el mensaje de creación exitosa.
  5. Se debe navegar automaticamente a la lista de álbumes, y verificar que el nuevo álbum se creo exitosamente.
  6. Ir al detalle del álbum creado y verificar que los datos coinciden con los datos ingresados.  
- Artistas:
  1. Abrir la app, navegar al tab de artistas y verificar que se cargan los artistas.
  2. Hacer click en el boton de crear y verificar que se carga la pantalla de creacion de artista.
  3. Hacer click en crear artista y verificar que se muestra error en los campos vacios.
  4. Completar los campos de creación, hacer click en crear artista y verificar el mensaje de creación exitosa.
  5. Se debe navegar automaticamente a la lista de artistas, y verificar que el nuevo artista se creo exitosamente.
  6. Ir al detalle del artista creado y verificar que los datos coinciden con los datos ingresados. 
- Coleccionistas:
  1. Abrir la app, navegar al tab de Coleccionistas y verificar que se cargan los coleccionistas.
  2. Hacer click en el boton de crear y verificar que se carga la pantalla de creacion de coleccionista.
  3. Hacer click en crear coleccionista y verificar que se muestra error en los campos vacios.
  4. Completar los campos de creación, hacer click en crear coleccionista y verificar el mensaje de creación exitosa.
  5. Se debe navegar automaticamente a la lista de coleccionista, y verificar que el nuevo coleccionista se creo exitosamente.
  6. Ir al detalle del coleccionista creado y verificar que los datos coinciden con los datos ingresados. 
- Verificación de diseño y colores:
  1. Verificar que todas las pantallas tengan los colores indicados en Dark mode.
  2. Verificar que todas las pantallas tengan los colores indicados en Light mode.
  3. Verificar que la pantalla de álbumes coincida con el diseño de figma.
  3. Verificar que la pantalla de detalle álbum coincida con el diseño de figma.
  3. Verificar que la pantalla de crear álbum coincida con el diseño de figma.
  4. Verificar que la pantalla de artistas coincida con el diseño de figma.
  4. Verificar que la pantalla de detalle artista coincida con el diseño de figma.
  4. Verificar que la pantalla de crear artista coincida con el diseño de figma.
  5. Verificar que la pantalla de coleccionistas coincida con el diseño de figma.
  5. Verificar que la pantalla de detalle coleccionista coincida con el diseño de figma.
  5. Verificar que la pantalla de crear coleccionista coincida con el diseño de figma.
- Offline:
  1. Abrir la aplicación sin internet y verificar que el mensaje de sin conexion aparece.
  2. Navegar por la aplicación y verificar que se carguen los datos que estan en la base de datos de la aplicación.
  3. Navegar al detalle de álbum, artista y coleccionista y verificar que se cargan los datos de cache.
  4. Intentar crear un álbum, artista y coleccionista y verificar que un mensaje de error aparece.

3. Pruebas de estres:
- Configurar pruebas de estrés, con el Monkey Test de Android, para ejecutar pruebas de estrés aleatorias de la aplicación.
- Ejecutar las pruebas por 10 minutos, y repetirlas en cada release.
- Ejecuta pruebas de estrés con diferentes configuraciones para simular una amplia variedad de condiciones y comportamientos del usuario.
Registra y analiza los resultados de las pruebas con monkeys para identificar problemas, bloqueos o cierres inesperados que puedan surgir durante el estrés aleatorio.

4. Pruebas de unidad:

Durante los sprint se estaran desarrollando prueban unitarias para el viewmodel y el repositorio.


