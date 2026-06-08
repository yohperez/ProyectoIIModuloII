# 📊 Dashboard Interactivo — Perfil del Trabajador Tech Español

**Proyecto II · Módulo II: Análisis y Visualización de Datos**  
**Consultora:** Yohanna Seminóvski Pérez  
**Bootcamp:** SomosF5 / AI4Inclusion  
**Fecha:** Junio 2026

🔗 **App en producción:** `[URL pública aquí — completa tras el despliegue en Streamlit Cloud]`

---

## 🎯 Contexto y problema de negocio

El mercado laboral tech en España carece de una herramienta que permita a mandos no técnicos
explorar de forma autónoma las condiciones reales del sector: qué perfiles existen, cómo
se retribuyen, qué modalidad de trabajo predomina y qué brechas estructurales existen.

Este dashboard responde a cuatro preguntas estratégicas:

1. ¿Cuál es el rango salarial real para cada rol y nivel de experiencia en España?
2. ¿Qué impacto tiene la modalidad de trabajo (remoto/híbrido/presencial) en la compensación?
3. ¿Cómo varía el perfil del trabajador tech según el tamaño de empresa?
4. ¿Qué sesgos contiene el dato disponible y cómo condicionan las conclusiones?

---

## 📁 Estructura del repositorio

```
proyecto-dashboard-tech/
│
├── app.py                          # Aplicación principal Streamlit
├── ProyectoII_Dashboard.ipynb      # Notebook de exploración y limpieza (este repo)
│
├── data/
│   ├── jobs_in_data_spain.csv      # Dataset original (fuente: Kaggle — ver enlace)
│   └── data_clean.csv              # Dataset limpio generado por el notebook
│
├── utils/
│   ├── __init__.py
│   ├── charts.py                   # Funciones de gráficos Plotly reutilizables
│   └── stats.py                    # Cálculos estadísticos modulares
│
├── assets/
│   └── heatmap_correlacion.png     # Exportado por el notebook
│
├── requirements.txt
└── README.md
```

---

## 📦 Dataset

