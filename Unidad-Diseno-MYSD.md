---
layout: default
title: "Diseño con Astah · MYSD"
parent: "Unidad 5: Diseño con Astah"
nav_order: 1
permalink: /Unidad-Diseno-MYSD/
---

# 🗄️ Diseño con Astah · MYSD
> **Línea de Fundamentos de Ingeniería de Software** | *IS-FUNDAMENTOS*
> Monitoría de **Modelos y Servicios de Datos (MYSD)** 🎓

{: .note }
> **Resultados de Aprendizaje:** Al finalizar esta sub-unidad, estarás en capacidad de diseñar con Astah la base de datos del caso **Empresa comercializadora** siguiendo el ciclo de vida **iterativo + incremental** de MYSD, donde los **ciclos son áreas de negocio** y dentro de cada ciclo el desarrollo es **por grandes conceptos**: del diseño conceptual (conceptos, funciones y consultas) al lógico (Modelo Mini) y al físico (datos, componentes y seguridad).

---

## 🏗️ Estructura de diseño

| Nivel | Artefactos |
| :--- | :--- |
| **Diseño conceptual · General** | Conceptos · Consultas gerenciales |
| **Diseño conceptual · Extendido** | Conceptos · Funciones · Consultas operativas |
| **Diseño lógico** | Modelo Mini |
| **Diseño físico** | Datos · Componentes · Actores |

### 📁 Esquema Astah (requisito de entrega)

```text
EmpresaComercializadora.asta
├── ◈ 0. General                      (modelo)
│   ├── Conceptos                     (solo los conceptos, color por gran concepto)
│   └── ConsultasGerenciales          (casos de uso con su historia de usuario)
├── ◈ 1. Ciclo Ventas                 (modelo, uno por ciclo)
│   ├── ◈ 1. Conceptual
│   │   ├── Conceptos                 (diagrama de clases extendido)
│   │   ├── Funciones                 (casos de uso por actor y tabla)
│   │   └── ConsultasOperativas       (casos de uso con su historia de usuario)
│   ├── ◈ 2. Logico
│   │   ├── Bosquejo lógico           (tablas sobre el modelo conceptual)
│   │   └── Modelo Mini               (Tabla (cols): PK rojo, UK azul punteado, FK verde, ! nulo)
│   └── ◈ 3. Fisico
│       ├── Datos                     (TABLE, PK/FK/UNIQUE/NULLABLE/CHECK, TRIGGER, vistas, índices)
│       ├── Componentes               (paquetes PC_ por gran concepto)
│       └── Seguridad                 (paquetes PA_ por actor)
├── 📦 Actores                        (actores de las funciones)
├── 📦 Casos de uso                   (funciones)
├── 📦 Conceptos                      (clases del modelo conceptual)
├── 📦 Tipos                          (dominios: TipoId, Cadena(20), Moneda…)
└── 📦 xSQL
    ├── 📦 Paquetes                   (PC_ y PA_ en PL/SQL)
    ├── 📦 Tablas                     (tablas, vistas e índices)
    └── 📦 Tipos                      (CHAR, NUMBER, VARCHAR…)
```

{: .note }
> Los **modelos** (◈) agrupan los diagramas por ciclo y nivel de diseño; los **paquetes** (📦) guardan los elementos, que los diagramas solo muestran. Así un mismo concepto aparece en varios diagramas sin duplicarse. Cada consulta (caso de uso) lleva en su **definición** la historia de usuario: `COMO … QUIERO … PARA PODER …` y el `Detalle: [tabla.columna, …]` con los valores de la consulta SQL.

---

## 1️⃣ Presentación del caso

Las empresas comercializadoras son organizaciones dedicadas a la **compra de productos a proveedores** para su posterior **venta a clientes finales**, actuando como intermediarias con el objetivo de satisfacer las necesidades del mercado; además, pueden complementar esta actividad mediante la **oferta de servicios asociados**.

## 2️⃣ Diseño general

### Conceptos

![Diseño conceptual general]({{ '/assets/diagramas/mysd-conceptos-general.svg' | relative_url }})

El diseño general solo identifica los **grandes conceptos (GC)** y sus relaciones; los atributos llegan en el diseño extendido.

### Consultas gerenciales

![Consultas gerenciales]({{ '/assets/diagramas/mysd-consultas-gerenciales.svg' | relative_url }})

