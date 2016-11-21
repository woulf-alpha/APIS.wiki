## DOMParser
Nos permite trabajar con archivos xml ( DOM )

### Caracteristicas:
* [Leer Elemento](https://github.com/woulf-alpha/APIS/wiki/DOMParse#lectura)
* [Leer Atributo](https://github.com/woulf-alpha/APIS/blob/master/README.md#leer)
* [Leer todo](https://github.com/woulf-alpha/APIS/blob/master/README.md#escribir)

##### CONSTRUCTOR
___
El constructor recibe una URL para parsear datos desde la red. O podemos pasarle una ruta especifca para leer en local.

``` java
 parser = new DOMParserWeb(new URL("http://infocar.dgt.es/etraffic/rss_ca_1.xml"));

 parser = new DOMParserWeb("file.xml");
```

##### LEECTURA
___

``` java
parser.getValorEtiqueta(e, "title");

parser.getAtributoEtiqueta(e, "padre", "Tag");

```

























