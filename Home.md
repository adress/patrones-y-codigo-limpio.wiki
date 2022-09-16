## Programación orientada a objetos
De la programación orientada a objetos nacen una gran cantidad de patrónes de diseño que se veran a acontinuación, este blog no tiene por objetivo encontrar información de manera rápida pero no es una guia de apendizaje desde cero, teniendo esto en cuenta empecemos

### Pilares de la progrmaación orientada a objetos
1. **Abstración**: La Abstracción es el modelo de un objeto o fenómeno del mundo real, limitado a un contexto específico, que representa todos los datos relevantes a este contexto con gran precisión, omitiendo el resto.

2. **Encapsulación**: La encapsulación es la capacidad que tiene un objeto de esconder partes de su estado y comportamiento de otros objetos, exponiendo únicamente una interfaz limitada al resto del programa. Esto ilustra el modo en que cada objeto cuenta con una interfaz.

3. **Herencia**: La herencia es la capacidad de crear nuevas clases sobre otras existentes. Si una superclase implementa una interfaz, todas sus subclases deben implementarla también. Una subclase puede extender una única superclase, por otro lado, cualquierclase puede implementar varias interfaces al mismo tiempo.

4. **Polimorfismo**: El polimorfismo se puede entender como la capacidad de un objeto para “fingir” ser otra cosa, normalmente una clase que extiende o una interfaz que implementa, asi de desta manera un Pero o un Gato pueden ser un Animal si implementan o extienden esta clase.

## Diagramas UML
Clase
![](https://i.ibb.co/pnfHGnJ/uml.png)
![](https://i.ibb.co/4ZVF45N/clase-abstracta.png)

Herencia
![](https://i.ibb.co/vVfmgn3/herencia.png)

Implementacion
![](https://i.ibb.co/bBXRTVf/implementacion.png)

##Relaciones entre objetos
Dependencia: si se cambia algo en una clase B y la clase A se descompone a eso se le llama de pendencia, entonces A depende de B.

**Dependencia**: en alguna parte del codigo(en un metodo) usas el otra clase.\
**Asociación**: es una dependencia pero además puedes usar en cualquier parte de tu codigo la otra clase, es decir esta declarada como un atributo y no solo se usa en un metodo (puede ser bidirecional).\
**Agregación**: Es una Asociacion que puede representar  “uno a muchos”, “muchos a muchos” o “todo a parte” entre múltiples objetos. (el rombo vacio esta en la case que tiene el contenedor (objeto, lista, array, etc) y flecha en el extremo apuntando hacia el componente).\
**Composición**: La composición es un tipo específico de agregación en la que un objeto se compone de una o más instancias del otro. La di ferencia entre ésta y otras relaciones está en que el componente sólo puede existir como parte del contenedor.



**Dependencia**: La clase A puede verse afectada por cambios en la
clase B.
**Asociación**: El objeto A conoce el objeto B. La clase A depende
de B.
**Agregación**: El objeto A conoce el objeto B y consiste en B. La clase
A depende de B.
**Composición**: El objeto A conoce el objeto B, consiste en B y gestiona el ciclo vital de B. La clase A depende de B.
**Implementación**: La clase A define métodos declarados en la inte-
rfaz B. Los objetos A pueden tratarse como B. La clase A depende
de B.
**Herencia**: La clase A hereda la interfaz y la implementación de la
clase B, pero puede extenderla. El objeto A puede tratarse como B.
La clase A depende de B.

dependencias
![dependencias](https://i.ibb.co/dPLTVgj/dependencias.png)

##Patrones de diseño

Los patrones creacionales proporcionan mecanismos de crea-
ción de objetos que incrementan la flexibilidad y la reutiliza-
ción de código existente.
•
Los patrones estructurales explican cómo ensamblar objetos y
clases en estructuras más grandes a la vez que se mantiene la
flexibilidad y eficiencia de la estructura.
•
Los patrones de comportamiento se encargan de una comu-
nicación efectiva y la asignación de responsabilidades entre
objetos.

### Principios del diseño
Encapsula lo que varía: Identifica los aspectos de tu aplicación que varían y sepáralos de los que se mantienen inalterables.
Es decir si hay algo que varia ya sea en el tiempo u otro factor debe separarse en otro metodo asi solo tendras que modificar este unico metodo, muy probablemente este metodo que varia tendras que ir agregando cosas asi podras pasarlo facilmente a otra clase.

**Programa a una interfaz, no a una implementación**: Programa a una interfaz, no a una implementación. Depende de abstracciones, no de clases concretas.

**Favorece la composición sobre la herencia**: cuando son muchas clases para hacer una jeararquia/herencia (es de tipo) es mejor usar una composicion (tiene un/a) (se puede usar el partron strategy)

## principios solid


