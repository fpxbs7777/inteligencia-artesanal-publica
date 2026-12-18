# Indicadores y estrategias en Pine Script

Archivos para TradingView. Se cargan desde el Pine Editor: abrís el editor, pegás el contenido, compilás y agregás al gráfico. Cada archivo tiene arriba un comentario con qué hace, qué timeframe conviene y cómo cargarlo.

| Archivo | Tipo | Qué hace | Timeframe |
|---|---|---|---|
| `arbitraje-soberano-al30-gd30.pine` | estrategia | Spread entre AL30 y su par en ley extranjera (GD30D): ratio móvil, z-score y filtros de volumen y RSI | diario |
| `correlacion-r2-alpha-beta.pine` | indicador | Correlación, R², beta, alpha y z-score del ratio contra un segundo activo, en tabla sobre el gráfico | diario / semanal |
| `distribucion-retornos.pine` | indicador | Media, volatilidad anualizada, Sharpe, VaR 95%, asimetría y curtosis de los retornos | diario |
| `montecarlo-rangos.pine` | indicador | Rango de confianza proyectado por Montecarlo (bootstrap o normal) para un horizonte de barras | diario |
| `emas-bollinger-atr.pine` | indicador | EMAs 20/50/200, bandas de Bollinger y tres niveles de stop por ATR | el que operes |
| `order-blocks-msft.pine` | estrategia | Repaso histórico de zonas de order block en MSFT con fecha y precio fijos | diario |
| `order-blocks-amd.pine` | estrategia | Lo mismo sobre AMD | diario |

Los dos de order blocks son pruebas, no sistemas en vivo: sirven para ver qué habría pasado operando cada zona.

Las estrategias se ven en la pestaña "Strategy Tester" del gráfico.
