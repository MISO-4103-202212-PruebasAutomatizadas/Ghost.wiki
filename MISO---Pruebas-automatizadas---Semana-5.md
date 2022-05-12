## Equipo

| Apellidos | Nombres | Correo @uniandes |
| --------- | ------- | ---------------- |
| Morales | Edinson | e.moralesm2@uniandes.edu.co  | 
| Lugo Quimbayo | Ronald Augusto | r.lugoq@uniandes.edu.co | 
| Ballesteros Muñoz | Juan Sebastian | j.ballesterosm@uniandes.edu.co |
| Brache | Rafael | r.brache@uniandes.edu.co |

## Pros y contra de Kraken

| Pros | Contra |
| --------- | ------- |
| Intuitivo/fácil de enterder las pruebas que se realizan | Setup muy manual |
| Simulación de pruebas con lógica | Se necesita instalaciones que psiblemente no se utilicen |
| La funcionalidad signaling es muy útil para simular escenarios sincronizados con más de un usuario | El manejo de excepciones no es tan claro en algunos casos como en casos de comillas erradas |
| El formato del reporte es muy útil, intuitivo y usable| La implementación de escenarios paralelos que se hablan entre si, genera un trade-off respecto al principio del patrón `Given-When-Then` que sugiere que cada escenario debe ser independiente, es decir, no debe depender de la ejecución de otro escenario|
| Las imágenes generadas generalmente son acordes al step correspondiente (pocas imágenes en blanco o erradas) | Los `Step` no soportan `expect`de manera nativa. Conceptualmente frente al manejo de `Given-When-Then` es mucho más claro el manejo de expect o asserts, que indiquen explíctamente el cumplimiento de la prueba|
| El soporte del patrón `Given-When-Then` es muy útil desde la perspectiva de pruebas E2E y la comunicación con los stakeholders| No se observó soporte nativo para las `Page objects` |
| La implementación del patrón `Page objects` fue relativamente sencilla| El proceso de instalación en windows fue bastante complicado |
| El soporte de eventos como waitForDisplayed reduce la ocurrencia de eventos aleatorios como tiempo de respuesta, carga alta, entre otros, que afectan la estabilidad en la ejecución de las pruebas | El setup de las pruebas es muy manual | Se necesitan instalaciones que posiblemente no se utilicen|
||  El consumo y carga de recursos de la máquina al momento de ejecutar las pruebas, afecta significativamente el resultado de las pruebas, generando falsos positivos en el sentido que arroja errores porque no encuentra un elemento, pero en realidad si lo carga, solo que tardó más del timeout |
|| Se necesitan instalaciones que posiblemente no se utilicen |

## Pros y contra de <<segunda herramienta>>

| Pros | Contra |
| --------- | ------- |
|  |  |
|  |  |
|  |  |