| Ciclo | Historia de usuario |
| :--- | :--- |
| Ventas | **COMO** Gerente de ventas **QUIERO** consultar el detalle de información de todos los bienes **PARA PODER** determinar incrementos de precio para el año entrante. *(Código, nombre, precio de venta, precio de compra y utilidad esperada, de mayor a menor utilidad.)* |
| Ventas | **COMO** Gerente de ventas **QUIERO** consultar el total vendido en cada mes **PARA PODER** evaluar el desempeño comercial y planear las metas de venta. *(Mes, número de facturas y total vendido.)* |
| Ventas | **COMO** Gerente de ventas **QUIERO** consultar los bienes que más se venden **PARA PODER** decidir qué bienes promocionar y de cuáles mantener más existencias. *(Código, nombre, unidades vendidas y total vendido.)* |
| Ventas | **COMO** Gerente de ventas **QUIERO** consultar los clientes que más compran **PARA PODER** ofrecerles beneficios y fidelizarlos. *(Identificación, nombre, número de compras y total comprado.)* |
| Ventas | **COMO** Gerente de ventas **QUIERO** consultar los clientes que más clientes nuevos han recomendado **PARA PODER** reconocer a quienes atraen nuevos clientes. *(Identificación, nombre y número de recomendados.)* |
| Ventas | **COMO** Gerente de ventas **QUIERO** consultar los productos con menos existencias y sus reemplazos **PARA PODER** anticipar las compras a los proveedores. *(Código, nombre, existencias, precio de compra y número de reemplazos.)* |
| Compras *(propuesta)* | **COMO** Gerente de compras **QUIERO** consultar los proveedores con mayor valor comprado **PARA PODER** negociar mejores condiciones. |

## 3️⃣ División por ciclos

| Ciclo | Área de negocio | Grandes conceptos (en orden) | Funciones |
| :--- | :--- | :--- | :--- |
| **1** | Ventas | Clientes → Bienes → Facturas | Mantener Cliente, Mantener Bien, Registrar Factura |
| **2** | Compras | Proveedores → Compras (reutiliza Bienes) | Mantener Proveedor, Registrar Compra |

{: .highlight }
> Facturas se diseña al final del ciclo 1 porque depende de Clientes y de Bienes. Cada ciclo recorre de nuevo el diseño extendido, lógico y físico, solo para su área.

---

## 4️⃣ Diseño detallado · Ciclo 1 Ventas

### Diseño conceptual extendido · Conceptos

![Conceptos del ciclo Ventas]({{ '/assets/diagramas/mysd-conceptos-ventas.svg' | relative_url }})

* `«I»` identificador, `«U»` único, `/` atributo derivado, `[0..1]` opcional, `[1..*]` multivaluado.
* `Factura ◆— LineaFactura`: composición, una línea no existe sin su factura.
* Herencia **exclusiva y completa**: todo bien es producto o servicio, nunca ambos.
* `Utiliza` es una clase de asociación: cuántas `unidades` de un producto usa un servicio.

### Funciones

![Diagrama de funciones]({{ '/assets/diagramas/mysd-funciones.svg' | relative_url }})

Cada función guarda en su definición las tablas que mantiene; los colores son los de su gran concepto: 🟢 **Bienes**, 🔵 **Clientes**, 🟠 **Facturas**.

### Consultas operativas

![Consultas operativas]({{ '/assets/diagramas/mysd-consultas-operativas.svg' | relative_url }})

> **COMO** Vendedor **QUIERO** consultar la información completa de un servicio **PARA PODER** definir el monto de un descuento especial.
> Para el servicio definido (CSERVICIO): costo de mano de obra, costo de productos, costo total, precio de venta y utilidad esperada.

| Actor | Historia de usuario |
| :--- | :--- |
| Vendedor | **COMO** Vendedor **QUIERO** consultar las facturas de un cliente **PARA PODER** atender sus reclamos y verificar sus compras. |
| Vendedor | **COMO** Vendedor **QUIERO** consultar el detalle de una factura **PARA PODER** explicarle al cliente cada uno de los cobros. |
| Vendedor | **COMO** Vendedor **QUIERO** consultar los productos que pueden reemplazar a un producto **PARA PODER** ofrecer una alternativa cuando no hay existencias. |
| Cliente | **COMO** Cliente **QUIERO** consultar mis facturas con sus bienes **PARA PODER** llevar el control de lo que he comprado. |

### Diseño lógico · Bosquejo

![Bosquejo del diseño lógico]({{ '/assets/diagramas/mysd-bosquejo-logico.svg' | relative_url }})

