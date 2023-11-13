## Aplicación bajo pruebas

* Nombre de la aplicación: Vinilos

### Versión
* Sprint 1: https://github.com/leinaro/MISW-4203-2023-15-Vinilos/wiki/Releases#release-2---semana-4
* Sprint 2:
* Sprint 3:

### Descripción
Aplicación para ver artistas, albunes y coleccionistas.

### Funcionalidades Core
- Listar Albumes
- Crear Album
- Ver detalle album
- Listar Artistas
- Crear Artista
- Ver detalle artista
- Listas Coleccionistas
- Agregar album a artista
- Ver detalle coleccionista

### Arquitectura
* [Arquitectura Sprint 1](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/wiki/Sprint-1#arquitectura)
* [Arquitectura Sprint 2](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/wiki/Sprint-2#arquitectura)
* [Arquitectura Sprint 3](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/wiki/Sprint-3#arquitectura)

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

# Resultados Sprint 1
En el siguiente archivo de Excel se muestra el resultado de la ejecución de las pruebas del Sprint 1 y las evidencias.

[Pruebas Sprint 1](https://uniandes-my.sharepoint.com/:x:/g/personal/jd_rios2_uniandes_edu_co/EZNYw9gnznNKtOTKX7LE4r8Bt2sZDJMF1L82i0Jdm0FlJw?e=tlENDC)

Documento de pruebas en formato PDF
[Pruebas Vinilos.pdf](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/files/13329910/Pruebas.Vinilos.pdf)

Documento de pruebas en formato JPG
![Pruebas Vinilos_page-0001](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/74ef88a8-0605-404c-b337-b00c2a773618)


las pruebas end to end se ejecutaron correctamente para los tareas de la entrega

![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/a252d384-72c0-43fb-a628-a0da9b6c0916)

video ejecución de pruebas con Espresso

[Pruebas Espresso](https://uniandes-my.sharepoint.com/:v:/g/personal/jd_rios2_uniandes_edu_co/EeMMT_UHEadHs3l3_nmzXKgBr3s62kUkBN4tAUYA0SEyGw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=zqSZtM)
