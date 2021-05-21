# CREAR POSTS COMO BORRADOR

## Escenario:
 10 Escenarios de Crear un post como borrador con un pool de datos a-priori.

## Descripción: 
Se realiza un login, se navega hasta los Post, se escribe un texto precargado en el post, se verifica que exista en la lista de post, se elimina el post |

## TIPO
pool de datos a-priori aleatorio  de escenarios positivos

## Generación de datos:

Para la generación de datos se utilizo la herramienta online: https://mockaroo.com/

Para los post se selecciono: 

| Campo | Tipo | 
|-------------------------|---------------------------|
| title       | movie title |
| body       | paraghaph| 


Esta herramienta permite generar un pool de datos en diferentes formatos, como: csv, json, xml entre otros.
En este proyecto se utilizo un archivo tipo json, el cual se descargo y se alojo en la carpeta cypress/integration/pool/a-priori/data-post.js en una variable llamada positiveScenary, la cual almacena el json descargado. Esta se utiliza en el escenario y se ejecuta mediante un ciclo que recorre todos los objetos que contenga dicho json. Se espera que todos estos post se ejecuten de forma exitosa. 