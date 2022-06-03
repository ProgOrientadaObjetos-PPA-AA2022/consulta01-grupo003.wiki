## ¿Qué es Python?
Es un lenguaje de programación, multiparadigma y multinivel, con soporte en programación orientada a objetos, imperativa y funcional. Con este tipo de lenguaje se pueden crear aplicaciones nativas e híbridas, y cuenta con una sintaxis accesible para las personas con un nivel de 'alfabetización' básico en lenguajes de programación. 
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c3/Python-logo-notext.svg/1200px-Python-logo-notext.svg.png" width="400">

Este es un lenguaje de programación de código abierto, de propósitos generales y es gratuito, por lo que no tendrás que pagar una licencia para utilizarlo. Es interpretado, es decir que no se compila, lo que implica un tiempo mayor de  ejecución frente a programas desarrollados con lenguajes compilados.
## Clases
Son los tipos de los objetos que serán creados. Funcionan de forma similar a los tipos de las variables (int, string) según lo que le sea definido. Proveen una forma de empaquetar datos y funcionalidad juntos.

Al crear una nueva clase, estamos creando un nuevo tipo de objeto, permitiendo crear instancias de dicho tipo. Cada instancia de la clase puede tener atributos adjuntos para mantener su estado y métodos o funciones (definidos en la clase) para modificar su estado.
Las instancias de dichas clases, serán los objetos.
### Creación de Clases en Python
Para comenzar a definir la clase en Python, tenemos la palabra reservada class. Luego de class viene el nombre de la clase, seguida por el nombre de la clase padre entre paréntesis, de la cual heredará características. Si no se indica una clase padre, tomará por defecto la clase Object (que es una clase predefinida en el lenguaje). Luego vienen dos puntos (como en los condicionales if-else o en los ciclos for-while) y dentro del bloque de código estarán los métodos y atributos de la clase.
![image](https://user-images.githubusercontent.com/92813913/171765633-65035e94-e686-4a89-9f08-202cdf097590.png)
## Constructores
Un constructor es el primer método que se llama en la creación de objetos (un concepto de programación orientada a objetos). Siempre es parte de una clase (los métodos de un objeto se definen en una clase).
El constructor siempre se llama al crear un nuevo objeto. Se puede utilizar para inicializar variables de clase y rutinas de inicio.
En la POO, al definir una clase, también se definen métodos constructores. Un método constructor es la función que genera o crea el objeto con los atributos que le sean especificados.

Tenemos detalles nuevos.
1. En Python, los constructores de las clases llevan por nombre __init__. Los constructores se ejecutan al definir alguna instancia u objeto de la clase.
1. El constructor recibe varios argumentos, entre los cuales se encuentra self. self indica que se están trabajando con todos los atributos y métodos de la clase.
1. Al definir las variables self.nombre, self.genero y self.cumpleaños, se está definiendo el valor de los atributos definidos al principio de la clase

![image](https://user-images.githubusercontent.com/92813913/171767519-d591cab4-ae86-4165-86da-c1f3d3977aa0.png)

## Objetos
Los objetos son la abstracción de los datos en el sistema. Todos los datos en un programa son representados como objetos o relaciones entre objetos. Cada objeto tiene una identidad, un tipo y un valor.

Tenemos que la identidad es el nombre del objeto, la forma con la cual nos referimos a dicho objeto. Se puede pensar que es la dirección o el apuntador del objeto en la memoria. La identidad de un objeto es inmutable.

* El tipo del objeto determina las operaciones y el conjunto de valores que admite como valor.

* El valor de un objeto será el dato o los datos que están contenidos en dicho objeto.

* Para definir  todo esto referente a los objetos, Python utiliza la creación de clases.

### Creación de Objetos
Una vez que tenemos creada nuestra clase con todos sus atributos y métodos, tendremos que crear los objetos de nuestro programa. Como fue mencionado al principio, los objetos serán instancias de la clase que creamos.

La creación o instanciación de objetos a partir de la clase es sencilla. Tenemos que el constructor de la clase se ejecuta al crear un objeto, por lo tanto, al crear el objeto, tenemos que pasarle los argumentos que recibe el constructor. Esto es:

![image](https://user-images.githubusercontent.com/92813913/171768851-5b5d30d3-ede8-4053-8432-9742d2bad9b8.png)

obj1 será un humano, llamado Miguel, de genero Masculino, cuyo cumpleaños es el 18-02.

De igual manera se pueden crear todos los que queramos.

![image](https://user-images.githubusercontent.com/92813913/171768985-afc8b8d6-1b42-4753-8801-2c3c10e41189.png)

Para cambiar el valor de alguna de las características de nuestros objetos (en este caso queremos cambiar la edad), se tiene que cambiar el valor de la variable adecuada en el objeto.

![image](https://user-images.githubusercontent.com/92813913/171769051-a09fd17d-e818-48d3-a431-c649c842af45.png)

La sintaxis para modificar las variables de los objetos es:

![image](https://user-images.githubusercontent.com/92813913/171769075-eb98b552-4ea2-4945-b631-98f484e551f3.png)

## Bibliografías 
Caminiti, G. (2021, 1 septiembre). ¿Qué es y para qué sirve Python? Coderhouse. https://latam.coderhouse.com/blog/que-es-python

Tutorial de Python. (s. f.). Phyton. https://tutorial.recursospython.com/clases/

M. (2020, 25 junio). Clases en Python. ▷ Cursos de Programación de 0 a Experto © Garantizados. https://unipython.com/clases-en-python/?fbclid=IwAR0hpgNpYm26y7XAzKYOzBgQsc6y856dyRSl_WL0GSEJbZkaUR958n0vwbE

P.F. (2022, 12 enero). Constructores en Python. Lenguajes. https://lenguajes.com.mx/constructores-en-python-python/#:%7E:text=En%20Python%2C%20un%20constructor%20se%20llama%20init.%20class,cada%20vez%20que%20se%20crea%20un%20nuevo%20objeto.