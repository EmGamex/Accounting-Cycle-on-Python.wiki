# Sistema Integral de Contabilidad Automatizada (Guatemala)

<div align="center">

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Tests](https://img.shields.io/badge/tests-174%20passed-success.svg)](Exp-Estrategia-Testing-Calidad)
[![Precision](https://img.shields.io/badge/precision-decimal.Decimal-informational.svg)](Exp-Precision-Decimal-Financiera)
[![Jurisdiction](https://img.shields.io/badge/jurisdicción-Guatemala%20(SAT%2FIGSS)-darkblue.svg)](Ref-Legislacion-Tasas-Guatemala)
[![Architecture](https://img.shields.io/badge/framework-Diátaxis-purple.svg)](Home)
[![CLI](https://img.shields.io/badge/UI-Rich%20Terminal-orange.svg)](Ref-Interfaz-Terminal-Reportes)

**Suite contable modular para la gestión, orquestación y auditoría del Ciclo Contable bajo el marco legal y tributario de Guatemala.**

[Comenzar en 15 Minutos](Tutorial-Primer-Ciclo-Contable) • [Ver Catálogo de Cuentas](Ref-Catalogo-Cuentas-NIIF-SAT) • [Código Fuente en GitHub](https://github.com/EmGamex/Accounting-Cycle-on-Python)

</div>

---

## Descripción del Sistema

El sistema ejecuta el **Ciclo Contable Clásico** de forma desatendida y verificable a partir del inventario inicial y hechos económicos diarios. Diseñado con rigor matemático y contable, garantiza integridad absoluta mediante precisión `decimal.Decimal` (sin coma flotante), persistencia estructurada en JSON y visualización interactiva en terminal mediante `rich`.

Cumple con los requisitos del **Código de Comercio de Guatemala (Decreto 2-70)**, normativas del **IGSS**, retenciones de **SAT** y lineamientos para pequeñas y medianas empresas (**NIIF para PYMES**).

---

## Flujo Operativo del Ciclo Contable

```mermaid
flowchart LR
    A["1. Apertura<br/><i>(Balance Inicial)</i>"] -->|Partida #1| D["2. Libro Diario<br/><i>(Partidas 2 Columnas)</i>"]
    P["5. Planilla<br/><i>(Sueldos e IGSS)</i>"] -->|Partida Nómina| D
    O["Operaciones Diarias<br/><i>(Compras/Ventas)</i>"] -->|Asientos Diarios| D

    D -->|"group by cuenta"| M["3. Libro Mayor<br/><i>(T-Gráficas)</i>"]
    M -->|"Sumas y Saldos"| B["4. Balance 4 Cols<br/><i>(Comprobación)</i>"]
    B -->|"Cuentas Reales"| BG["1. Balance Final<br/><i>(Situación Cierre)</i>"]
```

---

## Rutas de Lectura Sugeridas

Selecciona la ruta según tu perfil y objetivo:

| Perfil | Objetivo Principal | Ruta Recomendada |
| :--- | :--- | :--- |
| **Contador / Estudiante CPA** | Aprender a registrar el ciclo, verificar partidas dobles, emitir libros oficiales y liquidar nóminas en Quetzales. | 1. [Tutorial: Primer Ciclo en 15 Min](Tutorial-Primer-Ciclo-Contable)<br/>2. [Guía: Apertura de Empresa](HowTo-Apertura-Empresa)<br/>3. [Guía: Nóminas y Planillas](HowTo-Procesar-Nominas-Planillas)<br/>4. [Guía: Mayor y T-Gráficas](HowTo-Mayorizar-T-Graficas)<br/>5. [Guía: Balances y Cierre](HowTo-Emitir-Balances-Cierre)<br/>6. [Referencia: Legislación y Tasas](Ref-Legislacion-Tasas-Guatemala) |
| **Desarrollador / Ingeniero de Software** | Comprender la arquitectura de software, tipos de datos inmutables, precisión monetaria, pruebas unitarias y extensiones. | 1. [Explicación: Arquitectura Modular](Exp-Arquitectura-Modular-Sistema)<br/>2. [Explicación: Precisión con Decimal](Exp-Precision-Decimal-Financiera)<br/>3. [Explicación: Persistencia y JSON](Exp-Persistencia-JSON-Snapshots)<br/>4. [Referencia: Modelos y Dataclasses](Ref-Modelos-Dataclasses)<br/>5. [Guía: Extender Catálogo](HowTo-Extender-Catalogo-Cuentas)<br/>6. [Explicación: Testing y Calidad (174 Tests)](Exp-Estrategia-Testing-Calidad) |
| **Auditor / Administrador** | Auditar cuadres de balance, verificar deducciones laborales/patronales del IGSS y retenciones fiscales. | 1. [Referencia: Legislación y Tasas](Ref-Legislacion-Tasas-Guatemala)<br/>2. [Explicación: Motor Fiscal de Guatemala](Exp-Motor-Fiscal-Laboral-Guatemala)<br/>3. [Guía: Balances y Cierre](HowTo-Emitir-Balances-Cierre)<br/>4. [Referencia: Catálogo de Cuentas](Ref-Catalogo-Cuentas-NIIF-SAT) |

---

## Explorador por Cuadrantes Diátaxis

```mermaid
flowchart TD
    subgraph OrientacionAprendizaje ["▲ ORIENTADO AL APRENDIZAJE"]
        direction LR
        T["TUTORIALES<br/><i>(Paso a paso)</i><br/>• Primer Ciclo en 15 Min"]
        E["EXPLICACIÓN<br/><i>(Conceptos y arquitectura)</i><br/>• Ciclo Contable y Efecto Dominó<br/>• Precisión Decimal Financiera<br/>• Arquitectura Modular<br/>• Persistencia JSON Snapshots<br/>• Motor Fiscal de Guatemala<br/>• Búsqueda y Normalización<br/>• Estrategia de Testing"]
    end

    subgraph OrientacionInformacion ["▼ ORIENTADO A LA INFORMACIÓN"]
        direction LR
        H["GUÍAS HOW-TO<br/><i>(Tareas puntuales)</i><br/>• Apertura de Empresa<br/>• Nóminas y Planillas<br/>• Partidas de Diario<br/>• Extender Catálogo<br/>• Mayor y T-Gráficas<br/>• Balances y Cierre"]
        R["REFERENCIA<br/><i>(Diccionario técnico y legal)</i><br/>• Catálogo de Cuentas NIIF/SAT<br/>• Modelos y Dataclasses<br/>• Legislación y Tasas Guatemala<br/>• Terminal y Reportes"]
    end

    T <===>|Práctico  ◀─────────▶  Teórico| E
    H <===>|Práctico  ◀─────────▶  Teórico| R
```

### 1. Tutoriales
* [Primer Ciclo en 15 Min](Tutorial-Primer-Ciclo-Contable): Guía de inicio rápido paso a paso desde el inventario de apertura hasta el balance de comprobación.

### 2. Guías Prácticas (How-To)
* [Apertura de Empresa](HowTo-Apertura-Empresa): Inventario inicial, aportaciones y balance de situación inicial.
* [Nóminas y Planillas](HowTo-Procesar-Nominas-Planillas): Cálculo de devengados, IGSS laboral/patronal, retención ISR y emisión de boletas.
* [Partidas de Diario](HowTo-Estructurar-Partidas-Diario): Reglas de registro en dos columnas, glosas y balanceo Debe/Haber.
* [Extender Catálogo](HowTo-Extender-Catalogo-Cuentas): Incorporar nuevas cuentas respetando la jerarquía NIIF y SAT.
* [Mayor y T-Gráficas](HowTo-Mayorizar-T-Graficas): Pases automáticos, agrupación en T-gráficas y mayor formal a 3 columnas.
* [Balances y Cierre](HowTo-Emitir-Balances-Cierre): Generación del balance de 4 columnas, doble cuadre y balance final.

### 3. Referencia Técnica
* [Catálogo de Cuentas NIIF/SAT](Ref-Catalogo-Cuentas-NIIF-SAT): Nomenclatura contable completa clasificada por clase y rubro.
* [Modelos y Dataclasses](Ref-Modelos-Dataclasses): Estructuras de datos Python fuertemente tipadas de cada subsistema.
* [Legislación y Tasas Guatemala](Ref-Legislacion-Tasas-Guatemala): Resumen de bases legales, tarifas impositivas y porcentajes laborales.
* [Terminal y Reportes](Ref-Interfaz-Terminal-Reportes): Componentes de consola Rich, temas visuales y exportadores.

### 4. Explicación Teórica
* [Arquitectura Modular del Sistema](Exp-Arquitectura-Modular-Sistema): Diseño desacoplado en capas, flujo de datos e interfaces.
* [Efecto Dominó Contable](Exp-Ciclo-Contable-Efecto-Domino): Mecánica de derivación continua desde el Diario hasta el Balance.
* [Precisión con Decimal](Exp-Precision-Decimal-Financiera): Justificación técnica contra el uso de float en cálculos monetarios.
* [Persistencia JSON y Snapshots](Exp-Persistencia-JSON-Snapshots): Almacenamiento seguro, atomicidad y prevención de corrupción de datos.
* [Motor Fiscal de Guatemala](Exp-Motor-Fiscal-Laboral-Guatemala): Lógica de cálculo tributario y provisiones laborales automáticas.
* [Búsqueda y Normalización](Exp-Normalizacion-Busqueda-Contable): Algoritmos de coincidencia fonética y resolución de cuentas.
* [Testing y Calidad (174 Tests)](Exp-Estrategia-Testing-Calidad): Cobertura, pruebas de estrés y validación continua.

---

## Resumen del Ciclo Contable Soportado

| Etapa | Subsistema | Entrada Principal | Salida Generada | Marco Legal / Estándar |
| :--- | :--- | :--- | :--- | :--- |
| **1. Apertura** | `apertura/` | Inventario / Aportaciones | Balance de Situación Inicial y Partida #1 | Código de Comercio art. 368, 371 |
| **2. Planilla** | `planilla/` | Datos de Empleados / Horas | Boletas de Pago y Partida Contable | Dto. 295 (IGSS), Dto. 78-89 |
| **3. Diario** | `diario/` | Apertura, Planilla y Operativas | Libro Diario oficial a 2 columnas | Código de Comercio art. 368, 373 |
| **4. Mayor** | `mayor/` | Asientos del Libro Diario | T-Gráficas y Libro Mayor a 3 columnas | Código de Comercio art. 368 |
| **5. Balances** | `balance/` | Saldos del Libro Mayor | Balance de 4 Columnas y Balance de Situación | Código de Comercio art. 368, 374 |