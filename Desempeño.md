# Version bajo prueba: [Release 3 - semana 5](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/wiki/Releases#release-3---semana-5)

## Micro Optimizaciones

Para revisar las micro optimizaciones del proyecto de Vinilos, se analizo el codigo con Lint y adicionalmente se instalo el plugin de SonarLint en Android Studio, para ayudar a mantener las optimizaciones durante el tiempo de desarrollo. 

- Lint 

Al inspeccionar el código con Lint, nos encontramos 19 errores, 117 warnings, 26 weak warnings y 173 typos.

<img width="675" alt="Screenshot 2023-11-17 at 10 46 45 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/dcc459f2-0b03-46d2-94f7-54276e8bacf0">

## Profiler

Ejecutamos las pruebas e2e y al revisar el profiler vimos que en general la aplicación tiene un buen rendimiento.
<img width="1646" alt="Screenshot 2023-11-18 at 12 14 52 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/21487586-f3e8-403d-a4cd-1daaa23ae74d">

- CPU (Velocidad de la interfaz, responsividad de la interfaz, ANR): 

Podemos ver el uso de cpu, donde se presentan picos de uso de cpu, relacionados a las acciones del usuarios. El renderizado de la vista y la fluidez de la aplicación siempre fue rapido, viendo el grafico de uso de cpu podemos ver que el tiempo de respuesta siempre fue en milisegundos. Adicionalmente no se reportaron ANRs.
<img width="1365" alt="Screenshot 2023-11-18 at 12 22 02 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/f559eb34-89c4-44ee-b88e-4f9d3e72f13d">

- Memoria (memory leaks, memory bloats, recoleccion excesiva de garbage collector): 

Para el uso de memoria podemos ver que el pico más alto se da al iniciar la aplicación, los demás picos se dan al cambiar de pantalla. De la misma manera podemos ver que el garbage collector se llama cuando el usuario cambia de pantalla, lo cual es esperado. Adicionalmente no se reportaron memory leaks, ni memory bloats.

<img width="1071" alt="Screenshot 2023-11-18 at 12 27 16 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/09236e79-95a4-40c5-a0ef-83d52c52e43d">

- Bateria (uso inhadecuado de apis y componentes):

El uso de bateria se ve relacionado al uso de CPU, en el grafico podemos ver que no hay un uso inadecuado de apis y componentes, ya que el usuo de bateria relacionado a Network y Allocation, es minimo.

<img width="1652" alt="Screenshot 2023-11-18 at 12 36 36 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/56f08de2-68f6-4183-8340-d38aab31152b">


## Desempeño

- Servicios asincronos: 

Con la arquitectura definida, toda la comunicación entre la vista y la capa de datos se da a través del uso de coroutines, flows y funciones suspendidas. Desde el ViewModel las peticiones se realizan con el ViewModelScope. Esto nos ayuda a evitar ANRs y bloqueos en el hilo principal. 
 
<img width="715" alt="Screenshot 2023-11-19 at 8 10 52 AM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/15ab20db-7631-4980-9e22-e462c1d7ab90">

- Cache:

Para que la visualización de datos en la UI se diera más rapido se implemento la estrategia de manejo de cache con room, lo que nos permité obtener los datos más rapido desde la base de datos local mientras se actualizan los datos desde los servicios remotos.

# Version bajo prueba: [Release 4 - semana 6](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/wiki/Releases#release-4---semana-6)

## Micro Optimizaciones

- Lint 

Solucionamos los errores y warnings relacionados a imports que no se usan y variables no usadas, entre otros. Dejandonos con 28 warnings y 215 typos.
 
<img width="750" alt="Screenshot 2023-11-19 at 9 53 08 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/e2b690dc-a828-4606-a008-4185e38da0a6">

## Profiler

https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/8b49ec23-7786-4ccb-89d0-db1be2127fd1

- CPU (Velocidad de la interfaz, responsividad de la interfaz, ANR): 

La respuesta de la cpu se mantuvo en milisegundos, no se presentaron ANRs, el uso de CPU se mantuvo bajo el limite indicado todo el tiempo.

<img width="964" alt="Screenshot 2023-11-19 at 9 58 26 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/a18e0cc6-e430-46f4-b341-7bfff706a41d">

- Memoria (memory leaks, memory bloats, recoleccion excesiva de garbage collector): 

Durante la ejecución de las pruebas no se observaron memory leaks ni memory bloats y el garbage collector se ejecuto solo cuando se dieron cambios de pantalla y cuando la aplicación se cerraba para iniciar un nuevo tests.

<img width="785" alt="Screenshot 2023-11-19 at 9 59 24 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/781bc77f-f567-4b13-ab94-2ed6e7b1d274">


- Bateria (uso inhadecuado de apis y componentes):

Durante la ejecución de las pruebas pudimos observar que el uso de bateria se mantuvo entre light y none.

<img width="1240" alt="Screenshot 2023-11-19 at 9 59 59 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/49e33a9b-b6d1-4ef4-a00a-1340c9597974">

