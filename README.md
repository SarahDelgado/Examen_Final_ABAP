# Solución: Examen Práctico ABAP Cloud / POO
## Caso de Estudio: Gestión de Empleados con Persistencia en Base de Datos

Este repositorio contiene la solución al examen práctico de **SAP ABAP Cloud** utilizando Programación Orientada a Objetos (POO) en el entorno **Eclipse ADT**. El proyecto implementa la lógica de negocio y la persistencia en base de datos para la gestión de empleados.

---

## 🛠️ Tecnologías y Entorno
* **Entorno:** SAP ABAP Cloud (Eclipse ADT)
* **Paradigma:** Programación Orientada a Objetos (POO)
* **Persistencia:** Open SQL / ABAP SQL (SELECT, MODIFY, COMMIT WORK)

---

## 📦 Estructura del Diccionario ABAP

### 1. Elementos de Datos (Data Elements)
Objetos creados en el diccionario para la tipificación exacta de los campos:

| # | Nombre Técnico | Tipo de Datos Recomendado | Longitud | Decimales | Uso |
|---|---|---|---|---|---|
| 1 | `zde_id_der` | NUMC | 8 | | Identificador del empleado. |
| 2 | `zde_nombre_der` | CHAR | 40 | | Nombre y apellido. |
| 3 | `zde_tele_der` | CHAR | 15 | | Teléfono. |
| 4 | `zde_salary_der` | DEC | 13 | 2 | Sueldo. |

### 2. Tabla Transparente de Base de Datos (`ztab_eje_obj_der`)
Tabla encargada de almacenar la persistencia de los empleados con las siguientes propiedades técnicas:

* **Categoría de mejora:** `#NOT_EXTENSIBLE`.
* **Categoría de tabla:** `#TRANSPARENT`.
* **Mantenimiento de datos:** `#RESTRICTED`.
* **Etiqueta:** `tabla para poo`.

#### Campos de la Tabla:
1. `mandt` (Key) - `mandt`
2. `id_empleado` (Key) - `zde_id_der`
3. `nombre` - `zde_nombre_der`
4. `apellido` - `zde_nombre_der`
5. `telefono` - `zde_tele_der`
6. `sueldo` - `zde_salary_der`
7. `currency_code` - `waers`

---

## 💻 Componentes de Código

* **Clase Global `zcl_creadora_der`:** Contiene la lógica de negocio, la firma de los métodos requeridos (`alta_empleado`, `modificacion`, `traer_lt`, etc.) y las operaciones CRUD mediante Open SQL.
* **Fórmula del Sueldo:** Calculada automáticamente bajo el criterio de:
  $$sueldo = (certificaciones \times 50) + (experiencia \times 100) + 1000$$
* **Clase Ejecutable `zcl_main_der`:** Actúa como orquestador implementando la interfaz `if_oo_adt_classrun` para ejecutar y validar los casos de prueba mediante bloques `CASE`.

---

## 🧪 Casos de Prueba Disponibles

El programa ejecutable permite modificar la variable de control interna para evaluar los siguientes escenarios directos en la consola de Eclipse:

| Acción | Comportamiento Esperado |
|---|---|
| **1 (Alta)** | Da de alta a un empleado simulado con ID autogenerado, calcula su sueldo base y muestra `Subida correcta.`. |
| **2 (Modificación)** | Busca un ID específico (ej. `10`). Si existe lo actualiza, de lo contrario notifica que el ID no se encuentra en la base de datos. |
| **3 (Listar Todo)**| Devuelve y muestra todos los registros de la tabla ordenados por el ID del empleado. |
| **4 (Listar N Filas)**| Limita la consulta y muestra como máximo 2 registros ordenados de la tabla. |
| **3 (Listar Todo)**| [cite_start]Devuelve y muestra todos los registros de la tabla ordenados por el ID del empleado[cite: 112]. |
| **4 (Listar N Filas)**| [cite_start]Limita la consulta y muestra como máximo 2 registros ordenados de la tabla[cite: 112]. |
