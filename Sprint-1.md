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

En la capa de datos estamos utilizando retrofit para consumir los servicios de la API de vinilos.

- Proveedor-Consumidor

Se utiliza para enviar los datos desde el repositorio al viewmodel donde el repositorio es el proveedor y el viewmodel es el consumidor.
utilizamos flows para emitir los datos. 

- MVVVM

La UI está separado de la capa de datos a traves del viewmodel que es quien consume los datos del repositorio.
La ui se actualiza cuando el estado de los datos en el viewmodel cambia. 

- Repositorio

Es una fachada que encapsula logica de negocio, llamados a la API y almacenamiento local con Room. 

- DAO

Utilizamos DAOs para abstraer el acceso a la base de datos local, se agregaron los métodos para realizar las operaciones del CRUD.

- Adaptador de servicio
Retrofit encapsula toda la lógica para consumir los endpoints del API y mappear la respuesta a DTOs.

Adicionalmente estamos usando los patrones MVVM para manejar los datos en la interfaz y Repository para mapear los datos desde los diferentes origenes de datos.
<img width="1094" alt="Screenshot 2023-10-28 at 1 09 07 AM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/c10790dd-15ce-4a7a-8966-3e9ae04f45aa">

## Diagrama de clases
![diagrama-de-clases](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/111260034/cf4094d5-b031-4630-88ef-b082afb7d52c)

## Estrategia de Pruebas
[Estrategia de pruebas](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/wiki/Estrategia-de-Pruebas#resultados-sprint-1)

## Retrospectiva Sprint 1
[URL Miro Sprint 1](https://miro.com/app/board/uXjVMmqv6M0=/)

![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/9c9c7990-172c-4179-a14f-f2c42e8d4f32)

## Compromisos y Acciones
![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/ff575d5f-0060-4b2e-8603-5e4730d37e66)



