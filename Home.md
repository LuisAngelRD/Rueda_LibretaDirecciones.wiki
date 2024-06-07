# AddressBook Wiki

## Descripción
Este proyecto está destinado a crear una libreta de direcciones, en donde se despliega un menú interactivo para poder elegir entre varias opciones disponibles, el usuario deberá indicarle las acciones al programa para poder darle seguimiento a las funciones, donde el programa desplegará los registros de manera ordenada separada por los campos proporcionados. El proyecto fue realizado tomando un enfoque personal con lo que respecta a las muestras ejemplares dadas en la asignación, manteniendo las funciones esperadas pero con un diseño de la consola ligeramente diferente, así como también de realizó la respectiva modificación al diagrama UML de clases para que fuera acorde a mi proyecto.

## Estado del sistema
Se ha probado múltiples veces, todas las funciones esenciales pedidas se cumplen al pie de la letra, la única función que no está agregada es la del guardado de direcciones permanente, ya que fue una petición opcional.

## Limitaciones
El programa no guarda los registros de las entradas ingresadas, será necesario volver a ingresar registros de entradas en las futuras ejecuciones para poder usar el AddressBook satisfactoriamente.
El programa puede llegar a tener un error persistente en la opción a) Upload from a file, en caso de que el archivo txt no se encuentre en la ruta correcta para su lectura y obtención de datos.

