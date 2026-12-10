---
layout: default
title: "Diseño con Astah · DOPO"
parent: "Unidad 5: Diseño con Astah"
nav_order: 2
permalink: /Unidad-Diseno-DOPO/
---

# ☕ Diseño con Astah · DOPO
> **Línea de Fundamentos de Ingeniería de Software** | *IS-FUNDAMENTOS*
> Monitoría de **DOPO (Desarrollo Orientado por Objetos)** 🎓

{: .note }
> **Resultados de Aprendizaje:** Al finalizar esta sub-unidad, estarás en capacidad de diseñar con Astah el caso **Batalla N** (batalla naval) siguiendo el ciclo de vida **iterativo + incremental** de DOPO, donde los **ciclos son versiones del sistema** y dentro de cada ciclo el desarrollo es **por comportamiento**: método → diagrama de clases → diagrama de secuencia → código.

---

## 🏗️ Estructura de diseño

| Artefacto | Propósito |
| :--- | :--- |
| **Package Diagram** | Capas del sistema: `presentation` depende de `domain`, nunca al revés. |
| **Presentation · Class Diagram** | La interfaz gráfica y a quién del dominio le pide los datos. |
| **Domain · Class Diagram** | La estructura: clases, atributos, operaciones y asociaciones. |
| **Domain · Sequence Diagram** | El comportamiento de cada método nuevo. |

### 📁 Esquema Astah (requisito de entrega)

```text
BatallaN.asta
├── Package Diagram                   (presentation → domain)
├── 📦 presentation
│   └── Class Diagram                 (BatallaNavalGUI · PanelTablero)
├── 📦 domain
│   ├── Class Diagram                 (versión actual del dominio)
│   ├── BatallaNavalException         (constantes con los mensajes de error)
│   ├── Flota                         (cada secuencia cuelga de su operación)
│   │   ├── numeroMaquinas()          › Flota.numeroMaquinas
│   │   ├── suficientesMarinos()      › Flota.suficientesMarinos
│   │   ├── alias()                   › Flota.alias
│   │   ├── disponibilidadEnPortaaviones() › Flota.disponibilidadEnPortaaviones
│   │   ├── muevase()                 › Flota.muevase
│   │   ├── seranDestruidas()         › Flota.seranDestruidas
│   │   ├── esBuenAtaque()            › Flota.esBuenAtaque
│   │   ├── enAire()                  › Flota.enAire
│   │   └── problemaEnAire()          › Flota.problemaEnAire
│   └── Barco
│       └── esta()                    › Barco.esta
├── 📦 Casos de uso                   (actor Jugador; historia "Como jugador, quiero…, para poder…")
│   └── Casos de uso                  (coloreados por ciclo)
├── 📦 versiones                      (historia del diseño)
│   ├── 📦 v1   Class Diagram · Memory Map (Ciclo 1)
│   ├── 📦 v2   Class Diagram
│   └── 📦 v3   Class Diagram
└── 📦 Tipos                          (java.lang, java.util, javax.swing, java.awt)
```

> **Diagramas de secuencia.** Cada uno arranca en el actor `jugador : Jugador` y se despliega desde su línea de vida con numeración anidada (`1`, `1.1`, `1.1.1`…). La nota roja **L,P,A** indica qué excepciones **L**anza, **P**ropaga o **A**tiende el método; el lanzamiento se dibuja como un `«create»` de `e : BatallaNavalException(CONSTANTE)` dentro de su `opt`.

---

## 1️⃣ Presentación del caso

En el juego batalla naval una serie de **flotas** compiten entre sí para tomar el control del **tablero**. Estas flotas se componen de **barcos, portaaviones, aviones y marinos**. De la totalidad de los marinos disponibles en la flota, sólo los que están en turno están asignados a una de estas máquinas. Cada máquina tiene una **ubicación** determinada por su longitud y latitud. En una ubicación pueden estar muchas naves. *(Todos los contenedores son `ArrayList`.)*

## 2️⃣ Diseño general

### Package Diagram y presentación

![Diagrama de paquetes]({{ '/assets/diagramas/dopo-paquetes.svg' | relative_url }})

![Diagrama de clases de presentación]({{ '/assets/diagramas/dopo-presentacion.svg' | relative_url }})

### Dominio · versión inicial

![Diagrama de clases inicial]({{ '/assets/diagramas/dopo-dominio-v1.svg' | relative_url }})

