# Herramientas de Ecuador · ADVISE.ia

Calculadoras de Ecuador y cifras de 14.488 empresas para Claude y otros asistentes de inteligencia artificial: un conector MCP público y gratuito, y un plugin para Claude. Las publica [ADVISE.ia](https://advise.ec/?ref=github), empresa de inteligencia artificial (IA) en Ecuador que implementa Claude en empresas medianas y grandes.

## Qué hay aquí

- **El conector «Herramientas de Ecuador»:** un servidor MCP en `https://mcp.advise.ec/mcp`, sin cuenta ni clave, con 15 herramientas. Está en el directorio de conectores de Claude desde el 30 de noviembre de 2026 y en el registro de MCP ([registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io)) como `ec.advise/herramientas-ecuador`. Su ficha para ese registro está en [`server.json`](server.json).
- **El plugin [`advise-herramientas-ecuador`](advise-herramientas-ecuador/):** el mismo conector más tres skills que le indican a Claude cómo usarlo bien: impuestos y SRI, nómina, y finanzas de la empresa.

## Las 15 herramientas

| Herramienta | Qué hace | Explicación |
|---|---|---|
| `validar_ruc_o_cedula` | Revisa el formato de un RUC o una cédula: provincia, tipo y dígito verificador | [Validador de RUC y cédula](https://advise.ec/herramientas/validador-ruc-cedula/?ref=github) |
| `leer_clave_de_acceso_sri` | Lee los 49 dígitos de la clave de acceso de un comprobante electrónico | [Clave de acceso del SRI](https://advise.ec/herramientas/clave-de-acceso-sri/?ref=github) |
| `vencimientos_tributarios_sri` | Fechas de vencimiento por noveno dígito y tipo de contribuyente, de noviembre de 2026 a diciembre de 2027 | [Calendario tributario del SRI](https://advise.ec/herramientas/calendario-tributario-sri/?ref=github) |
| `calcular_impuesto_renta_2026` | Impuesto a la renta 2026 de personas naturales, con la rebaja por gastos personales | [Impuesto a la renta](https://advise.ec/herramientas/calculadora-impuesto-renta-personas-naturales/?ref=github) |
| `calcular_retencion_sri` | Retenciones de renta y de IVA de una factura de compra | [Retenciones del SRI](https://advise.ec/herramientas/calculadora-retenciones-sri/?ref=github) |
| `calcular_iva` | Agrega o quita el IVA (15 % o 0 %) | [IVA](https://advise.ec/herramientas/calculadora-iva-ecuador/?ref=github) |
| `calcular_decimo_tercero` | Décimo tercer sueldo, completo o proporcional | [Décimo tercero](https://advise.ec/herramientas/calculadora-decimo-tercer-sueldo/?ref=github) |
| `calcular_decimo_cuarto` | Décimo cuarto sueldo por región, completo o proporcional | [Décimo cuarto](https://advise.ec/herramientas/calculadora-decimo-cuarto-sueldo/?ref=github) |
| `calcular_liquidacion_laboral` | Liquidación por renuncia, despido, mutuo acuerdo, fin de obra o fin de contrato eventual | [Liquidación laboral](https://advise.ec/herramientas/calculadora-liquidacion-laboral/?ref=github) |
| `calcular_sueldo_neto_iess` | Sueldo neto, aportes al IESS y costo del empleado para la empresa | [Sueldo neto e IESS](https://advise.ec/herramientas/calculadora-sueldo-neto-iess/?ref=github) |
| `calcular_horas_extra` | Horas suplementarias, extraordinarias y recargo nocturno | [Horas extra](https://advise.ec/herramientas/calculadora-horas-extra/?ref=github) |
| `calcular_dias_de_cartera` | Días de cartera y caja que se libera cobrando más rápido | [Días de cartera](https://advise.ec/herramientas/calculadora-dias-de-cartera/?ref=github) |
| `calcular_punto_de_equilibrio` | Punto de equilibrio en unidades y en ventas | [Punto de equilibrio](https://advise.ec/herramientas/calculadora-punto-de-equilibrio/?ref=github) |
| `calcular_indicadores_financieros` | Liquidez, endeudamiento y rentabilidad con las fórmulas de la Superintendencia de Compañías | [Indicadores financieros](https://advise.ec/herramientas/calculadora-indicadores-financieros/?ref=github) |
| `consultar_empresa_supercias` | Por razón social o RUC, las cifras 2025 que una de las 14.488 empresas medianas y grandes presentó a la Superintendencia de Compañías: ventas, utilidad, activos, patrimonio, impuesto a la renta, empleados, evolución e indicadores | [Empresas del Ecuador en cifras](https://advise.ec/empresas/?ref=github) |

Cada cálculo trae la base legal, el aviso cuando el resultado es referencial y el enlace a su explicación en advise.ec. Cada consulta de empresa trae el año, la fuente (Superintendencia de Compañías, Valores y Seguros) y el enlace a su ficha en advise.ec; no da datos de personas.

## Cómo usarlo

**En Claude (web y escritorio):** en Conectores, busca «Herramientas de Ecuador» en el directorio o agrégalo como conector personalizado con la dirección `https://mcp.advise.ec/mcp`.

**En Claude Code**, con el plugin:

```
/plugin marketplace add advise-ec/herramientas-ecuador
/plugin install advise-herramientas-ecuador@advise-ec
```

O solo el conector:

```
claude mcp add --transport http herramientas-ecuador https://mcp.advise.ec/mcp
```

**En otros asistentes compatibles con MCP:** agrega un servidor remoto con la dirección `https://mcp.advise.ec/mcp` (Streamable HTTP).

## Datos y privacidad

El plugin no guarda nada. Cuando un asistente usa una herramienta, envía a `mcp.advise.ec` solo los datos de ese cálculo, por ejemplo un sueldo, unas fechas, un RUC o el nombre de una empresa. El servidor responde y no guarda esos datos: solo anota qué herramienta se usó, si funcionó, cuánto tardó y el nombre de la aplicación que se conectó. Aviso de privacidad: https://advise.ec/privacidad/

Más sobre el conector: https://advise.ec/herramientas/mcp-herramientas-ecuador/?ref=github

## Licencia

[MIT](LICENSE). Copyright (c) 2026 IDNT S.A.S. (ADVISE.ia).

ADVISE.ia es independiente de Anthropic: no es parte de Anthropic ni su socio. Claude y Anthropic son marcas de Anthropic.
