# INFORME TÉCNICO DE ENTREGABLE DE PROYECTO
## SISTEMA DE GESTIÓN DE CASETONES — CASETECH
**Programa:** Tecnólogo en Análisis y Desarrollo de Software (ADSO) - SENA  
**Centro de Gestión de Mercados, Logística y Tecnologías de la Información**  
**Competencia:** Aplicar metodologías ágiles para la planificación, desarrollo y seguimiento de proyectos de software.  

---

## 👥 Grupo de Trabajo / Desarrolladores
*   **Andrés Fernández**
*   **Oscar Ruiz**
*   **Javier Sepúlveda**
*   **Angélica Arregoces**

---

# Capítulo 1. Resumen Ejecutivo del Proyecto

### 1.1 Nombre del Proyecto
**CASETECH** (Sistema de Gestión de Casetones).

### 1.2 Contexto
El proyecto surge en el entorno de una pequeña y mediana empresa (pyme) dedicada a la fabricación y alquiler de casetones (estructuras temporales y moldes reutilizables empleados para el vaciado de losas de concreto en el sector de la construcción). Tradicionalmente, la empresa gestionaba sus flujos operativos de forma manual e informal mediante hojas de cálculo distribuidas (Excel) y notas físicas. Esto generaba silos de información, demoras en la respuesta al cliente, dificultades en el cálculo de consumo de materiales por orden de producción y una alta probabilidad de cometer errores humanos en los inventarios físicos de materias primas críticas.

### 1.3 Problema
La fábrica de casetones enfrenta los siguientes problemas operativos:
*   **Falta de control de inventarios:** Pérdidas económicas por falta de trazabilidad en el consumo manual de materiales (madera, icopor, lona y guadua) requeridos en la producción diaria.
*   **Pérdida de historial de compras:** Al desvincular a un proveedor del sistema mediante borrado físico, se eliminaban también las referencias y registros históricos de sus transacciones, rompiendo la integridad de los reportes contables.
*   **Errores humanos de dosificación:** Los cálculos del material a descontar del stock se hacían manualmente según el tipo de casetón, ocasionando descuadres recurrentes entre el inventario del sistema y las existencias reales.
*   **Inseguridad de accesos:** Riesgos de alteración malintencionada de información crítica debido a la ausencia de autenticación y seguridad para el personal administrador.

### 1.4 Objetivo General
Desarrollar e implementar una aplicación web para la gestión integral de proveedores, control de inventario de materias primas y seguimiento transaccional de pedidos de producción de casetones, garantizando consistencia de datos, seguridad de accesos y una óptima trazabilidad histórica.

### 1.5 Objetivos Específicos
1.  **Implementar un módulo de seguridad** que controle el acceso al panel administrativo mediante la validación de credenciales únicas para usuarios con rol `ADMINISTRADOR`.
2.  **Desarrollar un registro estructurado de proveedores** que reemplace el borrado físico por un mecanismo de borrado lógico (estados `ACTIVO` / `INACTIVO`) para proteger el histórico transaccional de compras.
3.  **Automatizar el descuento de stock de materiales** según recetas específicas para cada tipología de casetón (Lona, Icopor, Guadua) mediante la ejecución de procedimientos almacenados en la base de datos PostgreSQL.
4.  **Diseñar un sistema de alertas visuales** que resalte automáticamente los insumos que caigan por debajo del stock mínimo de seguridad configurado.
5.  **Crear una bitácora o historial de ajustes manuales** de inventario con justificación obligatoria por escrito para fines de auditoría interna de pérdidas físicas.

### 1.6 Solución Propuesta
La solución informática propuesta consiste en una **aplicación web responsiva estructurada en 3 capas**:
1.  **Capa de Presentación (Frontend):** Diseñada en React, proporcionando una interfaz limpia y moderna que se adapta a dispositivos móviles y computadoras.
2.  **Capa de Lógica (Backend):** Construida con FastAPI (Python), encargada de exponer endpoints seguros en formato JSON, aplicar validaciones de datos con Pydantic y controlar la conexión ORM con SQLAlchemy.
3.  **Capa de Persistencia (Base de Datos):** Basada en PostgreSQL. Centraliza la lógica de mutación de datos de alta concurrencia (inserción, actualización y transiciones de estados de inventario) mediante procedimientos almacenados nativos (`CALL sp_...`), asegurando transacciones de tipo ACID (Atomicidad, Consistencia, Aislamiento y Durabilidad).

### 1.7 Alcance
*   **Funcionalidades Implementadas (Fase Actual - Sprint 1):**
    *   Módulo de Autenticación de Administradores (Login/Logout).
    *   Módulo de Gestión de Proveedores (Registrar, Listar, Buscar, Modificar y Desactivar Lógicamente).
*   **Funcionalidades Previstas para Versiones Futuras (Sprints 2, 3 y 4):**
    *   Registro y categorización de materiales de fabricación de casetones.
    *   Registro y trazabilidad de órdenes de producción/pedidos.
    *   Procedimiento de descuento automático de inventario al pasar a estado `'En producción'`.
    *   Auditoría de ajustes de stock y panel de alertas visuales.

---

# Capítulo 2. Levantamiento de Requerimientos

La especificación de los requerimientos de **Casetech** se organiza por módulos lógicos mediante tablas descriptivas:

### Módulo 0: Autenticación y Seguridad
| Código | Tipo | Requerimiento | Descripción |
| :--- | :--- | :--- | :--- |
| **RF-01** | Funcional | Validar ingreso de administradores | El sistema deberá permitir el inicio de sesión a usuarios administradores validando correo y contraseña contra la base de datos. |
| **RF-02** | Funcional | Restricción de rutas privadas | El sistema deberá impedir el acceso de usuarios no autenticados a las vistas internas de proveedores, pedidos e inventarios. |

### Módulo 1: Gestión de Proveedores
| Código | Tipo | Requerimiento | Descripción |
| :--- | :--- | :--- | :--- |
| **RF-03** | Funcional | Registrar proveedor con NIT único | El sistema deberá registrar nuevos proveedores con NIT, razón social, contacto, teléfono, correo y dirección, asignando por defecto el estado `'ACTIVO'`. |
| **RF-04** | Funcional | Consulta y búsqueda de proveedores | El sistema deberá listar todos los proveedores y permitir filtrar por NIT, Razón Social o Nombre del Contacto en la interfaz. |
| **RF-05** | Funcional | Modificación restringida del NIT | El sistema deberá permitir editar los datos comerciales de un proveedor, pero bloqueará de forma estricta la modificación del NIT para proteger la integridad de datos. |
| **RF-06** | Funcional | Eliminación lógica de proveedor | El sistema deberá cambiar el estado del proveedor a `'INACTIVO'` en lugar de borrar el registro físico de la base de datos. |