* Una flecha indica **navegabilidad**: la clase de origen conoce a la de destino.
* El rol (`aviones`, `ubicacion`, …) es el nombre del atributo privado en la clase de origen; `*` se implementa con `ArrayList`.
* `piloto 1` y `copiloto 0..1` son dos asociaciones distintas entre `Avion` y `Marino`.
* `Tablero — Flota` es una asociación en ambos sentidos.

## 3️⃣ División por ciclos

| Ciclo | Versión | Comportamiento |
| :--- | :--- | :--- |
| **1** | Estructura | Mapa de memoria, atributos diseñados y nuevos atributos |
| **2** | Gestión de la flota | `numeroMaquinas` (\*), `suficientesMarinos` (\*), `alias` (\*\*), `disponibilidadEnPortaaviones` (\*\*), `muevase` (\*\*) |
| **3** | Ataque en agua | `seranDestruidas` (1\*\*), `esBuenAtaque` (1\*\*\*) |
| **4** | Espacio aéreo | `enAire` (2\*\*), `problemaEnAire` (2\*\*\*) |

{: .highlight }
> Los métodos de un mismo grupo (1 y 2) se resuelven en orden: `esBuenAtaque` reutiliza `seranDestruidas` y `problemaEnAire` reutiliza `enAire`.

### Casos de uso

![Casos de uso]({{ '/assets/diagramas/dopo-casos-uso.svg' | relative_url }})

| Ciclo | Caso de uso · historia de usuario | Método |
| :--- | :--- | :--- |
| 2 | **Consultar el número de máquinas:** Como jugador, quiero consultar cuántas máquinas (portaaviones, barcos y aviones) tiene mi flota, para poder conocer su tamaño antes de planear un ataque. | `numeroMaquinas()` |
| 2 | **Verificar si hay suficientes marinos:** Como jugador, quiero saber si mi flota tiene suficientes marinos para conducir todas sus máquinas (portaaviones 5, barco 4, avión 2), para poder decidir si debo reclutar más antes de combatir. | `suficientesMarinos()` |
| 2 | **Consultar el alias de la flota:** Como jugador, quiero consultar cuántas otras flotas del tablero tienen el mismo nombre que la mía, para poder evitar confusiones entre flotas homónimas. | `alias()` |
| 2 | **Consultar la disponibilidad en portaaviones:** Como jugador, quiero consultar cuántos aviones adicionales se pueden cargar en los portaaviones de mi flota, para poder saber si puedo recibir más aviones. | `disponibilidadEnPortaaviones()` |
| 2 | **Mover los barcos de la flota:** Como jugador, quiero mover todos los barcos de mi flota una distancia en longitud y latitud, para poder reposicionarlos dentro del tablero cuando sea posible. | `muevase(dLon, dLat)` |
| 3 | **Consultar las máquinas que serán destruidas:** Como jugador, quiero consultar qué máquinas de mi flota se verían afectadas por una explosión en agua, para poder anticipar mis bajas. | `seranDestruidas(lon, lat)` |
| 3 | **Verificar si es un buen ataque:** Como jugador, quiero verificar si una ubicación es adecuada para un ataque en agua (destruye enemigos sin causar bajas propias), para poder atacar sin dañar mi flota. | `esBuenAtaque(lon, lat)` |
| 4 | **Consultar los aviones enemigos en el aire:** Como jugador, quiero consultar las placas de los aviones enemigos que están volando, para poder identificar amenazas aéreas. | `enAire()` |
| 4 | **Verificar si hay problema en el aire:** Como jugador, quiero saber si alguno de mis aviones tiene la misma placa que un avión enemigo en el aire, para poder evitar confundirlos. | `problemaEnAire()` |

---

## 4️⃣ Diseño detallado

{: .note }
> El código Java de cada ciclo se escribe y se compila con el **JDK 21 (LTS)**, la versión del curso. Si aún no lo tienes, sigue la guía de instalación de la [Unidad 6](../Unidad-Java/).

### Ciclo 1 · Mapa de memoria

> LA GRAN FLOTA BLANCA tiene un portaaviones (número 100) que lleva dos aviones en misión de ataque (placas HR100 y JB100), piloteados por Henry Reuterdahl y John Charles Roach. Este portaaviones, cuyo capitán es el almirante Sperry, está al 50% de su capacidad. LA GRAN ARMADA DE CASTILLA tiene un barco (número 900) y un avión (placa PEACE). Pedrarias Dávila y Fernando Villamil son marinos de esta flota; Pedrarias está asignado al barco 900 y Fernando está sin asignación.

![Mapa de memoria]({{ '/assets/diagramas/dopo-memoria.svg' | relative_url }})

