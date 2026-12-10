---
status: revisar
---

# Sección 6

> [!summary] En una frase
> 

## 6.1 Introducción a Oracle APEX
### **Software de aplicación vs. Software del sistema**
 El software de aplicación está diseñado para el usuario final (por ejemplo, correo electrónico, cajas de supermercado o portales web como Yahoo) y oculta la complejidad técnica subyacente, tal como el chasis de un coche oculta el motor. El software del sistema, en cambio, administra los recursos del equipo.

### **Oracle APEX** 
Herramienta para el desarrollo, despliegue y mantenimiento de aplicaciones web.

### **Componentes de Oracle APEX:**
- **Taller de SQL (SQL Workshop):** Se utiliza para escribir, ejecutar y aprender comandos SQL.
- **Creador de Aplicaciones (Application Builder):** Se utiliza para diseñar aplicaciones.
- **Explorador de Objetos (Object Browser):** Permite inspeccionar los objetos de la base de datos.

### **Sintaxis básica de `SELECT`**
Para mostrar **todas las columnas y filas** de una tabla:
```sql
SELECT *
FROM <nombre_tabla>;
```
Para mostrar un **subjuego de columnas** filtradas por una condición:
```sql
SELECT <columna_1, columna_2>
FROM <nombre_tabla>
WHERE <condicion>;
```

## **6.2 Lenguaje de consulta estructurado (SQL)**

### 1. Conceptos clave
- **Base de datos relacional y DBMS:** Los datos se almacenan en matrices bidimensionales llamadas **tablas**, gestionadas por un software llamado **DBMS**.
- **Claves para relacionar tablas:**
    - **Llave primaria (Primary Key):** Identifica de forma única cada fila dentro de una tabla.
    - **Clave foránea (Foreign Key):** Relaciona de forma lógica datos entre varias tablas.
- **Qué es SQL:** Es un lenguaje **declarativo basado en juegos** (conjuntos) que sirve de interfaz para definir, recuperar, manipular y controlar datos. Es estándar **ANSI** y compatible con **ISO (SQL 1999)**. No necesitas indicar rutas físicas ni saber cómo se guardan los datos en disco.
> APRENDER 
- **Fases del procesamiento SQL (en orden exacto):**
    1. Análisis
    2. Optimización
    3. Generación del Origen de la Fila
    4. Ejecución
---
- **Herramientas cliente para Oracle Database:** Las tres herramientas mencionadas en el curso para enviar comandos SQL al servidor son **Oracle Application Express (APEX)**, **`SQL*Plus`** y **Oracle SQL Developer**.

> APRENDER

**Tipos de comandos SQL:**

|**Sigla**|**Nombre**|**Función principal**|
|---|---|---|
|**DDL**|Lenguaje de definición de datos|Define estructuras de bases de datos|
|**DML**|Lenguaje de manipulación de datos|Manipula datos (`INSERT`, `UPDATE`, `DELETE`)|
|**DQL**|Lenguaje de consulta de datos|Selecciona o consulta datos (`SELECT`)|
|**DCL**|Lenguaje de control de datos|Controla el acceso de usuarios|
|**TCL**|Lenguaje de control transaccional|Gestiona las transacciones de la base de datos|

***
## 6.3 Lenguaje de definición de datos (DDL)

#### 1. Conceptos clave y sintaxis exacta
**Objetos de base de datos y reglas de nombres**
- **Objetos:** Tabla (almacenamiento básico en filas), Vista (subjuego lógico de una o más tablas), Secuencia (genera números), Índice (mejora el rendimiento de consultas) y Sinónimo (nombre alternativo).
- **Reglas de nombres (tablas y columnas):** Deben empezar por una letra, medir entre 1 y 30 caracteres, usar solo `A-Z`, `a-z`, `0-9`, `_`, `$` y `#`, no duplicar otro objeto del mismo usuario y no ser una palabra reservada de Oracle.

**Tipos de datos más evaluados**

|**Tipo de dato**|**Uso principal**|
|---|---|
|`VARCHAR2(size)`|Texto de longitud variable (obligatorio indicar tamaño; máx. 32767 bytes).|
|`CHAR(size)`|Texto de longitud fija (por defecto 1; máx. 2000 bytes).|
|`NUMBER(p, s)`|Números: `p` es precisión (total de dígitos, 1 a 38) y `s` es escala (decimales a la derecha, -84 a 127).|
|`DATE` / `TIMESTAMP`|Fecha y hora hasta el segundo (`DATE`) o con segundos fraccionarios (`TIMESTAMP`).|
|`INTERVAL`|Diferencias de tiempo: `INTERVAL YEAR TO MONTH` e `INTERVAL DAY TO SECOND`.|
|`CLOB` / `BLOB` / `BFILE`|Grandes objetos de texto (`CLOB`), binarios dentro de la BD (`BLOB`) o archivo binario externo (`BFILE`).|

