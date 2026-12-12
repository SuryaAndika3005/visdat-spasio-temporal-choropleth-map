# Geo-Dashboard Sumbar

An interactive choropleth map of human development (IPM) across West Sumatra's 19 regencies and cities, from 2015 to 2025.

**[Open the live map](https://surya-andika.github.io/visdat-spasio-temporal-choropleth-map/)**

![Geo-Dashboard Sumbar showing IPM per regency in 2023](assets/screenshot.webp)

## What it shows

Pick an indicator and a year, and each regency or city is coloured by how far it has come, from *Sangat Rendah* (very low) to *Sangat Tinggi* (very high). Hover over an area to see its exact figure.

Indicators:

- **IPM**: Indeks Pembangunan Manusia (Human Development Index)
- **UHH**: Umur Harapan Hidup (life expectancy)
- **HLS**: Harapan Lama Sekolah (expected years of schooling)
- **RLS**: Rata-Rata Lama Sekolah (mean years of schooling)
- **Pengeluaran per kapita**: per-capita spending

The **Kecamatan** view draws the district boundaries inside each regency. The figures are only published per regency, so hovering a district shows the value of the regency it belongs to.

## Built with

- [Leaflet](https://leafletjs.com/) for the map
- [PapaParse](https://www.papaparse.com/) to read the CSV in the browser
- Plain HTML, CSS and JavaScript: no build step, no server code
- Base map tiles &copy; Esri

## Files

| File | Contents |
| --- | --- |
| `choropleth-map/index.html` | The dashboard |
| `choropleth-map/style.css` | Sidebar, legend and info box styles |
| `choropleth-map/data_pmi_sumbar_2015-2025.csv` | IPM and its components per regency, 2015–2025 |
| `choropleth-map/kabkota_sumbar.json` | Regency and city boundaries (GeoJSON) |
| `choropleth-map/kecamatan_sumbar.json` | District boundaries (GeoJSON) |
| `choropleth-map/desa_sumbar.json` | Village boundaries (GeoJSON, not used by the map yet) |

## Run it locally

The page loads its data with `fetch`, so it needs a local web server rather than opening the file directly:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/choropleth-map/.

---

Made by [Surya Andika](https://surdik.infokand23.my.id/) for a data visualisation course at Universitas Andalas.
