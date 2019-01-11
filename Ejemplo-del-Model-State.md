La clase **ModelState** tiene dos propósitos, el primero es guardar estados de los steps a través del método Extra (Map<String, Object>), y el segundo es alterar el modelo del siguiente step.

El siguiente ejemplo no definimos ningún modelo y agregamos un valor al extra con la llave tag.

```java

modelState.setMetaModel(null)
                .putExtra("tag", element.html());
```

**IMPORTANTE:** al ejecutar el comando siempre retorna los extras, por cada selector se debería tener uno o mas extra como resulta final del scraping.


**ModelState tiene los siguientes métodos**:

| Método| Descripción |
| ------------- | ------------- |
| setMetaModel(:MetaModel)| el meta modelo que se ejecuta |
| setMetaModel(:MetaModel).putExtra(:String,:Object)| clave-valor para guardar  |
| getExtra(): Map| objecto clave-valor|
| getExtra().put(:String,:Object)| para agregar o alterar un extra|


