# Solución: Examen Práctico ABAP Cloud / POO
## Caso de Estudio: Gestión de Empleados con Persistencia en Base de Datos

[cite_start]Este repositorio contiene la solución al examen práctico de **SAP ABAP Cloud** utilizando Programación Orientada a Objetos (POO) en el entorno **Eclipse ADT**[cite: 1, 4]. [cite_start]El proyecto implementa la lógica de negocio y la persistencia en base de datos para la gestión de empleados[cite: 2].

---

## 🛠️ Tecnologías y Entorno
* [cite_start]**Entorno:** SAP ABAP Cloud (Eclipse ADT) [cite: 4]
* [cite_start]**Paradigma:** Programación Orientada a Objetos (POO) [cite: 1]
* [cite_start]**Persistencia:** Open SQL / ABAP SQL (SELECT, MODIFY, COMMIT WORK) [cite: 11]

---

## 📦 Estructura del Diccionario ABAP

### 1. Elementos de Datos (Data Elements)
[cite_start]Objetos creados en el diccionario para la tipificación exacta de los campos[cite: 7, 22]:

| # | Nombre Técnico | Tipo de Datos Recomendado | Longitud | Decimales | Uso |
|---|---|---|---|---|---|
| 1 | `zde_id_der` | NUMC | 8 | | [cite_start]Identificador del empleado[cite: 24]. |
| 2 | `zde_nombre_der` | CHAR | 40 | | [cite_start]Nombre y apellido[cite: 24]. |
| 3 | `zde_tele_der` | CHAR | 15 | | [cite_start]Teléfono[cite: 24]. |
| 4 | `zde_salary_der` | DEC | 13 | 2 | [cite_start]Sueldo[cite: 24]. |

### 2. Tabla Transparente de Base de Datos (`ztab_eje_obj_der`)
[cite_start]Tabla encargada de almacenar la persistencia de los empleados con las siguientes propiedades técnicas[cite: 25, 26, 27]:

* [cite_start]**Categoría de mejora:** `#NOT_EXTENSIBLE`[cite: 29].
* [cite_start]**Categoría de tabla:** `#TRANSPARENT`[cite: 29].
* [cite_start]**Mantenimiento de datos:** `#RESTRICTED`[cite: 29].
* [cite_start]**Etiqueta:** `tabla para poo`[cite: 29].

#### Campos de la Tabla:
1. [cite_start]`mandt` (Key) - `mandt` [cite: 32, 33]
2. [cite_start]`id_empleado` (Key) - `zde_id_der` [cite: 32, 33]
3. [cite_start]`nombre` - `zde_nombre_der` [cite: 33]
4. [cite_start]`apellido` - `zde_nombre_der` [cite: 33]
5. [cite_start]`telefono` - `zde_tele_der` [cite: 33]
6. [cite_start]`sueldo` - `zde_salary_der` [cite: 33]
7. [cite_start]`currency_code` - `waers` [cite: 33]

---

## 💻 Componentes de Código

* [cite_start]**Clase Global `zcl_creadora_der`:** Contiene la lógica de negocio, la firma de los métodos requeridos (`alta_empleado`, `modificacion`, `traer_lt`, etc.) y las operaciones CRUD mediante Open SQL[cite: 35, 44, 51].
* **Fórmula del Sueldo:** Calculada automáticamente bajo el criterio de:
  [cite_start]$$sueldo = (certificaciones \times 50) + (experiencia \times 100) + 1000$$ [cite: 60]
* [cite_start]**Clase Ejecutable `zcl_main_der`:** Actúa como orquestador implementando la interfaz `if_oo_adt_classrun` para ejecutar y validar los casos de prueba mediante bloques `CASE`[cite: 97, 98, 103, 108].

---

## 🧪 Casos de Prueba Disponibles

[cite_start]El programa ejecutable permite modificar la variable de control interna para evaluar los siguientes escenarios directos en la consola de Eclipse[cite: 104, 111]:

| Acción | Comportamiento Esperado |
|---|---|
| **1 (Alta)** | [cite_start]Da de alta a un empleado simulado con ID autogenerado, calcula su sueldo base y muestra `Subida correcta.`[cite: 112]. |
| **2 (Modificación)** | Busca un ID específico (ej. `18`). [cite_start]Si existe lo actualiza, de lo contrario notifica que el ID no se encuentra en la base de datos[cite: 112]. |
| **3 (Listar Todo)**| [cite_start]Devuelve y muestra todos los registros de la tabla ordenados por el ID del empleado[cite: 112]. |
| **4 (Listar N Filas)**| [cite_start]Limita la consulta y muestra como máximo 2 registros ordenados de la tabla[cite: 112]. |