### Módulo 2: Pedidos y Compras
| Código | Tipo | Requerimiento | Descripción |
| :--- | :--- | :--- | :--- |
| **RF-07** | Funcional | Registrar orden con proveedor activo | El sistema deberá crear órdenes de producción de casetones asociando obligatoriamente un proveedor activo, la cantidad y tipología de casetón. |
| **RF-08** | Funcional | Actualización secuencial de estado | El sistema deberá transicionar las órdenes de manera lógica: `'Pendiente'`, `'En producción'`, `'En proceso de entrega'`, `'Entregado'` o `'Cancelado'`. |
| **RF-09** | Funcional | Historial y filtros dinámicos | El sistema deberá permitir filtrar el histórico de pedidos según proveedor, fechas de creación o estado de la orden. |

### Módulo 3: Control de Inventarios
| Código | Tipo | Requerimiento | Descripción |
| :--- | :--- | :--- | :--- |
| **RF-10** | Funcional | Registrar materias primas y stock mínimo | El sistema deberá parametrizar los materiales base (Madera, Lona, Icopor, Guadua, etc.) definiendo su unidad de medida y stock de seguridad. |
| **RF-11** | Funcional | Descuento automático de stock | El sistema deberá calcular y restar de forma automática la cantidad de material consumido según la receta del casetón una vez el pedido cambie a `'En producción'`. |
| **RF-12** | Funcional | Notificación visual de stock bajo | El sistema deberá alertar con un color destacado en la vista del inventario si la existencia de un insumo es menor o igual al stock mínimo. |

### Requerimientos No Funcionales (RNF)
| Código | Categoría | Requerimiento | Descripción |
| :--- | :--- | :--- | :--- |
| **RNF-01** | Arquitectura | Arquitectura de 3 capas | El sistema deberá estructurarse de forma monolítica desacoplada: Presentación (React), Negocio (FastAPI) y Persistencia (PostgreSQL). |
| **RNF-02** | Rendimiento | Velocidad de transacciones | Las mutaciones de base de datos ejecutadas mediante procedimientos almacenados deberán procesarse en menos de 3 segundos. |
| **RNF-03** | Compatibilidad | Navegadores web | El sistema deberá ser compatible con navegadores web modernos basados en Chromium (Google Chrome, Microsoft Edge) y Firefox. |
| **RNF-04** | Usabilidad | Diseño Responsivo | La interfaz gráfica de la aplicación web deberá adaptarse a resoluciones móviles, de tabletas y computadoras de escritorio. |
| **RNF-05** | Persistencia | Base de datos relacional | Toda la información transaccional y de auditoría se almacenará de manera persistente en una base de datos relacional PostgreSQL. |

---

# Capítulo 3. Historias de Usuario

A continuación se detallan las Historias de Usuario que componen el backlog del proyecto, estimadas en **Story Points (SP)** utilizando la escala de Fibonacci:

### Módulo 0: Autenticación y Seguridad
*   **HU-01: Iniciar Sesión**
    *   *Descripción:* **Como** Administrador de la plataforma, **quiero** ingresar mis credenciales de acceso en el formulario de login, **para** acceder de manera segura al panel de administración de Casetech.
    *   *Criterios de Aceptación:* 
        *   Dado que el administrador está en la interfaz de login, cuando ingresa un correo electrónico registrado y la contraseña correcta en texto plano, entonces el sistema le concede acceso al panel principal.
        *   Dado que se ingresa un correo no registrado o una contraseña incorrecta, cuando presiona "Ingresar", entonces el sistema bloquea el ingreso y muestra un mensaje de "Credenciales incorrectas".
    *   *Prioridad:* Alta (Must Have) | *Estimación:* 13 SP.
*   **HU-06: Cerrar Sesión**
    *   *Descripción:* **Como** Administrador autenticado, **quiero** dar clic en el botón de cerrar sesión, **para** destruir la sesión activa y evitar que terceros manipulen la información.
    *   *Criterios de Aceptación:*
        *   Dado que el usuario tiene una sesión activa, cuando hace clic en "Cerrar Sesión", entonces el sistema destruye el estado de sesión temporal en el cliente y lo redirige automáticamente al login.
    *   *Prioridad:* Baja (Could Have) | *Estimación:* 3 SP.

### Módulo 1: Gestión de Proveedores
*   **HU-02: Registrar Proveedor**
    *   *Descripción:* **Como** Administrador de la plataforma, **quiero** registrar un nuevo proveedor con sus datos comerciales, **para** agregarlo a la red de contactos y habilitar compras asociadas.
    *   *Criterios de Aceptación:*
        *   Dado que el formulario de creación está abierto, cuando se rellenan todos los campos obligatorios (NIT único, Razón Social, Contacto, Teléfono, Correo, Dirección) y se guarda, entonces la base de datos inserta el registro usando `sp_registrar_proveedor` en estado `'ACTIVO'`.
        *   Dado que se ingresa un NIT ya existente en el sistema, cuando se guarda el formulario, entonces la base de datos restringe la inserción y el backend retorna un código `400 Bad Request` indicando la duplicidad.
    *   *Prioridad:* Alta (Must Have) | *Estimación:* 13 SP.
*   **HU-03: Consultar Lista de Proveedores**
    *   *Descripción:* **Como** Administrador de la plataforma, **quiero** visualizar una tabla con la lista completa de proveedores y poder buscarlos por su nombre, empresa o NIT, **para** auditar rápidamente los datos generales o encontrar un proveedor específico.
    *   *Criterios de Aceptación:*
        *   Dado que el administrador accede a la sección de proveedores, cuando carga la vista, entonces se listan todos los registros de forma paginada y ordenada.
        *   Dado que se ingresa un término de búsqueda en la barra de texto, cuando el sistema lo procesa, entonces se actualiza la tabla con los proveedores cuyo NIT o Razón Social coincidan parcialmente.
    *   *Prioridad:* Alta (Must Have) | *Estimación:* 8 SP.
*   **HU-04: Modificar Información de Proveedor**
    *   *Descripción:* **Como** Administrador de la plataforma, **quiero** editar los datos de contacto de un proveedor existente, **para** mantener actualizada la base de datos operativa de la empresa.
    *   *Criterios de Aceptación:*
        *   Dado que el administrador selecciona editar un proveedor, cuando modifica los datos de contacto (teléfono, correo, dirección) y guarda, entonces se ejecuta `sp_modificar_proveedor` de forma correcta.
        *   Dado que el formulario de edición está desplegado, el campo del NIT debe permanecer bloqueado en modo "Solo Lectura" (Read-Only) para evitar romper la consistencia de datos históricos.
    *   *Prioridad:* Media (Should Have) | *Estimación:* 8 SP.
*   **HU-05: Desactivar Proveedor (Eliminación Lógica)**
    *   *Descripción:* **Como** Administrador de la plataforma, **quiero** inactivar a un proveedor del sistema en lugar de borrarlo físicamente, **para** suspender relaciones comerciales sin perder el historial de transacciones anteriores.
    *   *Criterios de Aceptación:*
        *   Dado que el administrador selecciona eliminar un proveedor activo, cuando confirma la acción, entonces la base de datos cambia su estado a `'INACTIVO'` llamando a `sp_desactivar_proveedor` y el frontend lo destaca visualmente como inactivo.
    *   *Prioridad:* Media (Should Have) | *Estimación:* 5 SP.

