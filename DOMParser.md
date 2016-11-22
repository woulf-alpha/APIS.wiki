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

El proceso de lectura se simplifico más en la nueva versión, ahora llamamos al metodo getItems y este nos devolverá un array de elementos, después sacaremos el atributo o etiqueta que necesitamos.


``` java
foreach(Element e : parser.getItems("PADRE","Item")){

}
```

``` java
parser.getValorEtiqueta(e, "title");

parser.getAtributoEtiqueta(e, "padre", "Tag");

```

_Nota: Se está trabajando en un método más rápido y sencillo_
























