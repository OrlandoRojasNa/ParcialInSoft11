# ParcialInSoft11

 Parcial 1 Ingenieria de Software II

---

## 👥 Equipo de Desarrollo
El presente proyecto ha sido desarrollado por:

* **Carlos Andres Rueda** - [GitHub](https://github.com/AndrexxR)
* **Orlando Rojas Narváez** - [GitHub](https://github.com/OrlandoRojasNa)

---

## 🗄️ Arquitectura de Datos (PostgreSQL)

La persistencia de datos es el núcleo de este sistema. Se ha seleccionado **PostgreSQL** como motor de base de datos relacional debido a su cumplimiento estricto de las propiedades **ACID**, permitiendo transacciones seguras y un manejo avanzado de tipos de datos complejos.

### Modelo Entidad-Relación (MER)
El diseño lógico se basa en una arquitectura normalizada para mitigar la redundancia y optimizar el rendimiento de las consultas. A continuación, se presenta el esquema visual del modelo:

![Modelo Entidad Relación](./img/MER.png)

> **Nota para el despliegue:** La imagen anterior se encuentra alojada en la carpeta `/img`. Asegúrate de que el nombre del archivo coincida para una visualización correcta.

---

### 🛠️ Implementación Técnica

La base de datos se ha diseñado siguiendo una jerarquía de dependencias que garantiza la integridad referencial. Los aspectos clave incluyen:

* **Normalización:** Aplicación de las tres primeras formas normales (1NF, 2NF, 3NF).
* **Integridad:** Implementación de restricciones `NOT NULL`, `UNIQUE` y `FOREIGN KEY` con acciones referenciales (`ON DELETE CASCADE`).
* **Automatización:** Uso de `SEQUENCES` para la generación de identificadores únicos.

#### Ejemplo de Estructura DDL
A continuación, un extracto del script de creación de tablas principales:

```sql
-- Estructura de la tabla de usuarios
CREATE TABLE usuarios (
    id_usuario SERIAL PRIMARY KEY,
    nombre_completo VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    creado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Relación con la tabla de roles (Ejemplo)
CREATE TABLE roles (
    id_rol SERIAL PRIMARY KEY,
    descripcion_rol VARCHAR(50) NOT NULL
);