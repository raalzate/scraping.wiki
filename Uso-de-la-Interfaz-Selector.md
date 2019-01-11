Un selector es una función que permite consumir el elemento extraído por el Scraping, un selector es el encargado en muchas de las ocasiones de acumular la respuesta requerida, por ese motivo el método de la interfaz recibe como argumento el label o tag, el estado del modelo y elemento.

```java

public interface Selector<E extends Element> {
    void accept(String label, ModelState modelState, E element);
    default Selector<E> andThen(Selector<Element> after) {
        Objects.requireNonNull(after);
        return (String l, ModelState m, E e) -> { accept(l, m, e); after.accept(l, m, e); };
    }
}
```
**EJEMPLO DE USO**

```java

public class HtmlSelector implements Selector<Element> {
    @Override
    public void accept(String label, ModelState modelState, Element element) {
        modelState.setStateModel(null)
                .putExtra(label, element.html());
    }
}
```

```java

public class ListHtmlSelector implements Selector<Element> {
    @Override
    public void accept(String label, ModelState modelState, Element element) {
        List<String> result = element.ownerDocument()
                .select(modelState.getMetaModel().getSelector())
                .stream()
                .map(Element::html)
                .collect(Collectors.toList());

        modelState.setStateModel(null)
                .putExtra(label, result);
    }
}
```

```java

public class ListTextSelector implements Selector<Element> {
    @Override
    public void accept(String label, ModelState modelState, Element element) {
        List<String> result = element.ownerDocument()
                .select(modelState.getMetaModel().getSelector())
                .stream()
                .map(Element::text)
                .collect(Collectors.toList());

        modelState.setStateModel(null)
                .putExtra(label, result);
    }
}
```

```java

public class TextSelector implements Selector<Element> {
    @Override
    public void accept(String label, ModelState modelState, Element element) {
        modelState.setStateModel(null)
                .putExtra(label, element.text());
    }
}
```

**Model State**

Para acumular respuesta y alterar los estados del scraping es requerido el ModelState, esta clase se carga en memora para poder ser alterada. 

Ver mas [aquí](Ejemplo-del-Model-State) acerca del **ModelState**.