{: .important }
> **Se necesitan 9 tablas:** Clientes, Telefonos, Bienes, Productos, Servicios, Utilizaciones, Reemplazos, Facturas y LineasFactura. Las relaciones *Recomienda*, *EsDueño* y *EsDe* se guardan como claves foráneas; *Utiliza* y *PuedeReemplazar* (muchos a muchos) tienen tabla propia; la herencia usa tres tablas.

### Diseño lógico · Modelo Mini

![Modelo Mini]({{ '/assets/diagramas/mysd-modelo-mini.svg' | relative_url }})

Colores por gran concepto: 🔵 **Clientes** (Clientes, Telefonos) · 🟢 **Bienes** (Bienes, Productos, Servicios, Utilizaciones, Reemplazos) · 🟠 **Facturas** (Facturas, LineasFactura).

Notación: `Tabla (columnas)`; la **PK** va subrayada en rojo, la **UK** subrayada en azul punteado, `!` marca la columna que admite nulos y cada **FK** es una línea verde desde la tabla que la tiene hacia la tabla referenciada.

### Diseño físico · Datos

![Diseño físico de datos]({{ '/assets/diagramas/mysd-datos.svg' | relative_url }})

* Estereotipos de tabla `«TABLE»` y `«ASSOCIATIVE_TABLE»`; de columna `«PK»`, `«FK»`, `«UNIQUE»`, `«NULLABLE»` y `«CHECK»`, con las restricciones `{key = PK, order = n}` y `{key = FK, table = Tabla}`.
* Los disparadores son operaciones `«TRIGGER»` con su evento `{event = before insert}`; los índices `«Index»` y las vistas `«View»` dependen de sus tablas.

```sql
-- Tablas
CREATE TABLE Clientes(
  tid CHAR(2) NOT NULL, nid NUMBER(15) NOT NULL, nombre VARCHAR(20) NOT NULL,
  correo VARCHAR(10), tidRecomienda CHAR(2), nidRecomienda NUMBER(15));
CREATE TABLE Telefonos(
  tid CHAR(2) NOT NULL, nid NUMBER(15) NOT NULL, telefono VARCHAR(10) NOT NULL);
CREATE TABLE Bienes(
  codigo VARCHAR(5) NOT NULL, nombre VARCHAR(10) NOT NULL, precioVenta NUMBER(10,2) NOT NULL);
CREATE TABLE Productos(
  codigo VARCHAR(5) NOT NULL, existencias NUMBER(5) NOT NULL, precioCompra NUMBER(10,2) NOT NULL);
CREATE TABLE Servicios(
  codigo VARCHAR(5) NOT NULL, manoDeObra NUMBER(10,2) NOT NULL);
CREATE TABLE Utilizaciones(
  servicio VARCHAR(5) NOT NULL, producto VARCHAR(5) NOT NULL, unidades NUMBER(5) NOT NULL);
CREATE TABLE Reemplazos(
  producto VARCHAR(5) NOT NULL, reemplazo VARCHAR(5) NOT NULL);
CREATE TABLE Facturas(
  numero NUMBER(9) NOT NULL, fecha DATE NOT NULL, total NUMBER(10,2) NOT NULL,
  tidCliente CHAR(2) NOT NULL, nidCliente NUMBER(15) NOT NULL);
CREATE TABLE LineasFactura(
  factura NUMBER(9) NOT NULL, bien VARCHAR(5) NOT NULL,
  cantidad NUMBER(5) NOT NULL, precioVenta NUMBER(10,2) NOT NULL);

-- Claves primarias
ALTER TABLE Clientes      ADD CONSTRAINT PK_CLIENTES      PRIMARY KEY(tid, nid);
ALTER TABLE Telefonos     ADD CONSTRAINT PK_TELEFONOS     PRIMARY KEY(tid, nid, telefono);
ALTER TABLE Bienes        ADD CONSTRAINT PK_BIENES        PRIMARY KEY(codigo);
ALTER TABLE Productos     ADD CONSTRAINT PK_PRODUCTOS     PRIMARY KEY(codigo);
ALTER TABLE Servicios     ADD CONSTRAINT PK_SERVICIOS     PRIMARY KEY(codigo);
ALTER TABLE Utilizaciones ADD CONSTRAINT PK_UTILIZACIONES PRIMARY KEY(servicio, producto);
ALTER TABLE Reemplazos    ADD CONSTRAINT PK_REEMPLAZOS    PRIMARY KEY(producto, reemplazo);
ALTER TABLE Facturas      ADD CONSTRAINT PK_FACTURAS      PRIMARY KEY(numero);
ALTER TABLE LineasFactura ADD CONSTRAINT PK_LINEASFACTURA PRIMARY KEY(factura, bien);

-- Claves únicas
ALTER TABLE Clientes ADD CONSTRAINT UK_CLIENTES_CORREO UNIQUE(correo);

-- Claves foráneas
ALTER TABLE Clientes ADD CONSTRAINT FK_CLIENTES_RECOMIENDA
  FOREIGN KEY(tidRecomienda, nidRecomienda) REFERENCES Clientes(tid, nid);
ALTER TABLE Telefonos ADD CONSTRAINT FK_TELEFONOS_CLIENTES
  FOREIGN KEY(tid, nid) REFERENCES Clientes(tid, nid);
ALTER TABLE Productos ADD CONSTRAINT FK_PRODUCTOS_BIENES
  FOREIGN KEY(codigo) REFERENCES Bienes(codigo);
ALTER TABLE Servicios ADD CONSTRAINT FK_SERVICIOS_BIENES
  FOREIGN KEY(codigo) REFERENCES Bienes(codigo);
ALTER TABLE Utilizaciones ADD CONSTRAINT FK_UTILIZACIONES_SERVICIOS
  FOREIGN KEY(servicio) REFERENCES Servicios(codigo);
ALTER TABLE Utilizaciones ADD CONSTRAINT FK_UTILIZACIONES_PRODUCTOS
  FOREIGN KEY(producto) REFERENCES Productos(codigo);
ALTER TABLE Reemplazos ADD CONSTRAINT FK_REEMPLAZOS_PRODUCTO
  FOREIGN KEY(producto) REFERENCES Productos(codigo);
ALTER TABLE Reemplazos ADD CONSTRAINT FK_REEMPLAZOS_REEMPLAZO
  FOREIGN KEY(reemplazo) REFERENCES Productos(codigo);
ALTER TABLE Facturas ADD CONSTRAINT FK_FACTURAS_CLIENTES
  FOREIGN KEY(tidCliente, nidCliente) REFERENCES Clientes(tid, nid);
ALTER TABLE LineasFactura ADD CONSTRAINT FK_LINEASFACTURA_FACTURAS
  FOREIGN KEY(factura) REFERENCES Facturas(numero);
ALTER TABLE LineasFactura ADD CONSTRAINT FK_LINEASFACTURA_BIENES
  FOREIGN KEY(bien) REFERENCES Bienes(codigo);

-- Ejemplo de restricción declarativa: Moneda positiva con decimales 00, 25 o 50
ALTER TABLE Bienes ADD CONSTRAINT CK_BIENES_PRECIO
  CHECK (precioVenta > 0 AND MOD(precioVenta, 1) IN (0, 0.25, 0.5));
```

