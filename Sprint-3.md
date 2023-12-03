
# Releases:

APK Release 5 Semana 7: [Release 5](https://uniandes-my.sharepoint.com/:u:/g/personal/ia_rojas2_uniandes_edu_co/EQzEEkPbMn5Ih-b5R-tfhe4Bl86uUe6ZlKLvP3UvsmvEPQ?e=Uw1J96)

APK Release 6 Semana 8: [Release 6](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/releases/tag/semana-8)

https://uniandes-my.sharepoint.com/:u:/g/personal/ia_rojas2_uniandes_edu_co/EYGvHyhuBLBLtk8E_-RiYEYBfslI-WVEowoXFuLlBFbrKg?e=D9qUwM

# Arquitectura

## Diagrama de clases

![diagrama-de-clases](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/111260034/cf4094d5-b031-4630-88ef-b082afb7d52c)

## Diagrama de components

<img width="847" alt="Screenshot 2023-11-13 at 3 13 44 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/aa2eddfe-8d2a-458b-8940-8e4a278d9a76">

## Diagrama de paquetes

<img width="1094" alt="Screenshot 2023-10-28 at 1 09 07 AM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/c10790dd-15ce-4a7a-8966-3e9ae04f45aa">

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


# Estrategia de Pruebas Sprint 3
[Estrategia de pruebas Sprint 3](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/wiki/Estrategia-de-Pruebas#resultados-sprint-3)

# Retrospectiva Sprint 2

[url miro Sprint 2](https://miro.com/app/board/uXjVNM01q6I=/)

<img width="862" alt="Screenshot 2023-11-21 at 9 31 34 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/1ff70a1e-28b4-40ba-87e3-f322f736a75f">

## Compromisos y Acciones

<img width="809" alt="Screenshot 2023-11-21 at 9 37 39 PM" src="https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/7f31d7a5-0d8d-4ade-a7d8-c031e144cf3c">



# Desempeño

[Desempeño Sprint 3](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/wiki/Desempe%C3%B1o#version-bajo-prueba-in-progress-release-5---semana-7)

# Internacionalización

despues de ejecutar el Codelab de internacionalización 
se utilizó el siguiente archivo de configuración

![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/326d3a82-7313-4ece-8644-32170b278c00)

se eliminaron los Strings hardcoded dentro de la aplicación
![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/226e141c-2bbd-4ee7-a8ee-8c51d3df9839)

se crearon automáticamente los a archivos de Strings para diferentes idiomas y se agregaron al proyecto.
![hindi](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/dc6972bf-339d-44b3-a45d-68c67b19df6d)

![ruso](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/812a8908-53f7-4e21-929b-51fa68822f9a)


se hicieron pruebas en la aplicacion con diferentes idiomas.
ruso
![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/7a58a927-28f4-4c62-8346-248a0d93da51)

![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/743e6b61-2393-4153-9cf6-472a8dc0eaa8)

Arabe
![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/ed8d227d-6273-40fa-8e50-392a4e224945)

![image](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/123895702/b8477377-36b0-4f4c-961a-450449610560)



