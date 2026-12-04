# Herramientas de Ecuador · ADVISE.ia

Plugin para Claude con 14 calculadoras de Ecuador: impuestos y comprobantes del SRI, nómina y pagos laborales, y finanzas de la empresa. Trae el conector público «Herramientas de Ecuador» (`https://mcp.advise.ec/mcp`) y tres skills que le indican a Claude qué herramienta usar, qué datos pedir y qué límites explicar.

## Qué hace

- **Impuestos y SRI:** revisa el formato de un RUC o una cédula, lee la clave de acceso de un comprobante electrónico, da los vencimientos por noveno dígito y calcula el impuesto a la renta 2026 de personas naturales, las retenciones de una factura de compra y el IVA.
- **Nómina:** décimo tercero, décimo cuarto, liquidación laboral, sueldo neto con los aportes al IESS y horas extra.
- **Finanzas:** días de cartera, punto de equilibrio e indicadores financieros con las fórmulas de la Superintendencia de Compañías.

Cada respuesta trae la base legal, el aviso cuando el resultado es referencial y un enlace a la explicación en advise.ec.

## Cómo se usa

Instala el plugin y conecta «Herramientas de Ecuador» cuando Claude lo pida. No necesita cuenta ni clave. Después pregunta en español, por ejemplo:

- «¿Cuánto le toca de décimo cuarto a alguien de la Costa que entró a trabajar el 1 de junio de 2026?»
- «¿Cuándo vence la declaración de IVA de una sociedad con noveno dígito 5 en enero de 2027?»
- «Con estas cifras del balance, ¿cómo está la liquidez de mi empresa?»

## Datos que envía

El plugin no guarda nada. Cuando Claude usa una herramienta, envía a `mcp.advise.ec` solo los datos de ese cálculo, por ejemplo un sueldo, unas fechas o un RUC. El servidor responde y no guarda esos datos: solo anota qué herramienta se usó, si funcionó, cuánto tardó y el nombre de la aplicación que se conectó. Aviso de privacidad: https://advise.ec/privacidad/

## Quién lo hace

[ADVISE.ia](https://advise.ec/?ref=github) (IDNT S.A.S.), empresa de inteligencia artificial (IA) en Ecuador que implementa Claude en empresas medianas y grandes.

ADVISE.ia es independiente de Anthropic: no es parte de Anthropic ni su socio. Claude y Anthropic son marcas de Anthropic.

Licencia MIT.
