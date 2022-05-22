## Semana 7: Validación de datos

### Estrategias de validación de datos

| Estrategia        | Objetivo                              | Implementación                     |
|-------------------|---------------------------------------|------------------------------------|
| A priori          | Contar con datos predefinidos orientados al cumplimiento del oráculo en el que son usados | Archivo Json *post.datapool.js* con estructura *[element][valid\|invalid][values]*. Se realiza la carga a través de *import* y se usa en los escenarios definidos. Se usa la estrategia `dataPoolVar.element.status.forEach((item, index) => { test('test', async ({page}) => { ... }) })`, de tal forma que cada valor definido se ejecuta en el escenario de manera aislada |
| Pseudo-aleatorio  | Generar un pool de datos aleatorios en tiempo de ejecución, basados en un esquema previamente establecido, el cual está orientado al oráculo para el que son usados | Consumo de API Mockaroo, el cual retorna un archivo JSON con datos del esquema establecido. El esquema está configurado con datos de tipo *sentences, datetime, time, linkedid skill, username, words, paragraphs, naughty string*. La integración con el proyecto se realiza a través del paquete de node *mockaroo* y se instancia en *test.beforeAll* generando el pool una única vez por ejecución, a través del cliente `new Mockaroo.Client({ apiKey: ... })` y generando/obteniendo los datos a través de `client.generate({count,schema}).then(function(records) { poolLocal = records })`, de tal manera que el pool pueda ser usado en todos los escenarios establecidos. Los valores correspondientes se leen de `properties.js` | 
| Aleatorios        | Generar datos aleatorios en tiempo de ejecución al momento en que son requeridos | Uso de paquete `@faker-js/faker`. Se asigna la semilla en `beforeAll` a partir de la configuración de `properties.js`. Se instancia en cada escenario donde es requerido de la forma `faker.tipo.dato()`. Principalmente fueron usados en casos donde se requería una cantidad fija de caracteres. | 

### Escenarios

| Nro | Escenario                  | Tipo de test | Estrategia principal  | Hallazgo identificado |
|-----|----------------------------|--------------|-----------------------|-----------------------|
| 1   | Crear post con titulo y descripcion vacios | Positiva | A priori | |  
| 2   | Crear post con titulo válido | Positiva | A priori | |  
| 3   | Crear post con titulo inválido | Negativa | Aleatorio | |  
| 4   | Crear post titulo con caracteres especiales | Positiva | Pseudo aleatorio | |  
| 5   | Crear post con url válida | Positiva | Pseudo aleatorio | Issue-27 |  
| 6   | Crear post con url vacia | Negativa | A priori | Issue-28 |  
| 7   | Crear post con url invalida por valor | Negativa | A priori | |  
| 8   | Crear post con url invalida por longitud | Negativa | Aleatorio | Issue-29 |  
| 9   | Programar publicación de post con fecha y hora valida | Positiva | Aleatorio | |  
| 10  | Programar publicación de post con fecha y hora en el pasado | Negativa | Aleatorio | |  
| 11  | Programar publicación de post con formato de fecha invalido | Negativa | Pseudo aleatorio | |  
| 12  | Programar/desprogramar/publicar post con fecha y hora invalida | Negativa | Aleatorio | Issue-30 |  
| 13  | Programar publicación de post con formato de hora invalido | Negativa | Aleatorio | |  
| 14  | Crear post con tag aleatorio válido | Positiva | Pseudo aleatorio | |  
| 15  | Crear post con tag aleatorio inválido | Negativa | Aleatorio | Issue-31 |  
| 16  | Crear post con tag existente | Positiva | A priori | |  
| 17  | Publicar post sin author | Negativa | A priori | |  
| 18  | Publicar post con author aleatorio | Negativa | Pseudo aleatorio | |  
| 19  | Crear post con metadata title vacio | Positiva | A priori | |  
| 20  | Crear post con metadata title válido | Positiva | Pseudo aleatorio | |  
| 21  | Crear post con metadata title válido mayor a 60 caracteres | Positiva | Aleatorio | |  
| 22  | Crear post con metadata title válido mayor a 300 caracteres | Negativa | Aleatorio | |  
| 23  | Crear post con metadata description vacio | Positiva | A priori | |  
| 24  | Crear post con metadata description válido | Positiva | Pseudo aleatorio | |  
| 25  | Crear post con metadata description válido mayor a 145 caracteres | Positiva | Aleatorio | |  
| 26  | Crear post con metadata description válido mayor a 500 caracteres | Negativa | Aleatorio | |  
| 27  | Crear post con metadata url canónica vacia | Positiva | A priori | |  
| 28  | Crear post con metadata url canónica válida | Positiva | A priori | |  
| 29  | Crear post con metadata url canónica inválida | Negativa | Pseudo aleatorio | |  
| 30  | Crear post con excerpt aleatorio | Positiva | Aleatorio | |  