### Módulo 2: Pedidos y Compras
*   **HU-07: Registrar Pedido de Producción**
    *   *Descripción:* **Como** Administrador de la fábrica, **quiero** crear un nuevo pedido asociando un proveedor y las materias primas requeridas, **para** iniciar y documentar el ciclo de fabricación de casetones de forma organizada.
    *   *Criterios de Aceptación:*
        *   Dado que se abre el formulario de registro de pedidos, cuando se selecciona un proveedor y se detallan las cantidades de casetones, entonces el pedido se guarda en estado `'Pendiente'`.
        *   Dado que un proveedor se encuentra desactivado (`'INACTIVO'`), cuando se carga el listado de selección de proveedores para el pedido, entonces este proveedor inactivo no debe aparecer como opción.
    *   *Prioridad:* Alta (Must Have) | *Estimación:* 13 SP.
*   **HU-08: Actualizar Estado de Producción**
    *   *Descripción:* **Como** Administrador de la fábrica, **quiero** cambiar secuencialmente el estado del pedido, **para** monitorear con exactitud la etapa operativa del ciclo de vida del producto.
    *   *Criterios de Aceptación:*
        *   Dado que se edita el estado de un pedido, cuando se selecciona uno de los estados permitidos (`'Pendiente'`, `'En producción'`, `'En proceso de entrega'`, `'Entregado'`, `'Cancelado'`), entonces el cambio se guarda y se propaga en el sistema.
    *   *Prioridad:* Media (Should Have) | *Estimación:* 8 SP.
*   **HU-09: Consultar Historial de Pedidos**
    *   *Descripción:* **Como** Administrador de la fábrica, **quiero** acceder a un historial parametrizado por fecha, proveedor o estado, **para** evaluar los tiempos de entrega y auditar las compras hechas por la empresa.
    *   *Criterios de Aceptación:*
        *   Dado que se accede al historial de pedidos, cuando se aplica el filtro por estado `'En producción'`, entonces el sistema lista únicamente las órdenes activas que se encuentran en el área de fabricación.
    *   *Prioridad:* Media (Should Have) | *Estimación:* 5 SP.

### Módulo 3: Control de Inventarios
*   **HU-10: Registrar Materiales de Fabricación**
    *   *Descripción:* **Como** Administrador de la fábrica, **quiero** dar de alta materias primas indicando su unidad de medida y stock mínimo de seguridad, **para** estructurar el catálogo de materiales requeridos en la planta.
    *   *Criterios de Aceptación:*
        *   Dado que se registra un material (ej. Madera, unidad: metros lineales, stock mínimo: 48), cuando se completa el formulario de insumos, entonces la base de datos lo registra persistente y exitosamente.
    *   *Prioridad:* Alta (Must Have) | *Estimación:* 8 SP.
*   **HU-11: Actualizar Cantidades (Descuento Automático por Receta de Casetón)**
    *   *Descripción:* **Como** Administrador de la fábrica, **quiero** que el sistema reste de forma automática los insumos del inventario según el tipo de casetón aprobado, **para** mantener las existencias digitales alineadas perfectamente con el stock físico.
    *   *Criterios de Aceptación:*
        *   Dado que un pedido transiciona al estado `'En producción'` para fabricar casetones de lona, cuando el sistema procesa el cambio mediante `sp_actualizar_estado_pedido`, entonces descuenta de forma automática 24 metros de madera y 6.9 metros cuadrados de lona de la tabla de materiales por cada unidad fabricada.
        *   Dado que no hay existencias de un material en stock, cuando el pedido intenta pasar a `'En producción'`, entonces el procedimiento cancela la transacción completa (`ROLLBACK`) y retorna un mensaje de error detallando el material faltante.
    *   *Prioridad:* Alta (Must Have) | *Estimación:* 13 SP.
*   **HU-12: Visualizar Alertas de Stock Bajo**
    *   *Descripción:* **Como** Administrador de la fábrica, **quiero** percibir alertas visuales en la interfaz cuando un material esté al límite del stock mínimo, **para** programar el reabastecimiento con los proveedores antes de desabastecer la línea de producción.
    *   *Criterios de Aceptación:*
        *   Dado que el inventario disponible de un material es inferior o igual a su stock mínimo, cuando se visualiza la tabla del inventario en el panel del frontend, entonces la fila del material afectado se pinta de color rojo y resalta una alerta de atención.
    *   *Prioridad:* Baja (Could Have) | *Estimación:* 13 SP.

---

# Capítulo 4. Product Backlog

A continuación se presenta la priorización general de la cartera de productos (**Product Backlog**) mediante la matriz de clasificación **MoSCoW**:

| ID | Historia de Usuario | Clasificación MoSCoW | Valor de Negocio | Esfuerzo Técnico | Destino / Sprint |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **HU-01** | Iniciar Sesión (Módulo 0) | **MUST HAVE** | Alto | Bajo | Sprint 1 |
| **HU-02** | Registrar Proveedor (Módulo 1) | **MUST HAVE** | Alto | Medio | Sprint 1 |
| **HU-03** | Consultar Lista de Proveedores | **MUST HAVE** | Alto | Bajo | Sprint 1 |
| **HU-10** | Registrar Materiales (Módulo 3) | **MUST HAVE** | Alto | Bajo | Sprint 2 |
| **HU-11** | Descuento Automático de Stock | **MUST HAVE** | Alto | Alto | Sprint 2 |
| **HU-07** | Registrar Pedido de Producción | **MUST HAVE** | Alto | Medio | Sprint 3 |
| **HU-04** | Modificar Información de Proveedor | **SHOULD HAVE** | Medio | Medio | Sprint 1 |
| **HU-05** | Desactivar Proveedor (Borrado Lógico) | **SHOULD HAVE** | Medio | Bajo | Sprint 1 |
| **HU-08** | Actualizar Estado de Producción | **SHOULD HAVE** | Medio | Bajo | Sprint 3 |
| **HU-09** | Consultar Historial de Pedidos | **SHOULD HAVE** | Medio | Medio | Sprint 3 |
| **HU-06** | Cerrar Sesión (Módulo 0) | **COULD HAVE** | Bajo | Bajo | Sprint 1 |
| **HU-12** | Alertas de Stock Bajo (Módulo 3) | **COULD HAVE** | Bajo | Bajo | Sprint 2 |

---

# Capítulo 5. Planeación de los Sprints

La distribución temporal del proyecto de software se divide en cuatro iteraciones de desarrollo (**Sprints**):

### Sprint 1: Autenticación de Seguridad y Base de Terceros
*   **Objetivo del Sprint:** Construir e implementar el flujo de control de accesos para el Administrador de la fábrica y habilitar la base de datos comercial para el registro y gestión de los proveedores operativos de insumos.
*   **Duración:** 2 Semanas (Trimestre Académico).
*   **Historias Seleccionadas:** HU-01, HU-02, HU-03, HU-04, HU-05, HU-06.
*   **Justificación:** Representa el cimiento del sistema. Sin seguridad de rutas ni un catálogo de proveedores inicial, es imposible registrar compras, asociar pedidos válidos o proteger la consistencia de los inventarios posteriores.
*   **Valor Entregado:** Una API funcional protegida con roles de acceso que permite crear, consultar, modificar y desactivar lógicamente la información comercial de los proveedores del sistema.

