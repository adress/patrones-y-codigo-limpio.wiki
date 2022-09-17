### Principio single Responsibility de responsabilidad única
Una clase solo debe tener una razon para cambiar. Al tener que modificar solo una clase por un motivo en espesifico tendras menos chance de romper tu codigo a si mantienes modificando una clase por varios motivos.
Esta principio va relacionado al princicpio de diseño encapsula lo que varia.

### Principio open/Closed de abierto/cerrado.
Las clases deben estar abiertas a la extensión pero cerradas a la modificación. si deseas agregar una funcionalidad debes exender la clase en lugar de modificar la original ya que esto podria romper tu codigo.

### Principio de sustitución de Liskov

Los tipos de parámetros en el método de una subclase deben
coincidir o ser más abstractos que los tipos de parámetros del
método de la superclase

El tipo de retorno en el método de una subclase debe coincidir
o ser un subtipo del tipo de retorno del método de la supercla-
se

Un método de una subclase no debe arrojar tipos de excepcio-
nes que no se espere que arroje el método base.

Una subclase no debe fortalecer las condiciones previas. 

Una subclase no debe debilitar las condiciones posteriores.


Al extender una clase, recuerda que debes tener la capacidad de pasar objetos de las subclases en lugar de objetos de la clase padre, sin descomponer el código cliente.

### Principio de segregación Segregation de la interfaz
No se debe forzar a los clientes a depender de métodos que no utilizan. Implementar varias interfaces es posible y de esta forma implentar solo los metodos necesarios en lugar de extender de una sola uinterfaz con muchos metodos y tener que implementarlos asi no se usen.

### Principio ependency de inversión Inversion de la dependencia

Las clases de alto nivel no deben depender de clases de bajo nivel. Ambas deben depender de abstracciones. Las abstracciones no deben depender de detalles. Los detalles deben depender de abstracciones.

* Las **clases de bajo nivel** implementan operaciones básicas,
como trabajar con un disco, transferir datos por una red, conectar con una base de datos, etc.

* Las **clases de alto nivel** contienen la lógica de negocio compleja que ordena a las clases de bajo nivel que hagan algo. -- (DDD)

Resumiendo generalmente las clases de alto nivel (Logica de negocio) de penden de clases de bajo nivel para relaizar funciones, entonces se deben crear interfaces preferible mente con metodos en terminos de negocio, ejemplo abrirInforme(archivo) en lugar de abrirArchivo(x) luego las clases de alto nivel se vuelven dependientes de estas interfaces pero esta es una dependencia mas debil, ahora las clases de bajo nivel implementan esta interfaz y listo!!! se ha invertido la dependencia ahora las clases de bajo nivel se vuelven dependientes de la lógica de negocio (alto nivel)