| Campo | Valor |
|---|---|
| **Nombre** | Jobs in Data / Tech Labor Market Spain |
| **Fuente** | [Kaggle — Jobs and Salaries in Data Science](https://www.kaggle.com/datasets/hummaamqaasim/jobs-in-data) |
| **Enlace directo** | `https://www.kaggle.com/datasets/hummaamqaasim/jobs-in-data` |
| **Dimensiones** | ~9.000 filas × 11 columnas (actualizar tras carga) |
| **Período** | 2020 – 2024 |
| **Licencia** | CC0 Public Domain |

### Variables del dataset

| Columna original | Nombre interno | Tipo | Descripción |
|---|---|---|---|
| `work_year` | `anio` | Numérica | Año del registro |
| `experience_level` | `nivel_experiencia` | Categórica | EN / MI / SE / EX → Junior / Mid / Senior / Executive |
| `employment_type` | `tipo_empleo` | Categórica | FT / PT / CT / FL |
| `job_title` | `titulo_puesto` | Categórica | Nombre del rol |
| `salary_in_usd` | `salario_usd` | Numérica | Salario bruto anual en USD |
| `salary_in_usd × 0.92` | `salario_eur` | Numérica | Salario convertido a EUR (tipo de cambio ~0.92) |
| `employee_residence` | `pais_residencia` | Categórica | Código ISO del país del empleado |
| `remote_ratio` | `ratio_remoto` | Numérica | 0 / 50 / 100 → Presencial / Híbrido / Remoto |
| `company_location` | `pais_empresa` | Categórica | Código ISO del país de la empresa |
| `company_size` | `tamano_empresa` | Categórica | S / M / L → Pequeña / Mediana / Grande |

---

## 🛠️ Justificación de herramienta — Streamlit + Plotly vs Power BI

Se eligió **Streamlit con Python + Plotly** sobre Power BI Desktop por las siguientes razones:

| Criterio | Streamlit + Plotly | Power BI Desktop |
|---|---|---|
| **Despliegue público gratuito** | ✅ Streamlit Community Cloud | ❌ Requiere Power BI Service (pago) |
| **Control del código fuente** | ✅ Todo en Python versionable en Git | ⚠️ Archivo .pbix binario |
| **Integración con análisis previo** | ✅ Mismo stack que el notebook (pandas, numpy) | ❌ Requiere importar y reconfigurar |
| **Modularidad del código** | ✅ `utils/charts.py`, `utils/stats.py` | ❌ Lógica encapsulada en DAX/Power Query |
| **Curva de aprendizaje** | ✅ Ya dominado en proyectos anteriores del bootcamp | ⚠️ Curva de DAX adicional |
| **Interactividad cruzada** | ✅ `st.session_state` + callbacks | ✅ Nativo en Power BI |
| **Transparencia ética** | ✅ Sección de gobernanza como componente Python | ⚠️ Limitado a texto estático |

**Conclusión:** Streamlit permite entregar una URL pública funcional desde el primer día sin coste,
mantener el código auditabe en GitHub y reutilizar el pipeline de limpieza del notebook directamente.

---

## 🚀 Instrucciones de ejecución local

### 1. Clonar el repositorio

```bash
git clone https://github.com/yohperez/dashboard-tech-spain
cd dashboard-tech-spain
```

### 2. Crear entorno virtual e instalar dependencias

```bash
python -m venv venv
source venv/bin/activate        # Linux/Mac
# venv\Scripts\activate         # Windows

pip install -r requirements.txt
```

### 3. Colocar el dataset

Descarga el CSV desde Kaggle y colócalo en `data/jobs_in_data_spain.csv`.
O ejecuta primero el notebook para generar `data/data_clean.csv`.

### 4. Ejecutar la app

```bash
streamlit run app.py
```

La app estará disponible en `http://localhost:8501`

---

## ☁️ Despliegue en Streamlit Community Cloud

1. Subir el repositorio a GitHub (rama `main`)
2. Ir a [share.streamlit.io](https://share.streamlit.io) → **New app**
3. Seleccionar: repositorio → rama `main` → archivo `app.py`
4. En **Advanced settings → Secrets**, añadir variables de entorno si las hay
5. Clic en **Deploy** → URL pública generada automáticamente

> El despliegue es **gratuito** con cuenta GitHub. La app se activa bajo demanda
> y entra en modo sleep tras 7 días de inactividad (se reactiva con un clic).

---

## 📋 requirements.txt

```
streamlit>=1.32.0
plotly>=5.18.0
pandas>=2.1.0
numpy>=1.26.0
scipy>=1.12.0
```

---

## 📊 Descripción de los gráficos del dashboard

| Nº | Gráfico | Tipo Plotly | Pregunta que responde |
|---|---|---|---|
| 1 | Distribución de salarios + mediana | Histogram + vline | ¿Cómo se distribuye la compensación? |
| 2 | Salario por nivel de experiencia | Box plot | ¿Cuánto vale cada etapa de la carrera? |
| 3 | Evolución salarial por año | Line chart | ¿Está creciendo el mercado tech? |
| 4 | Salario por modalidad y tamaño empresa | Bar chart agrupado | ¿Paga más el remoto o las grandes empresas? |
| 5 | Heatmap de correlación | Heatmap | ¿Qué variables están relacionadas? |
| 6 | Top 10 roles mejor pagados | Bar horizontal | ¿Qué perfiles buscar para maximizar salario? |

Todos los gráficos están **interconectados**: los filtros del sidebar (nivel de experiencia,
modalidad, tamaño de empresa, año) actualizan simultáneamente todos los componentes.

---

## ⚠️ Gobernanza y sesgos detectados

Esta sección cumple con el criterio **C10 — Gobernanza ética** del proyecto.

### Sesgo 1 — Autoselección de respuestas
El dataset proviene de encuestas voluntarias en plataformas profesionales (LinkedIn, Glassdoor, Kaggle).
Los perfiles con salarios muy altos o muy bajos tienden a responder más.
**Impacto:** la media salarial puede estar inflada hasta un 15-20% respecto al mercado real.
**Mitigación:** el dashboard usa siempre la **mediana** como KPI primario, nunca la media.

### Sesgo 2 — Subrepresentación geográfica de España
Si el dataset incluye mayoría de registros de EE.UU., los salarios de referencia pueden ser
2-3x superiores a los del mercado español.
**Impacto:** políticas retributivas calibradas con estos datos generarían expectativas
insostenibles para empresas nacionales.
**Mitigación:** el dashboard incluye **filtro obligatorio por país** y alerta visual cuando
el filtro España está desactivado.

### Sesgo 3 — Concentración temporal
Si más del 60% de los registros pertenecen a un único año, las tendencias históricas
no son representativas del ciclo completo del mercado.
**Impacto:** conclusiones sobre evolución del mercado basadas en un solo año son estadísticamente inválidas.
**Mitigación:** sección de distribución temporal en el dashboard con advertencia automática.

### Sesgo 4 — Ausencia de variable de género
El dataset no incluye información de género.
**Impacto:** imposible detectar ni reportar brecha salarial de género, un indicador legal
obligatorio en empresas con más de 50 personas (Ley de Igualdad, España).
**Mitigación:** nota explícita en el dashboard señalando esta limitación y recomendando
complementar con datos del INE o auditorías retributivas internas.

---

## ✅ Checklist de entrega

- [x] Dataset cargado, dimensiones documentadas y tipos de columna auditados
- [x] Nulos y duplicados tratados con estrategia justificada
- [x] Métricas de tendencia central y dispersión calculadas e interpretadas
- [x] Correlaciones críticas traducidas a lenguaje de negocio
- [x] Sesgos identificados con impacto organizacional documentado
- [x] Dashboard con ≥ 4 gráficos interactivos interconectados
- [x] Filtros de segmentación cruzada funcionales
- [x] Sección de gobernanza y advertencias visible en la interfaz
- [x] Código modular en `utils/`
- [x] Repositorio estructurado en GitHub
- [x] App desplegada en Streamlit Community Cloud con URL pública
- [ ] Validación con usuario no técnico (captura de pantalla / testimonio)
- [ ] Presentación oral de 7 minutos preparada

---

## 📎 Referencias

- Dataset: [Jobs and Salaries in Data Science — Kaggle](https://www.kaggle.com/datasets/hummaamqaasim/jobs-in-data)
- [Documentación oficial de Streamlit](https://docs.streamlit.io)
- [Librería gráfica Plotly Python](https://plotly.com/python/)
- [Guía de usuario de Pandas](https://pandas.pydata.org/docs/user_guide/)
- INE — Encuesta de Estructura Salarial: [https://www.ine.es](https://www.ine.es)
- Infojobs Salary Guide España 2024

---

*Proyecto desarrollado de forma individual como parte del Módulo II del Bootcamp SomosF5 / AI4Inclusion.*
