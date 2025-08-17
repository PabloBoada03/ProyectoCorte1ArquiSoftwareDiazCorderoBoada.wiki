#  Diseño de Software - AllLink

## Principios SOLID aplicados

- **S - Single Responsibility Principle (SRP):**  
  Cada clase tiene una única responsabilidad, por ejemplo:  
  - `UsuarioPrincipal` se encarga de manejar acciones del adulto mayor.  
  - `UsuarioAuxiliar` gestiona las interacciones del acompañante.  
  - `Recordatorio` se encarga de la lógica de recordatorios.  

- **O - Open/Closed Principle (OCP):**  
  El sistema permite agregar nuevos tipos de notificaciones (`NotiMedicamento`, `NotiCita`, `NotiEmergencia`) sin modificar las clases existentes.  

- **L - Liskov Substitution Principle (LSP):**  
  Las clases `UsuarioPrincipal` y `UsuarioAuxiliar` implementan la misma interfaz `LoginStrategy`, por lo que se pueden intercambiar sin romper el sistema.  

- **I - Interface Segregation Principle (ISP):**  
  Se definen interfaces específicas como `LoginStrategy`, `Observer`, `NotificacionCommand` en lugar de una interfaz monolítica.  

- **D - Dependency Inversion Principle (DIP):**  
  Las clases dependen de abstracciones (interfaces) y no de implementaciones concretas, por ejemplo:  
  - `AuthProvider` depende de `LoginStrategy`.  
  - `NotiInvoker` depende de `NotificacionCommand`.  

---

## Patrones de Diseño usados

- **Strategy:** Para manejar diferentes formas de autenticación según el tipo de usuario.  
- **Observer:** Para el envío de notificaciones desde `Recordatorio` hacia el `UsuarioAuxiliar`.  
- **Facade:** Para ofrecer una interfaz simplificada a los usuarios (`InterfazSimple`).  
- **Command:** Para encapsular acciones de notificación como objetos independientes.  
- **Singleton:** Para garantizar que la base de datos `Firebase` sea una única instancia global.  
- **Composite (opcional):** Permite que un `Auxiliar` gestione varios `UsuarioPrincipal` registrados.  

---

## Diagramas UML

### 🔹 Diagrama de Clases

![Diagrama de Clases](https://github.com/PabloBoada03/ProyectoCorte1ArquiSoftwareDiazCorderoBoada/blob/main/Assets/DiagramaProyecto_1.png)

---

### 🔹 Diagrama de Secuencia
Ejemplo del flujo cuando un **UsuarioPrincipal crea un recordatorio** y el **UsuarioAuxiliar recibe la notificación**.

![Diagrama de Secuencia](https://github.com/PabloBoada03/ProyectoCorte1ArquiSoftwareDiazCorderoBoada/blob/main/Assets/Sequencia.png)
