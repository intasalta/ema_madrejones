# Estación Meteorológica Automática — Astilleros Madrejones (COREBE)

Proyecto independiente listo para publicar en GitHub Pages con sincronización automática desde el portal **Polaris COREBE**.

- **Estación:** Astilleros - Madrejones (`COREBE Madrejones`)
- **Ubicación:** Paraje Madrejones, San Martín, Salta (`-22.3325`, `-64.0955`, Altitud `483 msnm`)
- **Station ID (Polaris):** `101`
- **Modelo:** Estación Automática MET-Sat (COREBE)
- **Portal origen:** http://corebe.ddns.net/polaris?guest=JMB

## Variables meteorológicas registradas

- Temperatura del aire (°C) — con cálculo derivado de Punto de Rocío, Wind Chill e Índice de Calor
- Humedad relativa (%)
- Presión atmosférica (hPa) — con tendencia barométrica a 3 hs
- Velocidad media horaria del viento (km/h y m/s) y dirección (°N y rumbo)
- Radiación solar PIR (W/m²)
- Precipitación horaria (mm)

## Archivos generados automáticamente

- `current.json`: Condiciones actuales + extremos diarios, mensuales y anuales + salida/puesta del sol.
- `historico_horario.json` / `.csv` / `.xlsx`: Serie horaria histórica acumulada persistentemente en GitHub.
- `datos_diarios.json` / `.csv` / `.xlsx`: Acumulado diario histórico persistente.
- `downld02.txt` / `.csv` / `.xlsx`: Reporte horario de las últimas 48 horas.
- `downld08.txt` / `.csv` / `.xlsx`: Reporte horario de los últimos 8 días.
- `NOAAMO.TXT` y `NOAAYR.TXT`: Resúmenes mensuales y anuales en formato NOAA.
- `YYYY_MM.pdf` e `informes.json`: Informes climatológicos mensuales en PDF generados al cierre de cada mes.
- `index.html`, `resumen.html`, `tiempo_hoy.html`: Tablero principal, resumen mensual/anual e interfaz móvil PWA.

## Configuración en GitHub

1. Crear un repositorio en GitHub y subir el contenido completo de esta carpeta.
2. En **Settings → Pages**, habilitar **Deploy from a branch** (`main` / `root`).
3. En **Settings → Actions → General**, habilitar **Read and write permissions** en *Workflow permissions* para que GitHub Actions pueda guardar el historial en el repositorio.
4. El workflow `.github/workflows/actualizar_clima.yml` sincroniza los datos automáticamente cada 30 minutos (`20,50 * * * *`), sin requerir secretos adicionales.

## Ejecución local

```bash
pip install pandas openpyxl reportlab
python actualizar_clima.py --days 30
```
