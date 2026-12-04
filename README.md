# Examen — CRUD de libros en tres capas

**Estudiante:** Alejandro Camacho

API REST con Spring Boot para consultar el catálogo de la biblioteca «Palabras». Los datos viven en una lista en memoria, sin base de datos ni JPA.

## Requisitos

- Java 21 o superior
- Maven (o el wrapper `./mvnw` generado por Spring Initializr)

## Cómo ejecutar

```bash
./mvnw spring-boot:run
```

La aplicación queda en `http://localhost:8080`.

## Estructura

```
com.biblioteca
├── BibliotecaApplication
├── presentacion   → ControladorLibros
├── negocio        → Libro, RepositorioLibros (interfaz), ServicioLibros
└── persistencia   → RepositorioLibrosEnMemoria
```

Dependencias: presentación → negocio ← persistencia. El servicio depende de la interfaz `RepositorioLibros`, y la inyección es por constructor.

## Endpoints

| Método | Ruta | Respuesta |
|--------|------|-----------|
| GET | `/libros` | 200 y arreglo con 5 libros |
| GET | `/libros/{id}` | 200 y el libro |
| GET | `/libros/{id}` inexistente | 500 (`NoSuchElementException: No existe el libro {id}`) |

## Pruebas manuales

Con la aplicación en ejecución, puedes comprobar los endpoints con estos comandos:

```bash
curl -i http://localhost:8080/libros
curl -i http://localhost:8080/libros/1
curl -i http://localhost:8080/libros/4
curl -i http://localhost:8080/libros/99
```

El último comando consulta un identificador inexistente y permite comprobar el manejo de ese caso según la implementación actual.
