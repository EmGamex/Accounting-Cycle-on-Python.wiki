# Sistema Integral de Contabilidad Automatizada (Guatemala)

Bienvenido a la Wiki oficial del **Sistema Contable Integral**, una suite modular desarrollada en Python para la gestión y orquestación del Ciclo Contable bajo el marco mercantil y tributario de **Guatemala** (Código de Comercio arts. 368-381, SAT, IGSS y NIIF para PYMES).

El sistema ejecuta el **Ciclo Contable Clásico** de forma desatendida a partir del inventario inicial y hechos económicos diarios, garantizando integridad matemática estricta mediante precisión `decimal.Decimal`, exportaciones automatizadas a libros de trabajo en Microsoft Excel (`.xlsx`) y una consola interactiva con `rich`.

---

## Flujo del Ciclo Contable

```mermaid
flowchart LR
    A["1. Apertura<br/><i>(Balance Inicial)</i>"] -->|Partida #1| D["2. Libro Diario<br/><i>(Partidas 2 Columnas)</i>"]
    P["5. Planilla<br/><i>(Sueldos e IGSS)</i>"] -->|Partida Nómina| D
    O["Operaciones Diarias<br/><i>(Compras/Ventas)</i>"] -->|Asientos Diarios| D

    D -->|"group by cuenta"| M["3. Libro Mayor<br/><i>(T-Gráficas)</i>"]
    M -->|"Sumas y Saldos"| B["4. Balance 4 Cols<br/><i>(Comprobación)</i>"]
    B -->|"Cuentas Reales"| BG["1. Balance Final<br/><i>(Situación Cierre)</i>"]