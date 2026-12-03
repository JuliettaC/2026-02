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
