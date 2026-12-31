# Módulo 08. Bases de datos y gestión de información

## 1. ¿Qué es una base de datos?
Es una colección organizada de datos que permite almacenarlos, consultarlos, modificarlos y administrarlos. Un sistema gestor de bases de datos (SGBD o DBMS) es el software que permite crear y administrar bases de datos.

## 2. Conceptos relacionales
- **Tabla:** organiza datos sobre un tema.
- **Fila o registro:** representa una instancia, por ejemplo, un cliente.
- **Columna o campo:** representa una característica, por ejemplo, correo.
- **Clave primaria:** identifica de forma única cada registro.
- **Clave foránea:** relaciona registros entre tablas.

## 3. Ejemplo de tienda
Tabla Clientes: id_cliente, nombre, correo.
Tabla Pedidos: id_pedido, fecha, id_cliente.

id_cliente es clave primaria en Clientes y clave foránea en Pedidos. Así se identifica qué cliente realizó cada pedido.

## 4. SQL básico
SQL permite definir, consultar y modificar datos en bases relacionales. Ejemplos ilustrativos:

    CREATE TABLE Clientes (
      id_cliente INT PRIMARY KEY,
      nombre VARCHAR(100) NOT NULL,
      correo VARCHAR(150)
    );

    INSERT INTO Clientes (id_cliente, nombre, correo)
    VALUES (1, 'Ana Perez', 'ana@example.com');

    SELECT nombre, correo FROM Clientes;

    UPDATE Clientes
    SET correo = 'ana.perez@example.com'
    WHERE id_cliente = 1;

    DELETE FROM Clientes
    WHERE id_cliente = 1;

Practica en una base de prueba. Antes de actualizar o eliminar, verifica cuidadosamente la condición WHERE.

## 5. Diseño y normalización
Diseñar una base de datos implica identificar entidades, atributos y relaciones. La normalización ayuda a reducir duplicidad y anomalías de inserción, actualización y eliminación.

## 6. Seguridad y respaldo
Asigna permisos según las funciones de cada usuario, utiliza contraseñas robustas, mantén copias verificadas, cifra información sensible cuando corresponda y prueba la restauración.

## 7. Actividad
Diseña una base para una biblioteca con tablas Libros, Usuarios y Prestamos. Identifica claves primarias y foráneas y dibuja las relaciones.

## 8. Preguntas
- ¿Qué diferencia existe entre una base de datos y un SGBD?
- ¿Para qué sirve una clave primaria?
- ¿Qué función cumple una clave foránea?
- ¿Por qué es importante hacer copias de seguridad?

**Glosario:** base de datos, SGBD, tabla, registro, campo, SQL, clave primaria, clave foránea, normalización.
