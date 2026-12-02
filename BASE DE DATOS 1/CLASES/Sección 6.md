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
``` [cite: 142, 143, 144, 145, 146, 147, 149, 150]
