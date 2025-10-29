# 🧠 Power BI Dashboard – Homicidios en Colombia (2003–2025)

## 📊 Overview
This Power BI dashboard analyzes **homicide trends in Colombia** between 2003 and 2025.  
It includes visual insights by **year, department, municipality, zone, and sex**, allowing users to explore regional and temporal patterns interactively.

---

## 🎯 Objectives
- Visualize the **trend of homicides** per year and month.
- Identify **departments and municipalities** with the highest homicide rates.
- Analyze differences by **sex (male, female)** and **zone (urban, rural)**.
- Provide an interactive tool for better understanding violence patterns across Colombia.

---

## 🧩 Data Model
The dashboard is built on a **star schema** structure with the following tables:

| Table | Description |
|-------|--------------|
| **FAC_Homicidios** | Fact table with homicide data (Cantidad, FechaHecho, IdSexo, IdZona, CodMpio) |
| **DIM_Tiempo** | Calendar dimension with Year and Month |
| **DIM_Departamentos** | Department reference table with latitude and longitude |
| **DIM_Municipios** | Municipality details |
| **DIM_Sexos** | Gender dimension |
| **DIM_Zonas** | Zone type (Rural, Urbana) |

---

## 🗺️ Main Dashboards
### 1. **Geoinformación**
Displays filled maps of Colombia showing homicide distribution:
- **By Department**
- **By Municipality**

### 2. **Tendencia**
Shows:
- Homicide trends over time with a **line chart**.
- **Top 5 municipalities** with most homicides.
- Distribution by **zone** and **sex** using pie charts.
- KPI cards with **total**, **average**, **max**, and **min** values.

### 3. **Años y Meses**
Includes:
- **Year range slicer** to filter specific timeframes.
- **Month buttons** for quick month-based filtering.
- Dynamic **trend line** and **Top 5 municipalities** for selected periods.

---

## 🧠 Tools Used
- **Power BI Desktop (Modern UI)**
- **Microsoft Bing Maps**
- **Data category mapping** for correct geolocation
- **Slicers, Cards, Line Charts, Bar Charts, Pie Charts**

---

## 🧱 How to Use
1. Download the file **`Homicidios_Colombia.pbix`**.
2. Open it with **Power BI Desktop**.
3. Interact with filters (Año, Mes, Sexo, Zona, Departamento, Municipio).
4. Explore each page using the bottom navigation tabs.

---

## 🚀 Future Improvements
- Add dynamic forecasting with Power BI’s analytics pane.
- Connect to live data sources (e.g., DANE, Policía Nacional).
- Implement RLS (Row Level Security) for department-level access.

---

## 👨‍💻 Author
**Jaison David Montero Vargas**  
Software Engineering Student | Data & Analytics Enthusiast  
📍 Mosquera, Cundinamarca – Colombia  

---

### 🌐 License
This project is open-source under the **MIT License**.  
You are free to use, modify, and distribute with attribution.
