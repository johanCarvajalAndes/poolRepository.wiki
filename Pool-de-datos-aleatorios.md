## Escenarios:
 40 Escenarios para probar el menu General Settings con un pool de datos  aleatorios usando Fakerjs.

## Descripción: 

* Estando loggeado exitosamente en la aplicación. Se ingresa al menu General ubicado en la parte inferior izquierda  Actualizo la zona horaria a un nuevo valor . Por ende  La nueva zona horaria se mantiene con el nuevo valor.passed
* Estando loggeado exitosamente en la aplicación. Se ingresa al menu General ubicado en la parte inferior izquierda  Actualizo Social Account con un valor de URL incorrecto . Por ende  Aparece una alerta que advierte el error.passed
* Estando loggeado exitosamente en la aplicación. Se ingresa al menu General ubicado en la parte inferior izquierda  Actualizo el titulo del site con un valor correcto. Por ende  El valor ingresado como titulo se mantiene con el nuevo valor.passed
* Estando loggeado exitosamente en la aplicación. Se ingresa al menu General ubicado en la parte inferior izquierda  Actualizo el Lenguaje del site con un valor correcto. Por ende  El valor ingresado como lenguaje se mantiene con el nuevo valorpassed
* Estando loggeado exitosamente en la aplicación. Se ingresa al menu General ubicado en la parte inferior izquierda  Actualizo la informacion de site metadata info con un valor correcto. Por ende  El valor ingresado en titulo y descripcion se mantiene con los nuevos valores.

## TIPO
Pool de datos aleatorios usando la libreria Faker js 

## Generación de datos:
"Faker.js: genera cantidades masivas de datos falsos en el navegador y node.js"

Para estas pruebas aleatorias se tomaron los siguientes Valores: 

| Campo | Tipo | 
|-------------------------|---------------------------|
| socialAccountFailedValue       |Lorem.word|
| socialAccount       | Lorem.text| 
|titleSite | Lorem.word|
|languaje | address cityName|
|metadataTitle | Lorem.word|
|metadataDescription | Lorem.paragraph|


> Esta herramienta permite generar un pool de datos en diferentes formatos, como: database, datatype. company, date, fake, finanzas internet, texto, musica, telefono, musica.