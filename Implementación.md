# Implementación de AllLink

En esta sección se describe cómo se llevó a cabo la implementación de la aplicación **AllLink**, desde la estructura del proyecto, patrones de diseño aplicados y la demostración funcional en consola.

---

##  Estructura del Proyecto

El proyecto sigue la convención de **Maven** para proyectos en Java:
---

##  Patrones de Diseño Implementados

- **Strategy** → utilizado para manejar distintos tipos de inicio de sesión (`UsuarioPrincipal` y `UsuarioAuxiliar`).  
- **Observer** → el `UsuarioAuxiliar` se suscribe a las notificaciones generadas por los `Recordatorios`.  
- **Command** → encapsula las notificaciones (ej: `NotiMedicamento`, `NotiCita`, `NotiEmergencia`) y las ejecuta a través del `NotiInvoker`.  
- **Facade** → la clase `InterfazSimple` actúa como una fachada que simplifica la interacción del usuario con el sistema.  
- **Singleton (conceptual)** → `DatabaseSimulator` se comporta como una capa centralizada de acceso a datos (futuro reemplazo por Firebase).

---

##  Persistencia de Datos

Por ahora, en lugar de usar una base de datos en la nube, se simulan **archivos JSON**:  

- `usuarios_principales.json` → almacena la lista de adultos mayores registrados.  
- `usuarios_auxiliares.json` → almacena los cuidadores o familiares auxiliares.  
---

##  Ejecución de la Aplicación

Existen tres formas de ejecutar AllLink:

### 1. Desde un IDE (NetBeans/IntelliJ/Eclipse)
- Abrir el proyecto Maven.  
- Ejecutar la clase `alllink.Main`.  

### 2. Usando Docker (recomendado)

1. Clonar este repositorio:
   ```bash
   git clone https://github.com/PabloBoada03/ProyectoCorte1ArquiSoftwareDiazCorderoBoada.git
   cd ProyectoCorte1ArquiSoftwareDiazCorderoBoada/alllink
   ```

2. Construir la imagen:
   ```bash
   docker build -t alllink-app .
   ```

3. Ejecutar la aplicación:
   ```bash
   docker run -it --rm alllink-app
   ```

### 3. Usando Maven y Java localmente

1. Asegúrate de tener instalado **Java 17+** y **Maven**.  
2. Compilar el proyecto:
   ```bash
   mvn clean package
   ```
3. Ejecutar:
   ```bash
   java -jar target/alllink-1.0-SNAPSHOT.jar
   ```

La aplicación abrirá un menú en consola donde puedes **registrar usuarios**, **iniciar sesión** y simular acciones (ej: "Tomar medicamento" → envía notificación al Auxiliar).


---
## Ejemplo de Flujo en Consola

===== Bienvenido a AllLink =====

1. Registrar usuario

2. Iniciar sesión

3. Salir

> 1

Seleccione tipo de usuario:

1. Principal (Adulto Mayor)

2. Auxiliar

> 1

Ingrese nombre: Juan


UsuarioPrincipal registrado: Juan

## Ejemplo de acción posterior:

[UsuarioPrincipal Juan]: Tomé mi medicamento.

[UsuarioAuxiliar Ana]: 1 notificación -> Juan: Tomé mi medicamento.
