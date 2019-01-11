Este archivo se ubica en ***resource/metadata.json***

```json
{

 "consultaBlogDeveloper": {
   "type": "consult",
   "action": "https://techandsolve.com/category/developer-e1533574812739/",
   "method": "GET",
   "selector": "body > div > div.container"
 },

  "consultaBlogs": {
    "type": "consult",
    "action": "https://techandsolve.com",
    "method": "GET",
    "query": "category=developer-e1533574812739",
   "selector": "body > div > div.container"
  },

  "consultaBlogMachineLearning": {
    "type": "consult",
    "action": "https://techandsolve.com/category/machinelearn/",
    "method": "GET",
    "selector": "body > div > div.container"
  },
}
``` 

| Propiedad  | Descripción |
| ------------- | ------------- |
| action  | url absoluta  |
| type  | cualquier cadena  |
| header  | objecto key-value |
| data  | objecto key-value  |
| method  | GET,POST  |
| selector  | Selector CSS  |
| path  | Parametro amigable  |
| query  | Query Param del Request  |

**MODELO CLASS**

```java
public class MetaModel {
    private String type;
    private String action;
    private String method;
    private String path;
    private String query;
    private String selector;
    private Map<String, String> data;
    private Map<String, String> header;
}
```