---
name: finanzas-empresa
description: "Calcula indicadores financieros de una empresa con sus propias cifras usando el conector Herramientas de Ecuador: días de cartera y caja que se libera cobrando más rápido, punto de equilibrio en unidades y en ventas, y liquidez, endeudamiento y rentabilidad con las fórmulas de la Superintendencia de Compañías de Ecuador. Úsala cuando un gerente o un contador pregunte en cuántos días cobra, cuánto hay que vender para no perder o cómo están la liquidez, la deuda o la rentabilidad de su empresa."
---

# Finanzas de la empresa

Usa las herramientas del conector «Herramientas de Ecuador» (`https://mcp.advise.ec/mcp`): calculan con las cifras que da el usuario y explican la fórmula y la lectura de cada resultado.

## Qué herramienta usar

| Pregunta | Herramienta | Datos que hay que tener |
|---|---|---|
| ¿En cuántos días cobro? ¿Cuánta caja libero si cobro más rápido? | `calcular_dias_de_cartera` | Cuentas por cobrar al cierre y ventas a crédito del período |
| ¿Cuánto tengo que vender para no perder? ¿Y para ganar cierto monto? | `calcular_punto_de_equilibrio` | Precio de venta por unidad, costo variable por unidad y costos fijos del período |
| ¿Cómo están la liquidez, el endeudamiento y la rentabilidad? | `calcular_indicadores_financieros` | Cifras del balance general y del estado de resultados |

## Cómo trabajar

1. Usa solo las cifras que da el usuario. Si faltan, pídelas. Si vienen de un balance, confirma que sean del mismo cierre y del mismo período.
2. No compares con promedios de la industria ni con otras empresas: las herramientas no lo hacen y no hay que suponerlo.
3. Explica el resultado en dinero: la caja que se libera, las ventas que hacen falta o la capacidad de pagar las deudas del año.
4. Si el balance no cuadra (el activo no es igual al pasivo más el patrimonio), dilo antes de interpretar los indicadores.
5. Conserva el enlace a la explicación en advise.ec que viene al final de cada respuesta.

## Límites que hay que decir

- Los indicadores describen las cifras que se dan. No son una auditoría ni una recomendación de inversión.
- Si el conector no está disponible, dilo. No calcules con cifras supuestas.
