# ConnectaTel · Análisis de comportamiento de usuarios

Análisis exploratorio de datos para entender cómo usan llamadas y mensajes los clientes de ConnectaTel según su **edad**, su **nivel de uso** y su **plan**, e identificar oportunidades comerciales.

## Objetivo

Integrar y limpiar tres fuentes de datos, construir un perfil de uso por cliente, detectar valores atípicos, segmentar a los clientes con reglas claras y traducir los hallazgos en recomendaciones para mejorar la oferta de planes.

## Datasets

| Archivo | Filas | Descripción |
|---|---|---|
| `data/plans.csv` | 2 | Planes Básico y Premium: minutos, mensajes y GB incluidos, y tarifas |
| `data/users_latam.csv` | 4,000 | Clientes: edad, ciudad, plan, fecha de alta y de baja |
| `data/usage.csv` | 40,000 | Eventos de uso entre enero y junio de 2024: llamadas (`duration`) y mensajes (`length`) |

## Etapas del análisis

1. **Carga y exploración:** estructura, tipos de datos y tamaño de cada dataset.
2. **Problemas de calidad:** valores nulos, valores inválidos (sentinels) y fechas fuera de rango.
3. **Limpieza:**
   - `age = -999` se reemplaza por la mediana.
   - `city = "?"` se convierte en nulo.
   - Las fechas de alta posteriores a 2024 se marcan como nulas.
   - Los nulos de `duration` y `length` se conservan porque dependen del tipo de evento.
4. **Estadísticas por usuario:** número de llamadas, mensajes y minutos por cliente, unido con los datos de usuarios.
5. **Visualización y outliers:** histogramas por plan, boxplots y método IQR.
6. **Segmentación:**
   - Por uso: Bajo uso, Uso medio y Alto uso.
   - Por edad: Joven, Adulto y Adulto Mayor.
7. **Insight ejecutivo:** conclusiones y recomendaciones para el negocio.
8. **Publicación:** notebook y README versionados en GitHub.

## Hallazgos principales

- El comportamiento de los clientes **no cambia por edad ni por plan**: unas 4.5 llamadas, 5.5 mensajes y 22 minutos por usuario en el periodo.
- La base se concentra en **uso medio (73.6%)**; el bajo uso es el 19.5% y el alto uso solo el 7%.
- Los usuarios usan una fracción mínima de lo que incluyen sus planes, y **los clientes Premium consumen lo mismo que los Básico** aunque aportan el 53% del ingreso mensual.
- Hay pocos outliers (1–2% de usuarios), todos hacia arriba y con valores plausibles.
- Se recomienda un plan de entrada más económico, reposicionar el Premium sobre datos y beneficios, y segmentar las campañas por nivel de uso en lugar de por edad.

## Estructura del repositorio

```
├── README.md
├── notebooks/
│   └── analisis_connectatel.ipynb
└── data/
    ├── plans.csv
    ├── users_latam.csv
    └── usage.csv
```

## Cómo ejecutar el notebook

### Opción 1: Google Colab

1. Entra a [colab.research.google.com](https://colab.research.google.com).
2. Elige **File → Open notebook → GitHub** y pega la dirección de este repositorio.
3. Abre 'S7 Version-Estudiante-Project-ConnectaTel.ipynb'
4. Sube los tres archivos CSV desde el panel de archivos de Colab (icono de carpeta).
5. Ajusta las rutas de carga (ver la nota de abajo) y ejecuta **Runtime → Run all**.

### Opción 2: Jupyter local

```bash
git clone <url-de-este-repositorio>
cd <carpeta-del-repositorio>
pip install pandas seaborn matplotlib jupyterlab
jupyter lab notebooks/analisis_connectatel.ipynb
```

Ejecuta todas las celdas con **Run → Run All Cells**.

> **Nota sobre las rutas:** el notebook original lee los archivos desde `/datasets/`, una ruta de la plataforma del curso. Para ejecutarlo fuera de ella, cambia las rutas de carga:
>
> ```python
> plans = pd.read_csv('../data/plans.csv')
> users = pd.read_csv('../data/users_latam.csv')
> usage = pd.read_csv('../data/usage.csv')
> ```
>
> En Colab, si subes los CSV directamente al panel de archivos, usa solo el nombre (`'plans.csv'`).

## Limitaciones

- Cada usuario tiene unos 10 eventos en seis meses, por lo que `usage` parece una muestra y no el registro completo.
- No hay datos de consumo de GB, que son clave para evaluar el valor real del plan Premium.
- Las fechas de alta (`reg_date`) no son totalmente coherentes con el periodo de uso y conviene validarlas con la fuente.

## Tecnologías

Python · pandas · seaborn · matplotlib · Jupyter
