Para ejecutar el scraping en necesario usar el comando que provee la librería. La clase ScraperCommand tiene 4 configuraciones para ejecutarse:

- Ejecuta con los valores definidos del Modelo(metadata) y el archivo por defecto(metadata.json) en la ruta por defecto
- Ejecuta definiendo el archivo .JSON (metadata) partiendo del directorio resource
- Ejecuta definiendo un modelo inicial 
- Ejecuta definiendo el archivo .JSON (metadata) y el modelo inicial

El resultado de los comando siempre es el valor de extras que tiene acumulado en el estado del modelo (el objeto estado de modelo es un memento que permite tener en memora datos que son compartidos a través de los steps).


**EJEMPLO DE USO**

```java
 JSoupAdapter adapter = new JSoupAdapter();


 ScraperCommand scraperCommand = new ScraperCommand(); //con valores por defecto

 ScraperCommand scraperCommand = new ScraperCommand(defaultMetaModel, metaModelFile);// un modelo inicial y un archivo metadata.json especifico
 ScraperCommand scraperCommand = new ScraperCommand(defaultMetaModel);// un modelo inicial y  la ruta del archivo por defecto
 ScraperCommand scraperCommand = new ScraperCommand(metaModelFile);// un archivo definido


 Map<String, Object> result = scraperCommand.execute(new AuthWebScraping(adapter)); //Scraping con login
 Map<String, Object> result = scraperCommand.execute(new WebScraping(adapter)); //Scraping sin login


 Map<String, Object> result = scraperCommand.execute(new AuthWebScraping(adapter), metaModel); //Scraping con la función buildExtractor (o solo un step) y con login
 Map<String, Object> result = scraperCommand.execute(new WebScraping(adapter), metaModel); //Scraping con la función buildExtractor (o solo un step)

 //Los metodos con MetaModel no influye las configuraciones del constructores con valores
 
```

