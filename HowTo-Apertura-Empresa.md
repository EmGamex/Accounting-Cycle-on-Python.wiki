[Inicio](Home) > **Guías Prácticas (How-To)** > [Apertura de Empresa](HowTo-Apertura-Empresa)

---

# Guía Práctica: Cómo Registrar la Apertura de una Empresa

Esta guía explica el procedimiento operativo y contable para registrar el inventario inicial de una entidad comercial, tratar adecuadamente las cuentas regularizadoras de activo y generar el Balance de Situación Inicial junto a la **Partida #1** conforme a la normativa legal de Guatemala.

---

## 1. Reglas de Negocio y Clasificación

En Guatemala, el Balance de Situación General de Apertura se rige por las NIIF para PYMES y los requerimientos del **Código de Comercio (Decreto 2-70, Arts. 368 al 373)**.

Las cuentas deben clasificarse rigurosamente en:
* **Activo Corriente:** Bienes y derechos de disponibilidad inmediata o realizables en menos de un año (**Caja General**, **Bancos**, **Cuentas por Cobrar Clientes**, **Inventario de Mercancías**, **Crédito Fiscal IVA**).
* **Activo No Corriente:** Bienes de uso duradero (**Terrenos**, **Edificios**, **Maquinaria**, **Mobiliario y Equipo**, **Vehículos**).
* **Cuentas Regularizadoras (-R):** Cuentas de naturaleza acreedora que disminuyen el valor del activo en el balance (ej. `(-) Depreciación Acumulada Mobiliario`, `(-) Estimación para Cuentas Incobrables`).
* **Pasivo Corriente:** Obligaciones exigibles a corto plazo (**Proveedores Locales**, **Cuentas por Pagar**, retenciones fiscales).
* **Pasivo No Corriente:** Deudas a más de un año plazo (**Hipotecas**, **Préstamos Bancarios a Largo Plazo**).
* **Capital Contable:** Calculado mediante la ecuación patrimonial canónica:
  $$\text{Capital Social} = \text{Total Activos Netos} - \text{Total Pasivos}$$

```mermaid
flowchart LR
    subgraph Activo ["Activos Totales"]
        AC["Activo Corriente"]
        ANC["Activo No Corriente"]
        REG["(-) Cuentas Regularizadoras"]
        AC & ANC --> AN["Activo Neto"]
        REG -.->|Resta| AN
    end

    subgraph Pasivo ["Obligaciones"]
        PC["Pasivo Corriente"]
        PNC["Pasivo No Corriente"]
        PC & PNC --> TP["Total Pasivo"]
    end

    AN & TP --> EQ["Ecuación Patrimonial<br/><b>Capital Social = Activo Neto - Pasivo</b>"]
    EQ --> P1["Partida #1 de Apertura<br/><b>Debe == Haber</b>"]
```

---

## 2. Flujo Operativo Paso a Paso

### Paso 1: Iniciar el Asistente de Apertura
Inicia el orquestador general y selecciona la opción **`[1] Sistema de Apertura Contable`**:
```bash
python main.py
```

> [!NOTE]
> También puedes ejecutar de forma directa el script independiente mediante `python apertura-cuentas.py`.

### Paso 2: Ingreso de Cuentas y Normalización
El sistema cuenta con un motor de normalización fonética y búsqueda difusa (ver [Búsqueda y Normalización Contable](Exp-Normalizacion-Busqueda-Contable)). Puedes escribir nombres exactos o términos aproximados:

```text
Ingrese el nombre de la cuenta (o 'fin' para terminar): caja
Cuenta detectada: [1101] Caja General (Activo Corriente)
Ingrese el monto en Quetzales: 15000.00
```

### Paso 3: Manejo de Cuentas Regularizadoras
Si la empresa inicia con bienes usados o activos con desgaste acumulado:
1. Registra el bien por su costo histórico (ej. `Mobiliario y Equipo`: Q 30,000.00).
2. Registra la cuenta regularizadora (ej. `Depreciación Acumulada Mobiliario`: Q 6,000.00).
3. **El sistema detecta automáticamente el prefijo `(-)` y resta el valor en el Activo**, sin necesidad de ingresar cifras negativas.

### Paso 4: Finalización y Cuadre Automático
Escribe `fin` cuando concluyas la captura. El motor ejecutará:
1. Validación de existencia de activos comprobables.
2. Sumatoria de Activo Corriente y No Corriente deduciendo regularizadoras.
3. Sumatoria de Pasivo Corriente y No Corriente.
4. Generación automática de la cuenta `3101 Capital Social` con el monto de equilibrio exacto.

---

## 3. Ejemplo Práctico con Cuentas Regularizadoras

A continuación se muestra un caso típico de balance de apertura con regularizadoras:

### Datos de Entrada:
* **Caja General:** `Q 20,000.00`
* **Bancos:** `Q 65,000.00`
* **Inventario de Mercancías:** `Q 45,000.00`
* **Mobiliario y Equipo:** `Q 30,000.00`
* **(-) Depreciación Acumulada Mobiliario:** `Q 6,000.00`
* **Proveedores Locales:** `Q 25,000.00`

### Determinación Patrimonial:
* **Activo Bruto:** $20,000 + 65,000 + 45,000 + 30,000 = Q 160,000.00$
* **Regularizadora:** $- Q 6,000.00$
* **Total Activo Neto:** $Q 154,000.00$
* **Total Pasivo:** $Q 25,000.00$
* **Capital Social Resultante:** $154,000 - 25,000 = Q 129,000.00$

### Partida No. 1 Generada:
```text
Partida No. 1 ------------------------------------------- [Fecha: 01/01/2026]
Código    Cuenta / Detalle                                    Debe        Haber
-------------------------------------------------------------------------------
1101      Caja General                                 Q 20,000.00
1102      Bancos                                       Q 65,000.00
1104      Inventario de Mercancías                     Q 45,000.00
1204      Mobiliario y Equipo                          Q 30,000.00
1205-03      A: (-) Deprec. Acum. Mobiliario                          Q  6,000.00
2101         A: Proveedores Locales                                   Q 25,000.00
3101         A: Capital Social                                        Q 129,000.00
          Valores con que inicia sus operaciones mercantiles la entidad
          Comercializadora El Quetzal, según inventario general a la fecha.
-------------------------------------------------------------------------------
SUMAS IGUALES:                                         Q 160,000.00 Q 160,000.00
===============================================================================
```

> [!NOTE]
> En la partida de diario, la cuenta regularizadora se abona al **Haber** para compensar algebraicamente el valor de costo bruto cargado al **Debe**, manteniendo la igualdad estricta de sumas a dos columnas.

---

## 4. Pruebas Automatizadas del Módulo

Puedes validar la integridad del subsistema ejecutando la suite con `pytest`:
```powershell
pytest tests/test_apertura.py -v
```

Estas pruebas verifican la cuadratura matemática, la búsqueda difusa de cuentas y la inmutabilidad de los cálculos con `Decimal`.

---

<div align="center">

← Anterior: **[Tutorial: Primer Ciclo en 15 Min](Tutorial-Primer-Ciclo-Contable)** | Siguiente: **[Guía: Nóminas y Planillas](HowTo-Procesar-Nominas-Planillas)** →

</div>
