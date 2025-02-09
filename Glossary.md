DI or Dependency Injection

DTO = Data transfer object

DAO = Data access object

BO = Business object

Un objeto de transferencia de datos (en [inglés](https://es.wikipedia.org/wiki/Idioma_ingl%C3%A9s): data transfer object, abreviado DTO)[1](https://es.wikipedia.org/wiki/Objeto_de_transferencia_de_datos#cite_note-msdn-1)​[2](https://es.wikipedia.org/wiki/Objeto_de_transferencia_de_datos#cite_note-fowler-2)​ es un objeto que transporta datos entre procesos. La motivación de su uso tiene relación con el hecho que la comunicación entre procesos se realiza generalmente mediante interfaces remotas (por ejemplo, [servicios web](https://es.wikipedia.org/wiki/Servicio_web)), donde cada llamada es una operación costosa.[2](https://es.wikipedia.org/wiki/Objeto_de_transferencia_de_datos#cite_note-fowler-2)​ Como la mayor parte del costo de cada llamada está relacionado con la comunicación de ida y vuelta entre el cliente y servidor, una forma de reducir el número de llamadas es usando un objeto (el DTO) que agrega los datos que habrían sido transferidos por cada llamada, pero que son entregados en una sola llamada.[2](https://es.wikipedia.org/wiki/Objeto_de_transferencia_de_datos#cite_note-fowler-2)​

La diferencia entre un objeto de transferencia de datos y un [objeto de negocio](https://es.wikipedia.org/wiki/Objeto_de_negocio_(inform%C3%A1tica)) (business object) o un [objeto de acceso a datos](https://es.wikipedia.org/wiki/Objeto_de_acceso_a_datos) (data access object, DAO) es que un DTO no tiene más comportamiento que almacenar y entregar sus propios datos ([métodos](https://es.wikipedia.org/wiki/M%C3%A9todo_(inform%C3%A1tica)) [mutadores](https://es.wikipedia.org/w/index.php?title=M%C3%A9todo_mutador&action=edit&redlink=1) y [accesores](https://es.wikipedia.org/w/index.php?title=M%C3%A9todo_accesor&action=edit&redlink=1)).

Los DTO son objetos simples que no deben contener lógica de negocio que requiera pruebas generales.[1](https://es.wikipedia.org/wiki/Objeto_de_transferencia_de_datos#cite_note-msdn-1)​