# Version bajo prueba: **in progress** [Release 5 - semana 7](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/releases/tag/semana-7)

Todas las peticiones que vienen desde la vista utilizan **corrutinas** y se ejecutan en el scope del ViewModel, lo que lo separa del thread de la vista principal.
esto evita que los errores en la petición se vean reflejados en la UI directamente.

![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/6650d121-ba73-44d0-ae8f-aab4e348418f)

Adicionalmente, en el repositorio las peticiones al API y las peticiones a la base de datos local utilizan **flows** que se ejecutan en hilos diferentes.

![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/aa587a5d-8215-43cb-a8ed-d47cb9e2ce64)

finalmente en cada una de las capas se utilizan las tácticas exception detection y exception Handling para detectar y enmascarar los mensajes de error.

## Micro Optimizaciones

- Lint 

Solucionamos los errores y warnings relacionados a imports que no se usan y variables no usadas, entre otros. Dejandonos con 28 warnings y 215 typos.
 
<img width="750" alt="Screenshot 2023-11-19 at 9 53 08 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/e2b690dc-a828-4606-a008-4185e38da0a6">

## Profiler

https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/8b49ec23-7786-4ccb-89d0-db1be2127fd1

- CPU (Velocidad de la interfaz, responsividad de la interfaz, ANR): 

La respuesta de la cpu se mantuvo en milisegundos, no se presentaron ANRs, el uso de CPU se mantuvo bajo el limite indicado todo el tiempo.

<img width="964" alt="Screenshot 2023-11-19 at 9 58 26 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/a18e0cc6-e430-46f4-b341-7bfff706a41d">

  - Evidencia buenas prácticas para evitar ANRs:






 
- Memoria (memory leaks, memory bloats, recoleccion excesiva de garbage collector): 

Durante la ejecución de las pruebas no se observaron memory leaks ni memory bloats y el garbage collector se ejecuto solo cuando se dieron cambios de pantalla y cuando la aplicación se cerraba para iniciar un nuevo tests.

<img width="785" alt="Screenshot 2023-11-19 at 9 59 24 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/781bc77f-f567-4b13-ab94-2ed6e7b1d274">


- Bateria (uso inhadecuado de apis y componentes):

Durante la ejecución de las pruebas pudimos observar que el uso de bateria se mantuvo entre light y none.

<img width="1240" alt="Screenshot 2023-11-19 at 9 59 59 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/49e33a9b-b6d1-4ef4-a00a-1340c9597974">


# Version bajo prueba: **in progress** [Release 6 - semana 8](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/releases/tag/semana-8)

Se evidencia el uso de **corrutinas** y se ejecutan en el scope del ViewModel, lo que lo separa del thread de la vista principal.
esto evita que los errores en la petición se vean reflejados en la UI directamente.

![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/6650d121-ba73-44d0-ae8f-aab4e348418f)

Uso de **flows**  para las peticiones al API y las peticiones a la base de datos local, que se ejecutan en hilos diferentes.

![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/aa587a5d-8215-43cb-a8ed-d47cb9e2ce64)

Nuevamente en cada una de las capas se utilizan las tácticas exception detection y exception Handling para detectar y enmascarar los mensajes de error.

## Micro Optimizaciones

- Lint 

No se inyectaron nuevos errores en la validación con LINT.
 
<img width="750" alt="Screenshot 2023-11-19 at 9 53 08 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/e2b690dc-a828-4606-a008-4185e38da0a6">

## Profiler

https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/8b49ec23-7786-4ccb-89d0-db1be2127fd1

- CPU (Velocidad de la interfaz, responsividad de la interfaz, ANR): 

La respuesta de la cpu se mantuvo en milisegundos, no se presentaron ANRs, el uso de CPU se mantuvo bajo el limite indicado todo el tiempo.

<img width="964" alt="Screenshot 2023-11-19 at 9 58 26 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/a18e0cc6-e430-46f4-b341-7bfff706a41d">

  - Evidencia buenas prácticas para evitar ANRs:

Se evidencia el uso de corrutinas y flows, que se ejecutan en hilos diferentes de la vista principal.

- Memoria (memory leaks, memory bloats, recoleccion excesiva de garbage collector): 

Durante la ejecución de las pruebas no se observaron memory leaks ni memory bloats y el garbage collector se ejecuto solo cuando se dieron cambios de pantalla y cuando la aplicación se cerraba para iniciar un nuevo tests.

<img width="785" alt="Screenshot 2023-11-19 at 9 59 24 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/781bc77f-f567-4b13-ab94-2ed6e7b1d274">


- Bateria (uso inhadecuado de apis y componentes):

Durante la ejecución de las pruebas pudimos observar que el uso de bateria se mantuvo entre light y none.

<img width="1240" alt="Screenshot 2023-11-19 at 9 59 59 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/49e33a9b-b6d1-4ef4-a00a-1340c9597974">