{: .warning }
> **Observa el avión PEACE:** el diagrama exige `piloto 1`, pero nadie lo pilotea, así que el objeto queda con `piloto = null` y **viola la multiplicidad**. Al diseñar, esa inconsistencia debe resolverse en el modelo (por ejemplo, `piloto 0..1` mientras el avión está en tierra) o en los datos.

### Ciclo 1 · Nuevos atributos

* Un **código** para identificar las flotas: no se puede modificar y todos lo pueden consultar.
* Los **tripulantes mínimos** y los **puntajes** de portaaviones, barco y avión: los puntajes cambian durante el juego, los tripulantes no.
* El **tablero es cuadrado**: longitudes y latitudes en el rango [-100, 100].

![Diagrama de clases versión 1]({{ '/assets/diagramas/dopo-dominio-v2.svg' | relative_url }})

```java
// Flota
private final String codigo;          // se asigna en el constructor
public String getCodigo() { return codigo; }

// Tablero
public static final int MINIMO = -100;
public static final int MAXIMO = 100;

// PortaAviones (Barco: TRIPULANTES = 4, Avion: TRIPULANTES = 2)
public static final int TRIPULANTES = 5;
private static int puntaje;
public static int getPuntaje() { return puntaje; }
public static void setPuntaje(int puntaje) { PortaAviones.puntaje = puntaje; }
```

### Ciclo 2 · Gestión de la flota

![Diagrama de clases versión 2]({{ '/assets/diagramas/dopo-dominio-v3.svg' | relative_url }})

| Método | Diagrama de secuencia |
| :--- | :--- |
| `numeroMaquinas()` | ![numeroMaquinas]({{ '/assets/diagramas/seq-numeroMaquinas.svg' | relative_url }}) |
| `suficientesMarinos()` | ![suficientesMarinos]({{ '/assets/diagramas/seq-suficientesMarinos.svg' | relative_url }}) |
| `alias()` | ![alias]({{ '/assets/diagramas/seq-alias.svg' | relative_url }}) |
| `disponibilidadEnPortaaviones()` | ![disponibilidad]({{ '/assets/diagramas/seq-disponibilidad.svg' | relative_url }}) |
| `muevase(dLon, dLat)` | ![muevase]({{ '/assets/diagramas/seq-muevase.svg' | relative_url }}) |

{: .note }
> Cada diagrama de secuencia arranca en `jugador : Jugador`, numera sus mensajes de forma anidada (`1`, `1.1`, `1.1.1`…) y lleva la nota roja **L,P,A** con las excepciones que el método **L**anza, **P**ropaga o **A**tiende. Las constantes de error viven en `BatallaNavalException` (ver el diagrama de clases final).

```java
// BatallaNavalException
public class BatallaNavalException extends Exception {
    public static final String FLOTA_VACIA = "La flota no tiene máquinas";
    public static final String SIN_TABLERO = "La flota no está en un tablero";
    public static final String SIN_PORTAAVIONES = "La flota no tiene portaaviones";
    public static final String FUERA_DEL_TABLERO = "La nueva posición sale del tablero [-100, 100]";
    public static final String COORDENADAS_INVALIDAS = "Las coordenadas están fuera de [-100, 100]";

    public BatallaNavalException(String message) { super(message); }
}

// Flota
public int numeroMaquinas() {
    return aviones.size() + portaAviones.size() + barcos.size();
}

public boolean suficientesMarinos() throws BatallaNavalException {          // L FLOTA_VACIA
    int nP = portaAviones.size(), nB = barcos.size(), nA = aviones.size();
    if (nP + nB + nA == 0) throw new BatallaNavalException(BatallaNavalException.FLOTA_VACIA);
    int requeridos = nP * PortaAviones.TRIPULANTES
                   + nB * Barco.TRIPULANTES
                   + nA * Avion.TRIPULANTES;
    return marinos.size() >= requeridos;
}

public int alias() throws BatallaNavalException {                         // L SIN_TABLERO
    if (tablero == null) throw new BatallaNavalException(BatallaNavalException.SIN_TABLERO);
    return tablero.flotasLlamadas(nombre) - 1;   // sin contarse a sí misma
}

public int disponibilidadEnPortaaviones() throws BatallaNavalException {  // L SIN_PORTAAVIONES
    if (portaAviones.isEmpty()) throw new BatallaNavalException(BatallaNavalException.SIN_PORTAAVIONES);
    int total = 0;
    for (PortaAviones p : portaAviones) total += p.disponibilidad();
    return total;
}

public void muevase(int dLon, int dLat) {                                  // A FUERA_DEL_TABLERO
    for (Barco b : barcos) {
        try {
            b.muevase(dLon, dLat);
        } catch (BatallaNavalException e) {
            // ese barco no se mueve y la flota sigue con los demás
        }
    }
}

// Tablero
public int flotasLlamadas(String nombre) {
    int n = 0;
    for (Flota otra : flotas) {
        if (otra.getNombre().equals(nombre)) n++;
    }
    return n;
}

// PortaAviones
public int disponibilidad() { return capacidad - aviones.size(); }

// Barco
public void muevase(int dLon, int dLat) throws BatallaNavalException {    // P FUERA_DEL_TABLERO
    ubicacion.muevase(dLon, dLat);
}

// Posicion
public void muevase(int dLon, int dLat) throws BatallaNavalException {    // L FUERA_DEL_TABLERO
    int lon = longitud + dLon, lat = latitud + dLat;
    if (lon < Tablero.MINIMO || lon > Tablero.MAXIMO
            || lat < Tablero.MINIMO || lat > Tablero.MAXIMO) {
        throw new BatallaNavalException(BatallaNavalException.FUERA_DEL_TABLERO);
    }
    longitud = lon;
    latitud = lat;
}
```

