# Cátedra - Sistema de Gestión de Cursada y Calificaciones

> **Proyecto desarrollado en el marco de la capacitación sobre diseño de interfaces con Inteligencia Artificial (Google Stitch).**

##  Descripción de la aplicación

**Cátedra** es una aplicación multiplataforma (web y móvil) diseñada exclusivamente para **docentes universitarios**. Permite gestionar y cargar de forma centralizada las calificaciones de los estudiantes a lo largo de todo el cuatrimestre, diferenciando instancias clave como:
* Parciales (1° y 2° parcial).
* Recuperatorios.
* Exámenes extraordinarios.
* Estado académico automático del alumno (**Promocional**, **Regular**, **A Extraordinario** o **Libre/Reprobado**).

Para proteger la privacidad y mantener la limpieza visual, la plataforma muestra únicamente el **nombre y apellido** de los estudiantes, omitiendo datos sensibles como el DNI.

---

##  Objetivo del proyecto

El objetivo principal es brindar **practicidad en el seguimiento académico**, permitiendo a los docentes cargar notas y visualizar estadísticas de rendimiento en un solo entorno. De esta manera, se busca evitar la dispersión y acumulación de múltiples archivos o planillas sueltas durante la cursada.

### Criterios de éxito definidos
1. **Carga de notas:** Permitir el registro ágil de calificaciones por alumno y por instancia evaluativa.
2. **Edición de notas:** Facilitar la modificación directa de calificaciones en caso de error.
3. **Cálculo de estadísticas:** Calcular y mostrar automáticamente los porcentajes y métricas del estado general del curso (aprobados, promocionados, regulares y reprobados).

---

##  Resultado obtenido

Se obtuvo un prototipo funcional y coherente estructurado en **dos pantallas principales**[cite: 2, 9]:
1. **Pantalla Principal (Mis Cursos):** Presenta una vista general de las comisiones y materias a cargo del docente, el acceso directo a la gestión de cada curso.
2. **Pantalla Secundaria (Planilla del Curso):** Muestra el tablero estadístico específico de la materia seleccionada (tasa de aprobación global, distribución proporcional de la cohorte) junto con la tabla interactiva de estudiantes para la carga y edición rápida de notas.

A nivel visual, la interfaz mantiene un **tono cálido** con tipografía **Roboto**, textos en español y una paleta basada en tonos tierra/dorados (`#EDB56A` como color principal, `#4F3C24` de fondo y `#FFFFFF` para tipografía principal), logrando un alto contraste y legibilidad.

---

##  Proceso de interacción con IA (Google Stitch)

El diseño de la interfaz se construyó de manera iterativa a partir de una definición estructurada de requerimientos y estilo.

### 1. Prompt inicial utilizado
Para generar la primera propuesta visual, se utilizó la siguiente instrucción base:

> *"Crear una aplicación para cargar notas de alumnos universitarios donde se distingan las notas de parciales, recuperatorios, examen extraordinarios, estado del alumno (promocional, regular). El usuario será el docente. Que brinde practicidad al cargar las notas de todo el cursado en un solo lugar, evitando la acumulación de archivos.*
> *La acción principal debe ser el cargado de notas y estadística del estado de la cursada (aprobados y reprobados). No debe mostrar en la primer pantalla los datos personales de los alumnos, como por ejemplo el DNI ni del docente. Solo nombre y apellido.*
> *Para plataforma móvil y web. Tono visual cálido, tipografia roboto, textos en español. Tono principal #EDB56A, fondo #4F3C24, texto principal #FFFFFF*
> *Debe mostrar dos pantallas, en la principal debe mostrarse los distintos cursos que tiene a cargo el docente. En la segunda pantalla, el listado de alumnos del curso seleccionado."*

---

### 2. Principales iteraciones realizadas

Tras evaluar la primera versión generada por la IA, se detectaron oportunidades de mejora a nivel de contenido y diseño visual, aplicando las siguientes iteraciones[cite: 3, 4]:

| Iteración | Nivel | Problema detectado | Instrucción aplicada a la IA | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Contenido | La pantalla principal incluía un resumen global de todo el cuatrimestre que no correspondía a esa vista. | *"Mostrar el resumen global del cuatrimestre solo en la pantalla secundaria, para cada curso"*. | Se limpió la pantalla de inicio y se trasladaron las métricas al detalle de cada materia. |
| **2** | Visual | Falta de contraste entre la paleta de colores cálidos elegida y las tipografías. | *"El tono de las letras debe ser contrastante con el fondo, las letras más blancas y las de color, con el color más intenso"*. | Mejora notable en la legibilidad general de los textos y estados académicos. |
| **3** | Visual | Algunos textos y etiquetas presentaban un tamaño de fuente demasiado pequeño. | *"Aumentar el tamaño de letras de las dos pantallas, sin perder la estructura original"*. | Mayor comodidad de lectura manteniendo la jerarquía y distribución de componentes. |

---

##  Autoras

* **Sosa Oviedo, Cristina Micaela**
* **Perez, Noelia Rocío**
