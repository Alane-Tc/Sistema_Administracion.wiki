Welcome to the Sistema_Administracion wiki!

### Explicación e implementación del programa

Para la realización de este proyecto se creó un programa que simula un sistema de administración de citas para un consultorio clínico.

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/Imagen1.png)
![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/Imagen2.png)

 El programa se encuentra estructurado por las siguientes clases: 

### Clase Login: 
En esta clase se crearon dos atributos los cuales son “Usuario” y “Contraseña”, así mismo se creó un método llamado “asklogin” con el propósito de que el usuario digite el usuario y contraseña que se la ha a signado. 
También se creó otro método con el nombre “Login” el cual consiste en mandar una advertencia de error al usuario en caso de que la contraseña o usuario sean incorrectos. 

### Clase menú 
En esta clase se utilizaron seis variables, en donde una de ellas es utilizada para crear un ciclo y evitar que el programa finalice su ejecución y permitir que el usuario continue realizando sus actividades.
Las variables que restan se utilizaron para llamar a otros métodos los cuales se encuentran en otras clases del programa (se explican más adelante). 
Se implementaron cuatro métodos, los cuales son: 
•	**Método “showmenu** el cual nos permite mostrar un menú interactivo, el cual permite al usuario realizar diferentes acciones dentro del programa.   
•	**Método llamado “ask** el cual permite al usuario seleccionar la opción requerida (Sección pacientes, sección doctores).
•	**Método “showSwitch** el cual permite seleccionar el caso. 
•	**Método “OptionMessage** en donde se implementó un do-while con el fin de evitar que se el programa finalice su ejecución. 




### Clase File
En esta clase agregaron cuatro variables, las cuales son: 
•	**HomePath:** se guarda una variable universal del programa. 
•	**FILENAMEDOCTOR:** se guardan los archivos csv.
•	**FILENAMEPATIENT:** se guardan los archivos csv. 
•	**FILENAMEDATE:** se guardan los archivos csv. 
Así mismo se implementaron los siguientes métodos: 
•	**Método FileManager:** en donde se crea el archivo “doctor”
•	**Método escribrirDatosDoctor:** se escriben los datos del médico (nombre, cédula)
•	**Método eliminarDoctores:** en este método se elimina todo el archivo relacionado con el médico. 
•	**Método MostrarDoctores:** este método lee lo que se encuentra en el archivo cvs. 
•	**Método FileManagerPacientes:** se crea el archivo de “pacientes”
•	**Método escribirDatosPaciente:** se escriben los datos del paciente (nombre: edad)
•	**Método eliminarPacientes:** se elimina todo el archivo relacionado con el paciente. 
•	**Método mostrarPacientes:** lee lo que se encuentra dentro del archivo cvs (si el archivo no cuenta con datos se mostrará una excepción al usuario mencionando error al visualizar archivo de paciente” 
•	**Método FileMangerCitas:** permite crear la cita del paciente. 

### Clase Doctor
En esta clase se crearon las siguientes variables las cuales están relacionadas con la información del doctor: 
•	**Filedoctor:** creación del archivo cvs.
•	**Ndoctores:** cantidad de doctores digitados. 
•	**nombreDoctor:** nombre de Doctor.
•	**idDoctor:** identificación de Doctor.
•	**Apellido:** Apellido de Doctor:
•	**Especialidad:**especialidad de doctor
•	**Submenú:** Permite agregar, mostrar o eliminar. 




Los métodos que se implementaron son los siguientes: 
•	**Método datosDoctores**: permite agregar información del doctor y guardarlos. 
•	**Método opciónDoctor:** este método permite al usuario seleccionar la opción que requiere realizar 
o	Alta doctores
o	mostrar doctores 
o	baja doctores

•	**Método altaDoctor:** este método permite dar de alta, mostrar doctores, y dar de baja doctores mediante un:
o	if (submenú) == 1 dar de alta doctores. 
o	if (submenú) == 2 mostrar doctores
o	if (submenú) == 3 dar de baja doctores. 

•	**Método lineaDiv:** permite dividir la estructura del programa. 

### Clase pacientes
Esta clase es parecida a la clase doctor, en donde tenemos las siguientes variables: 
•	**idPatient**: identificador del paciente. 
•	**PatientName:** nombre del paciente. 
•	**LastName:** apellido del paciente.
•	**Age:** edad del paciente.
•	**nPacientes.** Cantidad de pacientes. 
•	**Submenú.** Permite agregar, mostrar o eliminar. 
•	**FilePaciente:**creación del archivo cvs.

Los métodos que se implementaron son los siguientes: 
•	**Método NumPacientes:** permite registrar nuevos pacientes al sistema. 
•	**Método datosPaciente:** permite ingresar datos del paciente (id, nombre, edad.) 
•	**Método opcionPacientes:** permite seleccionar la opción de: 
o	Dar de alta pacientes
o	Mostrar pacientes 
o	Dar de baja pacientes. 

•	**Método altaPacientes:** este método permite dar de alta pacientes, mostrar pacientes y dar deba pacientes mediante un: 

o	if (submenú) == 1 agregar pacientes.
o	if (submenú) == 2 mostrar datos pacientes. 
o	if (submenú) == 3 eliminar pacientes. 

•	**Método lineaDiv:** permite dividir la estructura del programa. 

### Clase Date
Esta clase tiene como objetivo crear una cita para el paciente, las variables a utilizar son: 
•	**Id_date:** identificador de día. 
•	**Doctor_id:** identificador de Doctor.
•	**Patient_id:** identificador de paciente.
•	**Date.** Día 
•	**Time:** tiempo 
•	**Reason_date:** motivo de la cita.
•	**Ncitas:**número de cita.
•	**Submenú:** Permite agregar, mostrar o eliminar
•	**FileDate:** creación del archivo cvs.

Los métodos que se implementaron son los siguientes: 
•	**Método NumCitas:** permite registrar la cita del paciente. 
•	**Método datosCitas:** Permite digitar los datos de la cita que requiere el paciente. 
•	**Método OpciónCitas:** permite seleccionar la opción: 
o	Alta cita 
o	Mostrar citas 
o	Baja citas

•	**Método altacita:** este método permite dar de alta cita, mostrar citas y dar de bajas citas mediante un: 

o	if (submenú) == 1 dar de alta cita
o	if (submenú) == 2 mostrar citas  
o	if (submenú) == 3 dar de baja cita.  

•	**Método lineaDiv:** permite dividir la estructura del programa. 

### Clase Main
En esta clase se llamaron los métodos de la clase Login con el propósito de que el usuario pueda digitar la contraseña y el usuario que se le ha asignado. 


### Guía
Pasos para configurar, ejecutar el programa, y crear un JAR ejecutable desde el código almacenado en el repositorio.

Para configurar el sistema el primer paso a seguir es instalarlo desde el repositorio en la parte que dice 1 tag darle clic
![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i1.png)

Habiendo hecho clic en tags les aparecerá como en la siguiente imagen y procederíamos a darle clic a Releases o en el tag de V-1-0

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i2.png)