**Las 5 restricciones de integridad**
- `NOT NULL`: Impide valores nulos en la columna.
- `UNIQUE`: Todos los valores deben ser únicos (sí permite `NULL`).
- `PRIMARY KEY`: Identifica cada fila de forma única (`UNIQUE` + `NOT NULL`). Solo puede haber **una** por tabla.
- `FOREIGN KEY`: Relaciona una columna con la llave primaria de otra tabla (o de la misma). Acepta valores existentes en la tabla principal o `NULL`. Palabras clave opcionales: `ON DELETE CASCADE` (borra filas hijas) y `ON DELETE SET NULL` (pone la FK en `NULL`).
- `CHECK`: Exige que una condición sea verdadera para cada fila; no puede referenciar columnas de otras tablas.
### Lo esencial de la Lección 6-4: DML (Manipulación de datos)

- **Operaciones DML:** `INSERT` (agregar), `UPDATE` (modificar) y `DELETE` (eliminar filas).
- **`INSERT`:** Agrega una fila a la vez. Si omites la lista de columnas, debes entregar un valor para cada columna en el orden exacto de la tabla. Para insertar nulos puedes omitir la columna o escribir `NULL`, y puedes usar funciones como `SYSDATE` o `TO_DATE`.
- **Trampa al copiar tablas:** Al ejecutar `CREATE TABLE copia AS (SELECT * FROM tabla);`, **solo se copian las restricciones `NOT NULL`**.
- **Cuidado con omitir `WHERE`:** Si ejecutas `UPDATE` o `DELETE` sin cláusula `WHERE`, se modifican o eliminan **todas** las filas de la tabla.
- **Errores de integridad:** No puedes asignar una clave foránea que no exista en la tabla principal, ni borrar una fila cuya llave primaria esté siendo usada como clave foránea en otra tabla.
- **Trampa clásica (`DELETE` vs. `TRUNCATE`):** `TRUNCATE TABLE tabla;` elimina todas las filas dejando la estructura intacta, pero es una sentencia **DDL** (no DML), por lo que no se puede deshacer fácilmente.

>La diferencia clave para el parcial es esta: `DELETE` es **DML** y permite deshacer el borrado si te arrepientes, mientras que `TRUNCATE` es **DDL** (vacía todas las filas manteniendo la estructura de la tabla), pero **no se puede deshacer fácilmente**.

Pasemos a la **Lección 6-7: Restricción de datos (`WHERE`)**, donde filtramos filas con operadores de comparación y condiciones lógicas. Vamos directo a las 5 reglas que más preguntan en el parcial:

- 🎯 **`BETWEEN` (rangos):** Incluye ambos extremos y el valor menor siempre va primero. Ejemplo: `salary BETWEEN 1000 AND 2000`.
- 📋 **`IN` (listas):** Busca coincidencias exactas dentro de un grupo. Ejemplo: `department_id IN (10, 20, 30)`.
- 🔍 **`LIKE` (comodines de texto):** Usa `%` para **cero o más** caracteres y `_` para **exactamente un** carácter. Los textos van en comillas simples y distinguen mayúsculas de minúsculas.
- 🕳️ **`IS NULL` (trampa clásica):** Para buscar valores vacíos nunca se escribe `= NULL`; siempre se usa `IS NULL` (o `IS NOT NULL`).
- ⚡ **Prioridad (`AND` antes que `OR`):** Oracle evalúa primero el `AND` y después el `OR`, a menos que pongas paréntesis para cambiar ese orden.

Vamos con la última lección: **Lección 6-8: Ordenamiento de datos (`ORDER BY`)**. Estas son las 5 reglas que más entran en el parcial:

- 📍 **Ubicación obligatoria:** `ORDER BY` siempre va **al final** de toda la sentencia `SELECT`.
    
- ↕️ **Orden por defecto:** Si no escribes nada, ordena en forma ascendente (`ASC`: menor a mayor, A-Z). Para invertirlo, agregas `DESC` (mayor a menor, Z-A).
    
- 🏷️ **Alias y múltiples columnas:** A diferencia de `WHERE`, `ORDER BY` sí reconoce los alias del `SELECT`. Si ordenas por dos columnas (`ORDER BY department_id, salary DESC`), el `DESC` solo afecta a la columna que tiene justo a su izquierda (`salary`).
    
- 🕳️ **Posición de los `NULL`:** En Oracle, los valores `NULL` se muestran **al final** en orden ascendente (`ASC`) y **al principio** en orden descendente (`DESC`).
    
- ❓ **Variables de sustitución y `ROWNUM`:** Un solo `&` pide un dato al usuario en cada ejecución; `&&` lo guarda y lo reutiliza sin volver a preguntar. `ROWNUM` sirve para traer los _N_ primeros registros.