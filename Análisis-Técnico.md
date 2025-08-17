#  Análisis Técnico - AllLink

En esta sección se presenta el análisis técnico del proyecto **AllLink**, incluyendo su arquitectura, decisiones tecnológicas y el diagrama de despliegue que representa la infraestructura.

---

##  Arquitectura Adoptada
El sistema AllLink sigue una arquitectura **cliente-servidor**, apoyada en servicios en la nube:  

- **Aplicación del Adulto Mayor (Principal):** interfaz simplificada, enfocada en accesibilidad y facilidad de uso.  
- **Aplicación del Auxiliar:** permite gestionar múltiples adultos mayores, recibir notificaciones y dar soporte remoto.  
- **Servicios en la nube:**  
  - **Firebase (Singleton):** base de datos NoSQL y sistema de mensajería centralizado.  
  - **Auth Provider:** encargado de la autenticación y validación de usuarios.  

Este estilo arquitectónico facilita la **escalabilidad** y la **integración futura** con otros servicios.

---

##  Diagrama de Despliegue

El siguiente diagrama representa cómo se distribuyen los componentes principales de la aplicación en los dispositivos y la nube:

![Diagrama de Despliegue](https://github.com/PabloBoada03/ProyectoCorte1ArquiSoftwareDiazCorderoBoada/blob/main/Assets/Despliegue.png)

---

##  Decisiones Técnicas Relevantes

- **Base de Datos:** Se eligió **NoSQL (Firebase)** debido a su flexibilidad para manejar documentos, facilidad de integración con apps móviles y notificaciones en tiempo real.  
- **Estilo Arquitectónico:** Cliente-servidor con componentes distribuidos y comunicación asíncrona para notificaciones.  
- **Escalabilidad:** La infraestructura puede crecer fácilmente al añadir más usuarios y cuidadores sin cambios radicales en el diseño.  
- **Pruebas:**  
  - Unitarias → validación de lógica de recordatorios y autenticación.  
  - Integración → comunicación entre módulos (app ↔ Firebase).  
  - Carga → evaluación del desempeño con múltiples usuarios conectados.  
