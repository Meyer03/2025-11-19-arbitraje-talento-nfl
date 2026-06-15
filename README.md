# Arbitraje de Talento en la NFL

Identificación de jugadores subvaluados (WR / RB / TE) mediante clustering no supervisado,
cruzando rendimiento deportivo con costo salarial para detectar oportunidades de arbitraje
de talento.

**Autores:** Meyer Hemilson y Daniela Ortega · Proyecto final de Gestión de Datos (noviembre 2025)

## Idea

Los equipos de la NFL suelen pagar por reputación o por rachas cortas. Este proyecto busca
ineficiencias de mercado: jugadores cuyo nivel de producción es propio del grupo élite pero
cuyo salario está por debajo del promedio de ese grupo. Esos jugadores son "gangas".

## Fuentes de datos

- **Rendimiento semanal** (2004-2024): API de [`nfl_data_py`](https://github.com/nflverse/nfl_data_py)
  — targets, acarreos, yardas, touchdowns y EPA (Expected Points Added).
- **Salarios** (2004-2024): web scraping de [OverTheCap](https://overthecap.com) por posición y temporada.
- **Lesiones** (2024): reportes de disponibilidad vía `nfl_data_py`.

## Metodología

1. **Obtención y limpieza.** Descarga de rendimiento y scraping de salarios. Normalización de
   nombres para poder unir ambas fuentes (p. ej. "Kenneth Walker" vs "Kenneth Walker III") y
   ajuste de los salarios por inflación del salary cap para hacerlos comparables entre años.
2. **EDA.** Correlación salario-producción (débil, ~0.29 → mercado ineficiente) y caracterización
   de jugadores élite mediante el rango intercuartílico (IQR).
3. **Modelado.** K-Means sobre los veteranos (se excluyen los novatos por tener salarios fijados
   artificialmente por convenio). El número de grupos se elige con el método del codo (k = 3).
4. **Regla de arbitraje.** Dentro del grupo élite, se seleccionan los jugadores que cobran por
   debajo del salario promedio del grupo.
5. **Riesgo de salud.** Indicador construido a partir de los reportes de lesiones, más una nube
   de palabras con las lesiones más frecuentes de la liga.
6. **Resultado.** Lista corta de jugadores con rendimiento élite, salario bajo y bajo riesgo de salud.

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook 2025-11-19-arbitraje-talento-nfl.ipynb
```

Requiere conexión a internet (descarga de datos y scraping). La primera ejecución puede tardar
varios minutos.

## Stack

Python · pandas · numpy · nfl_data_py · requests · scikit-learn · matplotlib · seaborn · wordcloud