# Diagrama de clases UML
![AddressBook](https://github.com/LuisAngelRD/Rueda_LibretaDirecciones/assets/163966681/50314b64-0e1f-46c2-bb02-f5b2d56d8de2)

# Clases

## AddressBookApplication

### Descripción
La clase `AddressBookApplication` es la clase principal de la aplicación de libreta de direcciones, su responsabilidad principal es iniciar la aplicación y mostrar el menú principal.

### Métodos
- `main(String[] args)`: Método estático principal que inicia la aplicación, crea una instancia de `AddressBook` y `Menu`, y luego muestra el menú principal llamando a `displayMenu()` del `Menu`.

---

## Menu

### Descripción
La clase `Menu` maneja la interacción con el usuario a través de un menú de opciones permite al usuario cargar entradas desde un archivo, agregar nuevas entradas, eliminar entradas, buscar entradas y listar todas las entradas.

### Atributos
- `private final AddressBook addressBook`: Una referencia a la instancia singleton de `AddressBook`.

### Métodos
- `public Menu()`: Constructor que inicializa la libreta de direcciones obteniendo la instancia única de `AddressBook`.
- `public void displayMenu()`: Muestra el menú principal y maneja la selección de opciones del usuario en un bucle hasta que el usuario decida salir.
- `private void loadEntries(Scanner scanner)`: Solicita al usuario el nombre de un archivo y carga las entradas desde ese archivo a la libreta de direcciones.
- `public void addEntry(Scanner scanner)`: Solicita al usuario la información necesaria para crear una nueva entrada de dirección y la añade a la libreta de direcciones.
- `public void removeEntry(Scanner scanner)`: Solicita al usuario el inicio del apellido para buscar y eliminar la entrada correspondiente de la libreta de direcciones.
- `public void findEntry(Scanner scanner)`: Solicita al usuario el inicio del apellido para buscar entradas que coincidan y las muestra.
- `public void listEntries()`: Lista todas las entradas de la libreta de direcciones ordenadas alfabéticamente por el primer nombre.

---

## AddressBook

### Descripción
La clase `AddressBook` contiene todas las entradas de la libreta de direcciones y utiliza el patrón Singleton para asegurarse de que solo haya una instancia de `AddressBook`.

### Atributos
- `private List<AddressEntry> addressEntryList`: Una lista que contiene todas las entradas de direcciones.
- `private static AddressBook instance`: La instancia única de `AddressBook`.

### Métodos
- `private AddressBook()`: Constructor privado para evitar la creación directa de instancias.
- `public static AddressBook getInstance()`: Método estático que retorna la instancia única de `AddressBook`.
- `public List<AddressEntry> getAddressEntryList()`: Retorna la lista de entradas de direcciones.
- `public void list()`: Lista todas las entradas de direcciones ordenadas alfabéticamente por el primer nombre.
- `public void remove(AddressEntry addressEntry)`: Elimina una entrada de dirección de la lista.
- `public void add(AddressEntry addressEntry)`: Añade una nueva entrada de dirección a la lista.
- `public List<AddressEntry> find(String startOfLastName)`: Busca y retorna las entradas de dirección que coincidan con el inicio del apellido dado.
- `public void loadFromFile(String fileName) throws IOException`: Carga entradas de dirección desde un archivo.

---

## AddressEntry

### Descripción
La clase `AddressEntry` representa una única entrada de dirección en la libreta de direcciones.

### Atributos
- `private String firstName`: Primer nombre.
- `private String lastName`: Apellido.
- `private String street`: Calle.
- `private String city`: Ciudad.
- `private String state`: Estado.
- `private int zip`: Código postal.
- `private String phone`: Número de teléfono.
- `private String email`: Correo electrónico.

### Métodos
- `public AddressEntry(String firstName, String lastName, String street, String city, String state, int zip, String phone, String email)`: Constructor que inicializa una entrada de dirección con los datos proporcionados.
- `public String getFirstName()`: Retorna el primer nombre.
- `public void setFirstName(String firstName)`: Establece el primer nombre.
- `public String getLastName()`: Retorna el apellido.
- `public void setLastName(String lastName)`: Establece el apellido.
- `public String getStreet()`: Retorna la calle.
- `public void setStreet(String street)`: Establece la calle.
- `public String getCity()`: Retorna la ciudad.
- `public void setCity(String city)`: Establece la ciudad.
- `public String getState()`: Retorna el estado.
- `public void setState(String state)`: Establece el estado.
- `public int getZip()`: Retorna el código postal.
- `public void setZip(int zip)`: Establece el código postal.
- `public String getPhone()`: Retorna el número de teléfono.
- `public void setPhone(String phone)`: Establece el número de teléfono.
- `public String getEmail()`: Retorna el correo electrónico.
- `public void setEmail(String email)`: Establece el correo electrónico.
- `public String toString()`: Retorna una cadena que representa la entrada de dirección con toda la información de contacto.

# Funcionamiento
## Opción a)
El usuario indica que se desea cargar una serie de textos separados por un salto de línea, en donde cada uno contendrá información necesaria para llenar los registros. Es de suma importancia recordar que estos registros llevan un orden específico, siendo como primer dato a ingresar el nombre de la persona, seguido de su apellido, posteriormente debe encontrarse el dato correspondiente a la calle de residencia, seguido de la ciudad, el estado, el número postal, el número telefónico y por último una dirección de correo electrónico.

## Opción b)
El usuario indica que se desea agregar manualmente un nuevo registro en el AddressBook, en donde se realizará una serie de entradas dependiendo de lo solicitado, manteniendo el mismo orden ya antes visto en la opción a) siendo la primera entrada de dato el nombre de la persona, hasta llegar finalmente al correo electrónico. De igual forma, el programa siempre informará en todo momento cuál es el dato que se requiere al usuario.

Al terminar las entradas, el registro se encontrará disponible para su despliegue en las opciones posteriores.

## Opción c)
El usuario indica que se desea borrar una dirección de la libreta. El programa pedirá al usuario ingresar el apellido de la persona que se desea eliminar el registro, esto de modo más accesible para poder encontrar el registro correcto. Posteriormente, el programa despliega todos los resultados concordantes con el apellido ingresado, siendo una numeración en orden alfabético de la A-Z. Cada dirección contará con un número asignado a esta misma iniciando por el número 1-Límite, en donde el usuario deberá digitar el número identificador de la entrada a eliminar. En el momento en el que el usuario realiza la acción, la dirección es eliminada permanentemente del AddressBook.

