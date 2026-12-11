---
layout: default
title: "Unidad 5: Diseño con Astah"
nav_order: 7
permalink: /Unidad-Diseno/
has_children: true
---

# 📐 Unidad 5: Diseño con Astah
> **Línea de Fundamentos de Ingeniería de Software** | *IS-FUNDAMENTOS*
> Monitoría de **MYSD (Modelos y Servicios de Datos)** y **DOPO (Desarrollo Orientado por Objetos)** 🎓

{: .note }
> **Resultados de Aprendizaje:** Al finalizar esta unidad, (1) **apropias la metodología de desarrollo** definida para MYSD y DOPO y (2) **utilizas de forma adecuada una herramienta** (Astah) para diseñar siguiendo una metodología establecida.

---

## 🎯 Contexto

| Aspecto | Descripción |
| :--- | :--- |
| **Perfil** | Estudiantes de MYSD y DOPO que ya modelan conceptos y programan, y ahora deben **diseñar antes de construir**. |
| **Entorno pedagógico** | Desarrollo de proyectos. |
| **Entorno tecnológico** | Uso de la herramienta **Astah**. En DOPO, el código Java del diseño se compila con el **JDK 21 (LTS)** ([Unidad 6](../Unidad-Java/)). |
| **Recursos** | Dos recursos independientes, uno para MYSD y otro para DOPO, con el mismo propósito. |

---

## 🧠 Enfoque: aprendizaje activo

Las presentaciones son **actividades estructuradas con pausas** para que tú ejecutes el diseño en Astah:

* 🟢 **Reproduce en Astah:** pausa y reproduce el procedimiento propuesto en tu proyecto, paso a paso.
* 🟡 **Resuelve y contrasta:** primero lo resuelves tú; la solución aparece **velada** y solo la revelas (clic) para contrastar tus resultados.

## 🧭 Secuencia (S1 · Contexto)

1. **Presentación del caso** — el problema de negocio o del juego.
2. **Diseño general** — los grandes elementos del sistema.
3. **División por ciclos** — el desarrollo iterativo e incremental.
4. **Diseño detallado** — los diagramas de cada ciclo, listos para Astah.

---

## 🛠️ Elige tu curso

| | 🗄️ MYSD | ☕ DOPO |
| :--- | :--- | :--- |
| **Caso** | Empresa comercializadora | Batalla N (batalla naval) |
| **Estructura de diseño** | Conceptual (general y extendido) → Lógico (Modelo Mini) → Físico (datos, componentes, actores) | Package Diagram → Presentation (Class Diagram) → Domain (Class + Sequence Diagram) |
| **Ciclos** | Áreas de negocio, por **grandes conceptos** | Versiones del sistema, por **comportamiento** |
| **Página** | [Diseño con Astah · MYSD](../Unidad-Diseno-MYSD/) | [Diseño con Astah · DOPO](../Unidad-Diseno-DOPO/) |
| **Presentación** | [18 diapositivas](https://fis-eci.github.io/software-foundations-eci-slides/DisenoMYSD-presentation.html) | [23 diapositivas](https://fis-eci.github.io/software-foundations-eci-slides/DisenoDOPO-presentation.html) |
| **Proyecto Astah** (notación en inglés) | [MYSD-Empresa-Comercializadora-EN.asta]({{ '/assets/astah/MYSD-Empresa-Comercializadora-EN.asta' | relative_url }}) · [versión ES]({{ '/assets/astah/MYSD-Empresa-Comercializadora.asta' | relative_url }}) · 10 diagramas | [DOPO-Batalla-Naval-EN.asta]({{ '/assets/astah/DOPO-Batalla-Naval-EN.asta' | relative_url }}) · [versión ES]({{ '/assets/astah/DOPO-Batalla-Naval.asta' | relative_url }}) · 18 diagramas |

{: .highlight }
> **Todos los diagramas están completos** en las páginas de cada curso: puedes abrirlos en tamaño real y reproducirlos en Astah con la misma distribución. Además, cada curso tiene su **proyecto `.asta` de referencia** con todos los diagramas ya modelados en Astah: úsalo para **contrastar** tu diseño después de hacerlo, no para reemplazarlo.

---

## 📚 Verificación y Recursos Adicionales

{: .warning }
> **Pregunta de Verificación:** MYSD divide sus ciclos por **áreas de negocio** y DOPO por **versiones del sistema**. ¿Qué artefacto de Astah se diseña primero en cada ciclo de cada curso, y por qué ese orden permite que el diseño crezca de forma incremental sin rehacer lo anterior?

**Ejercicio práctico:** Escribe, en orden, los artefactos que diseñarías en Astah para el primer ciclo de **tu** curso.

<details markdown="1">
<summary>Ver la respuesta esperada (intenta primero)</summary>

- **MYSD:** primero el **diseño conceptual** del ciclo (conceptos del modelo `0. General` y consultas gerenciales), luego el extendido (funciones y consultas operativas), después el **lógico** (Modelo Mini) y por último el **físico** (datos, componentes y seguridad).
- **DOPO:** primero el **Package Diagram** (`presentation` → `domain`), luego los **diagramas de clases** de la versión y, por cada método nuevo, su **diagrama de secuencia** y su código.

Se empieza por lo más abstracto porque los artefactos siguientes se derivan de él: cada ciclo agrega conceptos (MYSD) o comportamiento (DOPO) sin rehacer lo ya diseñado.

</details>


**Recursos de referencia:**
* 🧰 [Astah — sitio oficial y descargas](https://astah.net/)
* 📘 [Astah — guía de usuario](https://astah.net/support/astah-pro/user-guide/)
* 📗 [UML — especificación oficial (OMG)](https://www.omg.org/spec/UML/)
