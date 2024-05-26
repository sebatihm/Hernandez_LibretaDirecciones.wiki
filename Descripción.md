Este sistema tiene como finalidad proporcionar al cliente un programa el cual ayude al registro de las libretas de direcciones

# Estado del sistema
El sistema actual funciona correctamente, lo único que se podría considerar como defecto es que al momento que se emplea el JFileChooser la ventana se pone atrás de la pestaña principal, sin embargo la entrada funciona correctamente solo seria localizarlo.

A continuación expondré el funcionamiento del sistema mediante capturas:
Ejecutar método para añadir contactos desde archivo

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/65744ec9-af92-4dc9-b4a2-79fa42c5d413)
![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/61ff5508-a946-46dc-a895-e1c8d62516ca)

Se cancelo la pestaña de JFileChooser

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/9a3243c2-c16a-4a9c-b4f3-7eaf2c215b15)

Elección de archivo

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/90485a8f-a93b-42c4-b1da-1bdfe25b0049)

Comprobación del contacto leído

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/da1a37cd-9aa3-4db1-aaac-2f57b2e804fd)

Añadir contacto

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/8dd434dd-6a26-4627-bec1-c8d2ecc8ff95)

Comprobación

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/1e1ac19a-f1e6-4ca3-b542-9c784fcbdd85)

Búsqueda con inicio apellido "hernan"

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/3981d399-8ad1-46b8-ad9a-47029b9308ba)

Eliminar contacto con apellido "Rueda"

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/76cc8386-da38-4752-9660-88c655eb95fb)

Comprobación

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/a8fe496a-18e6-4c9d-8e08-31b78551b4c9)

Salida del programa

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/d9109da8-6e20-44be-90b8-b4ab5348481c)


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

##### Métodos

Cuenta con el método isSame el cual sirve para comparar si un contacto es el mismo (posee exactamente los mismos atributos) a comparación con otro, esto siendo implementado con el fin de usarse para evitar duplicados.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/e213a506-a6a6-4526-8344-0fa60697c7ea)


Tiene metodos de modificacion y de acceso los cuales en una terminologia mas tecnica vienen siendo los getters y setters del codigo
Igualmente cuentan con el metodo **ToString()** el cual esta sobrescribido de tal manera que despliegue la informacion de una manera mas clara para la correcta visualizacion de una entrada.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/aefbe5c7-a9b1-4c7b-913b-eac06cb7d7aa)



#### AddressBook
Esta clase administra una libreta de direcciones (addressBook) que contiene contactos (AddressEntry). Proporciona funcionalidades para agregar, eliminar, buscar y mostrar contactos. El unico atributo que posee es:
* contacts: Un ArrayList de objetos AddressEntry que contiene la lista de contactos en la libreta de direcciones.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/9fd444c7-f4d8-4707-ab8b-126a2c2a2117)


##### Métodos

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

#### Menu
Esta clase proporciona una interfaz basada en menús para interactuar con un objeto AddressBook, la cual permite a los usuarios agregar, eliminar, buscar y mostrar entradas de la libreta de direcciones (AddressBook); igualmente sirve para la validacion de cadenas de manera que controla la entrada de datos. Sus atributos o campos son: 
* addressBook: Un objeto AddressBook que almacena la información de contacto.
* scan: Un objeto Scanner utilizado para la entrada del usuario desde la consola (para entrada de texto básica).
* scanner: Otro objeto Scanner utilizado para la entrada del usuario desde la consola destinado especificamente para la eleccion de las opciones a ejecutar.

##### Constructores
Menu(AddressBook addressBook): Constructor que inicializa un menú con un objeto AddressBook dado.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/3e880f5d-cc1d-4dca-b633-7e1c55742728)


##### Metodos
* getAddressBook(): Devuelve el objeto AddressBook asociado a este menú.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/02008aec-e68e-4578-aa7c-f33f978d99c1)


* setAddressBook(AddressBook addressBook): Establece el objeto AddressBook asociado a este menú.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/7bebf10e-50e7-4f7d-9677-634390046627)


* add(): Solicita al usuario información de contacto (nombre, apellido, calle, ciudad, estado, código postal, número de teléfono, correo electrónico) y agrega una nueva entrada de AddressEntry al AddressBook. Atrapa cualquier excepción que pueda ocurrir durante este proceso.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/aeac11f5-b072-4ada-a07f-58fda8be6a4e)


* remove(): Este metodo solicita al usuario el apellido del contacto que se eliminará busca contactos con ese apellido y los muestra, pide al usuario que seleccione el contacto específico para eliminar (introduciendo un número entero correspondiente a la posición en los resultados de la búsqueda) y finalmente elimina el contacto elegido del AddressBook.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/aa958a32-b6e1-46e9-bd94-85ed6f4ece5a)


* readFile(): Utiliza un JFileChooser para permitir que el usuario seleccione un archivo de texto que contiene información de contacto lo que hace es intentar leer el archivo y agregar cada entrada como un objeto AddressEntry al AddressBook valida la extensión del archivo para asegurarse de que sea un archivo .txt en caso de no serlo muestra un mensaje advertencia.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/c49d1353-c45c-4e2e-bd2c-73445d3ce154)


* find(): Solicita al usuario el apellido del contacto que desea buscar para posteriormente llamar al método Search del AddressBook para encontrar entradas coincidentes, una vez que se ejecuta el metodo search en caso de no se encuentran contactos, muestra un mensaje, de lo contrario, muestra los resultados de la búsqueda (todos los contactos con ese apellido).

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/eafa6b26-69ca-4786-a4f9-9e432b78272d)


* show(): Llama al método show del AddressBook para mostrar todas las entradas de contacto.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/ccd6ec5d-0034-4932-8aa2-48fffe5657a0)


* displayMenu(): Presenta un menú de opciones al usuario (cargar desde archivo, agregar entrada, eliminar entrada, buscar entrada, mostrar todas las entradas, salir)una vez que el usuario ingresa la opcion el programa lee la elección del usuario utilizando un Scanner y llama al método correspondiente (readFile, add, remove, find, show, o sale del programa), en caso de que la entrada sea invalida pide que se vuelva a ingresar.

![image](https://github.com/sebatihm/Hernandez_LibretaDirecciones/assets/163715872/60a4d182-2d6a-4390-843f-30782f300658)

 

#### AddressBookAplication
Esrta clase se encarga de correr el codigo, solo posee el metodo principal para la ejecucion de displayMenu
