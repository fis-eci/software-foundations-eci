---
layout: default
title: "Análisis en VS Code"
parent: "Unidad 4: Análisis de Software"
nav_order: 2
permalink: /Unidad-Analisis-VSC/
---

# 💻 Análisis de Software en Visual Studio Code
> **Línea de Fundamentos de Ingeniería de Software** | *IS-FUNDAMENTOS*
> Monitoría de **DOPO (Desarrollo Orientado por Objetos)** 🎓

{: .note }
> **Resultados de Aprendizaje:** Al finalizar esta sub-unidad, estarás en capacidad de (1) preparar VS Code para DOPO con la instalación de extensiones y el `settings.json` completo de la **[Guía VS Code Vainilla](../VSCode-Vanila/)**, (2) ejecutar en VS Code los cuatro análisis (SonarLint, PMD, JaCoCo y PIT) aplicando la teoría y el ejemplo de la [Unidad 4 — Página Principal](../Unidad-Analisis/), y (3) cerrar tu proyecto inicial en VS Code con su análisis final.

---

## 🔌 Extensiones Necesarias para esta Unidad

Asegúrate de tener instaladas las siguientes extensiones antes de continuar. Si no las tienes, sigue los pasos de la [Guía VS Code Vainilla](../VSCode-Vanila/):

| Extensión / Herramienta | Propósito en esta Unidad |
| :--- | :--- |
| **Extension Pack for Java** | Compilación, ejecución y gestión del proyecto Java |
| **Java Test Runner** | Ejecución de pruebas JUnit desde VS Code |
| **JaCoCo** | Generación del reporte de cobertura |
| **Coverage Gutters** | Visualización de la cobertura en el editor |
| **PMD** | Análisis estático de calidad del código |
| **SonarLint** | Análisis de diseño en tiempo real |

{: .note }
> **Requisito:** ten instalado el **JDK 21 (LTS)**, la versión del curso; compruébalo con `java -version` y `javac -version`. La guía paso a paso está en la [Unidad 6: Historia y Ecosistema Java](../Unidad-Java/).

---

## 🔬 S3: Los Cuatro Análisis en VS Code

### 🔵 Análisis 1: SonarLint — Análisis de Diseño

SonarLint analiza el código en tiempo real y muestra los problemas directamente en el editor al escribir y guardar, sin necesidad de ejecutar ningún comando adicional.

**Cómo interpretarlo:**
1. Los problemas aparecen subrayados en el editor con distintos colores según severidad.
2. Abre la vista **Problems** con `Ctrl+Shift+M` para ver todos los incidentes agrupados por archivo.
3. Haz clic sobre cualquier incidente para navegar a la línea afectada.
4. El panel inferior de SonarLint describe la regla violada y ofrece ejemplos de corrección.

**Flujo de resolución:**

| Paso | Acción |
| :---: | :--- |
| 1 | Identifica el incidente de mayor severidad en la vista **Problems** |
| 2 | Navega a la línea afectada y lee la descripción de la regla violada |
| 3 | Documenta: *¿Por qué es relevante? ¿Qué principio viola?* |
| 4 | Aplica la corrección y verifica que el subrayado desaparece al guardar |

**Actividad mientras ves el video:** Pausa cuando SonarLint subraye el primer incidente e intenta escribir la corrección antes de ver la solución aplicada.

### 🟠 Análisis 2: PMD — Análisis de Calidad

**Cómo ejecutarlo:**
1. Abre la paleta de comandos con `Ctrl+Shift+P`.
2. Escribe `PMD: Run` y selecciona el archivo o carpeta a analizar.
3. Los resultados aparecen en la vista **Problems** (`Ctrl+Shift+M`), clasificados por severidad.

**Flujo de resolución:**

| Paso | Acción |
| :---: | :--- |
| 1 | Ordena los problemas por severidad (mayor a menor) |
| 2 | Selecciona el incidente más relevante |
| 3 | Documenta: *¿Por qué es relevante? ¿Qué principio viola?* |
| 4 | Aplica la corrección en el código fuente |
| 5 | Re-ejecuta PMD y confirma que el incidente desapareció |

**Actividad mientras ves el video:** Antes de ver la solución, escribe en papel tu propuesta de corrección para el incidente de mayor severidad que aparezca en pantalla.

### 🟢 Análisis 3: JaCoCo + Coverage Gutters — Pruebas de Cobertura