### Sprint 2: Gestión de Insumos y Automatización de Fórmulas
*   **Objetivo del Sprint:** Modelar el inventario de materias primas base e implementar en base de datos las recetas de dosificación automática de materiales por casetón.
*   **Duración:** 2 Semanas.
*   **Historias Seleccionadas:** HU-10, HU-11, HU-12.
*   **Justificación:** La automatización de descuentos de inventario y el monitoreo de alertas de abastecimiento resuelven directamente las pérdidas económicas asociadas a descuadres de stock físicos.
*   **Valor Entregado:** Catálogo de insumos parametrizado y lógica transaccional que descuenta stock por recetas de casetones de Lona, Icopor y Guadua, previniendo errores humanos de digitación.

### Sprint 3: Transaccionalidad de Pedidos y Ciclo de Producción
*   **Objetivo del Sprint:** Desplegar el flujo operativo principal que vincula la red de proveedores con el registro de las órdenes de producción en planta.
*   **Duración:** 2 Semanas.
*   **Historias Seleccionadas:** HU-07, HU-08, HU-09.
*   **Justificación:** Permite cerrar la trazabilidad transaccional de compras. Relaciona el estado del pedido con la activación automática de la lógica del inventario desarrollada en el Sprint anterior.
*   **Valor Entregado:** Módulo transaccional de pedidos capaz de emitir órdenes de producción asociadas exclusivamente a terceros activos y controlar secuencialmente las fases de fabricación.

### Sprint 4: UX, Reportes y Look & Feel
*   **Objetivo del Sprint:** Refinar la usabilidad y diseño del cliente, e implementar el panel interactivo inicial (Dashboard) con KPIs del negocio.
*   **Duración:** 1 Semana.
*   **Historias Seleccionadas:** HU-13 (Dashboard), HU-14 (Ajustes de stock con observaciones), HU-15 (Look & Feel responsivo).
*   **Justificación:** Facilita la toma de decisiones gerenciales mediante indicadores visuales del volumen de pedidos y permite correcciones de stock manuales debidamente auditadas.
*   **Valor Entregado:** Una interfaz web responsiva, estéticamente cuidada bajo principios de diseño limpio, con panel de control gerencial e histórico transaccional de auditoría.

---

# Capítulo 6. Relación entre Historias de Usuario y Tareas Técnicas

En este capítulo se expone la trazabilidad completa entre las necesidades del negocio (Historias de Usuario del Sprint 1) y los desarrollos de software realizados (Back-End, DB y Esquemas):

### HU-01: Iniciar Sesión
*   **Tareas Técnicas Realizadas:**
    1.  Creación física de la tabla `usuarios` en PostgreSQL con columnas `correo`, `password`, `rol` y `estado`.
    2.  Modelado del mapeo de base de datos en [user_model.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/models/user_model.py) mediante SQLAlchemy ORM.
    3.  Implementación del esquema de validación sintáctica de datos en [user_schema.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/schemas/user_schema.py) utilizando Pydantic.
    4.  Diseño de la lógica de autenticación en [user_controller.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/controllers/user_controller.py) que busca al usuario activo y compara credenciales en texto plano.
    5.  Exposición del endpoint en la ruta [user_routes.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/routes/user_routes.py) expuesta en la URL `/api/auth/login`.
*   **Archivos Modificados:** `casetech_db.sql`, `user_model.py`, `user_schema.py`, `user_controller.py`, `user_routes.py`, `main.py`.
*   **Tecnologías Utilizadas:** FastAPI (Python), PostgreSQL, SQLAlchemy ORM, Pydantic, pg8000 (Driver de conexión).
*   **Resultado Obtenido:** Un endpoint POST de autenticación seguro que valida credenciales del administrador del sistema y retorna datos unificados de rol de usuario o errores controlados de acceso.

### HU-02: Registrar Proveedor
*   **Tareas Técnicas Realizadas:**
    1.  Diseño de la estructura de la tabla `proveedores` con restricciones de llave única (`UNIQUE`) sobre el campo `nit`.
    2.  Desarrollo del procedimiento almacenado `sp_registrar_proveedor` en PostgreSQL para encapsular la inserción SQL de proveedores.
    3.  Creación del esquema Pydantic `ProviderCreateSchema` en [provider_schema.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/schemas/provider_schema.py) con restricciones de caracteres para NIT, teléfono y correo electrónico.
    4.  Implementación del controlador en [provider_controller.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/controllers/provider_controller.py) que abre un bloque transaccional (`SessionLocal`), invoca la sentencia `CALL sp_registrar_proveedor` y gestiona capturas de excepciones de integridad (`IntegrityError`).
    5.  Vinculación de ruta HTTP en [provider_routes.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/routes/provider_routes.py) asociada al método POST.
*   **Archivos Modificados:** `casetech_db.sql`, `provider_model.py`, `provider_schema.py`, `provider_controller.py`, `provider_routes.py`.
*   **Tecnologías Utilizadas:** PostgreSQL (Stored Procedures), FastAPI, SQLAlchemy ORM, Pydantic.
*   **Resultado Obtenido:** Un endpoint POST seguro (`/api/proveedores`) que registra nuevos proveedores validando que el NIT no exista previamente y aplicando transacciones atómicas.

### HU-03: Consultar Lista de Proveedores
*   **Tareas Técnicas Realizadas:**
    1.  Creación de índices de rendimiento en base de datos PostgreSQL (`idx_proveedores_razon_social`) para agilizar consultas concurrentes de listados.
    2.  Implementación del método `get_all_providers` en el controlador, consultando la base de datos mediante la API del ORM SQLAlchemy.
    3.  Configuración de ruta HTTP GET `/api/proveedores` para retornar la lista completa estructurada en formato JSON estándar.
*   **Archivos Modificados:** `casetech_db.sql`, `provider_controller.py`, `provider_routes.py`.
*   **Tecnologías Utilizadas:** PostgreSQL, SQLAlchemy ORM, FastAPI.
*   **Resultado Obtenido:** Endpoint GET `/api/proveedores` que retorna un listado en formato JSON con la información de todos los proveedores registrados en un tiempo menor a 3 segundos.

### HU-04: Modificar Información de Proveedor
*   **Tareas Técnicas Realizadas:**
    1.  Desarrollo del procedimiento almacenado `sp_modificar_proveedor` en PostgreSQL que actualiza los datos comerciales en función del ID.
    2.  Definición del esquema `ProviderUpdateSchema` en [provider_schema.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/schemas/provider_schema.py), omitiendo deliberadamente la columna del `nit` para evitar su alteración.
    3.  Lógica del controlador que valida la existencia del proveedor (HTTP 404) y ejecuta la llamada SQL del SP en base de datos.
    4.  Creación de ruta PUT `/api/proveedores/{id}` en el backend.
