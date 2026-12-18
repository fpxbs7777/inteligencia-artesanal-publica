# Inteligencia artesanal

Herramientas que armé a mano para trabajar con el mercado argentino: scripts de datos, indicadores de TradingView y utilidades web.

La idea del repo es simple: juntar en un solo lugar las piezas que fui resolviendo de a una, prolijas y documentadas, para no volver a empezar de cero cada vez.

## Qué hay

| Carpeta | Qué contiene |
|---|---|
| [`pine/`](pine/) | Indicadores y estrategias para TradingView: correlación y beta contra otro activo, distribución de retornos, proyección por Montecarlo, EMAs + Bollinger + ATR, order blocks y arbitraje AL30/GD30. |
| [`scripts/`](scripts/) | Google Apps Script y Python: precio por ticker contra la API de IOL, cálculo de TIR dinámica y análisis fundamental con Yahoo Finance. |
| [`herramientas/`](herramientas/) | Utilidades que se abren en el navegador, sin instalar nada. |
| [`datos/`](datos/) | Listas de referencia, como tickers agrupados por sector e industria. |

## Para qué sirve

Tres usos concretos:

1. **Planillas que consultan solas.** Los scripts de Apps Script agregan funciones propias a Google Sheets (`=getPrecioIOL("GD30")`, `=CALCULAR_TIR_DINAMICA(...)`) para traer precios del broker y estimar la TIR de un bono cuando cambia el precio, sin salir de la planilla.
2. **Estadística sobre el gráfico.** Los indicadores de Pine muestran, sobre el activo que estés mirando, correlación, R², alpha y beta contra otro activo, la distribución de retornos con VaR y Sharpe, y un rango proyectado por Montecarlo.
3. **Datos a mano.** Un script en Python para bajar estados contables y calcular ratios, más listas de tickers por sector para armar universos de análisis.

## Cómo se usa

Cada carpeta tiene su propio README con las instrucciones. En general:

- **Apps Script:** abrís la planilla, vas a Extensiones → Apps Script, pegás el archivo `.gs` y guardás. Las credenciales van en las Propiedades del script, no en el código.
- **Pine:** TradingView → Pine Editor → pegás el archivo → "Añadir al gráfico".
- **HTML:** doble clic. No necesita servidor ni instalación.
- **Python:** cada script lista sus dependencias arriba.

## Credenciales

Ningún archivo de este repo trae claves. Cada script pide las tuyas y las guarda fuera del código: en las Propiedades del script (Apps Script) o en variables de entorno (Python). Si clonás esto, no pongas tus claves adentro del archivo.

## Aviso

Material de trabajo y educativo. No es asesoramiento de inversión ni una recomendación de compra o venta de ningún instrumento. Los datos vienen de APIs de brokers y de fuentes públicas, y pueden tener errores, demoras o faltantes.

---

Cintia Boos · asesora financiera independiente