{: .note }
> **Decisión de diseño en `muevase`:** cada barco se mueve si su destino queda dentro del tablero. `Posicion` **lanza** `FUERA_DEL_TABLERO`, `Barco` la **propaga** y `Flota` la **atiende**: ese barco no se mueve y la flota sigue con los demás. Si "si es posible" se interpretara como "todos o ninguno", primero habría que verificar todos los destinos y solo después mover.

### Ciclos 3 y 4 · Ataque en agua y espacio aéreo

![Diagrama de clases final]({{ '/assets/diagramas/dopo-dominio-v4.svg' | relative_url }})

| Método | Diagrama de secuencia |
| :--- | :--- |
| `seranDestruidas(lon, lat)` | ![seranDestruidas]({{ '/assets/diagramas/seq-seranDestruidas.svg' | relative_url }}) |
| `esta(lon, lat)` (apoyo) | ![esta]({{ '/assets/diagramas/seq-esta.svg' | relative_url }}) |
| `esBuenAtaque(lon, lat)` | ![esBuenAtaque]({{ '/assets/diagramas/seq-esBuenAtaque.svg' | relative_url }}) |
| `enAire()` | ![enAire]({{ '/assets/diagramas/seq-enAire.svg' | relative_url }}) |
| `problemaEnAire()` | ![problemaEnAire]({{ '/assets/diagramas/seq-problemaEnAire.svg' | relative_url }}) |

```java
// Flota
public ArrayList<Object> seranDestruidas(int lon, int lat) throws BatallaNavalException {  // L COORDENADAS_INVALIDAS
    if (lon < Tablero.MINIMO || lon > Tablero.MAXIMO || lat < Tablero.MINIMO || lat > Tablero.MAXIMO) {
        throw new BatallaNavalException(BatallaNavalException.COORDENADAS_INVALIDAS);
    }
    ArrayList<Object> destruidas = new ArrayList<>();
    for (PortaAviones p : portaAviones) if (p.esta(lon, lat)) destruidas.add(p);
    for (Barco b : barcos) if (b.esta(lon, lat)) destruidas.add(b);
    for (Avion a : aviones) if (!a.isEnAire() && a.esta(lon, lat)) destruidas.add(a);
    return destruidas;
}

public boolean esBuenAtaque(int lon, int lat) throws BatallaNavalException {  // L SIN_TABLERO · P COORDENADAS_INVALIDAS
    if (tablero == null) throw new BatallaNavalException(BatallaNavalException.SIN_TABLERO);
    if (!seranDestruidas(lon, lat).isEmpty()) return false;   // sin bajas propias
    int afectadas = 0;
    for (Flota enemiga : tablero.enemigas(this)) {
        afectadas += enemiga.seranDestruidas(lon, lat).size();
    }
    return afectadas > 0;                                       // destruye enemigos
}

public ArrayList<String> enAire() throws BatallaNavalException {        // L SIN_TABLERO
    if (tablero == null) throw new BatallaNavalException(BatallaNavalException.SIN_TABLERO);
    ArrayList<String> placas = new ArrayList<>();
    for (Flota enemiga : tablero.enemigas(this)) placas.addAll(enemiga.placasEnAire());
    return placas;
}

public ArrayList<String> placasEnAire() {
    ArrayList<String> placas = new ArrayList<>();
    for (Avion a : aviones) if (a.isEnAire()) placas.add(a.getPlaca());
    return placas;
}

public boolean problemaEnAire() throws BatallaNavalException {         // P SIN_TABLERO (de enAire)
    ArrayList<String> enemigos = enAire();
    for (String placa : placasEnAire()) {
        if (enemigos.contains(placa)) return true;
    }
    return false;
}

// Tablero
public ArrayList<Flota> enemigas(Flota flota) {
    ArrayList<Flota> enemigas = new ArrayList<>();
    for (Flota f : flotas) if (f != flota) enemigas.add(f);
    return enemigas;
}

// PortaAviones, Barco y Avion
public boolean esta(int lon, int lat) {
    return ubicacion != null && ubicacion.esta(lon, lat);
}

// Posicion
public boolean esta(int lon, int lat) {
    return longitud == lon && latitud == lat;
}
```

