## Escenario:
 10 Escenarios de Login con un pool de datos a-priori

## Descripción: 
Se digitan campos en email y contraseña y se valida la retroalimentación

## TIPO
pool de datos a-priori semi-aleatorio  de escenarios positivos

## Generación de datos:

Para la generación de datos se utilizo la herramienta online: https://mockaroo.com/ y del json resultante se adicionaron variables de correo y contraseña validas, para algunos escenarios.

Para los post se selecciono: 

| Campo | Tipo | 
|-------------------------|---------------------------|
| email       | email |
| password       | password| 


Esta herramienta permite generar un pool de datos en diferentes formatos, como: csv, json, xml entre otros.
En este proyecto se utilizo un archivo tipo json, el cual se descargo y se alojo en la carpeta cypress/integration/pool/a-priori/data-login.js en una variable llamada Scenary, la cual almacena el json descargado. Esta se utiliza en el escenario y se ejecuta mediante un ciclo que recorre todos los objetos que contenga dicho json. Se espera que todos estos post se ejecuten de forma exitosa. 