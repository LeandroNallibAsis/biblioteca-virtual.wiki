# PLAN DE GESTIÓN DE PROYECTO (PMI)
**Nombre del Proyecto:** Biblioteca Virtual  
**Espacio Curricular:** Prácticas Profesionalizantes II (Tecnicatura Superior en Desarrollo de Software - ISBH / UPC)  
**Modalidad:** Acreditación en condición de libre bajo metodología Scrum  
**Versión:** 2.0  
**Fecha de Actualización:** 18 de octubre de 2026  

---

## TABLA DE CONTENIDOS
1. [Introducción](#1-introducción)
2. [Descripción General](#2-descripción-general)
   - 2.1. [Necesidades de Negocio del Cliente](#21-necesidades-de-negocio-del-cliente)
   - 2.2. [Entorno](#22-entorno)
   - 2.3. [Descripción de Producto o Servicio](#23-descripción-de-producto-o-servicio)
   - 2.4. [Objetivos de Proyecto](#24-objetivos-de-proyecto)
   - 2.5. [Entregables de Proyecto](#25-entregables-de-proyecto)
   - 2.6. [Suposiciones](#26-suposiciones)
   - 2.7. [Restricciones](#27-restricciones)
   - 2.8. [Involucrados en el Proyecto](#28-involucrados-en-el-proyecto)
   - 2.9. [Requerimientos Detallados Técnicos y de Gestión](#29-requerimientos-detallados-técnicos-y-de-gestión)
3. [Equipo de Proyecto](#3-equipo-de-proyecto)
   - 3.1. [Organigrama de Proyecto (OBS)](#31-organigrama-de-proyecto-obs)
   - 3.2. [Proveedores y Subcontratistas](#32-proveedores-y-subcontratistas)
   - 3.3. [Matriz de Asignación de Responsabilidades (RACI)](#33-matriz-de-asignación-de-responsabilidades-raci)
4. [Cronograma de Proyecto](#4-cronograma-de-proyecto)
   - 4.1. [Gráfico Gantt y Planificación de Sprints](#41-gráfico-gantt-y-planificación-de-sprints)
   - 4.2. [Hitos del Proyecto](#42-hitos-del-proyecto)
5. [Presupuesto del Proyecto (Gestión de Costos)](#5-presupuesto-del-proyecto-gestión-de-costos)
   - 5.1. [Estructura de Desglose de Costos](#51-estructura-de-desglose-de-costos)
   - 5.2. [Línea de Base de Costos (Presupuesto)](#52-línea-de-base-de-costos-presupuesto)
   - 5.3. [Control y Monitoreo del Presupuesto](#53-control-y-monitoreo-del-presupuesto)
6. [Registro y Gestión de Riesgos](#6-registro-y-gestión-de-riesgos)
   - 6.1. [Matriz de Evaluación Cualitativa y Cuantitativa](#61-matriz-de-evaluación-cualitativa-y-cuantitativa)
   - 6.2. [Planes de Mitigación y Contingencia](#62-planes-de-mitigación-y-contingencia)
7. [Control de Cambios](#7-control-de-cambios)
   - 7.1. [Comité de Control de Cambios](#71-comité-de-control-de-cambios)
   - 7.2. [Procedimiento de Control de Cambios](#72-procedimiento-de-control-de-cambios)
8. [Comunicaciones Interpersonales en el Proyecto](#8-comunicaciones-interpersonales-en-el-proyecto)
9. [Plan de Pruebas y Aceptación](#9-plan-de-pruebas-y-aceptación)
10. [Gestión de Subcontratistas](#10-gestión-de-subcontratistas)
11. [Logística y Entorno de Ejecución](#11-logística-y-entorno-de-ejecución)
12. [Anexo I - Contratos](#12-anexo-i---contratos)
13. [Anexo II – Minutas de Reunión y Comunicaciones](#13-anexo-ii--minutas-de-reunión-y-comunicaciones)
14. [Anexo III – Documentos de Control de Cambios](#14-anexo-iii--documentos-de-control-de-cambios)
15. [Anexo IV – Otros Documentos y Enlaces](#15-anexo-iv--otros-documentos-y-enlaces)

---

## 1. Introducción
El presente Plan de Gestión de Proyecto (PMI) constituye el documento formal de planificación, seguimiento y control para el desarrollo del sistema web Biblioteca Virtual. Este instrumento formaliza las líneas de base de alcance, cronograma y costos acordadas en el marco del Plan de Acción y Acompañamiento del espacio curricular Prácticas Profesionalizantes II (Tecnicatura Superior en Desarrollo de Software - ISBH / UPC), asegurando el cumplimiento de un ciclo riguroso de 6 semanas bajo la metodología ágil Scrum adaptada a desarrollo individual.

---

## 2. Descripción General

### 2.1. Necesidades de Negocio del Cliente
Se requiere un sistema web integral y confiable para gestionar una Biblioteca, permitiendo:
- Administrar el catálogo de libros (altas, bajas, modificaciones y consultas).
- Mantener un control automatizado y consistente del stock físico (total y disponible).
- Registrar préstamos y devoluciones asociando ejemplares con socios (lectores), garantizando la integridad transaccional y la prevención de pérdidas.

### 2.2. Entorno
El proyecto se desarrolla en el ámbito académico de la Tecnicatura Superior en Desarrollo de Software (ISBH / UPC). Las pautas de trabajo y seguimiento se rigen bajo los siguientes acuerdos:
- **Instancias de seguimiento presencial:** Encuentros de seguimiento pautados cada dos semanas, los días viernes a las 15:50 horas en la sede institucional, donde se presentan los incrementos funcionales y se evalúa el avance frente a los docentes evaluadores.
- **Corte semanal de entregas en repositorio:** Se establece de manera fija el límite de commits y cierre de actividades semanales los días domingo a las 23:59 horas, asegurando un historial auditable previo a cada revisión.
- **Entorno tecnológico:** Node.js, Express, SQLite3, HTML5, CSS3 y JavaScript moderno, bajo control de versiones en GitHub utilizando ramas (`main`, `develop`, `feature/*`), GitHub Projects (Kanban) y GitHub Wiki.

### 2.3. Descripción de Producto o Servicio
Aplicación web monolítica ligera de gestión bibliotecaria que comprende:
- **Catálogo y Búsqueda:** Listado paginado/filtrable, alta, modificación y eliminación condicionada a stock.
- **Padrón de Socios:** Gestión de lectores con control de morosidad y validación de préstamos activos.
- **Gestión de Préstamos:** Transacciones atómicas de asignación de libros a socios, recálculo automático de stock y alertas de vencimiento (> 15 días).

### 2.4. Objetivos de Proyecto
- **Alcance / Calidad:** Construir un sistema funcional y robusto, con cobertura de validaciones tanto en frontend como en API backend, integridad referencial en base de datos SQLite y código modularizado.
- **Tiempos:** Completar el proyecto a lo largo del período estipulado de 6 Sprints quincenales/semanales (del 18 de septiembre al 27 de noviembre de 2026), cumpliendo con cada fecha de hito.
- **Costos:** Gestionar el presupuesto del proyecto proyectando un costo económico formal de $885.500 ARS (absorbido mediante horas de dedicación académica y recursos propios del estudiante).

### 2.5. Entregables de Proyecto
| ID | Entregable | Responsable | Fecha Límite | Criterio de Aceptación |
| --- | --- | --- | --- | --- |
| **ENT-01** | Plan de Gestión (PMI) e Historias de Usuario | Asis | 18/09/2026 (Sprint 1) | Repositorio creado, PMI inicial, Product Backlog en Markdown y aprobación docente. |
| **ENT-02** | Planificación de Sprint 1 y Repositorio Base | Asis | 02/10/2026 (Sprint 2) | HU priorizadas, estructura de carpetas, servidor Express básico y SQLite configurado. |
| **ENT-03** | Primer Incremento: Catálogo y Stock Inicial | Asis | 16/10/2026 (Sprint 3) | CRUD completo de libros, validación de stock disponible, commits periódicos y ramas. |
| **ENT-04** | Segundo Incremento: Préstamos, Socios y Alertas | Asis | 30/10/2026 (Sprint 4) | Módulos de Socios y Préstamos transaccionales funcionales, alertas de libros vencidos. |
| **ENT-05** | Integración y Robustez de Datos | Asis | 13/11/2026 (Sprint 5) | Validaciones backend HTTP 400, claves foráneas (`PRAGMA foreign_keys = ON`), búsquedas. |
| **ENT-06** | Cierre, Documentación en Wiki y Defensa Final | Asis | 27/11/2026 (Sprint 6) | Rama `develop` mergeada en `main`, Wiki con PMI completo y defensa oral aprobada. |

### 2.6. Suposiciones
- Disponibilidad del entorno de desarrollo personal (PC, Node.js v18+, SQLite, Git) y acceso a conectividad para sincronización remota en GitHub.
- Disponibilidad en sede institucional de equipo informático con Node.js y navegador web para las demostraciones presenciales los viernes cada dos semanas a las 15:50 hs (o autorización para operar con equipo portátil propio).
- Las retroalimentaciones docentes recibidas en cada encuentro se incorporan como requerimientos y mejoras en el Sprint inmediato posterior.

### 2.7. Restricciones
- Cumplimiento estricto del cronograma de 6 Sprints finalizando el 27 de noviembre de 2026.
- Obligatoriedad de registrar la trazabilidad del trabajo con commits atómicos antes de los domingos a las 23:59 horas.
- Flujo de trabajo obligatorio en GitHub con ramas (`main` para producción, `develop` para integración y `feature/*` para cada HU), acompañamiento visual mediante GitHub Projects (Kanban) y documentación viva en GitHub Wiki.
- Prohibición de frameworks de servidor complejos no abordados en la carrera (mantener arquitectura pura en Node.js + Express).

### 2.8. Involucrados en el Proyecto
- **Desarrollador / Alumno:** Leandro Nallib Asis.
- **Docente Evaluadora Principal:** Prof. Mónica Yamil Alvarado (`monicayamilalvarado.sedecmonte@upc.edu.ar`).
- **Docente Acompañante Técnico:** Christian Di Guardi (`christiandiguardia.sedecmonte@upc.edu.ar`).
- **Docente Evaluador / Coordinación:** Fernando Juárez (`fernandojavierjuarez.sedecmonte@upc.edu.ar` / GitHub: `fyalva`).

### 2.9. Requerimientos Detallados Técnicos y de Gestión
| ID | Requerimiento | Tipo | Prioridad | Criterio de Aceptación |
| --- | --- | --- | --- | --- |
| **REQ-01** | Stack Tecnológico de Cátedra | Técnico | Alta | Uso exclusivo de Node.js, Express, SQLite3, HTML5, CSS3 y JavaScript puro. |
| **REQ-02** | Arquitectura y Código Limpio | Técnico | Alta | Separación MVC/modular: `server.js` (rutas y controladores), `database.js` (conexión), `public/` (frontend). |
| **REQ-03** | Trazabilidad y Buenas Prácticas Git | Gestión | Alta | Uso de rama `develop`, ramas por feature, Pull Requests descriptivos y commits dominicales antes de las 23:59 hs. |
| **REQ-04** | Catálogo de Libros (CRUD) | Funcional | Alta | Permite crear, listar, editar y eliminar libros; impide borrar ejemplares con préstamos activos. |
| **REQ-05** | Integridad y Transacciones de Stock | Funcional | Alta | Descuento e incremento de stock disponible bajo transacciones SQLite (`BEGIN` / `COMMIT` / `ROLLBACK`). |
| **REQ-06** | Validaciones Estrictas Backend | Seguridad | Alta | Rechazo de peticiones con datos incompletos o inválidos mediante códigos de estado HTTP 400. |
| **REQ-07** | Activación de Claves Foráneas | Técnico | Alta | Ejecución de `PRAGMA foreign_keys = ON;` al conectar la base de datos para impedir inconsistencias. |
| **REQ-08** | Documentación en GitHub Projects y Wiki | Gestión | Alta | Tablero Kanban activo con historias de usuario y Wiki con el contenido completo del PMI. |

---

## 3. Equipo de Proyecto

### 3.1. Organigrama de Proyecto (OBS)
- **Desarrollador Full-Stack & Scrum Master:** Leandro Nallib Asis (planificación, codificación, pruebas, despliegue y documentación).
- **Comité Evaluador (Cátedra PPII):**
  - Mónica Yamil Alvarado (Evaluadora Titular).
  - Christian Di Guardi (Asesor Técnico Complementario).
  - Fernando Juárez (Evaluador y Coordinador).

```text
PROYECTO
└── Leandro Nallib Asis – Desarrollador Full-Stack & Scrum Master
    ├── Planificación y documentación
    ├── Diseño y desarrollo (Backend / Frontend)
    ├── Pruebas e integridad de datos
    └── Despliegue y documentación en GitHub (Wiki / Projects)
        └── Cátedra PPII – Comité Evaluador / Cliente simulado / Auditor
            ├── Prof. Mónica Yamil Alvarado
            ├── Prof. Christian Di Guardi
            └── Prof. Fernando Juárez

<html>
<body>
<!--StartFragment--><html><head></head><body><h3 data-path-to-node="4" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3.2. Proveedores y Subcontratistas</h3><p data-path-to-node="5" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">No aplica.</span><span style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"> Proyecto individual con software de código abierto y hardware propio.</span></p><h3 data-path-to-node="6" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3.3. Matriz de Asignación de Responsabilidades (RACI)</h3>
Paquete de Trabajo / Entregable | Leandro Asis (Alumno) | Prof. Yamil Alvarado | Prof. Christian Di Guardi | Prof. Fernando Juárez
-- | -- | -- | -- | --
Plan de Gestión (PMI) y Cronograma | R / A | A | C | I
Definición y Trazabilidad de HU | R / A | A | C | I
Desarrollo Backend (API REST y BD) | R | I | C | I
Desarrollo Frontend (UI / Interacción) | R | I | C | I
Pruebas de Integración y Validaciones | R | A | C | I
Gestión de GitHub (Projects, Wiki, Develop) | R | A | C | A
Demostración Presencial y Defensa Oral | R | A | A | A

<p data-path-to-node="8" style="--animation-duration: 553ms; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><i data-path-to-node="8" data-index-in-node="0" class="" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">(Referencias: R = Responsable de ejecución, A = Aprobador final, C = Consultado, I = Informado).</i></p><h2 data-path-to-node="10" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">4. Cronograma de Proyecto</h2></body></html><!--EndFragment-->
</body>
</html>