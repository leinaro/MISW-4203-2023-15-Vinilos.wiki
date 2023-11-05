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

## Estrategia de Pruebas
[Estrategia de pruebas](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/wiki/Estrategia-de-Pruebas#resultados-sprint-1)
