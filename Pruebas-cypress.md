### Versión de Ghost: 3.41.1

### Pool a priori

Identificamos que según las características de la generación de este tipo de datos (manual o automática) y su consumo en cada test, los escenarios que se encuentran en la carpeta `Cypress/cypress/e2e/features` y sus step definitions ubicados en `Cypress/cypress/e2e/step_definitions`, consumen datos a priori genenerados manualmente en formato `.json` ubicados en `Cypress/cypress/fixtures`

Para ejecutar estos test simplemente es necesario ejecutar el comando `cypress open` y elegir el proyecto asociado a los test. Esto asumiendo que la configuración del archivo `cypress.config.js` tiene la siguiente configuración para el atributo `e2e`

````
module.exports = defineConfig({
  e2e: {
    setupNodeEvents,
    specPattern: "cypress/e2e/features/*.feature",
    stepDefinitions: "./cypress/e2e/step_definitions/*.js",
    baseUrl: "http://localhost:3002/",
    chromeWebSecurity: false,
    env: {
      allureReuseAfterSpec: true,
    },
  },
});
````

Nota: Si es necesario ajustar url y puesto de la aplicación Ghost en esta misma configuración.

### Aleatorio

Para la generación de datos aleatorios utilizamos `faker.js`. Para ejecutar estos test es necesario modificar la configuración de cypress ubicada en el archivo `cypress.config.js` con la siguiente estructura:

````
e2e: {
    setupNodeEvents,
    specPattern: "cypress/semana7/*/*/*.cy.js",
    baseUrl: "http://localhost:3002/",
    chromeWebSecurity: false,
    env: {
      allureReuseAfterSpec: true,
    },
  }
````

Nota: Si es necesario ajustar url y puesto de la aplicación Ghost en esta misma configuración.

### Pool dinámico


Para la generación de datos dinamicos utilizamos una api de Mokaroo. Para ejecutar estos test es necesario modificar la configuración de cypress ubicada en el archivo `cypress.config.js` con la siguiente estructura:

````
e2e: {
    setupNodeEvents,
    specPattern: "cypress/semana7/*/*/*.cy.js",
    baseUrl: "http://localhost:3002/",
    chromeWebSecurity: false,
    env: {
      allureReuseAfterSpec: true,
    },
  }
````

Nota: Si es necesario ajustar url y puesto de la aplicación Ghost en esta misma configuración.

los test pueden ser ejecutados en consola con el comando:
```
 npx cypress run --spec "cypress/semana7/post/dinamico/post.cy.js"
```
```
 npx cypress run --spec "cypress/semana7/page/dinamico/page.cy.js"
```

o tambien se pueden ejecutar de forma visual con el comando `cypress open` 

para hacer esta ejecucion se debe encontrar ubicados en la carpeta ./Cypress del proyecto