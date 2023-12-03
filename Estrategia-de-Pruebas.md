## Aplicación bajo pruebas

* Nombre de la aplicación: Vinilos

### Versión
* Sprint 1: https://github.com/leinaro/MISW-4203-2023-15-Vinilos/wiki/Releases#release-2---semana-4
* Sprint 2: https://github.com/leinaro/MISW-4203-2023-15-Vinilos/wiki/Releases#release-4---semana-6
* Sprint 3: Pendiente

### Descripción
Aplicación para ver artistas, álbumes y coleccionistas.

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

### Modelo de GUI
* [Figma](https://www.figma.com/file/GH6DKndEjJgN9b8UXOnIV5/app-Movil?type=design&node-id=0-1&mode=design&t=qRG7oHxs2Pu5C6xk-0)
* [Prototipo](https://www.figma.com/proto/GH6DKndEjJgN9b8UXOnIV5/app-Movil?type=design&node-id=1-4&t=NX4rcG3m3lpOHzyh-1&scaling=scale-down&page-id=0%3A1&mode=design)
<img width="545" alt="Screenshot 2023-11-13 at 3 20 39 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/f9cacc41-fb22-4f39-a48b-48624a7aa68b">

## Contexto de la estrategia de pruebas

### Objetivos:
Diseñar y automatizar las pruebas de unidad, sistema, integración y aceptación, incluyendo pruebas de reconocimiento, de extremo a extremoy escenarios de validación de datos, usando las técnicas manual y automatizadas, adicionalmente se quiere reportar al menos 5 incidencias detectadas en la aplicación Vinilos, durante los 3 sprints.
- Agregar pruebas unitarias con cobertura de 80% ignorando compoentes de UI.
- Agregar pruebas e2e a los funcionalidades principales de listar albumes, artistas y coleccionistas.
- Agregar validaciones de codigo estatico con Lint y Sonar.
- Automatizar la ejecución de pruebas para cada PR.
- Diseñar y ejecutar pruebas de UX, usabilidad y accesibilidad
### Duración de la iteración de pruebas

Se definió la duración del plan de pruebas de 3 sprints.

### Presupuesto

4 desarrolladores con experiencia en desarrollo de aplicaciones mobiles y automatización de pruebas.
24 horas hombre para el desarrollo de las funcionalidades del sprint 
12 horas hombre para la automatización de pruebas.
6 horas hombre para la ejecución de las pruebas.

En promedio la hora de trabajo del desarrollador según el mercado en latinoamérica oscila entre 20 y 25 dolares la hora.

por tanto, se usará un presupuesto de 1100 dolares para el sprint.
 

### TNT (Técnicas, Niveles y Tipos) de pruebas

La estrategia de pruebas que utilizaremos combina pruebas exploratorias y e2e manuales, y pruebas e2e automatizadas con Expresso, en conjunto con pruebas de estres automaticas con monkeys, con una distribución de esfuerzo tipo piramide. A continuación explicamos a detalle las pruebas a implementar, donde podremos ver que hay mucho más esfuerzo en pruebas manuales:

Nivel | Tipo | Técnica | Objetivo
-- | -- | -- | --
**Unitarias:** Crear los pipelines para ejecutar pruebas unitarias cada vez que se hace un push al repositorio. | funcionales, caja blanca, enfoque positivo y negativo. | automatizadas | 
**Sistema:** Ejecutar las pruebas exploratorias, y Reporte de incidencias. | funcionales, no funcionales, caja negra y/o enfoque positivo y negativo | manual y automatizadas | 
**Integración:** Diseño y ejecución  de pruebas end-2-end para reproducir los flujos principales. | funcionales, no funcionales, caja negra y/o enfoque positivo | manual y automatizadas | 
**Aceptación:** Diseñar y ejecutar pruebas que permitan establecer que se cumplen los criterios de aceptación de cada HU | funcionales, caja negra y/o enfoque positivo | manual y automatizadas | 

## Escenarios de pruebas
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

## Fragmentación de dispositivos

Para la ejecución de pruebas se utilizaron diferentes dispositivos:

Dispositivo | Sistema Operativo
------------|------------------
Pixel 3a | Android 14
S22 Ultra | Android 13
Xiaomi 10T | Android 12
Motorola G20 | Android 11
Pixel 5 | Android 11
Galaxy Note 9 | Android 10

5. pruebas de UX, accesibilidad y usabilidad.

- Se debe ejecutar pruebas manuales con la ayuda de la herramienta **talkbar** 
- Se deben ejecutar pruebas con la herrmienta **prueba de accesibilidad** 
- se deben reportar los bugs encontrados con cada herramienta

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


# Resultados Sprint 2


## Ejecución de pruebas con monkeys.

Se ejecutaron pruebas empleando "monkey testing" en la aplicación vinilos con una semilla de 10,000. Esta metodología ha permitido la detección proactiva de posibles vulnerabilidades, bugs y cuellos de botella, asegurando una optimización profunda en la aplicación. 

Video de ejecucion de monkeys.
[monkeys.webm](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/dcbbabe1-0b98-410c-91aa-b6585d1762f0)

## Ejecución de pruebas con TestLab.

Se llevó a cabo un set de pruebas en Teslab de Firebase utilizando tres dispositivos distintos, y los resultados fueron satisfactorios. se puede ver en las capturas que se probaron las funcionalidades y rendimiento, la herramienta no reportó ninguna incidencia significativa.

![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/6d8b0188-1e25-49d7-942c-70eea34e1232)

Clústeres de capturas de pantalla

![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/48cb94f6-810f-488a-bcb0-c60ebd8f3755)


## Ejecución de pruebas con Espresso.

Para el sprint 2 se crearon 2 pruebas e2e nuevas y se actualizaron las pruebas existentes para cubrir los escenarios mensionados en el plan de pruebas, Listar álbum, Detalle álbum, Crear álbun, Listar artista, Detalle artista, Listar Coleccionista y Detalle Coleccionista. Estas pruebas incluyen validaciones para algunos de los bugs reportados en el sprint 1, como lo es la valición de campos al crear álbum, mensaje de confirmación al crear álbum exitosamente y los placeholder de las imagenes cuando hay error.

Evidencía de la ejecución de las pruebas:

<img width="1436" alt="Screenshot 2023-11-19 at 8 16 17 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/5e068b8d-4964-4c9a-8369-1b643e2afe31">

https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/15082a47-0bfc-404f-b15f-4fe2cc531b6f


## Ejecución de pruebas unitarias.

En este Sprint se agregaron pruebas unitarias al viewmodel, y al repositorio hasta el 100% 

<img width="723" alt="Screenshot 2023-11-19 at 9 35 34 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/5f42b59c-31be-4435-83dd-e0f30cea32f5">

# Resultados Sprint 3 

## Ejecución de pruebas con monkeys.

Se ejecutaron pruebas empleando "monkey testing" en la aplicación vinilos con una semilla de 10,000. Esta metodología ha permitido la detección proactiva de posibles vulnerabilidades, bugs y cuellos de botella, asegurando una optimización profunda en la aplicación.

Video de ejecucion de monkeys.[monkeys semana 8.webm](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/10e132a2-c559-4922-86e8-9e232178db61)

## Ejecución de pruebas con TestLab.

Se llevó a cabo un set de pruebas en Teslab de Firebase utilizando tres dispositivos distintos, y los resultados fueron satisfactorios. se puede ver en las capturas que se probaron las funcionalidades y rendimiento, la herramienta no reportó ninguna incidencia significativa.

<img width="1233" alt="Screenshot 2023-12-03 at 3 05 36 AM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/ab9dc905-76a8-48d8-a140-321c9e620a28">

Problemas de la prueba 
<img width="1184" alt="Screenshot 2023-12-03 at 3 09 43 AM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/bb7ed0e7-c2cf-4ecc-9edd-a66311af8e6c">

Grafico de ratreo

![grafico de ratreo](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/93b598d6-3930-4690-86dc-ff31bd55e90f)

Desempeño

<img width="1241" alt="Screenshot 2023-12-03 at 3 13 18 AM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/3ef7b89b-d732-4992-b5fd-c5d7b910e12c">


## Ejecución de pruebas con Espresso.

Para el sprint 3 se actualizaron las pruebas para funcionar con los cambios de internacionalizacion y se actualizaron los flujos de pruebas e2e para validar que se agregar album a artista. 

Evidencía de la ejecución de las pruebas:


[espreso 8.webm](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/116a5785-1d31-45e3-aebe-cbda7671e27e)


## Ejecución de pruebas unitarias.

En este Sprint se agregaron más pruebas unitarias para intentar subir la cobertura del codigo. Se alcanzo una cobertura de codigo de 42% 
<img width="560" alt="Screenshot 2023-12-03 at 3 32 59 AM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/47e2419c-d46e-4139-8e8f-6f0975b03865">

<img width="300" alt="Screenshot 2023-12-03 at 3 33 26 AM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/44a7064c-cc8e-4114-930c-6f4fdcf8dcf0">