*   **Archivos Modificados:** `casetech_db.sql`, `provider_schema.py`, `provider_controller.py`, `provider_routes.py`.
*   **Tecnologías Utilizadas:** PostgreSQL (Stored Procedures), FastAPI, Pydantic, SQLAlchemy.
*   **Resultado Obtenido:** Endpoint PUT que actualiza datos de contacto de proveedores garantizando el NIT como campo inalterable de modo seguro.

### HU-05: Desactivar Proveedor (Eliminación Lógica)
*   **Tareas Técnicas Realizadas:**
    1.  Creación del procedimiento almacenado `sp_desactivar_proveedor` que cambia de forma interna el valor del enum a `'INACTIVO'`.
    2.  Creación del controlador en Python que valida la existencia física del proveedor y llama a la base de datos.
    3.  Exposición del endpoint PATCH en la ruta `/api/proveedores/{id}/desactivar`.
*   **Archivos Modificados:** `casetech_db.sql`, `provider_controller.py`, `provider_routes.py`.
*   **Tecnologías Utilizadas:** PostgreSQL, FastAPI, SQLAlchemy.
*   **Resultado Obtenido:** Endpoint PATCH funcional que realiza la inhabilitación comercial de proveedores (borrado lógico) sin romper relaciones históricas de pedidos.

---

# Capítulo 7. Evidencias de Desarrollo e Implementación

> [!NOTE]
> *Guía de Capturas e Instrucciones de Documentación para el Aprendiz:*  
> Este capítulo demuestra la estructura y la codificación de tu proyecto. Sigue los pasos que se detallan a continuación para tomar las capturas correctas del código y explicar de manera estructurada lo implementado en tu IDE.

### 🎥 Paso 1: Estructura Física del Proyecto en el IDE (VS Code)
*   **Qué hacer:** Abre el directorio raíz del proyecto **CASETECH** en tu editor de código VS Code. Expande las carpetas `backend`, `backend/app/config`, `backend/app/models`, `backend/app/schemas`, `backend/app/controllers`, `backend/app/routes` y la carpeta `database`.
*   **Qué capturar:** Toma una captura de pantalla clara del panel izquierdo (Explorador de Archivos) donde se observe visualmente el árbol de directorios del proyecto completo (mostrando que el backend está separado por carpetas según la arquitectura de capas).
*   **Qué explicar en el PDF:** Escribe una breve explicación detallando que el proyecto adopta una arquitectura monolítica limpia de 3 capas al separar:
    *   La persistencia y conexión en `config/database.py`.
    *   Los modelos ORM en `models/`.
    *   Las validaciones sintácticas en `schemas/`.
    *   La lógica y mutación de base de datos en `controllers/`.
    *   La declaración de endpoints y rutas en `routes/`.

### 🎥 Paso 2: Configuración y Conexión de la Base de Datos (`database.py`)
*   **Qué hacer:** Abre el archivo [database.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/config/database.py) en tu editor.
*   **Qué capturar:** Captura las líneas de código donde importas SQLAlchemy, declaras la URL de conexión a la base de datos mediante variables de entorno y construyes el objeto `SessionLocal`.
*   **Qué explicar en el PDF:** Justifica cómo la base de datos se comunica con Python a través del driver `pg8000` (adecuado para conexiones nativas con PostgreSQL sin requerir dependencias pesadas de compilación en Windows C++), y cómo se administra el pool de conexiones de base de datos para evitar fugas de memoria mediante sesiones transaccionales individuales.

### 🎥 Paso 3: Definición del Modelo ORM de Proveedores (`provider_model.py`)
*   **Qué hacer:** Abre el archivo [provider_model.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/models/provider_model.py).
*   **Qué capturar:** Una captura del bloque de código donde mapeas las columnas de la tabla `proveedores` usando los tipos de SQLAlchemy (`Integer`, `String`, `DateTime`, y la definición de tipo de datos ENUM para la columna `estado`).
*   **Qué explicar en el PDF:** Explica cómo el modelo de datos actúa como el espejo de la tabla en PostgreSQL, declarando las restricciones del nit como llave única (`unique=True`) y no nula (`nullable=False`), mapeando cada registro para ser manipulado desde Python de forma nativa.

### 🎥 Paso 4: Validaciones Sintácticas de Esquemas con Pydantic (`provider_schema.py`)
*   **Qué hacer:** Abre el archivo [provider_schema.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/schemas/provider_schema.py).
*   **Qué capturar:** Toma una captura donde se visualicen los esquemas Pydantic `ProviderCreateSchema` y `ProviderUpdateSchema`, destacando los tipos de datos de entrada (`str` y las anotaciones correspondientes).
*   **Qué explicar en el PDF:** Detalla cómo Pydantic valida que los correos electrónicos, números telefónicos y campos obligatorios cumplan con los estándares definidos en los requerimientos del negocio antes de pasar los datos a la base de datos. Explica que en el esquema de edición `ProviderUpdateSchema` se omitió de forma deliberada el campo del `nit` como medida de seguridad para impedir su edición en la API.

### 🎥 Paso 5: Controlador de la Lógica de Negocio (`provider_controller.py`)
*   **Qué hacer:** Abre el archivo [provider_controller.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/controllers/provider_controller.py) en las líneas donde implementas los métodos `create_provider` y `disable_provider`.
*   **Qué capturar:** Captura el código de los controladores enfocándote en las sentencias de SQL preparadas `CALL sp_registrar_proveedor(...)` y `CALL sp_desactivar_proveedor(...)`, incluyendo el manejo del bloque `try/except` con `db.commit()` y `db.rollback()`.
*   **Qué explicar en el PDF:** Sustenta técnicamente que la lógica pesada de inserción y de borrado lógico no reside en el código de Python, sino que se delega directamente a PostgreSQL mediante el llamado de procedimientos almacenados. Describe la importancia del `db.rollback()` para deshacer la transacción si se produce una violación de llave única (NIT duplicado).

### 🎥 Paso 6: Exposición de Rutas de la API (`provider_routes.py`)
*   **Qué hacer:** Abre el archivo [provider_routes.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/routes/provider_routes.py).
*   **Qué capturar:** Captura la declaración del router `APIRouter()` y los decoradores de rutas (`@router.post`, `@router.get`, `@router.put` y `@router.patch`).
*   **Qué explicar en el PDF:** Explica cómo el enrutador expone los endpoints HTTP a través de rutas semánticas que respetan los verbos del protocolo REST (POST para crear, GET para consultar, PUT para modificar y PATCH para ediciones parciales como el borrado lógico).

---

# Capítulo 8. Evidencias de Consumo de la API

