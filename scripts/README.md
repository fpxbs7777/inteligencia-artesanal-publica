# Scripts

Dos familias: Google Apps Script (corre dentro de Google Sheets) y Python (corre en tu máquina).

## Apps Script

| Archivo | Qué hace |
|---|---|
| `apps-script/iol-precio.gs` | Pide el token a la API de InvertirOnline y busca el precio de un ticker recorriendo los paneles del broker. Expone `=getPrecioIOL("GD30")` como función de la planilla. |
| `apps-script/tir-dinamica.gs` | `=CALCULAR_TIR_DINAMICA()`: estima la TIR de un bono u ON cuando cambia el precio, usando duration y convexidad (Taylor de segundo orden). |

### Cómo se instala

1. Abrí la planilla de Google Sheets.
2. Extensiones → Apps Script.
3. Creá un archivo con el nombre que quieras y pegá el contenido del `.gs`.
4. Guardá y volvé a la planilla.

Las credenciales del broker no van en el código: se cargan en Archivo → Configuración del proyecto → Propiedades del script (`IOL_USUARIO` e `IOL_PASSWORD`).

## Python

| Archivo | Qué hace |
|---|---|
| `python/analisis-fundamental.py` | Baja estados contables y datos de Yahoo Finance con `yfinance` y calcula ratios: liquidez, endeudamiento, rentabilidad, valoración. |

Requiere `yfinance`, `pandas` y `numpy`.

```bash
pip install yfinance pandas numpy
python python/analisis-fundamental.py
```