### Diseño físico · Componentes y actores

![Componentes y actores]({{ '/assets/diagramas/mysd-componentes-actores.svg' | relative_url }})

![Componentes]({{ '/assets/diagramas/mysd-componentes.svg' | relative_url }})

![Seguridad]({{ '/assets/diagramas/mysd-seguridad.svg' | relative_url }})

* **Componentes `PC_`:** un paquete PL/SQL por gran concepto con operaciones `ad_` (adicionar), `mo_` (modificar), `el_` (eliminar) y `co_` (consultar).
* **Actores `PA_`:** un paquete por actor que expone solo lo que ese usuario puede hacer; se otorga a su rol con `GRANT EXECUTE ON PA_GERENTE_VENTAS TO GERENTE_VENTAS;`.

### Consultas implementadas

```sql
-- Operativa · Vendedor: información completa de un servicio
SELECT s.codigo, b.nombre,
       s.manoDeObra AS costoManoDeObra,
       NVL(SUM(u.unidades * p.precioCompra), 0) AS costoProductos,
       s.manoDeObra + NVL(SUM(u.unidades * p.precioCompra), 0) AS costoTotal,
       b.precioVenta,
       b.precioVenta - s.manoDeObra - NVL(SUM(u.unidades * p.precioCompra), 0) AS utilidad
FROM Servicios s
  JOIN Bienes b ON b.codigo = s.codigo
  LEFT JOIN Utilizaciones u ON u.servicio = s.codigo
  LEFT JOIN Productos p ON p.codigo = u.producto
WHERE s.codigo = 'CSERVICIO'
GROUP BY s.codigo, b.nombre, s.manoDeObra, b.precioVenta;

-- Gerencial · Gerente de ventas: detalle de todos los bienes
SELECT b.codigo, b.nombre, b.precioVenta,
       NVL(p.precioCompra, sv.costo) AS precioCompra,
       b.precioVenta - NVL(p.precioCompra, sv.costo) AS utilidad
FROM Bienes b
  LEFT JOIN Productos p ON p.codigo = b.codigo
  LEFT JOIN (SELECT s.codigo,
                    s.manoDeObra + NVL(SUM(u.unidades * pr.precioCompra), 0) AS costo
             FROM Servicios s
               LEFT JOIN Utilizaciones u ON u.servicio = s.codigo
               LEFT JOIN Productos pr ON pr.codigo = u.producto
             GROUP BY s.codigo, s.manoDeObra) sv
    ON sv.codigo = b.codigo
ORDER BY utilidad DESC;
```