{: .highlight }
> **¿Siguiente versión?** Las tres máquinas repiten `ubicacion` y `esta`. El proyecto `battleShip` propone una superclase `Machine` con la ubicación común: un buen ejercicio es rediseñar los diagramas con herencia.

---

## 🖼️ Material de Apoyo Visual

Recorre el diseño de Batalla N versión por versión con las diapositivas interactivas y contrasta tu trabajo con el proyecto de referencia:

{: .highlight }
> 🚀 **Diapositivas de la Unidad:** [Presentación Interactiva - Diseño con Astah DOPO](https://fis-eci.github.io/software-foundations-eci-slides/DisenoDOPO-presentation.html#1)
>
> 📐 **Proyecto Astah de referencia:** [DOPO-Batalla-Naval.asta]({{ '/assets/astah/DOPO-Batalla-Naval.asta' | relative_url }}) — los 18 diagramas del diseño (paquetes, presentación, dominio y sus tres versiones anteriores, casos de uso, mapa de memoria y 10 diagramas de secuencia) listos para abrir en Astah y contrastar con tu diseño.

---

## ✅ Lista de entrega por versión

* [ ] Package Diagram con `presentation` → `domain`.
* [ ] Class Diagram de presentación y de dominio actualizados a la versión.
* [ ] Un Sequence Diagram por método nuevo, nombrado `Clase.metodo`.
* [ ] Cada mensaje de una secuencia existe como operación en el diagrama de clases.
* [ ] Código Java idéntico al diseño: mismos nombres, tipos y visibilidades, y que compile con el **JDK 21**.
* [ ] Mapa de memoria (diagrama de objetos) del ciclo 1.
* [ ] Casos de uso con su historia de usuario (`Como jugador, quiero…, para poder…`).
* [ ] Cada secuencia arranca en el jugador, con numeración anidada y su nota **L,P,A** de excepciones.

---

## 📚 Verificación y Recursos Adicionales

{: .warning }
> **Pregunta de Verificación:** En `muevase`, `Posicion` lanza `FUERA_DEL_TABLERO`, `Barco` la propaga y `Flota` la atiende. ¿Qué cambiaría en los diagramas de secuencia y en el código si la flota debiera moverse "toda o ninguna", y qué clase tendría que atender la excepción?

**Ejercicio práctico:** Diseña la versión "toda o ninguna" de `Flota.muevase`: escribe el código y di qué clase lanza, cuál propaga y cuál atiende la excepción.

<details markdown="1">
<summary>Ver la respuesta esperada (intenta primero)</summary>

Primero se verifican **todos** los destinos y solo después se mueve; si uno falla, ningún barco se mueve y la excepción llega a la interfaz:

```java
// Flota: P (propaga)
public void muevase(int dLon, int dLat) throws BatallaNavalException {
    for (Barco b : barcos) b.verifiqueMovimiento(dLon, dLat);   // lanza si alguno sale
    for (Barco b : barcos) b.muevase(dLon, dLat);               // ya no puede fallar
}
// Barco: P (propaga)
public void verifiqueMovimiento(int dLon, int dLat) throws BatallaNavalException {
    ubicacion.verifiqueMovimiento(dLon, dLat);
}
```

`Posicion` **lanza** `FUERA_DEL_TABLERO`, `Barco` y `Flota` **propagan** y `BatallaNavalGUI` **atiende** (muestra el mensaje). En los diagramas de secuencia aparecen dos fragmentos `loop`: uno de verificación y otro de movimiento, y la nota L,P,A cambia de acuerdo con ello.

</details>


**Recursos de referencia:**
* 🧰 [Astah — sitio oficial y descargas](https://astah.net/)
* 📘 [Astah — guía de usuario](https://astah.net/support/astah-pro/user-guide/)
* 📗 [Java — excepciones (The Java Tutorials)](https://docs.oracle.com/javase/tutorial/essential/exceptions/)
