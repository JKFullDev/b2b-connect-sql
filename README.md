# 📊 B2B Connect - Arquitectura de Base de Datos Relacional

> Diseño y optimización de la capa de persistencia para una plataforma de matchmaking empresarial ("Tinder para empresas").

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Database](https://img.shields.io/badge/Architecture-Database-blue?style=for-the-badge)
![Logic](https://img.shields.io/badge/Business-Logic-green?style=for-the-badge)

## 📖 Concepto del Proyecto
Este proyecto define la estructura de datos para una plataforma B2B donde las empresas pueden interactuar mediante un sistema de "likes". Cuando dos empresas muestran interés mutuo, se genera un **Match**, permitiendo la creación de **Colaboraciones** formales. 

El diseño se centra en la integridad de los datos y en trasladar reglas de negocio complejas directamente a la lógica de la base de datos (Server-side logic).

---

## 🏗️ Diagrama Entidad-Relación (EER)
![Diagrama EER](./ModeloER.png)

---

## 🛠️ Características Técnicas Destacadas

### 1. Integridad Referencial y Relaciones
El sistema gestiona una red compleja de dependencias asegurando que no existan datos huérfanos mediante el uso intensivo de `FOREIGN KEY` en tablas críticas como:
* `personaContacto` <=> `empresa`
* `likes` / `matches` <=> `empresa`
* `colaboracion` <=> `matches`

### 2. Lógica de Negocio mediante Constraints (Restricciones)
Se han implementado restricciones de nivel de tabla para garantizar la coherencia del modelo sin depender exclusivamente del código de aplicación:
* **Anti-Autolike:** Una empresa no puede darse "like" ni hacer "match" consigo misma mediante clausulas `CHECK (idEmpresa1 <> idEmpresa2)`.
* **Unicidad de Interacción:** Uso de `UNIQUE (idEmpresa1, idEmpresa2)` para evitar duplicidad de registros en interacciones.

### 3. Optimización de Consultas
Arquitectura preparada para el rendimiento mediante la implementación de índices (`INDEX`) en campos de alta frecuencia de filtrado, como administradores, usuarios y referencias de colaboración.

---

## 📂 Estructura del Repositorio
* `/EstructuraBDD.sql`: Script completo de creación de base de datos, tablas, restricciones e índices.
* `/diagramas/`: Documentación visual de la arquitectura (Draw.io).

---

## 🚀 Instalación y Uso
1.  Clona el repositorio.
2.  Importa el archivo `.sql` en tu gestor de base de datos favorito (MySQL Workbench, DBeaver, etc.):
    ```sql
    SOURCE EstructuraBDD.sql;
    ```
3.  La base de datos `proveedoresb2b` se creará automáticamente con todas las dependencias configuradas.

---

## 👨‍💻 Autor
**Juan Carlos Alonso Hernando**
*Desarrollo de arquitectura de datos como parte del módulo de Bases de Datos en 1º de DAW.*