> [!IMPORTANT]
> *Guía de Capturas e Instrucciones de Pruebas de API para el Aprendiz:*  
> En este capítulo debes demostrar el correcto funcionamiento de los endpoints del backend usando un cliente HTTP (Thunder Client, Postman o Insomnia).  
> A continuación se detalla la URL exacta de cada petición, el cuerpo JSON (Request) y la respuesta (Response). **Debes realizar cada petición descrita, tomar captura de pantalla de la interfaz de Thunder Client mostrando la URL, el JSON enviado, el JSON recibido y el código HTTP de respuesta, e insertarla bajo cada caso.**

---

### Caso 1: Inicio de Sesión Exitoso (Autenticación - HU-01)
*   **Método HTTP:** `POST`
*   **URL de la Petición:** `http://localhost:8000/api/auth/login`
*   **Request Body (JSON enviado):**
    ```json
    {
      "correo": "luis.admin@casetech.com",
      "password": "admin123"
    }
    ```
*   **Response (JSON esperado) y Código de Estado:** `200 OK`
    ```json
    {
      "success": true,
      "message": "Inicio de sesión exitoso",
      "data": {
        "id": 1,
        "correo": "luis.admin@casetech.com",
        "rol": "ADMINISTRADOR"
      },
      "error": null
    }
    ```
*   **Explicación de Criterio de Aceptación:** Este caso cumple con el criterio de *Caso Exitoso* de la **HU-01**. Cuando el usuario ingresa un correo electrónico registrado y activo con su respectiva contraseña correcta en texto plano, el backend consulta al modelo `UserModel` y valida los campos. Al coincidir las credenciales y verificar que cuenta con el rol de `'ADMINISTRADOR'` y el estado `'ACTIVO'`, el sistema concede el acceso retornando un código de estado HTTP `200 OK` y el JSON estructurado con el éxito de la operación.
*   **Acción del Aprendiz:** Ejecuta la petición en Thunder Client con este JSON. Toma captura de la respuesta donde se resalte el código de estado `200 OK` y el valor `"success": true` en el JSON devuelto.

---

### Caso 2: Inicio de Sesión Fallido - Contraseña Incorrecta (HU-01)
*   **Método HTTP:** `POST`
*   **URL de la Petición:** `http://localhost:8000/api/auth/login`
*   **Request Body (JSON enviado):**
    ```json
    {
      "correo": "luis.admin@casetech.com",
      "password": "clave_incorrecta"
    }
    ```
*   **Response (JSON esperado) y Código de Estado:** `401 Unauthorized`
    ```json
    {
      "success": false,
      "message": "Credenciales incorrectas",
      "data": null,
      "error": "HTTPException: Credenciales incorrectas"
    }
    ```
*   **Explicación de Criterio de Aceptación:** Este caso implementa el criterio de *Caso Datos Erróneos* de la **HU-01**. Si el usuario digita un password inválido, el controlador (`user_controller.py`) detecta que no hay coincidencia física y lanza una excepción HTTP `401 Unauthorized` con el mensaje unificado de `"Credenciales incorrectas"`, impidiendo el ingreso.
*   **Acción del Aprendiz:** Ejecuta la prueba en Thunder Client con una contraseña errónea. Captura la respuesta HTTP `401` y el mensaje de error de acceso unificado.

---

### Caso 3: Inicio de Sesión Fallido - Error de Validación de Formato de Correo (HU-01)
*   **Método HTTP:** `POST`
*   **URL de la Petición:** `http://localhost:8000/api/auth/login`
*   **Request Body (JSON enviado con formato de correo inválido):**
    ```json
    {
      "correo": "luis.admin-casetech.com",
      "password": "admin123"
    }
    ```
*   **Response (JSON esperado) y Código de Estado:** `400 Bad Request`
    ```json
    {
      "success": false,
      "message": "Error de validación en los datos de entrada",
      "data": null,
      "error": "body -> correo: Value error, Formato de correo electrónico inválido"
    }
    ```
*   **Explicación de Criterio de Aceptación:** Cumple con la regla de validación en frontera para la **HU-01**. Al enviar una estructura de correo sintácticamente inválida (sin `@` o dominio), el esquema Pydantic de entrada detiene la petición de forma inmediata antes de ejecutar código de negocio. Retorna un HTTP `400 Bad Request` detallando el campo con formato inválido para proteger a la base de datos de datos malformados.
*   **Acción del Aprendiz:** Envía un correo electrónico mal formateado (sin `@` o extensión). Toma captura del error de validación `400` autogenerado por Pydantic y unificado por el backend.

---

### Caso 4: Registro Exitoso de Proveedor (HU-02)
*   **Método HTTP:** `POST`
*   **URL de la Petición:** `http://localhost:8000/api/proveedores`
*   **Request Body (JSON enviado con datos obligatorios):**
    ```json
    {
      "nit": "900.888.777-6",
      "razon_social": "Maderas Casetech S.A.",
      "contacto_completo": "Andrés Felipe",
      "telefono": "3128887777",
      "correo": "contacto@maderascasetech.com",
      "direccion": "Zona Industrial Lote 14",
      "usuario_id": 1
    }
    ```
*   **Response (JSON esperado) y Código de Estado:** `200 OK`
    ```json
    {
      "success": true,
      "message": "Proveedor registrado exitosamente",
      "data": null,
      "error": null
    }
    ```
*   **Explicación de Criterio de Aceptación:** Implementa el *Caso Exitoso* de la **HU-02**. Al proveer todos los datos requeridos con formato correcto y un NIT único, el backend ejecuta la transacción relacional en PostgreSQL llamando al procedimiento `sp_registrar_proveedor`. El registro es almacenado exitosamente en estado `'ACTIVO'` por defecto y se retorna un HTTP `200 OK`.
*   **Acción del Aprendiz:** Ejecuta la creación del proveedor. Captura el resultado exitoso `200 OK` de la invocación de `sp_registrar_proveedor`.

---

### Caso 5: Registro Fallido de Proveedor - NIT Duplicado (HU-02)
*   **Método HTTP:** `POST`
*   **URL de la Petición:** `http://localhost:8000/api/proveedores`
*   **Request Body (JSON enviado - el mismo del Caso 4 para forzar duplicidad):**
    ```json
    {
      "nit": "900.888.777-6",
      "razon_social": "Maderas Casetech S.A.",
      "contacto_completo": "Andrés Felipe",
      "telefono": "3128887777",
      "correo": "contacto@maderascasetech.com",
      "direccion": "Zona Industrial Lote 14",
      "usuario_id": 1
    }
    ```
*   **Response (JSON esperado) y Código de Estado:** `400 Bad Request`
    ```json
    {
      "success": false,
      "message": "El NIT ya se encuentra registrado",
      "data": null,
      "error": "HTTPException: El NIT ya se encuentra registrado"
    }
    ```
*   **Explicación de Criterio de Aceptación:** Implementa el criterio de *Caso NIT Duplicado* de la **HU-02**. Si se intenta enviar por segunda vez el mismo NIT, la base de datos restringe la inserción disparando un `IntegrityError`. El backend intercepta el error SQL, ejecuta un `db.rollback()` para revertir los cambios temporales, y retorna una respuesta unificada HTTP `400 Bad Request` informando al usuario sobre el NIT duplicado.
*   **Acción del Aprendiz:** Vuelve a pulsar "Send" con los mismos datos en Thunder Client. Toma captura del error controlado de integridad por NIT duplicado.

