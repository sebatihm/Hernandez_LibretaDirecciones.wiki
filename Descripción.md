Este sistema tiene como finalidad proporcionar al cliente un programa el cual ayude al registro de las libretas de direcciones


# Lista de clases
El sistema se compone de dos paquetes los cuales son address y address.data en los cuales se encuentras diversas clases.

### address.data
En este paquete se encuentran las clases las cuales son el corazon del programa las cuales son AddressEntry y AddressBook las cuales la primera permite manipular los contactos o mejor dicho las entradas de las libretas de direcciones y la segunda la cual es la libreta de direcciones.

#### AddressEntry
Esta clase es la representación de lo que una "entrada" o mejor dicho un contacto de la libreta de direcciones, esta tiene como atributos:
* nombre
* apellido
* calle
* ciudad
* estado
* Código Postal
* Teléfono
* Email

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/6c273e0f-bd24-40c8-95ef-8211213eb34e)


Cuenta con el método isSame el cual sirve para comparar si un contacto es el mismo (posee exactamente los mismos atributos) a comparación con otro, esto siendo implementado con el fin de usarse para evitar duplicados.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/e213a506-a6a6-4526-8344-0fa60697c7ea)


Tiene metodos de modificacion y de acceso los cuales en una terminologia mas tecnica vienen siendo los getters y setters del codigo
Igualmente cuentan con el metodo **ToString()** el cual esta sobrescribido de tal manera que despliegue la informacion de una manera mas clara para la correcta visualizacion de una entrada.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/aefbe5c7-a9b1-4c7b-913b-eac06cb7d7aa)



#### AddressBook
Esta clase administra una libreta de direcciones (addressBook) que contiene contactos (AddressEntry). Proporciona funcionalidades para agregar, eliminar, buscar y mostrar contactos. El unico atributo que posee es:
* contacts: Un ArrayList de objetos AddressEntry que contiene la lista de contactos en la libreta de direcciones.

##### Metódos

* add(AddressEntry contact): Agrega un nuevo contacto a la libreta de direcciones antes de agregarlo este comprueba si hay entradas duplicadas utilizando el método isSame de AddressEntry en caso de que el contacto no sea un duplicado se agrega el contacto, ordena la lista por apellido y luego por nombre antes de agregarla; en caso de que sea el mismo el sistema no lo añade a la lista.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/3b1f2639-d582-4c6a-8fa3-dd831ffc2ced)


* delete(AddressEntry contactEntry): Elimina un contacto de la libreta de direcciones.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/9a0cbccb-6933-4dcb-be01-bb203fbcba5e)



* addFromFile(File filename): Lee la información de contacto de un archivo el cual tenga terminación ".txt" y la agrega a la libreta de direcciones.
El metodo espera que el archivo tenga un contacto por línea con ocho valores separados por comas:
* * Nombre
* * Apellido
* * Calle
* * Ciudad
* * Estado
* * Código postal
* * Número de teléfono
* * Dirección de correo electrónico
Maneja IOException si no se puede leer el archivo.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/0a6b2dc0-400d-45a4-93c5-fffa048e0c51)



* Search(String lastname): Busca contactos con un apellido que comienza con la cadena proporcionada (distingue mayúsculas y minúsculas) y devuelve un ArrayList de objetos AddressEntry que coinciden con los criterios de búsqueda.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/41ee9025-85a1-4018-a5c2-ed5e47ac058d)


* show(): Muestra todos los contactos en la libreta de direcciones mediante el **ToString()** de la clase AddressEntry, si la libreta de direcciones está vacía, imprime un mensaje que lo indica.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/7ebb81b5-67f1-4f41-8e17-727e941b8c8c)


### address
En el paquete address se encuentran las clases que se encargan de que el programa se ejecute correctamente y realize de manera correcta la entrada de datos.

#### AddressBookAplication
Esrta clase se encarga de correr el codigo, solo posee el metodo principal para la ejecucion de displayMenu
