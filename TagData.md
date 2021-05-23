## Escenario:
 40 Escenarios de creación y validación de tags en post y pages.

## Descripción: 
Se realiza el loggeo de la persona en la pagina de ghost, se navega a la sección de tags y allí se genera el nombre del tag, la cual es inyectadas por medio de datos de la API de Mockaroo. Posteriormente se guarda la tag , y se valida que este habilitado para los post y pages.

## TIPO
pool de datos pseudo-aleatorio dinamico escenarios positivos.

## Generación de datos:

Para la generación de datos se utilizo la herramienta online: https://mockaroo.com/

Para los post se selecciono: 

| Campo | Tipo | 
|-------------------------|---------------------------|
| tag       | app title |



Esta herramienta permite generar un pool de datos en diferentes formatos, como: csv, json, xml entre otros.
En este proyecto se utilizo un archivo tipo json, el cual se descargo y se alojo en la carpeta cypress/integration/fixtures/datos.json archivo que almacena los datos descargado. Esta se utiliza en el escenario y se ejecuta mediante un ciclo que recorre todos los objetos que contenga dicho json. Se espera que todos estos pages se ejecuten de forma exitosa. 