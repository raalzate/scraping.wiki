DocumentPort es una interfaz que permite determinar el Documento(org.jsoup.nodes.Document), funciona como protocolo del **Extractors** dado que por cada ejecución del scraping (por el comando) se realiza el connect, execute y parse respectivamente. 

```java
public interface DocumentPort {
    void connect(MetaModel model);
    void execute();
    Document parse();
}
```

**EJEMPLO DE USO ADAPTADOR**

Este adaptador es mas ligero para poder realizar la conexión con el recurso, tiene una limitante para una pagina SPA, dado que el contenido se renderiza a través del Javascript. 

```java
public class JSoupAdapter implements DocumentPort {

    private Connection connection;
    private Connection.Response result;

    @Override
    public void connect(MetaModel model) {
        connection =  Jsoup.connect(model.getAction())
                .cookies(CookieUtils.getCookies())
                .method(getMethod(model.getMethod()))
                .data(model.getData())
                .followRedirects(true);
    }

    @Override
    public void execute() {
        try {
            result = connection.execute();
        } catch (IOException e) {
           throw new DocumentException(e.getMessage());
        }
    }

    @Override
    public Document parse() {
        try {
            return result.parse();
        } catch (IOException e) {
            throw new DocumentException(e.getMessage());
        }
    }

    private Connection.Method getMethod(String method){
        return Connection.Method.valueOf(method.toUpperCase());
    }
}
```

**ADAPTADOR PARA SPA**

Este Adaptador es un poco mas pesado dado que virtualiza un Browser para poder determinar todos los recursos internos de la pagina, que este adaptador nos ayudar a renderizar contenido SPA. 

```java
public class HtmlUnitAdapter implements DocumentPort {
    private WebClient webClient;
    private MetaModel model;
    private HtmlPage page;

    @Override
    public void connect(MetaModel model) {
        webClient = new WebClient(BrowserVersion.CHROME);
        webClient.setCssErrorHandler(new SilentCssErrorHandler());
        webClient.getOptions().setCssEnabled(false);
        webClient.getOptions().setJavaScriptEnabled(true);
        webClient.getOptions().setRedirectEnabled(true);
        webClient.getOptions().setRedirectEnabled(true);
        webClient.getOptions().setThrowExceptionOnScriptError(false);
        this.model = model;
    }

    @Override
    public void execute() {
        try {
            page = webClient.getPage(model.getAction());
            webClient.closeAllWindows();
        } catch (IOException e) {
            throw new DocumentException(e.getMessage());
        }
    }

    @Override
    public Document parse() {
        return Jsoup.parse(page.asXml());
    }
}
```