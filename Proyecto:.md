**Diagrama de flujo:**
![image](https://github.com/user-attachments/assets/d90f1de4-a7bd-4fb6-81a0-2aff87dd57bc)


**Descripción de clases**
**clase Evidencia **
esta clase es la principal y coordina todo el sistema, se encarga de las interacciones con el usuario y llama a las demás clases y funciones. 
**Variables:**
* private List<Doctor> listaDoctores;   // Todos los doctores
* private List<Paciente> listaPacientes; // Todos los pacientes
* private List<Cita> listaCitas;        // Todas las citas

**Métodos **
* crearCarpetaYArchivos()   /   Crea la carpeta "db" y los archivos.
* cargarTodosLosDatos()   /    lee los archivos y llena las listas.
* menu()   /   muestra el menú principal. 
* crearDoctor()   /   registra a un nuevo doctor.
* crearPaciente()   /    Registra a un nuevo paciente. 
* crearCita()   /   crea una nueva cita.
* guardarTodosLosDatos()   Guarda los archivos con las listas actualizadas. 





**Clase Doctor**
**Variables**
* private String identificador;    //para guardar el Id
* private String nombre;   //Para guardar el nombre completo       
* private String especialidad;    //Para guardar la especialidad del doctor. 

**Métodos **
public Doctor(String id, String nombre, String especialidad)   /   el doctor se debe guardar en este formato , ID, Nombre y especialidad.





**Clase Paciente. **
**Variables:**
* private String identificador; // para guardar el Id 
* private String nombre;       // Para guardar el nombre completo 

**métodos **
public Paciente(String id, String nombre)   / para construir el formato de la información del paciente en este orden " Id , Nombre completo"





**Clase cita**
private String identificador;       // para guardar el Id de la cita
private String fecha;              // para guardar la fecha "AAAA/MM/DD"
private String hora;               // para guardar la hora "HH:MM"
private String motivo;             // para guardar el m motivo por el que se hace la cita 
private String identificadorDoctor; // para asignar un doctor
private String identificadorPaciente; // para asignar un paciente





