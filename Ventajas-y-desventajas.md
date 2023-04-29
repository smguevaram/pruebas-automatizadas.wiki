## monkey-cypress

### Ventajas

- La capacidad de encontrar casos límite difíciles de predecir es una característica de las pruebas que permite detectar posibles problemas o fallas que no serían evidentes en pruebas más comunes. 

- La ausencia de sesgo en las pruebas garantiza que los resultados obtenidos sean lo más objetivos posible y no estén influenciados por factores externos. 

- No se requiere un conocimiento profundo del software a probar, lo que facilita la realización de pruebas por parte de personal que no sea necesariamente especializado en la materia.

### Desventajas

- Como se evidencia en los resultados hay una gran cantidad de eventos no válidos lo que puede ser un obstáculo a la hora de encontrar un problema real que afecte la funcionalidad.

- Para la identificación de errores complejos o que sigan un flujo determinado no es adecuada esta técnica debido a que los eventos pueden variar en cada prueba.


## RIPuppet

### Ventajas

- Puede ser útil para validar la construcción adecuada de la interfaz gráfica al explorar todos los caminos de navegación entre las vistas, páginas o pantallas disponibles.

- Comparado con los monkeys pueden generar eventos que no son inválidos, lo que muestra la capacidad que tienen de interactuar con las aplicaciones de una manera más realista, precisa y eficiente.

- Tienen la capacidad de maximizar la cobertura, es decir, cubrir la mayor cantidad posible de escenarios en la aplicación y a esto se le puede adicionar que al tener memoria, los rippers toman decisiones mucho más informadas al momento de interactuar con la aplicación.
 
- Los resultados se pueden analizar fácilmente.

- Es de fácil uso y manipulación ideal para que un recurso Junior pueda iniciar labores de testing. 


### Desventajas

- Requieren una mayor cantidad de tiempo de procesamiento, ya que tienen que extraer información y seguir una heurística para maximizar la cobertura.

- No son conscientes del contexto histórico que se pueda presentar entre diferentes funcionalidades o casos de uso lo que puede limitar su capacidad para generar ciertos casos de pruebas. 

- Pueden generar eventos válidos pero no necesariamente significativos o relevantes para la aplicación, lo cual genera casos de pruebas muy poco útiles. 
