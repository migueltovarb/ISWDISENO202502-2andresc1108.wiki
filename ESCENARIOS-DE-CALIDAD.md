## EC001 – Seguridad y Protección de Datos

## Atributo de calidad: Seguridad

**Descripción:**

El sistema debe ser capaz de proteger la información sensible (credenciales, datos de acceso) y reaccionar de forma inmediata ante cualquier intento de acceso no autorizado o malintencionado.

 * **Escenario:** Intento de acceso con credencial reportada como robada o no registrada.
 * **Fuente del estímulo:** Usuario malintencionado o credencial comprometida.
 * **Estímulo:** El lector de acceso recibe una credencial que ha sido revocada por el administrador.
 * **Entorno:** El sistema está operando en línea, con conexión al Servidor Central.
 * **Artefacto afectado:** Módulo de Validación Central.
 * **Respuesta esperada:** El sistema debe **denegar el acceso inmediatamente**, **registrar el evento** como violación de seguridad y **generar una alerta** al administrador en menos de **1 segundo**.
 * **Criterio de evaluación:** El tiempo de respuesta es inferior a **1000 milisegundos**, y el evento se registra con el estado "Acceso Denegado: Credencial Inválida".


## EC002 – Disponibilidad del Servicio

## Atributo de calidad: Fiabilidad 

**Descripción:**

El sistema debe seguir funcionando, al menos con funcionalidades críticas, ante fallas en la red o en el servidor central para no paralizar el flujo de usuarios.

 * **Escenario:** Pérdida de conexión de red en un lector de acceso.
 * **Fuente del estímulo:** Falla en la infraestructura de red.
 * **Estímulo:** El Lector de Acceso pierde la conexión con el Servidor Central.
 * **Entorno:** El edificio está en hora pico, con alto tránsito de residentes.
 * **Artefacto afectado:** Terminal de Acceso.
 * **Respuesta esperada:** El Lector debe cambiar automáticamente a modo 'offline', utilizando una caché de permisos local para permitir el acceso a residentes autorizados. Debe reintentar la conexión cada 5 segundos.
 * **Criterio de evaluación:** El acceso no se interrumpe para usuarios con permisos en la caché. El tiempo de cambio al modo 'offline' es menor a 2 segundos.

---

## EC003 – Eficiencia del Desempeño

## Atributo de calidad: Eficiencia 

**Descripción:**

El tiempo de respuesta del sistema debe ser lo suficientemente rápido para procesar la validación y la apertura de puertas sin causar demoras o filas de espera.

 * **Escenario:** Alto tráfico de personas en la entrada principal del edificio.
 * **Fuente del estímulo:** Carga máxima de usuarios.
 * **Estímulo:** 50 Residentes intentan validar su credencial en 10 segundos en la entrada principal.
 * **Entorno:** Condiciones normales de operación del servidor.
 * **Artefacto afectado:** Servidor Central y Base de Datos.
 * **Respuesta esperada:** El sistema debe validar la credencial y enviar la señal de apertura en un tiempo promedio menor a 0.5 segundos por transacción para evitar congestión.
 * **Criterio de evaluación:** El tiempo de latencia de validación y respuesta es menor a 500 milisegundos bajo una carga sostenida de 5 transacciones por segundo.

---

## EC004 – Usabilidad 

## Atributo de calidad: Usabilidad

**Descripción:**

La interfaz de administración debe ser intuitiva y sencilla, permitiendo que las tareas comunes se realicen con mínima capacitación.

 * **Escenario:** Un Administrador necesita registrar 20 credenciales de acceso nuevas en poco tiempo.
 * **Fuente del estímulo:** Nuevo Administrador sin experiencia previa.
 * **Estímulo:** El Administrador debe cargar y asociar 20 credenciales a 20 usuarios existentes en el sistema.
 * **Entorno:** Interfaz web de gestión de usuarios.
 * **Artefacto afectado:** Módulo de Gestión de Usuarios.
 * **Respuesta esperada:** El Administrador puede realizar el registro masivo o individualmente sin consultar el manual de usuario y completando la tarea en menos de 5 minutos.
 * **Criterio de evaluación:** El proceso de alta de un usuario y su credencial no debe superar los 3 clics en el panel de administración.

---

## EC005 – Mantenibilidad del Sistema

## Atributo de calidad: Mantenibilidad

**Descripción:**

La arquitectura del sistema debe permitir que los desarrolladores puedan realizar correcciones de errores, actualizaciones y nuevas integraciones con facilidad.

 * **Escenario:** Se requiere integrar un nuevo tipo de lector biométrico.
 * **Fuente del estímulo:** Requisito de negocio.
 * **Estímulo:** Un desarrollador debe modificar el código para soportar un nuevo protocolo de comunicación de hardware.
 * **Entorno:** Entorno de desarrollo.
 * **Artefacto afectado:** Módulo de Comunicación con Hardware 
 * **Respuesta esperada:** El desarrollador puede añadir el nuevo protocolo sin necesidad de modificar el Módulo de Validación Central ni la Base de Datos.
 * **Criterio de evaluación:** La incorporación del nuevo protocolo requiere modificar o agregar código en solo un componente sin afectar la lógica de negocio central.

---