## Opción d)
El usuario indica que se desea buscar una dirección en concreto. Para realizar esto, el usuario deberá ingresar el apellido de la persona en cuestión, y al igual que en la opción anterior, se desplegará la lista de todos los resultados concordantes con el apellido ingresado anteriormente. En este caso, no se puede mostrar solo un resultado en caso de haber más de una persona con el mismo apellido, ya que al buscarlo por este mismo, el programa arrojará todos los resultados concordantes. El usuario podrá encontrar todas las personas con ese apellido, así como sus datos de dirección en la libreta en orden alfabético.

## Opción e)
El usuario indica que se desea mostrar un listado de todas las direcciones del AddressBook en un orden alfabético. Es importante recordar que se recomienda haber ingresado ya sea por una carga de archivo o manualmente, al menos un registro de dirección, de lo contrario no se mostrarán direcciones y el AddressBook estará vacío.

## Opción f)
El usuario indica que se desea finalizar el proceso de ejecución del programa. Al momento de ser digitada la entrada con la letra f, el programa se detendrá exitosamente. Es importante recordar que al momento de realizar esta acción, el AddressBook no guarda permanentemente ninguna dirección, siendo necesario volver a cargar o ingresar manualmente direcciones en futuras ejecuciones del programa.

# Programa ejecutando
# Evidencia D1
![image](https://github.com/LuisAngelRD/Rueda_LibretaDirecciones/assets/163966681/7ec9a11d-b6ff-4fe1-a54c-77168bc70bd0)

## Opción a)
![image](https://github.com/LuisAngelRD/Rueda_LibretaDirecciones/assets/163966681/efee22dc-738e-450c-abea-507452432f8f)

## Contenido
![image](https://github.com/LuisAngelRD/Rueda_LibretaDirecciones/assets/163966681/887957fa-af43-43ae-a621-ae0dd64179ed)

## Despliegue de contenido
![image](https://github.com/LuisAngelRD/Rueda_LibretaDirecciones/assets/163966681/95345080-01b0-4fe2-91e8-bb126abf93d4)

# Evidencia D2

## Nuevo entry
![image](https://github.com/LuisAngelRD/Rueda_LibretaDirecciones/assets/163966681/903a7c83-109a-4e56-a47d-5ab33227a305)

## Despliegue con los anteriores
![image](https://github.com/LuisAngelRD/Rueda_LibretaDirecciones/assets/163966681/c3cb5919-ad90-42bc-bc9e-66d74a4ca68f)

# Evidencia D3
## Eliminando entrada
![image](https://github.com/LuisAngelRD/Rueda_LibretaDirecciones/assets/163966681/381302c8-2a16-4b69-8ef6-dc348aecaf13)

## Despliegue después de la eliminación
![image](https://github.com/LuisAngelRD/Rueda_LibretaDirecciones/assets/163966681/05f57fb7-15e1-43d2-8e2a-ec199412daef)

# Evidencia D4
## Busqueda exitosa
![image](https://github.com/LuisAngelRD/Rueda_LibretaDirecciones/assets/163966681/8cbf2534-36ea-446a-af5f-e5991644f3c3)

## Busqueda sin resultados
![image](https://github.com/LuisAngelRD/Rueda_LibretaDirecciones/assets/163966681/5f0fd669-cf06-4671-a186-456859ea1126)

# Historial de algunos Commits
Esta es una fracción del historial de commits, donde se pueden ver algunas dificultades que tuve al momento de organizar mi proyecto, siendo honesto, no pude hacer el desplegable del JavaDoc y no logré encontrar una solución después de investigar mucho, a pesar de eso, el JavaDoc está creado dentro de los directorios del proyecto.
![image](https://github.com/LuisAngelRD/Rueda_LibretaDirecciones/assets/163966681/2fb2622b-4b1f-4729-9795-95511981bd0d)