---

### Caso 6: Consultar Listado Completo de Proveedores (HU-03)
*   **Método HTTP:** `GET`
*   **URL de la Petición:** `http://localhost:8000/api/proveedores`
*   **Request Body:** *(Dejar vacío)*
*   **Response (JSON esperado) y Código de Estado:** `200 OK`
    ```json
    {
      "success": true,
      "message": "Listado de proveedores obtenido exitosamente",
      "data": [
        {
          "id": 1,
          "nit": "890123456-1",
          "razon_social": "Maderas del Caribe S.A.S.",
          "contacto_completo": "Carlos Mendoza",
          "telefono": "3157778899",
          "correo": "contacto@maderascaribe.com",
          "direccion": "Zona Industrial Bodega 14",
          "estado": "ACTIVO",
          "fecha_registro": "2026-06-25T14:00:00"
        },
        {
          "id": 3,
          "nit": "900.888.777-6",
          "razon_social": "Maderas Casetech S.A.",
          "contacto_completo": "Andrés Felipe",
          "telefono": "3128887777",
          "correo": "contacto@maderascasetech.com",
          "direccion": "Zona Industrial Lote 14",
          "estado": "ACTIVO",
          "fecha_registro": "2026-07-01T18:00:00"
        }
      ],
      "error": null
    }
    ```
*   **Explicación de Criterio de Aceptación:** Implementa el *Caso Exitoso (Lista)* de la **HU-03**. Al acceder a la sección, el endpoint devuelve la lista de todos los registros comerciales en formato de arreglo JSON. La consulta se ejecuta de forma rápida (gracias a los índices creados sobre la tabla) cumpliendo con el RNF-02 de rendimiento de respuesta inferior a 3 segundos.
*   **Acción del Aprendiz:** Realiza la petición GET. Captura el arreglo de objetos JSON que contiene los proveedores registrados con su columna `estado` en `'ACTIVO'`.

---

### Caso 7: Modificar Datos de Contacto de un Proveedor Existente (HU-04)
*   **Método HTTP:** `PUT`
*   **URL de la Petición:** `http://localhost:8000/api/proveedores/3` *(Reemplazar el "3" por el ID del proveedor registrado en tu prueba)*
*   **Request Body (JSON enviado con nuevos datos comerciales sin enviar el NIT):**
    ```json
    {
      "razon_social": "Maderas Casetech S.A. Renovada",
      "contacto_completo": "Andrés Felipe Restrepo",
      "telefono": "3129990000",
      "correo": "ventas@maderascasetech.com",
      "direccion": "Zona Industrial Lote 15"
    }
    ```
*   **Response (JSON esperado) y Código de Estado:** `200 OK`
    ```json
    {
      "success": true,
      "message": "Proveedor actualizado exitosamente",
      "data": null,
      "error": null
    }
    ```
*   **Explicación de Criterio de Aceptación:** Implementa los criterios de *Caso Exitoso* y *Caso Restricción de Llave* de la **HU-04**. Al modificar la información comercial, el backend invoca el procedimiento `sp_modificar_proveedor` en PostgreSQL. Como el esquema `ProviderUpdateSchema` de Pydantic no tiene declarado el campo `nit`, el NIT queda protegido de forma estricta contra modificaciones, salvaguardando la integridad histórica de compras.
*   **Acción del Aprendiz:** Envía la actualización a través de PUT. Toma captura de la respuesta exitosa.

---

### Caso 8: Desactivar Proveedor (Eliminación Lógica - HU-05)
*   **Método HTTP:** `PATCH`
*   **URL de la Petición:** `http://localhost:8000/api/proveedores/3/desactivar` *(Reemplazar el "3" por el ID del proveedor)*
*   **Request Body:** *(Dejar vacío)*
*   **Response (JSON esperado) y Código de Estado:** `200 OK`
    ```json
    {
      "success": true,
      "message": "Proveedor desactivado exitosamente (eliminación lógica)",
      "data": null,
      "error": null
    }
    ```
*   **Explicación de Criterio de Aceptación:** Implementa el *Caso Exitoso* de la **HU-05**. El endpoint ejecuta de manera interna la sentencia `CALL sp_desactivar_proveedor(:id)` cambiando el estado del proveedor de `'ACTIVO'` a `'INACTIVO'`. Esto suspende su uso para futuros pedidos de compras sin borrar el registro físico de la base de datos, manteniendo la consistencia de reportes contables históricos.
*   **Acción del Aprendiz:** Ejecuta la petición PATCH. Captura la pantalla que indica que el proveedor fue desactivado lógicamente con éxito.

---

# Capítulo 9. Buenas Prácticas Aplicadas

El código fuente de **Casetech** se rige bajo buenas prácticas recomendadas por la industria para garantizar software limpio y mantenible:

1.  **Arquitectura por capas:**  
    El flujo de datos está estrictamente controlado y desacoplado de la siguiente forma:
    *   **Configuración:** Configura la infraestructura inicial (conexión a la base de datos en [database.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/config/database.py)).
    *   **Presentación (Rutas):** Define las firmas REST de entrada en [provider_routes.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/routes/provider_routes.py).
    *   **Validación (Schemas):** Modela las restricciones sintácticas usando Pydantic.
    *   **Negocio (Controladores):** Modela la lógica del negocio e invoca procedimientos almacenados.
    *   **Persistencia (Modelos):** Espejo relacional en PostgreSQL mediante SQLAlchemy.

2.  **Organización modular:**  
    El backend de Casetech organiza físicamente los archivos por tipo de responsabilidad lógica en subcarpetas bien delimitadas, lo que permite escalar el código fácilmente a medida que se agreguen nuevos módulos de inventario u órdenes de compra.

3.  **Convenciones de nombres claras:**  
    Se utiliza la convención estándar de nombres de Python (`snake_case` para variables y funciones, e `InvertedCamelCase` para clases y modelos de datos de Pydantic/SQLAlchemy) para maximizar la legibilidad y cumplir con el estándar PEP 8.

4.  **Uso de variables de entorno (`.env`):**  
    Las credenciales de acceso a la base de datos PostgreSQL, puertos de ejecución y configuraciones del host se desacoplan del código fuente y se gestionan a través de un archivo `.env`, protegiendo contraseñas sensibles contra fugas de seguridad en el repositorio Git.

5.  **Validación robusta en frontera:**  
    Se aplican validaciones estrictas al formato de datos con esquemas de Pydantic en los campos de correo y de NIT utilizando expresiones regulares, impidiendo el paso de strings malformados a capas de negocio.

6.  **Respuestas JSON unificadas y estándar:**  
    Se diseñó una estructura estándar única para el intercambio de datos entre cliente y servidor. Las solicitudes exitosas y fallidas retornan siempre el mismo formato estructurado:
    ```json
    {
      "success": true | false,
      "message": "Mensaje informativo para el frontend",
      "data": null | [...] | {...},
      "error": null | "Explicación técnica detallada del error"
    }
    ```

