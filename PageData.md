## Escenario:
 40 Escenarios de Crear una pagina como borrador, publicarla y eliminarla con un pool de datos pseudo-aleatorio dinámico.

## Descripción: 
Se realiza el loggeo de la persona en la pagina de ghost, se navega a la sección de pages y allí se genera un titulo de una pagina, la cual es guardada como borrador con inyección de datos de la API de Mockaroo. Posteriormente se guarda la pagina , se publica y se elimina.

## TIPO
pool de datos pseudo-aleatorio dinamico escenarios positivos.

## Generación de datos:

Para la generación de datos se utilizo la herramienta online: https://mockaroo.com/

Para los post se selecciono: 

| Campo | Tipo | 
|-------------------------|---------------------------|
| title       | app title |



Esta herramienta permite generar un pool de datos en diferentes formatos, como: csv, json, xml entre otros.
En este proyecto se utilizo un archivo tipo json, el cual se descargo y se alojo en la carpeta cypress/integration/fixtures/datos.json archivo que almacena los datos descargado. Esta se utiliza en el escenario y se ejecuta mediante un ciclo que recorre todos los objetos que contenga dicho json. Se espera que todos estos pages se ejecuten de forma exitosa. 