{: .note }
> Para los servicios, el "precio de compra" de la consulta gerencial es su **costo**: mano de obra más el costo de los productos que utiliza.

---

## 🖼️ Material de Apoyo Visual

Recorre el diseño completo de la empresa comercializadora con las diapositivas interactivas y contrasta tu trabajo con el proyecto de referencia:

{: .highlight }
> 🚀 **Diapositivas de la Unidad:** [Presentación Interactiva - Diseño con Astah MYSD](https://fis-eci.github.io/software-foundations-eci-slides/DisenoMYSD-presentation.html#1)
>
> 📐 **Proyecto Astah de referencia:** [MYSD-Empresa-Comercializadora.asta]({{ '/assets/astah/MYSD-Empresa-Comercializadora.asta' | relative_url }}) — los 10 diagramas del diseño (conceptos y consultas gerenciales; conceptos, funciones y consultas operativas; bosquejo lógico y Modelo Mini; datos, componentes y seguridad) listos para abrir en Astah y contrastar con tu diseño.

---

## ✅ Lista de entrega del ciclo

* [ ] Modelos `0. General` y `1. Ciclo Ventas` (`1. Conceptual`, `2. Logico`, `3. Fisico`); elementos en `Actores`, `Casos de uso`, `Conceptos`, `Tipos` y `xSQL`.
* [ ] Conceptos con tipos, estereotipos `«I»` `«U»`, derivados y multiplicidades.
* [ ] Funciones con todos los actores; consultas como historias de usuario.
* [ ] Modelo Mini con PK, UK y FK, coloreado por gran concepto.
* [ ] Datos, componentes `PC_` y actores `PA_` coherentes con las funciones.
* [ ] Todo nombrado igual en el diagrama, en el SQL y en la documentación.

---

## 📚 Verificación y Recursos Adicionales

{: .warning }
> **Pregunta de Verificación:** La relación *PuedeReemplazar* es de muchos a muchos entre productos. ¿Por qué necesita su propia tabla `Reemplazos` con dos claves foráneas hacia `Productos`, y qué restricción `CHECK` evita que un producto se registre como reemplazo de sí mismo?

**Ejercicio práctico:** Escribe la tabla `Reemplazos` completa con su clave primaria, sus dos claves foráneas y la restricción que impide que un producto sea su propio reemplazo.

<details markdown="1">
<summary>Ver la respuesta esperada (intenta primero)</summary>

Una relación muchos a muchos no cabe como columna en `Productos` (un producto tiene varios reemplazos y es reemplazo de varios), así que necesita una tabla asociativa con una fila por pareja:

```sql
CREATE TABLE Reemplazos(
  producto  VARCHAR(5) NOT NULL,
  reemplazo VARCHAR(5) NOT NULL);
ALTER TABLE Reemplazos ADD CONSTRAINT PK_REEMPLAZOS PRIMARY KEY(producto, reemplazo);
ALTER TABLE Reemplazos ADD CONSTRAINT FK_REEMPLAZOS_PRODUCTO
  FOREIGN KEY(producto) REFERENCES Productos(codigo);
ALTER TABLE Reemplazos ADD CONSTRAINT FK_REEMPLAZOS_REEMPLAZO
  FOREIGN KEY(reemplazo) REFERENCES Productos(codigo);
ALTER TABLE Reemplazos ADD CONSTRAINT CK_REEMPLAZOS_DISTINTOS
  CHECK (producto <> reemplazo);
```

</details>


**Recursos de referencia:**
* 🧰 [Astah — sitio oficial y descargas](https://astah.net/)
* 📘 [Astah — guía de usuario](https://astah.net/support/astah-pro/user-guide/)
* 📗 [Oracle Database — SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/21/sqlrf/)