7.  **Manejo Global de Excepciones:**  
    En [main.py](file:///c:/Users/andre/OneDrive/Desktop/CASETECH/backend/app/main.py) se definen interceptores globales (`@app.exception_handler`) encargados de capturar errores de validación de datos sintácticos de Pydantic (`RequestValidationError`) y excepciones HTTP (`HTTPException`), formateándolas en la estructura unificada JSON y previniendo caídas del servidor.

8.  **Control de versiones con Git:**  
    Uso constante de commits semánticos y estructurados que facilitan el seguimiento de los cambios aplicados en la base de datos y backend por el equipo de trabajo.

---

# Capítulo 10. Justificación Técnica del Desarrollo

El diseño y las decisiones tecnológicas del proyecto **Casetech** se basan en razones de ingeniería del software, rendimiento y restricciones académicas del programa ADSO:

### 10.1 Delegación de la Lógica Crítica en Stored Procedures (PostgreSQL)
*   **Decisión:** Las operaciones de creación (`sp_registrar_proveedor`), actualización (`sp_modificar_proveedor`) y borrado lógico (`sp_desactivar_proveedor`) se implementaron mediante Procedimientos Almacenados en PostgreSQL en lugar de código ORM en Python.
*   **Justificación:** Centralizar las mutaciones críticas en la base de datos garantiza **atomicidad y consistencia absoluta** a nivel del motor relacional. Esto reduce la latencia de red al enviar una sola llamada `CALL` y previene condiciones de carrera cuando múltiples usuarios intentan mutar el inventario de materiales de forma simultánea.

### 10.2 Borrado Lógico en Lugar de Eliminación Física (Proveedores)
*   **Decisión:** Uso obligatorio de la columna `estado` con tipo ENUM (`ACTIVO` / `INACTIVO`) modificada por `sp_desactivar_proveedor`.
*   **Justificación:** Si un proveedor dejase de operar comercialmente, eliminar físicamente su registro de la base de datos rompería la **integridad referencial histórica** de todos los pedidos y compras registradas con anterioridad, alterando los balances contables de la empresa. El borrado lógico inactiva al proveedor para compras futuras pero retiene su información histórica de auditoría.

### 10.3 Restricción de Edición del NIT (PUT /api/proveedores)
*   **Decisión:** En la edición de proveedores, el NIT se bloquea a modo de "Solo Lectura" en el esquema de actualización de Pydantic.
*   **Justificación:** El NIT representa el identificador fiscal exclusivo e inalterable de un tercero en el mundo empresarial. Permitir su edición libre generaría problemas legales de trazabilidad y riesgos de duplicidad accidentales en bases de datos relacionales con llaves compuestas.

### 10.4 Almacenamiento Temporal de Contraseñas en Texto Plano
*   **Decisión:** Omitir temporalmente los algoritmos de hash criptográficos (como bcrypt) en el login administrativo.
*   **Justificación:** De acuerdo a las restricciones del Sprint 1 en el trimestre académico del SENA, se priorizó la estructuración de la arquitectura de 3 capas, delegando la capa de cifrado completo para etapas de seguridad avanzadas en el Sprint posterior.

---

# Capítulo 11. Conclusiones

Los integrantes del grupo de desarrollo plasman a continuación sus conclusiones académicas y profesionales basadas en las metodologías y la implementación técnica del proyecto **Casetech**:

### 🧑‍💻 1. Andrés Fernández
1.  **Metodologías Ágiles y Scrum:** "El desarrollo de Casetech me enseñó que la priorización mediante historias de usuario y estimación en Story Points evita la sobrecarga de trabajo. Dividir el proyecto en Sprints nos permitió enfocarnos en entregar un Módulo de Autenticación y Proveedores funcional antes de programar la lógica compleja de inventarios."
2.  **Trazabilidad de Requerimientos:** "Mantener una relación directa entre los requisitos funcionales (RF) del negocio y los archivos físicos en el backend (rutas, esquemas y controladores) facilita la mantenibilidad del código y la incorporación de nuevos desarrolladores al equipo."
3.  **Arquitectura de Software:** "Implementar un monolito de 3 capas en FastAPI y SQLAlchemy nos obligó a desacoplar responsabilidades. Esto permite que los cambios en la validación sintáctica de datos en Pydantic no interfieran con las consultas ni con las transacciones de base de datos."

### 🧑‍💻 2. Oscar Ruiz
1.  **Importancia del Product Backlog:** "El Product Backlog estructurado bajo la técnica MoSCoW es indispensable. Nos sirvió como una hoja de ruta transparente para saber exactamente qué funcionalidades eran críticas (Must Have), como el login y el registro de proveedores, y cuáles podían posponerse."
2.  **Buenas Prácticas de Codificación:** "La estandarización de respuestas de la API en formato JSON unificado simplifica la futura integración con el frontend. No importa si ocurre un error de base de datos o de validación, el cliente siempre recibe una respuesta predecible."
3.  **Trabajo Colaborativo:** "El uso de repositorios en Git y la división modular por capas nos permitió trabajar de manera paralela sin generar conflictos constantes de fusión de código, aumentando la velocidad de entrega del equipo."

### 🧑‍💻 3. Javier Sepúlveda
1.  **Planificación por Sprints:** "Las reuniones de planificación de Sprints nos permitieron ajustar las expectativas de entrega basándonos en la velocidad del equipo. Esto garantizó que el Sprint 1 se entregara a tiempo con todos sus criterios de aceptación cumplidos."
2.  **Lógica Transaccional en Base de Datos:** "La utilización de Procedimientos Almacenados para operaciones que alteran datos (mutaciones) añade una capa extra de seguridad y rendimiento, asegurando que las reglas de negocio críticas, como el NIT único, se validen en el motor PostgreSQL."
3.  **Documentación Técnica:** "Comprendí que la documentación no es un proceso secundario o final, sino una herramienta de diseño viva. Archivos como `guia_endpoints_api.md` nos sirvieron como referencia continua durante el desarrollo para verificar el comportamiento de los endpoints."

### 👩‍💻 4. Angélica Arregoces
1.  **Trazabilidad del Desarrollo:** "El seguimiento de la trazabilidad técnica nos ayudó a justificar cada línea de código. Cada ruta HTTP creada corresponde a una necesidad real plasmada en una historia de usuario, lo cual aporta valor directo al cliente."
2.  **Manejo Global de Excepciones:** "Configurar manejadores de excepciones personalizados en FastAPI para errores sintácticos de Pydantic y excepciones HTTP de base de datos previene caídas inesperadas del servidor y mejora significativamente la experiencia del usuario final."
3.  **Metodología y Disciplina:** "Alinear el desarrollo de software con las competencias del programa ADSO del SENA nos prepara para enfrentar entornos laborales reales, donde la rigurosidad en la planeación y la calidad de la documentación técnica marcan la diferencia en los proyectos."
