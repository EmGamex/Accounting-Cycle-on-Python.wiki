[Inicio](Home) > **Explicación y Arquitectura** > [Motor Fiscal y Laboral de Guatemala](Exp-Motor-Fiscal-Laboral-Guatemala)

---

# Explicación: Fundamentos del Motor Fiscal y Laboral de Guatemala

Este artículo detalla la lógica contable y de negocio que sustenta el tratamiento automatizado de impuestos indirectos (IVA) y provisiones laborales conforme a la legislación tributaria y mercantil de la República de Guatemala.

---

## 1. Tratamiento Contable del Impuesto al Valor Agregado (IVA 12%)

En Guatemala, conforme a la **Ley del IVA (Decreto 27-92)**, los precios comerciales al consumidor o entre empresas se expresan con el impuesto incluido. Sin embargo, el principio contable de devengado exige segregar el impuesto del valor real de los bienes o servicios.

### La Mecánica de Desglose
Dado un monto bruto facturado $M_{\text{bruto}}$:

1. **Base Imponible (Gasto o Ingreso Real):**
   $$\text{Base} = \frac{M_{\text{bruto}}}{1 + \text{TASA\_IVA}} = \frac{M_{\text{bruto}}}{1.12}$$

2. **Cuota Tributaria del IVA:**
   $$\text{IVA} = M_{\text{bruto}} - \text{Base} = \text{Base} \times 0.12$$

Ambos cálculos se ejecutan en [`diario.operaciones.calculos.desglosar_iva`](https://github.com/EmGamex/Accounting-Cycle-on-Python/blob/main/diario/operaciones/calculos.py) empleando aritmética con `Decimal` y redondeo legal `ROUND_HALF_UP` al centavo (ver [Precisión Decimal Financiera](Exp-Precision-Decimal-Financiera)).

### Crédito Fiscal vs Débito Fiscal

```mermaid
flowchart LR
    subgraph Compras ["OPERACIONES DE COMPRA (Adquisiciones)"]
        direction TB
        C1["Factura de Proveedor (Monto Bruto)"] --> C2["Gasto / Inventario (Base Neta)"]
        C1 --> C3["<b>IVA Crédito Fiscal</b> (Cuenta 1107)<br/><i>Activo Corriente: Derecho exigible a SAT</i>"]
    end

    subgraph Ventas ["OPERACIONES DE VENTA (Ingresos)"]
        direction TB
        V1["Factura Emitida (Monto Bruto)"] --> V2["Ingresos por Ventas (Base Neta)"]
        V1 --> V3["<b>IVA Débito Fiscal</b> (Cuenta 2105)<br/><i>Pasivo Corriente: Obligación recaudada a pagar</i>"]
    end
```

Al cierre del período mensual, la liquidación tributaria consiste simplemente en confrontar:
$$\text{Impuesto a Pagar} = \sum \text{Débito Fiscal} - \sum \text{Crédito Fiscal}$$

Para ejemplos de asientos con IVA, consulta [Cómo Estructurar Partidas en el Libro Diario](HowTo-Estructurar-Partidas-Diario).

---

## 2. Dinámica de Provisiones y Cargas Laborales

Conforme al **Código de Trabajo** y normas internacionales de contabilidad aplicables en Guatemala:

1. El patrono contrae obligaciones diferidas que se devengan mes a mes, independientemente de cuándo se paguen físicamente.
2. Reconocer estos pasivos mensualmente evita distorsiones patrimoniales en los meses de desembolso masivo (como julio con el Bono 14 o diciembre con el Aguinaldo).

### Cargas Directas y Provisiones Mensuales

En el sistema, cada período se liquida la nómina a través del motor [`planilla/`](https://github.com/EmGamex/Accounting-Cycle-on-Python/tree/main/planilla) y se genera automáticamente la partida contable con las siguientes relaciones matemáticas sobre la masa salarial afecta:

```mermaid
flowchart TD
    Sueldo["Sueldo Devengado Afecto"]

    subgraph GastoInmediato ["Gasto del Período (Estado de Resultados)"]
        SueldosGasto["5201-01 / 5202-01 Sueldos"]
        BonifGasto["5201-02 / 5202-03 Bonificación Incentivo (Q 250/emp)"]
        CuotaPatGasto["5201-03 / 5202-04 Cuota Patronal IGSS (12.67%)"]
        ProvGasto["Prestaciones Laborales Provisionales"]
    end

    subgraph PasivosGenerados ["Pasivos Corrientes (Balance General)"]
        RetIGSS["2104-01 Cuotas IGSS por Pagar (4.83% laboral + 12.67% patronal)"]
        ProvAguinaldo["2108 Provisión para Aguinaldo (8.33% = 1/12)"]
        ProvBono14["2108 Provisión para Bono 14 (8.33% = 1/12)"]
        ProvIndemn["2205 Reserva para Indemnización (8.33% = 1/12)"]
        ProvVacaciones["2108 Provisión para Vacaciones (4.17% = 15/360)"]
        CajaBancos["1102 Bancos (Líquido a Pagar)"]
    end

    Sueldo --> SueldosGasto
    Sueldo --> CuotaPatGasto
    Sueldo --> ProvGasto

    Sueldo --> RetIGSS
    Sueldo --> ProvAguinaldo & ProvBono14 & ProvIndemn & ProvVacaciones
    Sueldo --> CajaBancos
```

### Justificación de las Tasas de Provisión ([`config.py`](https://github.com/EmGamex/Accounting-Cycle-on-Python/blob/main/config.py))

* **Aguinaldo (Decreto 76-78):** Un salario ordinario promedio por año de servicio ($1/12 \approx 8.33\%$).
* **Bono 14 (Decreto 42-92):** Un salario ordinario promedio por año de servicio ($1/12 \approx 8.33\%$).
* **Indemnización Legal (Art. 82 Código de Trabajo):** Un mes de salario por año laborado ($1/12 \approx 8.33\%$).
* **Vacaciones (Art. 130 Código de Trabajo):** 15 días hábiles remunerados por año laborado ($15/360 \approx 4.17\%$).

Para detalles legales completos, consulta [Legislación y Parámetros Fiscales de Guatemala](Ref-Legislacion-Tasas-Guatemala).

---

## 3. Conclusión

Al codificar estos parámetros legales dentro de [`config.py`](https://github.com/EmGamex/Accounting-Cycle-on-Python/blob/main/config.py) y desacoplarlos de las interfaces de usuario, el software garantiza que cualquier asiento generado por el asistente de compras, ventas o nómina cumpla de forma simultánea con las exigencias de fiscalización de la SAT y los principios de devengado de las NIIF.

---

<div align="center">

← Anterior: **[Explicación: Persistencia JSON y Snapshots](Exp-Persistencia-JSON-Snapshots)** | Siguiente: **[Explicación: Búsqueda y Normalización Contable](Exp-Normalizacion-Busqueda-Contable)** →

</div>