JaCoCo en VS Code requiere dos pasos: generar el reporte ejecutando las pruebas y luego visualizarlo con Coverage Gutters.

**Cómo ejecutarlo:**
1. Asegúrate de que tu `pom.xml` incluya el plugin `jacoco-maven-plugin` (bloque de abajo, dentro de `<build><plugins>...</plugins></build>`).
2. Ejecuta `mvn test` en la terminal integrada (`` Ctrl+` ``). JaCoCo genera el reporte `target/site/jacoco/jacoco.xml`.

```xml
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.12</version>
  <executions>
    <execution>
      <goals><goal>prepare-agent</goal></goals>
    </execution>
    <execution>
      <id>report</id>
      <phase>test</phase>
      <goals><goal>report</goal></goals>
    </execution>
  </executions>
</plugin>
```

3. Abre la paleta de comandos (`Ctrl+Shift+P`) → `Coverage Gutters: Display Coverage`.
4. El editor coloreará las líneas:

| Color | Significado |
| :---: | :--- |
| 🟢 Verde | Línea ejecutada por las pruebas |
| 🔴 Rojo | Línea **no** ejecutada — cobertura pendiente |

{: .highlight }
> Si Coverage Gutters no encuentra el reporte automáticamente, verifica en sus ajustes que `Coverage Gutters: Coverage Base Dir` apunte a la carpeta donde se generó el `jacoco.xml`.

**Flujo de resolución:**
1. Identifica el método con más líneas en rojo.
2. Diseña el caso de prueba faltante con la nomenclatura `shouldXWhenY`.
3. Agrega la prueba, re-ejecuta y verifica que la línea cambia a verde.

**Actividad mientras ves el video:** Cuando aparezca la cobertura en pantalla, identifica las líneas rojas antes de que el monitor las señale y escribe el caso de prueba que las cubriría.

### 🔴 Análisis 4: PIT — Pruebas de Mutación

PIT en VS Code se ejecuta como herramienta externa mediante Maven, ya que no existe un plugin nativo equivalente a Pitclipse.

**Cómo configurarlo:** Agrega el plugin PIT en tu archivo `pom.xml`:

```xml
<plugin>
    <groupId>org.pitest</groupId>
    <artifactId>pitest-maven</artifactId>
    <version>1.15.0</version>
    <configuration>
        <targetClasses>
            <param>com.tupackage.*</param>
        </targetClasses>
        <targetTests>
            <param>com.tupackage.*Test</param>
        </targetTests>
    </configuration>
</plugin>
```

**Cómo ejecutarlo:**
1. Abre la terminal integrada con `Ctrl+\``.
2. Ejecuta: `mvn pitest:mutationCoverage`
3. PIT genera un reporte HTML en `target/pit-reports/`. Abre `index.html` en el navegador.

**Cómo interpretar el reporte:**

| Indicador | Color | Significado |
| :--- | :---: | :--- |
| **Killed** | 🟢 Verde | Mutante detectado — prueba eficaz |
| **Survived** | 🔴 Rojo | Mutante no detectado — prueba débil |
| **No coverage** | ⚪ Gris | Línea sin ninguna prueba asociada |

**Flujo de resolución:**
1. Identifica los mutantes **Survived** (rojo) en el reporte HTML.
2. Para cada uno, determina: ¿qué cambio exacto hizo PIT en tu código?
3. Diseña una prueba que falle cuando ese cambio esté presente.
4. Re-ejecuta PIT y verifica que el Mutation Score mejoró.

**Actividad mientras ves el video:** Cuando aparezca un mutante superviviente, pausa el video y escribe la prueba que lo eliminaría antes de ver la solución.

---

## 🖼️ Material de Apoyo Visual

{: .highlight }
> 🚀 **Diapositivas de la Unidad:** [Presentación Interactiva - Análisis en VS Code](https://fis-eci.github.io/software-foundations-eci-slides/Analisis-VSC-presentation.html#1)

---

## 🎥 Práctica Guiada: Análisis Completo en VS Code

### 🔬 Los Cuatro Análisis en Acción sobre `CuentaBancaria`
¿Cómo ejecutar SonarLint, PMD, JaCoCo y PIT sobre tu proyecto Java en VS Code? En este tutorial ejecutamos el ciclo completo de análisis y resolvemos los incidentes encontrados.

* **Caso de estudio:** Clase `CuentaBancaria` con incidentes reales de los cuatro análisis.
* **Conceptos aplicados:** Lectura de reportes, selección y justificación de incidentes, solución y análisis comparativo final.

📺 **Ver el Video:** [Análisis de Software en VS Code: SonarLint, PMD, JaCoCo y PIT en Acción](https://youtu.be/N29OODjHMUE)

---

## 📋 S4: Práctica — Cierre del Proyecto Inicial en VS Code

### Paso 1: Abrir el Proyecto en VS Code

1. `File → Open Folder` → selecciona la carpeta raíz de tu proyecto.
2. VS Code detectará automáticamente el proyecto Java con **Extension Pack for Java** instalado.
3. Verifica que no haya errores en la vista **Problems** (`Ctrl+Shift+M`).
4. Confirma el JDK 21 con el comando **Java: Configure Java Runtime** (`Ctrl+Shift+P`). Si tu proyecto usa Maven, fija la versión en el `pom.xml`, dentro de `<properties>`:

```xml
<maven.compiler.release>21</maven.compiler.release>
```

{: .important }
> Si VS Code no detecta el proyecto, asegúrate de que la carpeta raíz contenga los archivos `.java` o la estructura de paquetes (`src/com/tupackage/`). El Extension Pack for Java necesita ver la estructura de carpetas para construir el proyecto.

### Paso 2: Compilación, Documentación y Ejecución

| Acción | Cómo hacerlo en VS Code |
| :--- | :--- |
| **Compilar** | Automático al guardar (con `java.autobuild.enabled: true`) |
| **Documentar** | Terminal integrada: `javadoc -d docs src/*.java` |
| **Ejecutar** | Clic en `▶ Run` sobre el método `main`, o presiona `F5` |
| **Probar (JUnit)** | Panel de Testing (🧪) → **Run All Tests** |

Si tu proyecto no tiene un método `main`, agrégalo en la clase `Contest` (o equivalente):

```java
public static void main(String[] args) {
    Contest contest = new Contest();
    contest.simular();
}
```

### Paso 3: Ciclo de Análisis para cada Herramienta

Para cada uno de los cuatro análisis, sigue el protocolo de cinco etapas:

| Etapa | Actividad |
| :--- | :--- |
| **(i) Análisis inicial** | Ejecuta la herramienta y registra la lista completa de incidentes |
| **(ii) Interpretación** | Lee cada incidente y clasifícalo por prioridad o impacto |
| **(iii) Selección** | Elige el incidente más relevante y justifica tu elección por escrito |
| **(iv) Solución** | Aplica la corrección y documenta el razonamiento detrás de ella |
| **(v) Análisis final** | Re-ejecuta la herramienta y compara el estado inicial vs. el final |

{: .highlight }
> **Entregable esperado:** Para cada análisis, documenta: tabla de incidentes inicial, incidente seleccionado con justificación, código antes y después de la corrección, y tabla de incidentes final.

---

## 📚 Verificación y Recursos Adicionales

{: .warning }
> **Pregunta de Verificación:** Tienes la configuración Vainilla activa pero VS Code sigue mostrando sugerencias de métodos Java. ¿Qué ajuste en `settings.json` es específico para Java y va más allá de la configuración general del editor? ¿Por qué existe una configuración separada para Java y no basta con desactivar `editor.quickSuggestions`?

**Ejercicio práctico:** Abre tu `settings.json` y escribe las claves exactas que desactivan las sugerencias de Java sin detener la compilación automática.

<details markdown="1">
<summary>Ver la respuesta esperada (intenta primero)</summary>

```json
{
    "editor.quickSuggestions": false,
    "java.completion.enabled": false,
    "java.autobuild.enabled": true
}
```

`editor.quickSuggestions` controla el editor en general, pero las sugerencias de métodos de Java las genera el servidor de lenguaje de la extensión de Java, que tiene su propia clave: `java.completion.enabled`. `java.autobuild.enabled` sigue en `true` para que el proyecto compile al guardar.

</details>


**Recursos:**
* 💻 [Guía VS Code Vainilla — Configuración completa](../VSCode-Vanila/)
* 📘 [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
* 📘 [Coverage Gutters](https://marketplace.visualstudio.com/items?itemName=ryanluker.vscode-coverage-gutters)
* 📘 [PMD para VS Code](https://marketplace.visualstudio.com/items?itemName=chuckjonas.apex-pmd)
* 📘 [PIT Mutation Testing](https://pitest.org/)
* 📘 [JaCoCo — Java Code Coverage](https://www.jacoco.org/)
