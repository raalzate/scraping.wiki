Para ejecutar el scraping en necesario usar el comando que provee la librería. La clase **ScraperCommand** tiene 4 configuraciones para ejecutarse usando un archivo [metadata](Ejemplo-de-la-Meta-Data) de forma externa, como recurso del proyecto:

- Con los valores definidos del modelo([MetaModel](Ejemplo-de-la-Meta-Data)) y el archivo por defecto (metadata.json - archivo para parametrizar los requests -) en la ruta por defecto.
- Definiendo el archivo [metadata.json](Ejemplo-de-la-Meta-Data) ubicado en el directorio resource.
- Definiendo un modelo inicial
- Definiendo el archivo [metadata.json](Ejemplo-de-la-Meta-Data) y el modelo inicial

El resultado de los comando siempre es el valor de extras (método del modelo de estado - (StateModel)[Ejemplo-del-Model-State]) que tiene acumulado en el estado del modelo (el objeto estado de modelo es un memento que permite tener en memora datos que son compartidos a través de los steps y que sirve para definir la acción sin necesidad de tener un archivo [metadata.json](Ejemplo-de-la-Meta-Data)).


**EJEMPLO DE USO**

```java
 JSoupAdapter adapter = new JSoupAdapter();//el adaptador es para la conexión

 scraperCommand = new ScraperCommand(); //con valores por defecto

 scraperCommand = new ScraperCommand(defaultMetaModel, metaModelFile);// un modelo inicial y un archivo metadata.json especifico
 scraperCommand = new ScraperCommand(defaultMetaModel);// un modelo inicial y  la ruta del archivo por defecto (resources/metadata.json)
 scraperCommand = new ScraperCommand(metaModelFile);// un archivo definido

```

Existen 4 formas para ejecutar los Web Scraping:

- Ejecuta el scraping con autenticación (login y logout).
- Ejecuta el scraping sin autenticación 
- Ejecuta sin necesidad de una archivo metadata y con login.
- Ejecuta sin necesidad de una archivo metadata y sin login.

```java
 Map<String, Object> result = scraperCommand.execute(new AuthWebScraping(adapter)); //Scraping con login
 Map<String, Object> result = scraperCommand.execute(new WebScraping(adapter)); //Scraping sin login


 Map<String, Object> result = scraperCommand.execute(new AuthWebScraping(adapter), metaModel); //Scraping con la función buildExtractor (o solo un step) y con login
 Map<String, Object> result = scraperCommand.execute(new WebScraping(adapter), metaModel); //Scraping con la función buildExtractor (o solo un step)

 //Los métodos con MetaModel no influye las configuraciones del constructores con valores
```

## Web Scraping ##

Existe dos tipos de Scraping uno sin autenticación y otro sin autenticación. Ver mas detalle [aquí](Uso-de-la-Interfaz-WebScraping). 