Se procede a descargar el archivo a su elección Sistema_Administracion-codigo-final.zip o Sistema_Administracion_jar.rar
Para después extraer el contenido de los archivos y ejecutar el programa en intelliJ o en la Línea de comandos.

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i3.png)

Para ejecutar el programa en intelliJ abriríamos el proyecto y procederíamos a ejecutarlo de la siguiente forma.

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i4.png)

Dar clic al botón de RUN  que aparece al lado izquirdo estando en la clase main y seleccionar  Run Main.main() o Ctrl+Mayus+F10 para ejecutar el programa

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i5.png)

Y con ello le aparecerá la ejecución del programa.

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i6.png)

Para crear un JAR ejecutable desde el código se siguen los siguientes pasos

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i7.png)

En la parte superior derecha de de IntelliJ aparece un botón que se llama Project Structure al cual se le dará clic

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i8.png)

En Project Structure seleccionar la opción de Artifacts

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i9.png)

Dar clic a Add

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i10.png)

Y seleccionar la Opción JAR

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i11.png)

Se le da click a From module with dependencies…

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i12.png)

Como resultado les aparecerá esta ventana donde en la parte de Main Class: se le dará clic

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i13.png)

Y se seleccionara Main(tecmileio.alantamez) Sistema _Administracion

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i14.png)

Procediendo a dar clic a ok

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/i15.png)

Se dejaría el estado predeterminado y se le daría clic a ok

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/Imagen16.png)

En la parte superior Izquierda en la barra de navegacion seleccionariamos Build para despues dar clic a Build Artefacts…

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/Imagen17.png)

Apareceria lo siguiente en donde daremos clic a Build
 
![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/Imagen18.png)

El Jar se crearía en la carpeta out donde cofirmariamos el path del .jar 

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/Imagen19.png)

Para abrir el CMD en el path de el Sistema_administracion_jar

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/Imagen20.png)

Y se ejecutaría el comando java -jar para que se ejecute el programa

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/Imagen21.png)

![Alt Text](https://raw.githubusercontent.com/Alane-Tc/Sistema_Administracion/master/Funcionamiento%20del%20programa/Imagen22.png)
### End