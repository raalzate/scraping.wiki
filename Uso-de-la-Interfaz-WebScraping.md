Esta interfaz tiene como objetivo definir los pasos para la extracción, estos pasos se debe definir a través del archivo JSON o puede ser destinado para que un comando con modelo definido lo pueda ejecutar sin necesidad de un archivo externo. A su vez recibe como argumento un estado del modelo, este tiene dos propósitos, alterar el modelo y acumular información en un mapa (extras). 

**Sin autenticación** 

```java
public interface WebScraping {
    Extractors build(ModelState modelState);
}
```
**Con autenticación** 

```java
public interface AuthWebScraping extends WebScraping {

    LoginScraper getLoginScraper();

    default void login() {
        getLoginScraper().login();
    }

    default void logout() {
        getLoginScraper().logout();
    }
}
```

***La interfaz con autenticación sigue un protocolo en el comando, dado que cada vez que se ejecuta inicia con el login y luego con la ejecución del comando y por ultimo el logout.*** 

En ambos casos es necesario hacer el build. 

**EJEMPLO DE USO PARA EL METODO getLoginScraper**

El **LoginScraper** es una abstracción a cualquier login que se requiera, el login debe ser un mecanismo que manipule la pagina, enviando eventos a la pantalla para poder realizar login e inicio de sesión.  


```java
public interface LoginScraper {
    void login();
    void logout();
}
```

**EJEMPLO DE USO PARA EL METODO BUILD**

```java  

@Override
public Extractors build(ModelState modelState) {

        return Extractors.builder(jSoupAdapter)
                .setState(modelState)// este objeto es para transportar datos
                .step("consultaBlogDeveloper",new TextSelector())// las cadenas son los objetos de la metadata
                .step("consultaBlogMachineLearning",new TextSelector())
                .step("consultaBlogIoT",new TextSelector())
                .build();
 }
```
Para entender mas, revisar la documentación del [Extractos Class](Ejemplo-del-Extractors-Class)

**Adaptadores**

Los adaptadores son requerido para poder generar un mecanismo de conexión con la pagina que se requiere hacer Scraping, existe dos adaptadores para poder realizar el scraper. Los adaptadores implementan la interfaz (DocumentPort)[Uso-de-la-Interfaz-DocumentPort], esta interfaz genera el protocolo para la conexión, ejecución y parse del Documento HTML. 

