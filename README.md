## Práctica: Flujo MVC en Spring Boot 3 (Unidad IV)

### Datos de la práctica
**Nombre:** Irvin Marcelo Cajas Ibarra
 
**Curso:** 5TO Software "A"
 
**Docente:** Dr. Gleiston Ulloa
 
**Fecha:** 7/8/2026

- **PFC:** SGB-SaaS — Sistema de Gestión de Biblioteca (repositorio: github.com/mloorm14/sgb-saas)
- **Endpoint trazado:** GET /api/v1/libros?page=&size=&sort= (listado paginado de libros)
- **Backend:** com.uteq.backend (Spring Boot 3)
- **Frontend:** frontend-angular/src/app/libros

## Parte 2 — Tabla de trazado del flujo

Nombres reales de clase, método y paquete para cada uno de los 9 pasos del flujo, verificados directamente en el código fuente del repositorio.

| # | Clase Java (nombre exacto) | Método (nombre exacto) | Paquete |
|---|---|---|---|
| 1 | LibrosComponent (Angular) | cargarLibros() | frontend-angular/src/app/libros |
| 2 | Tomcat embebido | Gestionado por Spring Boot | Spring interno |
| 3 | DispatcherServlet | doDispatch() | Spring interno |
| 4 | JwtAuthFilter | doFilterInternal() | com.uteq.backend.security |
| 5 | RequestMappingHandlerMapping | getHandler() | Spring interno |
| 6 | LibroController | listar() | com.uteq.backend.controller |
| 7 | LibroService | listar() | com.uteq.backend.service |
| 8 | LibroRepository (JpaRepository<Libro, Long>) | findByEstado_Nombre() | com.uteq.backend.repository |
| 9 | MappingJackson2HttpMessageConverter | write() | Spring interno |

*Nota: los pasos 1, 2, 3, 5 y 9 corresponden a componentes internos de Spring/Angular comunes a cualquier proyecto; los pasos 4, 6, 7 y 8 fueron localizados específicamente en el código del PFC.*

## Parte 3 — Preguntas de análisis

### 1. En el panel Frames del depurador, cuando la ejecucion esta dentro del JwtAuthFilter, aparecen clases de Spring y Tomcat encima de la suya. iQue representa esa pila de llamadas? ¿En que orden se ejecutaron esas clases?

Esa pila representa la cadena real de objetos que invocan el filtro antes de que la solicitud llegue al código propio: Tomcat recibe la conexión y crea el HttpServletRequest, lo pasa a ApplicationFilterChain/StandardWrapperValve (contenedor de servlets), y esta a su vez ejecuta la cadena de filtros de Spring Security registrada en SecurityConfig hasta llegar a JwtAuthFilter.doFilterInternal(). El orden de ejecución va de "afuera hacia adentro": primero las capas de infraestructura de Tomcat, luego la cadena de filtros de seguridad de Spring (en el orden en que fueron registrados), y por último el filtro propio del proyecto. Cada frame superior en la pila representa quién llamó al frame inferior, por lo que leerlos de arriba hacia abajo muestra el camino que siguió la petición.

### 2. Cuando el depurador entra en el servicio, encima del metodo del servicio aparecen clases como TransactionInterceptor y CglibAopProxy. iQue esta haciendo Spring en ese momento? ¿Por que es importante que esas clases se ejecuten antes del metodo del servicio?

Esas clases son la implementación de Spring AOP (Aspect-Oriented Programming) que hace posible la anotación @Transactional del método listar() en LibroService. CglibAopProxy es el proxy dinámico que Spring genera en tiempo de arranque para envolver el bean del servicio; cuando algo invoca un método del servicio, en realidad primero invoca al proxy. TransactionInterceptor.invoke() es el que, antes de ejecutar el código real del método, abre una transacción de base de datos (o, en este caso, una transacción de solo lectura porque el método usa @Transactional(readOnly = true)), y después de que el método termina, hace commit o rollback automáticamente. Es importante que se ejecuten antes del método del servicio porque así se garantiza que toda la lógica de negocio y las consultas al repositorio ocurran dentro de una única transacción consistente, sin que el desarrollador tenga que abrir y cerrar la transacción manualmente.

### 3. Al entrar en el repositorio, el depurador muestra la clase SimpleJpaRepository que nunca fue escrita por el equipo. iComo existe esa clase en tiempo de ejecucion si no esta en el codigo fuente del PFC? ¿Que mecanismo de Spring la genera?

LibroRepository es solo una interfaz que extiende JpaRepository<Libro, Long>; nunca contiene una implementación en el código fuente. En tiempo de arranque, Spring Data JPA escanea todas las interfaces que extienden Repository/JpaRepository y genera dinámicamente una implementación concreta usando un proxy (basado en el mecanismo de Proxy de Spring y reflexión), cuya clase base es SimpleJpaRepository. Esa clase generada implementa automáticamente los métodos estándar (findAll, findById, save, delete, etc.) traduciendo cada llamada a consultas JPQL/SQL a través de Hibernate, y también implementa los métodos derivados por convención de nombre, como findByEstado_Nombre(), interpretando el nombre del método para construir la consulta correspondiente. El mecanismo responsable es el módulo Spring Data JPA, apoyado en el EntityManager de Hibernate y en la creación de proxies en tiempo de ejecución (no en tiempo de compilación).

### 4. Si se envia la solicitud GET sin el encabezado Authorization: Bearer [token], ique paso del flujo detiene la solicitud y que codigo HTTP devuelve? ¿En que clase Java del proyecto ocurre esa decision?

El flujo se detiene en el paso 4, dentro de JwtAuthFilter.doFilterInternal(): al no encontrar el encabezado Authorization con el prefijo "Bearer ", el filtro deja pasar la solicitud sin establecer autenticación en el SecurityContextHolder. Como el endpoint /api/v1/libros exige un rol autenticado (@PreAuthorize/reglas de SecurityConfig), la solicitud nunca llega al controlador: Spring Security la rechaza en la cadena de filtros y devuelve código HTTP 401 Unauthorized (o 403 Forbidden si el usuario está autenticado pero no tiene el rol requerido). La decisión ocurre en la configuración de seguridad del proyecto, en la clase com.uteq.backend.config.SecurityConfig, en conjunto con el propio JwtAuthFilter, que es donde efectivamente se evalúa si hay o no un token válido.

### 5. Observando el SQL que Hibernate genera en la consola para el endpoint GET de listado: iHibernate genera un SELECT con todos los campos de la tabla o solo los que el DTO necesita? ¿Que implicaciones de rendimiento tiene esto cuando la tabla tiene 50 columnas?

Hibernate genera el SELECT según las columnas mapeadas en la entidad Libro (con @Entity/@Column), no según los campos del DTO: el repositorio devuelve entidades completas (Page<Libro>) y es LibroService quien las convierte a LibroResponseDTO después de la consulta. Esto significa que, aunque el DTO exponga menos campos que la tabla, Hibernate igual trae todas las columnas mapeadas de la entidad en cada fila. Si la tabla tuviera 50 columnas pero el DTO solo necesitara 5, se estaría transfiriendo y materializando en memoria mucha más información de la necesaria en cada solicitud, lo que aumenta el tiempo de red hacia PostgreSQL, el uso de memoria del JVM y el costo de mapear el ResultSet a objetos Java. La forma de evitarlo sería usar una proyección JPA (interface projection o DTO projection) o una consulta @Query que seleccione explícitamente solo las columnas necesarias.

