# 📊 B2B Connect - Case Study: Arquitectura de Base de Datos Relacional

> Diseño y optimización de una infraestructura de datos para una plataforma de matchmaking empresarial de alto rendimiento.

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Database](https://img.shields.io/badge/Architecture-Database-blue?style=for-the-badge)

## 📖 Resumen del Proyecto
B2B Connect nace como una solución técnica para digitalizar el networking entre empresas. El núcleo del sistema es un motor de emparejamiento basado en interacciones recíprocas ("likes" y "matches"), que permite la trazabilidad completa desde el contacto inicial hasta la formalización de colaboraciones comerciales.

Este repositorio contiene la arquitectura lógica del sistema, diseñada bajo principios de normalización y optimización de rendimiento.

---

## 🏗️ Modelo Entidad-Relación (EER)
Para facilitar la comprensión del sistema, la documentación se divide en dos niveles de detalle:

### Nivel 1: Modelo Entidad-Relación (EER)
Muestra la visión global del sistema y las relaciones lógicas entre las entidades de negocio (Empresas, Usuarios, Interacciones).
![Modelo EER](./ModeloER.png)

### Nivel 2: Esquema Detallado de Tablas (Diccionario de Datos)
Desglose técnico de cada tabla, definiendo atributos, claves primarias (P) y claves foráneas (PF).
![Modelo de Tablas](./ModeloTablas.png)

---

## 🛠️ Especificaciones Técnicas y Lógica de Datos

### 1. Robustez e Integridad Referencial
La base de datos implementa una red de dependencias que asegura la persistencia sin pérdida de integridad, utilizando claves foráneas (`FOREIGN KEY`) en flujos críticos:
* **Ecosistema de Empresa:** Relación centralizada entre empresas, sectores, CNAE y ubicaciones geográficas.
* **Gestión de Cuentas:** Trazabilidad de usuarios, personas de contacto y administradores asociados.

### 2. Implementación de Reglas de Negocio (Server-Side)
Para minimizar la carga en la capa de aplicación y garantizar la seguridad de los datos, se han integrado restricciones directamente en el esquema SQL:
* **Validación de Interacciones:** Restricciones `CHECK` que impiden acciones circulares (autolikes o automatches).
* **Control de Redundancia:** Cláusulas `UNIQUE` para evitar la duplicidad de registros en la gestión de interacciones recíprocas.

### 3. Optimización para Consultas Transaccionales
Se han definido índices (`INDEX`) en columnas clave para acelerar la respuesta en entornos de alta concurrencia, específicamente en la gestión de mantenimientos y colaboraciones activas.
---

## 🧪 Demostración de Lógica (Seeds & Queries)
Para validar la arquitectura, el repositorio incluye el archivo `ConsultasEjemplo.sql`, el cual contiene:
* **Poblado de Datos (Seeding):** Inserción de un entorno de prueba con empresas ficticias, cuotas, sectores y geolocalizaciones.
* **Queries de Negocio:** Consultas avanzadas que demuestran el funcionamiento del motor de matchmaking, el reporte de facturación pendiente y el estado de las colaboraciones activas.
* **Test de Restricciones:** Validación práctica de las restricciones `CHECK` definidas en el esquema.
---

## 📂 Contenido del Repositorio
* `EstructuraBDD.sql`: Script completo de creación de esquemas, tablas, restricciones e índices.
* `ConsultasEjemplo.sql`: Script de pruebas con datos ficticios y consultas de lógica de negocio.
* `ModeloER.png` / `ModeloTablas.png`: Documentación visual de la arquitectura técnica diseñada en Draw.io.
---

## 📬 Contacto

LinkedIn: [Juan Carlos Alonso Hernando](https://www.linkedin.com/in/jcah-dev/)

Email: jcarlos.al.hr@gmail.com

Ubicación: Madrid, España