# Process Variable Monitor (Excel / WPS)

Lightweight spreadsheet prototype for screening pressure and temperature readings across 8 process units (16 evaluated variables) with dirty-data handling and dynamic threshold references.

## What It Does
- Evaluates **Pressure (PSI)** and **Temperature (°C)** against centralized limits (`$B$12` and `$B$13`).
- Flags missing values, non-numeric text (`N/A`, `ERROR`), or negative readings as `REVISAR` instead of failing with formula errors or misclassifying them as normal.
- Classifies out-of-range values above the threshold as `ALARMA` and in-range values as `NORMAL`.
- Summarizes equipment-level follow-up actions (`Validar dato`, `Atender alarma`, `Operación normal`) and counts statuses in a summary block.

## Current Dataset & Validation
- **Units:** 8 equipment items (`P-101`, `R-201`, `E-102`, `K-301`, `T-401`, `V-105`, `P-102`, `H-202`).
- **Limits:** Pressure `150 PSI`, Temperature `90 °C`.
- **Summary (16 readings):**
  - Pressure: 4 `NORMAL`, 3 `REVISAR`, 1 `ALARMA` (Total: 8)
  - Temperature: 5 `NORMAL`, 1 `REVISAR`, 2 `ALARMA` (Total: 8)

## Honest Scope & Limitations
- Built and verified in WPS Spreadsheets using Spanish-locale formulas (`SI`, `O`, `NO`, `ESNUMERO`); verify separator/function names if opening in another locale.
- This is a screening spreadsheet prototype, not a SCADA system, historian, or process simulation model.

## Resumen en español
Prototipo de hoja de cálculo para revisar lecturas de presión y temperatura en 8 equipos (16 variables) usando límites fijos, aislamiento de datos sucios (`REVISAR`), detección de alarmas (`ALARMA`) y conteo resumen. Es una base operativa de portafolio, no un sistema SCADA ni simulación de procesos.
