# Pruebas de accesibilidad

## Pruebas manuales

Se ejecutaron pruebas manuales utilizando talkbar para navegar todas las pantallas de la app.

https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/ee5e3462-d238-45a9-9f27-817894b96817

## Pruebas con herramienta de análisis

Utilizamos la herramienta de análisis [Prueba de accesibilidad](https://play.google.com/store/apps/details?id=com.google.android.apps.accessibility.auditor&hl=es-419).

La herramienta de accesibilidad nos genero un reporte con pantallazos de la app y nos ayudó a identificar 3 errores diferentes en la aplicación. 
- [Reporte accesibilidad semana 7](https://uniandes-my.sharepoint.com/:u:/g/personal/ia_rojas2_uniandes_edu_co/EaP8nW_OoeZOiEqM5fgeyi0Btg0Eh46NZ41469ERxm8utQ?e=Ff7w0X)

https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/79ab18ad-929b-4812-8135-cdc7537b4d82

### Errores

Se reportaron los siguientes errores durante las ejecución de pruebas manuales con talkbar y con la aplicación de test de accesibilidad.

- No hay opción para salir del dialogo de información.

- Los números de telefono se leen como un número largo en vez de leerse como un número de telefono.

- Unexposed text

Algunos tarjetas de la lista de albumes no se mostraban en accesibilidad.

![acc4](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/cba9d183-fcb0-49b3-9e72-5c3ec5625678)
![acc5](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/bc79ae08-2bb1-47c1-84db-841d82b32e8d)

- Item description

En la lista de coleccionistas, teniamos iconos con el mismo content description, se actualizó para ignorarse en la lectura de talkbar por que no eran relevantes para accesibilidad.

![acc6](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/68cf377c-d253-43fc-82c2-41e7b4056424)


- Text contrast

La aplicación detecto que la pantalla anterior era seleccionable desde el detalle de artistas, pero no podía verse, aunque el error era de contraste la corrección que se aplicó fue evitar que la pantalla anterior se accediera desde la pantalla del detalle de artistas.

![acc7](https://github.com/leinaro/MISW-4203-2023-15-Vinilos/assets/8811999/b2abf70f-4434-440a-b1d9-f98d30783d19)





