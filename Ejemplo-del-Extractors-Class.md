La clase ***Extractors**** es un builder que ayuda a construir los pasos que se ejecuta la extracción, estos paso son los definidos en el modelo de datos del archivo .JSON.

```java  
Extractors.builder(jSoupAdapter) // Adaptador que tiene el puerto para poder realizar la conexión, ejecución y parse
                .setState(modelState) // el objeto que tiene como objetivo cambiar los estados
                .step("label",func) // el primer paso con su respectiva funciona selectora y el label del metamodelo
                .build() // el constructor de los pasos
```  

**OTRO EJEMPLO SIN UNSAR LOS LABEL DE META MODELO**

Este ejemplo no requiere tener un flujo de pasos, solo realiza la extracción.

```java
Extractors.builder(jSoupAdapter)// Adaptador que tiene el puerto para poder realizar la conexión, ejecución y parse
                .setState(modelState)// el objeto que tiene como objetivo cambiar los estados
                .buildExtractor("label",func);//  el label y funciona selectora
```  

**EJEMPLO DE USO PARA EL METODO BUILD**

```java  
public Extractors build(ModelState modelState) {
        Selector<Element> func = new DefaultSelector().andThen((label, modelState1, element) -> {
            List<String> listTitle = element.select(".panel-heading")
                    .stream()
                    .map(Element::text)
                    .collect(Collectors.toList());
            modelState1.getExtra().put(label, listTitle);
        });


        return Extractors.builder(jSoupAdapter)
                .setState(modelState)
                .step("consultaBlogDeveloper",func)
                .step("consultaBlogMachineLearning",func)
                .step("consultaBlogIoT",func)
                .build();
 }
```

**IMPORTANTE**: El estado del modelo trabaja como un memento entre steps, donde se acumula datos o resultados del scraping, en el ejemplo  ``` modelState1.getExtra().put(label, listTitle) ```, estamos guardando una llave según el label y el valor con el resultado esperado.
