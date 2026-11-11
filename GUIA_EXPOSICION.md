# Guía completa y guión de exposición
## Procesos Estocásticos — Cadenas de Markov (DAT262, Cap. 3)

Este documento explica **todo el sistema**: la matemática, cada variable, cada cálculo,
cada pestaña de las aplicaciones y la arquitectura del código. Incluye **capturas reales de
la aplicación** y de **las diapositivas** para saber en todo momento de qué apartado se
está hablando. Al final hay un **guión de exposición** y un banco de **preguntas probables**.

Los números y capturas se obtuvieron con los datos locales del repositorio
(`markov-clima/data.json` y `markov-cripto/data.json`) y los valores por defecto de la app.
Versión PDF: `docs/Guia_Exposicion_Markov.pdf`.

**Cómo leer las capturas:** cada figura indica su ubicación con 📍
*App › Pestaña › Apartado*, y cada bloque del guión indica 🖼️ la diapositiva a proyectar.

---

## Índice

1. Idea central en una frase
2. El sistema completo (arquitectura)
3. Glosario: qué significa cada símbolo y variable
4. Paso 0 — Discretización: de datos continuos a estados
5. Recorrido por la interfaz, pestaña por pestaña
6. Pruebas unitarias y fe de erratas
7. Resultados con los datos reales (resumen)
8. Correspondencia diapositivas ↔ sistema
9. Guión de exposición (~20 minutos)
10. Preguntas probables del jurado y respuestas

---

## 1. Idea central en una frase

> Tomamos un fenómeno real que varía día a día (lluvia o precio), lo convertimos en
> **3 estados**, contamos cómo se pasa de un estado a otro, y con esa **matriz de
> transición P** respondemos: *¿qué pasará mañana?, ¿y en n días?, ¿qué pasa a largo
> plazo?, ¿cuánto dura una racha?, ¿realmente el modelo no tiene memoria?*

Hay **dos aplicaciones** que comparten exactamente el mismo motor matemático:

| Proyecto | Fenómeno | Dato diario Rₜ | Estados S1 / S2 / S3 | Fuente |
|---|---|---|---|---|
| `markov-clima` | Lluvia | Precipitación (mm) | Seco / Lluvia leve / Lluvia intensa | Open-Meteo |
| `markov-cripto` | Mercado | Retorno diario (%) | Bajista / Lateral / Alcista | CoinGecko (BTC, ETH), Frankfurter (divisas) |

El mensaje didáctico: **la teoría es la misma, solo cambian los datos y la regla para
definir los estados.**

![Figura 1](docs/capturas/clima_overview.jpg)
*Figura 1. Pantalla inicial de la app de clima: barra lateral de parámetros (izquierda),
métricas principales, semáforos y pestañas. 📍 App Clima › vista general.*

![Figura 2](docs/capturas/cripto_overview.jpg)
*Figura 2. Pantalla inicial de la app de mercado con Bitcoin y datos locales.
📍 App Cripto › vista general.*

---

## 2. El sistema completo (arquitectura)

### 2.1 Estructura de carpetas

```text
procesos-estocasticos-markov/
├── README.md                     # Tabla teoría → código → interfaz
├── GUIA_EXPOSICION.md            # Este documento
├── docs/                         # PDF de la guía, capturas y diapositivas exportadas
├── requirements.txt              # numpy, pandas, scipy, plotly, streamlit, requests, pytest
├── Informe_Cadenas_de_Markov_DAT262.(docx|pdf)   # Informe escrito
├── markov-clima/
│   ├── data.json                 # 1 096 días de lluvia en La Paz (2023-10-23 → 2026-10-22)
│   ├── app/core/markov_engine.py # ★ MOTOR MATEMÁTICO (idéntico en ambos proyectos)
│   ├── app/core/discretize.py    # Regla mm → estado
│   ├── app/services/data_fetcher.py  # Lee data.json o llama a Open-Meteo
│   ├── app/database/cache.py + schema.sql + cache.sqlite3  # Caché local SQLite
│   ├── app/ui/app.py             # Página Streamlit: barra lateral + gráficas de datos
│   ├── app/ui/components.py      # ★ Las 7 pestañas (idéntico en ambos proyectos)
│   └── tests/                    # pytest: valida el motor con los ejemplos del libro
└── markov-cripto/                # Misma estructura; cambia discretize.py, data_fetcher.py y app.py
    └── data.json                 # BTC, ETH (365 días) y USD/EUR, GBP, JPY (3 años)
```

### 2.2 Las 4 capas

```text
 ┌──────────────┐   ┌────────────────┐   ┌───────────────┐   ┌──────────────────┐
 │ 1. DATOS     │ → │ 2. ESTADOS     │ → │ 3. MOTOR      │ → │ 4. INTERFAZ      │
 │ data_fetcher │   │ discretize     │   │ markov_engine │   │ app.py +         │
 │ + caché SQL  │   │ Rₜ → Xₜ∈{0,1,2}│   │ analyze()     │   │ components.py    │
 └──────────────┘   └────────────────┘   └───────────────┘   └──────────────────┘
```

1. **Datos (`services/data_fetcher.py`, `database/`)**
   - Orden de búsqueda: *caché SQLite → API → `data.json` (respaldo sin internet)*.
   - `cache.covers(key, start, end)` revisa si el rango ya fue descargado; si no, se llama
     a la API y `cache.save` guarda las filas en la tabla `series(key, date, value)` y el
     rango cubierto en `meta(key, start_date, end_date, fetched_at)`.
   - `df.attrs["source"]` registra el origen (`static`, `api`, `cache`, `static-fallback`)
     y se muestra en pantalla.
   - Clima: `consecutive_mask(dates)` devuelve `valid[t] = True` si el día t+1 es
     exactamente el siguiente al día t. Sirve para **no contar transiciones falsas**
     (p. ej. 31-mar → 1-dic al filtrar por temporada).
   - Cripto: `daily_returns` calcula Rₜ = (Precioₜ − Precioₜ₋₁)/Precioₜ₋₁. CoinGecko
     gratuito solo entrega ~365 días; las divisas no cotizan fines de semana, por eso
     allí un "paso" es un **día hábil**.

2. **Estados (`core/discretize.py`)**: convierte el número continuo en S1, S2 o S3
   (sección 4).

3. **Motor (`core/markov_engine.py`)**: la función `analyze(states, k, valid)` ejecuta
   todo y devuelve un diccionario con N, P, intervalos, π (3 métodos), μ, rachas,
   autovalores, tiempo de mezcla, ergodicidad y prueba de Markov.

4. **Interfaz (`ui/app.py` + `ui/components.py`)**: Streamlit + Plotly. `app.py` arma la
   barra lateral y la vista de datos propia de cada dominio; luego llama a
   `render_analysis(...)`, que dibuja el encabezado y las 7 pestañas comunes. Lo que cambia
   entre proyectos (nombres, colores, textos) se pasa en un objeto `Domain`.

### 2.3 Barra lateral (parámetros que controla el usuario)

| Sección | Clima | Cripto | Efecto matemático |
|---|---|---|---|
| 1 · Datos | Origen (local/en vivo), ciudad, rango de fechas, **Temporada** | Activo, origen, rango | Qué trayectoria x₁…xₙ se usa |
| 2 · Estados | Umbral seco (0 mm), umbral intensa (5 mm) | Modo de umbral: Fijo ±1.5 %, Volatilidad ±z·σ, Terciles | Define la función Rₜ → Xₜ |
| 3 · Predicción | Horizonte n (1–30), estado de hoy | Igual | n en Pⁿ y el vector π₀ |

<table class="pair"><tr>
<td><img src="docs/capturas/clima_sidebar.jpg" alt="Barra lateral clima"></td>
<td><img src="docs/capturas/cripto_sidebar.jpg" alt="Barra lateral cripto"></td>
</tr></table>

*Figura 3. Barras laterales: clima (izquierda) y mercado (derecha). Las secciones
1 · Datos, 2 · Estados y 3 · Predicción controlan la trayectoria, la regla de estados, n y π₀.
📍 App Clima / App Cripto › barra lateral «⚙️ Parámetros».*

### 2.4 Cómo se ejecuta

```bash
pip install -r requirements.txt
python -m pytest markov-clima/tests markov-cripto/tests
streamlit run markov-clima/app/ui/app.py                     # http://localhost:8501
streamlit run markov-cripto/app/ui/app.py --server.port 8502 # http://localhost:8502
```

---

## 3. Glosario: qué significa cada símbolo y variable

### 3.1 Notación matemática

| Símbolo | Nombre | Significado concreto |
|---|---|---|
| t, n | Tiempo / paso | Un día (o día hábil en divisas) |
| T = {1,…,n} | Conjunto de índices | Los días de la muestra |
| Ω | Espacio muestral | Todas las secuencias posibles de lluvia/precio |
| ω₀ | Un resultado | "La historia que realmente ocurrió" |
| Rₜ | Variable observada | mm de lluvia o retorno del día t (continua) |
| Xₜ | Estado del proceso | S1, S2 o S3 en el día t (discreto) |
| S = {S1,S2,S3} | Espacio de estados | k = 3 estados |
| {Xₜ : t ∈ T} | Proceso estocástico | Familia de variables aleatorias indexada por el tiempo |
| i, j, h, m, r | Índices de estado | i = hoy, j = mañana, h = ayer, m/r = estado intermedio |
| Nᵢⱼ | Conteo de transiciones | Veces que a un día en i le siguió uno en j |
| Nᵢ· | Total de la fila i | Σⱼ Nᵢⱼ = veces que se salió del estado i |
| pᵢⱼ | Probabilidad de transición | P(Xₜ₊₁ = j \| Xₜ = i) |
| p̂ᵢⱼ | Estimador de pᵢⱼ | Nᵢⱼ / Nᵢ· |
| P | Matriz de transición | Matriz 3×3 con los pᵢⱼ; cada fila suma 1 |
| pᵢᵢ | Persistencia | Probabilidad de quedarse en el mismo estado |
| pᵢⱼ⁽ⁿ⁾ | Transición en n pasos | Entrada (i,j) de Pⁿ |
| π₀ | Distribución inicial | Vector fila; si hoy es Seco: (1, 0, 0) |
| πₙ | Distribución en el paso n | πₙ = π₀Pⁿ |
| π | Distribución estacionaria | Vector que cumple πP = π, Σπᵢ = 1 |
| μᵢ | Tiempo medio de retorno | 1/πᵢ: pasos promedio entre dos visitas a i |
| d̄ᵢ | Duración media de racha (MTTF) | 1/(1−pᵢᵢ) |
| λ₁, λ₂, λ₃ | Autovalores de P | λ₁ = 1 siempre; \|λ₂\| mide la velocidad de convergencia |
| d(n) | Distancia de variación total | maxᵢ ½ Σⱼ \|pᵢⱼ⁽ⁿ⁾ − πⱼ\| |
| t_mix | Tiempo de mezcla | Menor n con d(n) ≤ 1 % |
| d(i) | Período del estado i | mcd{n ≥ 1 : pᵢᵢ⁽ⁿ⁾ > 0} |
| Nₕᵢⱼ | Conteo de 2.º orden | Veces que (ayer, hoy, mañana) = (h, i, j) |
| Eₕᵢⱼ | Frecuencia esperada bajo H₀ | Nₕᵢ·N·ᵢⱼ / N·ᵢ· |
| χ², gl, p-valor, α | Prueba estadística | Contraste de Anderson–Goodman, α = 0.05 |
| z | Cuantil normal | 1.96 para IC 95 % (y también el multiplicador de σ en cripto) |
| σ | Desviación típica de los retornos | Para umbrales por volatilidad |

### 3.2 Variables del código (claves que devuelve `analyze`)

| Clave | Contenido | Función que lo calcula |
|---|---|---|
| `N` | Matriz de conteos Nᵢⱼ | `transition_counts` |
| `P` | Matriz estimada p̂ᵢⱼ | `transition_matrix` |
| `P_lo`, `P_hi` | Límites del IC 95 % de cada p̂ᵢⱼ | `transition_ci` |
| `unobserved` | Estados sin datos (fila rellenada con 1/3) | `unobserved_states` |
| `pi` | π por sistema lineal | `stationary` |
| `pi_eig` | π por autovector | `stationary_eig` |
| `pi_power`, `power_iters` | π por método de potencia y nº de iteraciones | `stationary_power` |
| `mu` | μᵢ = 1/πᵢ | `mean_return_times` |
| `sojourn` | 1/(1−pᵢᵢ) | `mean_sojourn_times` |
| `emp_freq` | % del tiempo observado en cada estado | `empirical_distribution` |
| `emp_return` | Retorno promedio observado | `empirical_return_times` |
| `emp_sojourn` | Racha promedio observada | `empirical_sojourn_times` |
| `eigenvalues`, `lambda2` | Autovalores ordenados y \|λ₂\| | `eigenvalues` |
| `mixing` | Tiempo de mezcla (ε = 0.01) | `mixing_time` |
| `ergodicity` | Irreducible, aperiódica, regular, ergódica, clases, períodos | `ergodicity_report` |
| `markov` | χ², gl, p-valor, N3, P2, máx diferencia | `markov_property_test` |
| `n_obs`, `n_trans` | Nº de días y nº de transiciones contadas | — |

Otras variables: `states` (array de 0,1,2), `valid` (máscara de días consecutivos),
`pi0` / `s0` / `inicio` (estado de hoy), `n_steps` (horizonte), `leve`, `intensa`,
`bajista`, `alcista` (umbrales), `K = 3`.

> **Convención:** en el código los estados van de 0 a 2; en pantalla se muestran como S1–S3.
> Las distribuciones son **vectores fila** y se multiplican por la izquierda: πₙ = π₀·Pⁿ.

---

## 4. Paso 0 — Discretización: de datos continuos a estados

Un proceso estocástico es X: T × Ω → S. Los datos reales son continuos (mm, %), así que
necesitamos una **regla** que asigne a cada día uno de 3 estados.

### 4.1 Clima (`precip_to_states`)

```text
        ⎧ S1 Seco            si Rₜ ≤ 0 mm
  Xₜ =  ⎨ S2 Lluvia leve     si 0 < Rₜ < 5 mm
        ⎩ S3 Lluvia intensa  si Rₜ ≥ 5 mm
```

Ambos umbrales se pueden mover desde la barra lateral. Filtro **Temporada**: el modelo
supone que P no cambia en el tiempo (homogeneidad); como la lluvia en La Paz es muy
estacional, conviene estimar P solo con meses parecidos:
Lluvias (Dic–Mar), Seca (May–Ago), Transición (Abr, Sep–Nov).

![Figura 4](docs/capturas/c0_serie.jpg)
*Figura 4. Serie de precipitación Rₜ; cada barra es un día coloreado según su estado Xₜ.
La línea punteada es el umbral de lluvia intensa (5 mm). 📍 App Clima › ① Datos y estados ›
«Serie observada Rₜ coloreada por estado Xₜ».*

![Figura 5](docs/capturas/c0_estacional.jpg)
*Figura 5. Proporción de cada estado por mes: de diciembre a marzo casi no hay días secos
y de mayo a agosto casi todos lo son. Esta es la razón del filtro «Temporada».
📍 App Clima › ① Datos y estados › «Estacionalidad».*

### 4.2 Cripto/divisas (`returns_to_states`)

Primero el **retorno simple**: Rₜ = (Precioₜ − Precioₜ₋₁) / Precioₜ₋₁.

```text
        ⎧ S1 Bajista   si Rₜ < u_baj
  Xₜ =  ⎨ S2 Lateral   si u_baj ≤ Rₜ ≤ u_alc
        ⎩ S3 Alcista   si Rₜ > u_alc
```

Tres formas de elegir los umbrales:

| Modo | Umbrales | Por qué existe |
|---|---|---|
| Fijo | ±1.5 % (editable) | Criterio clásico, ideal para BTC/ETH |
| Volatilidad | media ± z·σ (z = 0.5 por defecto) | Las divisas casi nunca se mueven ±1.5 %; se adapta al activo |
| Terciles | percentiles 33.3 y 66.7 | Cada estado recibe ~1/3 de los días (estados equiprobables) |

Si un estado tiene menos de 10 días la app avisa: su fila de P será poco confiable.

![Figura 6](docs/capturas/k0_retornos.jpg)
*Figura 6. Bitcoin: retornos diarios coloreados por estado (arriba) e histograma con los
cortes ±1.5 % (abajo). La masa central gris es el estado Lateral.
📍 App Cripto › ① Datos y estados › «Retornos Rₜ» y «Distribución de retornos».*

![Figura 7](docs/capturas/eur_overview.jpg)
*Figura 7. USD/EUR con umbrales por **Volatilidad (±z·σ)**: la app calcula los cortes
−0.22 % y +0.20 %; un paso es un **día hábil**. 📍 App Cripto › Activo = USD/EUR ›
2 · Estados › Umbrales = Volatilidad.*

![Figura 8](docs/capturas/e0_retornos.jpg)
*Figura 8. Retornos de USD/EUR: con ±1.5 % casi todos los días serían «Lateral»; con ±0.5σ
los tres estados tienen datos suficientes. 📍 App Cripto (USD/EUR) › ① Datos y estados.*

---

## 5. Recorrido por la interfaz, pestaña por pestaña

### 5.0 Encabezado (siempre visible)

![Figura 9](docs/capturas/clima_header.jpg)
*Figura 9. Encabezado común a todas las pestañas. 📍 App Clima › parte superior.*

- **Transiciones observadas**: `n_trans` (pares de días consecutivos) y `n_obs` (días).
- **π₁, π₂, π₃** con su **μᵢ = 1/πᵢ** debajo.
- Tres semáforos:
  1. ¿Cadena **ergódica**? (π existe, es única y no depende del inicio)
  2. **Propiedad de Markov**: p-valor y si se rechaza al 5 %.
  3. **Tiempo de mezcla**: "la cadena olvida su estado inicial en ≈ t_mix días".

---

### ① Datos y estados — *Def. 1.1 proceso estocástico, espacio de estados*

**Qué muestra:** la serie original coloreada por estado, la estacionalidad por mes (clima),
el precio, los retornos e histograma con los cortes (cripto), la frecuencia de cada estado,
la regla de discretización en LaTeX y los primeros 20 estados de la trayectoria
(Figuras 4–8).

![Figura 10](docs/capturas/c0_elementos.jpg)
*Figura 10. Elementos formales del proceso (T, S, Ω, variable observada, trayectoria),
regla de discretización y frecuencia de cada estado. 📍 App Clima › ① Datos y estados ›
«Elementos del proceso».*

**Matemática:**
- {Xₜ : t ∈ T}, T = {1,…,n}: el proceso.
- S = {S1, S2, S3}: espacio de estados finito → **cadena de tiempo y estado discretos (CMTD)**.
- La secuencia observada x₁, x₂, …, xₙ es **una sola trayectoria** X(·, ω₀).

**Qué decir:** "Aquí convertimos el fenómeno continuo en una cadena. Cada barra es un día y
su color es el estado que le asignamos."

---

### ② Matriz P — *Def. 3.1 matriz estocástica + IC 95 %*

**Cálculo 1 — Conteos.** Se recorre la trayectoria y por cada par (Xₜ, Xₜ₊₁) = (i, j) se suma
1 a Nᵢⱼ (solo si `valid` indica días consecutivos).

**Cálculo 2 — Estimador de máxima verosimilitud:**

    p̂ᵢⱼ = Nᵢⱼ / Nᵢ· = Nᵢⱼ / Σₘ Nᵢₘ,     con pᵢⱼ ≥ 0 y Σⱼ pᵢⱼ = 1

*Por qué es MV:* la verosimilitud de la trayectoria es ∏ pᵢⱼ^Nᵢⱼ; maximizándola con la
restricción Σⱼ pᵢⱼ = 1 (multiplicadores de Lagrange) sale exactamente Nᵢⱼ/Nᵢ·.

![Figura 11](docs/capturas/c1_matriz.jpg)
*Figura 11. Fórmula del estimador, mapa de calor de los conteos Nᵢⱼ (izquierda) y matriz
P (derecha). Filas = hoy (i), columnas = mañana (j). 📍 App Clima › ② Matriz P.*

**Ejemplo real — La Paz, todo el año (1 096 días, 1 095 transiciones):**

```text
            Seco  Leve  Intensa   Nᵢ·            Seco    Leve    Intensa
N =  Seco  [ 313   108    12 ]    433     P = [ 0.7229  0.2494  0.0277 ]
     Leve  [ 110   273    88 ]    471         [ 0.2335  0.5796  0.1868 ]
     Int.  [  10    89    92 ]    191         [ 0.0524  0.4660  0.4817 ]
```

Fila S1 paso a paso: p̂₁₁ = 313/433 = 0.7229; p̂₁₂ = 108/433 = 0.2494; p̂₁₃ = 12/433 = 0.0277;
suma = 1.0000 ✓.

![Figura 12](docs/capturas/c1_fila.jpg)
*Figura 12. Cálculo paso a paso de una fila (se elige el estado de partida con los
botones). 📍 App Clima › ② Matriz P › «Cálculo paso a paso de una fila».*

**Lectura:** si hoy está seco, mañana sigue seco con 72.3 % (persistencia p₁₁). Después de
un día de lluvia intensa casi nunca viene un día seco (5.2 %).

**Cálculo 3 — Intervalo de confianza de Wald (95 %):**

    p̂ᵢⱼ ± 1.96 · √( p̂ᵢⱼ(1 − p̂ᵢⱼ) / Nᵢ· )

Se recorta a [0, 1]. **Menos datos en la fila (Nᵢ· chico) → intervalo más ancho → menos
confianza.** Ej.: p̂₁₁ = 0.7229 con N₁· = 433 → 0.7229 ± 0.042 ≈ [0.681, 0.765].

![Figura 13](docs/capturas/c1_ic.jpg)
*Figura 13. Matriz estimada con su intervalo de confianza al 95 % en cada celda y la
comprobación Σ fila = 1. 📍 App Clima › ② Matriz P › «Matriz estimada con intervalos de
confianza».*

**Caso especial:** si un estado nunca aparece (Nᵢ· = 0), su fila se rellena con 1/3 para
que P siga siendo estocástica, y la app lo advierte.

![Figura 14](docs/capturas/k1_matriz.jpg)
*Figura 14. La misma pestaña en la app de mercado (Bitcoin): las tres filas de P son muy
parecidas, primera pista de que el mercado tiene poca memoria. 📍 App Cripto › ② Matriz P.*

---

### ③ Propiedad de Markov — *ausencia de memoria*

**Definición:**

    P(Xₙ₊₁ = j | Xₙ = i, Xₙ₋₁ = h, …, X₀) = P(Xₙ₊₁ = j | Xₙ = i) = pᵢⱼ

"El futuro depende del pasado solo a través del presente."

![Figura 15](docs/capturas/c2_hipotesis.jpg)
*Figura 15. Definición, hipótesis H₀/H₁ y fórmula del estadístico χ².
📍 App Clima › ③ Propiedad de Markov.*

**Contraste de Anderson–Goodman (orden 1 vs orden 2):**

- H₀: P(j | i, h) = pᵢⱼ para todo h (no importa ayer): cadena de orden 1.
- H₁: depende de h: hay memoria más larga.

Procedimiento (`markov_property_test`):
1. Contar tripletas Nₕᵢⱼ = #{(Xₜ₋₁, Xₜ, Xₜ₊₁) = (h, i, j)}.
2. Para cada estado presente i se arma una tabla de contingencia 3×3: filas = ayer h,
   columnas = mañana j.
3. Frecuencia esperada si ayer no importa: Eₕᵢⱼ = Nₕᵢ· · N·ᵢⱼ / N·ᵢ· (fila × columna / total).
4. Estadístico: χ² = Σᵢ Σₕ,ⱼ (Nₕᵢⱼ − Eₕᵢⱼ)² / Eₕᵢⱼ
5. Grados de libertad: gl = Σᵢ (rᵢ − 1)(cᵢ − 1) → con 3 tablas 3×3 completas: 3·(2·2) = **12**.
6. p-valor = P(χ²₁₂ > χ²obs). Si p > 0.05 no se rechaza H₀.

También muestra **máx |P(j|i,h) − pᵢⱼ|** y una tabla comparando las probabilidades
condicionadas a dos días contra las de un día.

![Figura 16](docs/capturas/c2_resultado.jpg)
*Figura 16. Resultado con **todo el año**: χ² = 58.28, p-valor ≈ 0 → se rechaza H₀.
📍 App Clima › ③ Propiedad de Markov (Temporada = Todo el año).*

![Figura 17](docs/capturas/c2_tabla.jpg)
*Figura 17. Evidencia empírica: P(j | i, h) para cada combinación ayer–hoy frente a pᵢⱼ.
📍 App Clima › ③ Propiedad de Markov › «Evidencia empírica».*

![Figura 18a](docs/capturas/clima_header_lluvias.jpg)
![Figura 18b](docs/capturas/c2_resultado_lluvias.jpg)
*Figura 18. Mismo análisis con **Temporada = Época de lluvias (Dic–Mar)**: 361
transiciones, p-valor = 0.099 → **no se rechaza H₀**; π cambia a (12.0 %, 58.8 %, 29.2 %) y
la cadena olvida en 5 días. 📍 App Clima › barra lateral › Temporada = Época de lluvias ›
③ Propiedad de Markov.*

![Figura 19](docs/capturas/k2_resultado.jpg)
*Figura 19. Bitcoin: χ² = 5.88, p-valor = 0.92 → no se rechaza H₀.
📍 App Cripto › ③ Propiedad de Markov.*

**Resultados reales:**

| Datos | χ² | gl | p-valor | Conclusión |
|---|---|---|---|---|
| La Paz, todo el año | 58.28 | 12 | ≈ 0.00000005 | Se rechaza H₀ (hay memoria por estacionalidad) |
| La Paz, época de lluvias | 18.60 | 12 | 0.099 | No se rechaza: Markov de orden 1 es adecuado |
| BTC, umbral ±1.5 % | 5.88 | 12 | 0.92 | No se rechaza |
| USD/EUR, volatilidad z = 0.5 | 11.41 | 12 | 0.49 | No se rechaza |

**Mensaje clave:** con todo el año se rechaza porque **P no es constante** (llueve en
verano, no en invierno). Al filtrar por temporada se cumple el supuesto de homogeneidad y la
prueba ya no rechaza. Esto justifica el filtro "Temporada".

---

### ④ Predicción Pⁿ — *Ejemplo 3.1, Chapman–Kolmogorov*

**Fórmulas:**

    pᵢⱼ⁽ⁿ⁾ = [Pⁿ]ᵢⱼ
    pᵢⱼ⁽ᵐ⁺ⁿ⁾ = Σᵣ pᵢᵣ⁽ᵐ⁾ · pᵣⱼ⁽ⁿ⁾        (Chapman–Kolmogorov)
    πₙ = π₀ · Pⁿ = πₙ₋₁ · P

![Figura 20](docs/capturas/c3_formula.jpg)
*Figura 20. Ecuaciones de Chapman–Kolmogorov, el cálculo π₇ = π₀·P⁷ partiendo de «Seco» y
las tres probabilidades resultantes comparadas con π. 📍 App Clima › ④ Predicción Pⁿ
(horizonte n = 7, estado de hoy = S1 Seco).*

**Qué muestra:**
- πₙ calculado con π₀ = vector unitario del "estado de hoy".
- Tres tarjetas P(Xₙ = j | X₀ = i) con la diferencia en puntos porcentuales vs πⱼ
  (si es ≈ 0, el estado de hoy ya no influye).
- Tabla de la recursión πₙ₊₁ = πₙP para n = 0…N.
- Mapa de calor de Pⁿ.
- **Cálculo manual de un elemento de P²** (selectores i, j).

![Figura 21](docs/capturas/c3_recursion.jpg)
*Figura 21. Recursión πₙ = πₙ₋₁·P (tabla) y matriz P⁷ (mapa de calor): sus filas ya son
casi iguales. 📍 App Clima › ④ Predicción Pⁿ › «Recursión» y «Matriz Pⁿ».*

**Ejemplo real (La Paz, todo el año), de Seco a Intensa en 2 días:**

    p₁₃⁽²⁾ = p₁₁p₁₃ + p₁₂p₂₃ + p₁₃p₃₃
           = (0.7229)(0.0277) + (0.2494)(0.1868) + (0.0277)(0.4817)
           = 0.0200 + 0.0466 + 0.0133 = 0.0800

"Hay que sumar **todos los caminos intermedios**: eso es exactamente multiplicar matrices."

![Figura 22](docs/capturas/c3_manual.jpg)
*Figura 22. Cálculo manual de p₁₃⁽²⁾ con los selectores «Desde i» / «Hasta j».
📍 App Clima › ④ Predicción Pⁿ › «Cálculo manual de un elemento de P²».*

**Predicción a 7 días partiendo de Seco:** π₇ = (0.4079, 0.4233, 0.1688) frente a
π = (0.3949, 0.4292, 0.1758): a 7 días el estado inicial solo influye ~1.3 puntos porcentuales.

---

### ⑤ Distribución estacionaria π — *Ej. 3.2 y Aplicación 7.2*

**Definición:** el vector que **no cambia** al aplicar un paso:

    π P = π,     π₁ + π₂ + π₃ = 1,    πᵢ ≥ 0

Escrito ecuación por ecuación: πⱼ = Σᵢ πᵢ pᵢⱼ ("lo que entra a j = lo que hay en j").

**Método 1 — Sistema lineal (`stationary`):** (Pᵀ − I)πᵀ = 0 tiene una ecuación redundante
(las filas de P suman 1). Se reemplaza la última fila por (1, 1, 1) y se resuelve:

    A πᵀ = (0, 0, 1)ᵀ,    A = Pᵀ − I con última fila = 1

Si A es singular (cadena reducible) se usa mínimos cuadrados.

![Figura 23](docs/capturas/c4_sistema.jpg)
*Figura 23. Ecuaciones de balance con los valores de P, el sistema A·πᵀ = b y la
verificación πP ≈ π. 📍 App Clima › ⑤ Distribución estacionaria π.*

**Método 2 — Autovector (`stationary_eig`):** π es el **autovector izquierdo de P con
autovalor λ = 1** (autovector derecho de Pᵀ), normalizado para sumar 1.

**Método 3 — Potencia (`stationary_power`):** empezar en (1/3, 1/3, 1/3) y repetir π ← πP
hasta que el cambio sea < 10⁻¹²; es la idea de PageRank (Ej. 3.3). La app muestra cuántas
iteraciones necesitó.

Los tres dan el mismo vector → validación cruzada.

![Figura 24](docs/capturas/c4_metodos.jpg)
*Figura 24. Los tres métodos dan el mismo π hasta la sexta cifra decimal.
📍 App Clima › ⑤ Distribución estacionaria π › «Tres métodos, mismo resultado».*

**Tiempos característicos:**

| Fórmula | Nombre | Significado |
|---|---|---|
| μᵢ = 1/πᵢ | Tiempo medio de retorno (Kac) | Días promedio entre dos visitas a i |
| d̄ᵢ = 1/(1 − pᵢᵢ) | Duración media de racha (MTTF) | La permanencia en i es geométrica con prob. de salida 1 − pᵢᵢ |

La tabla compara **teoría vs observado** (frecuencia real, retorno real, racha real): eso es el
**teorema ergódico** en acción.

![Figura 25](docs/capturas/c4_tiempos.jpg)
*Figura 25. Tiempos característicos: π teórica vs frecuencia observada, μᵢ = 1/πᵢ vs retorno
observado, racha 1/(1−pᵢᵢ) vs racha observada. 📍 App Clima › ⑤ Distribución estacionaria π ›
«Tiempos característicos».*

**Ejemplo real (La Paz, todo el año):**

| Estado | πᵢ | Frecuencia observada | μᵢ = 1/πᵢ | Racha 1/(1−pᵢᵢ) |
|---|---|---|---|---|
| Seco | 39.49 % | 39.51 % | 2.53 días | 3.61 días |
| Lluvia leve | 42.92 % | 42.97 % | 2.33 días | 2.38 días |
| Lluvia intensa | 17.58 % | 17.52 % | 5.69 días | 1.93 días |

![Figura 26](docs/capturas/c4_ergodico.jpg)
*Figura 26. Barras π teórica vs frecuencia observada y la interpretación automática.
📍 App Clima › ⑤ Distribución estacionaria π › «Teorema ergódico».*

**Lectura:** a largo plazo el 17.6 % de los días tiene lluvia intensa; después de una, pasan
en promedio 5.7 días hasta la siguiente; una racha seca dura en promedio 3.6 días.

---

### ⑥ Convergencia y ergodicidad — *Propiedad de convergencia, Fig. 3.1, clasificación*

**Teorema:** si la cadena es **finita, irreducible y aperiódica** ⇒ es **ergódica**:

    lim (n→∞) pᵢⱼ⁽ⁿ⁾ = πⱼ  para todo i,       lim Pⁿ = 1·π  (todas las filas iguales a π)

![Figura 27](docs/capturas/c5_convergencia.jpg)
*Figura 27. πₙ partiendo de «Seco»: cada curva llega a su πⱼ (líneas punteadas); la vertical
marca el horizonte n elegido. 📍 App Clima › ⑥ Convergencia y ergodicidad.*

**Gráficas:**
1. **πₙ vs n** partiendo del estado de hoy, con líneas punteadas en πⱼ: las curvas llegan al
   equilibrio (Figura 27).
2. **Pérdida de memoria:** 3 paneles, uno por estado destino j; cada curva es "desde i". Las 3
   curvas se juntan en πⱼ: el punto de partida deja de importar (Figura 28).
3. **d(n) en escala log:** distancia de variación total

       d(n) = maxᵢ ‖Pⁿ(i,·) − π‖_TV = maxᵢ ½ Σⱼ |pᵢⱼ⁽ⁿ⁾ − πⱼ|

   y la recta de referencia |λ₂|ⁿ. Como P = Σ λₖ·(proyectores), el error decae como
   **d(n) ≈ C·|λ₂|ⁿ**: cuanto más chico |λ₂|, más rápido se olvida el pasado.
   **Tiempo de mezcla** = primer n con d(n) ≤ 1 % (Figura 29).

![Figura 28](docs/capturas/c5_memoria.jpg)
*Figura 28. Pérdida de memoria: en cada panel las tres curvas (una por estado inicial) se
juntan en πⱼ. 📍 App Clima › ⑥ Convergencia y ergodicidad › «Pérdida de memoria».*

![Figura 29](docs/capturas/c5_dn.jpg)
*Figura 29. d(n) en escala logarítmica junto a |λ₂|ⁿ, autovalores de P y tiempo de mezcla
(8 días). 📍 App Clima › ⑥ Convergencia y ergodicidad › «Velocidad de convergencia».*

**Ejemplos reales:**

| Datos | Autovalores | \|λ₂\| | Tiempo de mezcla |
|---|---|---|---|
| La Paz, todo el año | 1, 0.588, 0.196 | 0.588 | 8 días |
| La Paz, lluvias | 1, 0.367, 0.015 | 0.367 | 5 días |
| BTC | 1, 0.043, −0.037 | 0.043 | 2 días |
| USD/EUR | 1, −0.036, −0.006 | 0.036 | 2 días |

Interpretación: el clima tiene **memoria real** (8 días); el mercado casi no tiene
(\|λ₂\| ≈ 0, las filas de P son casi iguales → los retornos se comportan casi como
independientes, consistente con la hipótesis de mercado eficiente / paseo aleatorio).

![Figura 30](docs/capturas/k5_memoria.jpg)
*Figura 30. Bitcoin: las curvas se juntan en 1–2 pasos (comparar con la Figura 28).
📍 App Cripto › ⑥ Convergencia y ergodicidad › «Pérdida de memoria».*

**Clasificación de estados (`classify_states`):**

| Concepto | Definición | Cómo lo calcula el código |
|---|---|---|
| Accesible i → j | pᵢⱼ⁽ⁿ⁾ > 0 para algún n ≥ 0 | `reachability`: clausura transitiva de la matriz booleana P > 0 |
| Se comunican i ↔ j | i → j y j → i | `communicating_classes`: R ∧ Rᵀ |
| Irreducible | Una sola clase (todos se comunican) | `is_irreducible` |
| Recurrente / transitorio | El regreso es seguro / no | En cadenas finitas: clase recurrente ⇔ **cerrada** (no sale probabilidad) |
| Período d(i) | mcd{n ≥ 1 : pᵢᵢ⁽ⁿ⁾ > 0} | `period`: potencias booleanas hasta 2k² |
| Aperiódica | d(i) = 1 ∀i (basta pᵢᵢ > 0) | `is_aperiodic` |
| Regular | ∃ m con Pᵐ > 0 en todas las entradas | `is_regular`, cota de Wielandt m ≤ k² − 2k + 2 = 5 |
| Ergódica | Irreducible + aperiódica (+ finita) | `ergodicity_report` |

En nuestros datos P > 0 en todas sus entradas ⇒ irreducible, aperiódica, regular y ergódica.

![Figura 31](docs/capturas/c5_clasif.jpg)
*Figura 31. Clasificación: irreducible, aperiódica, regular y ergódica; una sola clase
comunicante, todos los estados recurrentes con período 1. 📍 App Clima › ⑥ Convergencia y
ergodicidad › «Clasificación de estados».*

**Simulación Monte Carlo (Ejercicio 3.2, `simulate`):** se generan 1 000 a 100 000 pasos
artificiales con la P estimada usando el **método de la transformada inversa**: se toma
u ~ U(0,1) y el siguiente estado es el primer j con Σₘ≤ⱼ pᵢₘ > u (acumulada de la fila).
La gráfica muestra la fracción acumulada (1/t)·Σ 1{Xₛ = j} convergiendo a πⱼ (el **teorema
ergódico**) y la tabla da el error absoluto (semilla 42, reproducible).

![Figura 32](docs/capturas/c5_montecarlo.jpg)
*Figura 32. Simulación Monte Carlo de 10 000 pasos: la fracción acumulada en cada estado
converge a π; la tabla muestra el error absoluto. 📍 App Clima › ⑥ Convergencia y
ergodicidad › «Simulación Monte Carlo».*

---

### 📘 Teoría DAT262

Resumen en 7 bloques (proceso estocástico, propiedad de Markov, matriz de transición,
Chapman–Kolmogorov, clasificación, estacionaria, teorema ergódico). Recordatorio del
supuesto clave: **homogeneidad temporal** (P no cambia con t).

![Figura 33](docs/capturas/c6_teoria.jpg)
*Figura 33. Resumen teórico del Capítulo 3. 📍 App Clima › 📘 Teoría DAT262.*

---

## 6. Pruebas unitarias y fe de erratas

`tests/test_engine.py` valida el motor contra los ejemplos resueltos del libro:

| Prueba | Qué verifica |
|---|---|
| Ej. 3.1 (servidor web: Operativo, Degradado, Caído) | Fila 1 de P² = (0.841, 0.107, 0.052); π₃ desde Operativo = (0.805, 0.128, 0.067) |
| Ej. 3.2 | Los 3 métodos dan π = (170, 37, 22)/229 |
| Aplicación 7.2 (enlace ISP) | π = (5/6, 1/8, 1/24); MTTF del estado Normal = 1/(1−0.95) = 20 |
| Estimación desde trayectoria | Filas suman 1, πP = π, IC contiene a p̂ |
| Huecos | Transiciones entre días no consecutivos no se cuentan |
| Teorema ergódico | Con 50 000 pasos simulados: frecuencias ≈ π, retornos ≈ 1/π, rachas ≈ 1/(1−pᵢᵢ) |
| Convergencia | λ₁ = 1, d(60) < 10⁻⁶, tiempo de mezcla entre 5 y 20 |
| Clasificación | Detecta cadenas reducibles y periódicas |

**Fe de erratas detectada:** en la Aplicación 7.2 el texto reporta π ≈ (0.813, 0.136, 0.051),
pero ese vector **no cumple** πP = π. La solución exacta es π = (5/6, 1/8, 1/24) ≈
(0.8333, 0.1250, 0.0417) → disponibilidad 83.3 %. Buen punto para mencionar: *las pruebas
automáticas sirvieron para verificar el propio libro.*

---

## 7. Resultados con los datos reales (resumen)

| | La Paz (año) | La Paz (lluvias) | BTC (±1.5 %) | USD/EUR (±0.5σ) |
|---|---|---|---|---|
| Días / transiciones | 1 096 / 1 095 | 364 / 361 | 364 / 363 | 764 / 763 |
| π (S1, S2, S3) | 0.395, 0.429, 0.176 | 0.120, 0.588, 0.292 | 0.220, 0.601, 0.179 | 0.267, 0.473, 0.260 |
| Persistencias pᵢᵢ | 0.72, 0.58, 0.48 | 0.21, 0.64, 0.53 | 0.26, 0.61, 0.14 | 0.27, 0.46, 0.23 |
| p-valor Markov | ≈ 0.000 | 0.099 | 0.92 | 0.49 |
| \|λ₂\| | 0.588 | 0.367 | 0.043 | 0.036 |
| Tiempo de mezcla | 8 días | 5 días | 2 días | 2 días hábiles |

Umbrales USD/EUR calculados: −0.217 % y +0.204 %.

---

## 8. Correspondencia diapositivas ↔ sistema

Las presentaciones (`markov-clima/Analizador_Estocástico_del_Clima_en_La_Paz.pptx` y
`markov-cripto/Analizador_Estocástico_Cripto.pptx`) se exportaron como imágenes en
`docs/diapositivas/`. Esta tabla indica qué apartado del sistema explica cada una.

### 8.1 Presentación del clima (15 diapositivas)

<table class="slides">
<tr><td><img src="docs/diapositivas/clima-01.jpg"><br><b>C1 · Portada</b></td>
<td><img src="docs/diapositivas/clima-02.jpg"><br><b>C2 · Motivación</b>: por qué un modelo probabilístico (§1)</td></tr>
<tr><td><img src="docs/diapositivas/clima-03.jpg"><br><b>C3 · Espacio de estados</b> → pestaña ① (§4.1, Fig. 10)</td>
<td><img src="docs/diapositivas/clima-04.jpg"><br><b>C4 · Propiedad de Markov</b> → pestaña ③ (Fig. 15)</td></tr>
<tr><td><img src="docs/diapositivas/clima-05.jpg"><br><b>C5 · Matriz P</b> → pestaña ② (Fig. 11)</td>
<td><img src="docs/diapositivas/clima-06.jpg"><br><b>C6 · Predicción Pⁿ</b> → pestaña ④ (Fig. 20–21)</td></tr>
<tr><td><img src="docs/diapositivas/clima-07.jpg"><br><b>C7 · Estacionaria π</b> → pestaña ⑤ (Fig. 23)</td>
<td><img src="docs/diapositivas/clima-08.jpg"><br><b>C8 · Tiempos de retorno μᵢ</b> → pestaña ⑤ (Fig. 25)</td></tr>
<tr><td><img src="docs/diapositivas/clima-09.jpg"><br><b>C9 · De la fórmula al código</b>: método 1 de π (Fig. 23–24)</td>
<td><img src="docs/diapositivas/clima-10.jpg"><br><b>C10 · Arquitectura</b> → §2</td></tr>
<tr><td><img src="docs/diapositivas/clima-11.jpg"><br><b>C11 · Heatmap de transiciones</b> → pestaña ② (Fig. 11)</td>
<td><img src="docs/diapositivas/clima-12.jpg"><br><b>C12 · Teorema ergódico / convergencia</b> → pestaña ⑥ (Fig. 27)</td></tr>
<tr><td><img src="docs/diapositivas/clima-13.jpg"><br><b>C13 · Producto final</b> → demo en vivo (Fig. 1)</td>
<td><img src="docs/diapositivas/clima-14.jpg"><br><b>C14 · Conclusión</b></td></tr>
<tr><td><img src="docs/diapositivas/clima-15.jpg"><br><b>C15 · Preguntas</b> (§10)</td><td></td></tr>
</table>

### 8.2 Presentación de mercado (11 diapositivas)

<table class="slides">
<tr><td><img src="docs/diapositivas/cripto-01.jpg"><br><b>K1 · Portada</b></td>
<td><img src="docs/diapositivas/cripto-02.jpg"><br><b>K2 · Contexto</b>: DAT262 aplicado al mercado</td></tr>
<tr><td><img src="docs/diapositivas/cripto-03.jpg"><br><b>K3 · Discretización</b> → §4.2, pestaña ① (Fig. 6)</td>
<td><img src="docs/diapositivas/cripto-04.jpg"><br><b>K4 · Propiedad de Markov</b> → pestaña ③ (Fig. 19)</td></tr>
<tr><td><img src="docs/diapositivas/cripto-05.jpg"><br><b>K5 · Matriz P</b> → pestaña ② (Fig. 14)</td>
<td><img src="docs/diapositivas/cripto-06.jpg"><br><b>K6 · Largo plazo</b> → pestañas ⑤ y ⑥</td></tr>
<tr><td><img src="docs/diapositivas/cripto-07.jpg"><br><b>K7 · Arquitectura</b> → §2</td>
<td><img src="docs/diapositivas/cripto-08.jpg"><br><b>K8 · Heatmap y μᵢ</b> → pestañas ② y ⑤</td></tr>
<tr><td><img src="docs/diapositivas/cripto-09.jpg"><br><b>K9 · Curvas de convergencia</b> → pestaña ⑥ (Fig. 30)</td>
<td><img src="docs/diapositivas/cripto-10.jpg"><br><b>K10 · Despliegue</b> (QR y URL)</td></tr>
<tr><td><img src="docs/diapositivas/cripto-11.jpg"><br><b>K11 · Síntesis</b></td><td></td></tr>
</table>

### 8.3 ⚠️ Diferencias entre las diapositivas y el sistema real

Las diapositivas usan **valores ilustrativos** y describen algunas tecnologías que no son las
que usa el código. Si el jurado compara la diapositiva con la app en vivo, conviene
anticiparlo: *"en la diapositiva usamos una matriz de ejemplo; los valores reales con los
datos son los que vemos en la app"*.

| Diapositiva | Dice | Sistema real (app con datos locales) |
|---|---|---|
| C5, C11 | P = [[0.7, 0.2, 0.1], [0.3, 0.4, 0.3], [0.2, 0.4, 0.4]] | P = [[0.723, 0.249, 0.028], [0.234, 0.580, 0.187], [0.052, 0.466, 0.482]] |
| C7, C12 | π = (6/13, 4/13, 3/13) ≈ (0.46, 0.31, 0.23) (correcto **para la P de ejemplo**) | π = (0.395, 0.429, 0.176) |
| C8 | μ = 2.16, 3.25, 4.33 días | μ = 2.53, 2.33, 5.69 días |
| C12 | Olvida el estado inicial en ~10 pasos | Tiempo de mezcla = 8 días |
| C10 | Dataset CSV (SENAMHI), Flask/Streamlit, Matplotlib/Seaborn | `data.json` de **Open-Meteo**, **Streamlit**, **Plotly**, caché SQLite |
| K3 | Retorno logarítmico Rₜ = ln(Pₜ/Pₜ₋₁) | Retorno **simple** (Pₜ − Pₜ₋₁)/Pₜ₋₁ (`daily_returns`); a escala diaria son casi iguales |
| K5 | P = [[0.45, 0.35, 0.20], [0.15, 0.60, 0.25], [0.10, 0.20, 0.70]] | BTC: P = [[0.259, 0.531, 0.210], [0.212, 0.608, 0.180], [0.200, 0.662, 0.138]] |
| K8, K10 | μ = 8, 4, 14 días | BTC: μ = 4.54, 1.66, 5.59 días |
| K9 | Oscila y converge en ~60–100 pasos | BTC converge en 2 pasos (\|λ₂\| = 0.04) |
| K7 | Dataset local (.csv) | `data.json` + CoinGecko/Frankfurter + caché SQLite |
| C13, K10 | Despliegue en Render | El README recomienda Streamlit Community Cloud (ambos sirven) |

---

## 9. Guión de exposición (~20 minutos)

> Sugerencia: si son varios expositores, dividir en **A** (introducción + datos),
> **B** (matriz P + Markov), **C** (predicción + estacionaria) y **D** (convergencia +
> cripto + cierre). Tener la app abierta en clima con datos locales (sin depender de internet)
> y alternar: 🖼️ = diapositiva a proyectar, 📍 = pantalla de la app a mostrar.

### Bloque 1 — Introducción (2 min) · Expositor A
🖼️ C1 → C2 · 📍 —

> "Buenos días. ¿Si hoy llovió en La Paz, qué tan probable es que mañana también llueva?
> ¿Y si Bitcoin cayó hoy, caerá mañana? Ambas preguntas tienen la misma estructura: un
> sistema que cada día está en uno de varios estados y salta de uno a otro con cierta
> probabilidad. Eso es una **cadena de Markov en tiempo discreto**.
>
> Construimos dos aplicaciones web que aplican paso a paso la teoría del Capítulo 3 de
> DAT262 a datos reales: una de **clima** con Open-Meteo y otra de **mercados** con
> CoinGecko y Frankfurter. Las dos usan **exactamente el mismo motor matemático**; solo
> cambia cómo definimos los estados."

### Bloque 2 — Arquitectura (2 min) · Expositor A
🖼️ C10 · 📍 Figura 1 (vista general) y Figura 3 (barra lateral)

> "El sistema tiene cuatro capas. **Datos**: descargamos de una API pública y guardamos en
> una caché SQLite para no repetir consultas; si no hay internet usamos un `data.json`
> local con 1 096 días de La Paz. **Discretización**: convertimos milímetros o retornos en
> 3 estados. **Motor**: un módulo de NumPy y SciPy que hace todos los cálculos. **Interfaz**:
> Streamlit con gráficas Plotly, organizada en pestañas que siguen el orden del capítulo.
> Además, tenemos pruebas automáticas que validan el motor con los ejemplos del libro."

### Bloque 3 — Pestaña ① Datos y estados (2 min) · Expositor A
🖼️ C3 · 📍 Figuras 4, 5 y 10 (pestaña ①)

> "Un proceso estocástico es una familia de variables aleatorias Xₜ indexadas por el tiempo.
> Aquí t es el día y el espacio de estados es S = {Seco, Lluvia leve, Lluvia intensa}.
> La regla es: 0 mm es seco, menos de 5 mm es leve y 5 mm o más es intensa. Los umbrales
> se pueden mover desde la barra lateral.
>
> Lo que vemos es **una sola trayectoria** del proceso: la historia que realmente ocurrió.
> En el gráfico mensual se nota algo importante: en enero casi todos los días llueve y en
> julio casi ninguno. Volveremos a esto."

### Bloque 4 — Pestaña ② Matriz P (3 min) · Expositor B
🖼️ C5 → C11 · 📍 Figuras 11, 12 y 13 (pestaña ②)

> "Contamos cuántas veces a un día en el estado i le siguió un día en el estado j: eso es
> Nᵢⱼ. Por ejemplo, hubo 433 días secos; 313 fueron seguidos de otro seco, 108 de lluvia
> leve y 12 de lluvia intensa. Dividimos entre el total de la fila y obtenemos el
> **estimador de máxima verosimilitud**: p̂₁₁ = 313/433 = 0.72. Cada fila suma 1 porque
> es una distribución de probabilidad: desde 'seco', a dónde voy mañana.
>
> La diagonal es la **persistencia**: un día seco tiene 72 % de probabilidad de repetirse.
> Y además mostramos el **intervalo de confianza al 95 %**: cuantos menos datos tiene una
> fila, más ancho es el intervalo y menos confiable es esa probabilidad."

*(Nota: la matriz de la diapositiva C5 es ilustrativa; los valores reales son los de la app.)*

### Bloque 5 — Pestaña ③ Propiedad de Markov (3 min) · Expositor B
🖼️ C4 · 📍 Figuras 15, 16 y luego 18 (cambio de temporada en vivo)

> "Todo el modelo descansa en un supuesto: **el futuro depende solo del presente**, no de
> ayer ni de anteayer. ¿Se cumple con datos reales? Lo comprobamos con el contraste de
> **Anderson–Goodman**: contamos tripletas ayer–hoy–mañana y, para cada estado de hoy,
> vemos si saber cómo fue ayer cambia la probabilidad de mañana. Es una prueba χ² de
> independencia con 12 grados de libertad.
>
> Con todo el año, χ² = 58.3 y el p-valor es prácticamente cero: **se rechaza**. ¿Por qué?
> Porque la matriz no es la misma en época de lluvias que en época seca: el modelo supone
> homogeneidad temporal. Si filtramos solo la época de lluvias…"

*(Barra lateral → Temporada → «Época de lluvias (Dic–Mar)», Figura 18.)*

> "…χ² = 18.6, p-valor ≈ 0.10, **no se rechaza**. Dentro de una temporada la cadena de
> Markov de orden 1 describe bien los datos. La prueba no solo valida el modelo: nos dice
> cómo usarlo correctamente."

*(Volver a «Todo el año» para lo que sigue.)*

### Bloque 6 — Pestaña ④ Predicción Pⁿ (2 min) · Expositor C
🖼️ C6 · 📍 Figuras 20, 21 y 22 (pestaña ④)

> "Si P da las probabilidades a un día, ¿cómo predecimos a n días? Con las ecuaciones de
> **Chapman–Kolmogorov**: la probabilidad en n pasos es la entrada de Pⁿ. Por ejemplo, para
> ir de Seco a Lluvia intensa en dos días hay tres caminos: seco-seco-intensa,
> seco-leve-intensa y seco-intensa-intensa. Sumamos sus probabilidades:
> 0.020 + 0.047 + 0.013 = **0.080**. Eso es exactamente multiplicar la matriz por sí misma.
>
> En general πₙ = π₀Pⁿ. Si hoy está seco, a 7 días la distribución es 40.8 % seco, 42.3 %
> leve y 16.9 % intensa, casi igual al equilibrio: el estado de hoy ya influye muy poco."

### Bloque 7 — Pestaña ⑤ Distribución estacionaria (3 min) · Expositor C
🖼️ C7 → C9 → C8 · 📍 Figuras 23, 24, 25 y 26 (pestaña ⑤)

> "Si seguimos multiplicando, llegamos a un vector que ya no cambia: πP = π. Es la
> **distribución estacionaria**. La calculamos de tres formas: resolviendo el sistema
> lineal reemplazando una ecuación redundante por π₁+π₂+π₃ = 1 (este es el código de la
> diapositiva); como el autovector de P con autovalor 1; y con el método de potencia, que
> es la idea de PageRank. Los tres dan lo mismo: **39.5 % seco, 42.9 % leve, 17.6 % intensa**.
>
> Y π tiene una interpretación muy concreta: es la **fracción del tiempo** en cada estado.
> Comparado con lo observado en los datos: 39.5 % contra 39.5 %, 17.6 % contra 17.5 %.
>
> De π salen dos tiempos: el **tiempo medio de retorno** μᵢ = 1/πᵢ (después de una lluvia
> intensa pasan en promedio 5.7 días hasta la siguiente) y la **duración media de una
> racha**, 1/(1 − pᵢᵢ), porque la permanencia es geométrica: una racha seca dura en
> promedio 3.6 días. En confiabilidad esto se llama MTTF."

### Bloque 8 — Pestaña ⑥ Convergencia y ergodicidad (2 min) · Expositor D
🖼️ C12 · 📍 Figuras 27, 28, 29, 31 y 32 (pestaña ⑥)

> "¿Por qué podemos confiar en que π existe y es única? Por el teorema de convergencia:
> si la cadena es **finita, irreducible y aperiódica**, es **ergódica**, y Pⁿ converge a
> una matriz con todas sus filas iguales a π. Aquí todas las entradas de P son positivas,
> así que todos los estados se comunican y d(i) = 1.
>
> En estas gráficas vemos la **pérdida de memoria**: partiendo de seco, leve o intensa, las
> curvas se juntan. La velocidad depende del segundo autovalor: el error decae como |λ₂|ⁿ.
> Con |λ₂| = 0.59, la cadena olvida su estado inicial en unos **8 días**.
>
> Finalmente, simulamos 10 000 días con Monte Carlo usando la P estimada y la fracción
> de tiempo en cada estado converge a π: es el **teorema ergódico** comprobado numéricamente."

### Bloque 9 — Aplicación cripto (2 min) · Expositor D
🖼️ K3 → K5 → K9 · 📍 Figuras 2, 6, 14, 19 y 30; opcional Figuras 7–8 (USD/EUR)

*(Abrir la app de mercado con Bitcoin, datos locales.)*

> "Mismo motor, otro fenómeno. Calculamos el retorno diario y lo clasificamos en bajista
> (< −1.5 %), lateral o alcista (> +1.5 %). Para divisas, que casi nunca se mueven 1.5 %,
> usamos umbrales por volatilidad ±0.5σ o terciles.
>
> El resultado es muy interesante: las tres filas de P son casi iguales, |λ₂| ≈ 0.04 y el
> tiempo de mezcla es 2 días. El mercado **casi no tiene memoria**: saber cómo fue hoy
> apenas ayuda a predecir mañana, lo cual es consistente con la hipótesis de mercado
> eficiente. El clima, en cambio, sí tiene memoria. El modelo nos permite **cuantificar**
> esa diferencia. (Herramienta educativa, no es recomendación de inversión.)"

### Bloque 10 — Validación y cierre (1 min) · Expositor D
🖼️ C13 → C14 → C15 · 📍 —

> "Validamos el motor con pruebas automáticas usando los ejemplos resueltos del libro.
> Al hacerlo encontramos una errata: en la Aplicación 7.2 el vector reportado no cumple
> πP = π; la solución exacta es (5/6, 1/8, 1/24).
>
> En conclusión: con una matriz 3×3 estimada a partir de datos podemos predecir a corto
> plazo, describir el comportamiento a largo plazo, medir rachas y tiempos de retorno y,
> lo más importante, **verificar estadísticamente** si el supuesto de Markov es válido.
> Muchas gracias."

---

## 10. Preguntas probables del jurado y respuestas

**¿Por qué 3 estados y no más?**
Equilibrio entre detalle y cantidad de datos. Con k estados hay k(k−1) parámetros libres;
más estados → menos observaciones por fila → intervalos más anchos. La prueba χ² también
necesita frecuencias esperadas razonables.

**¿Por qué p̂ᵢⱼ = Nᵢⱼ/Nᵢ· es el mejor estimador?**
Es el estimador de máxima verosimilitud: maximiza ∏ pᵢⱼ^Nᵢⱼ sujeto a Σⱼ pᵢⱼ = 1.
Es consistente y asintóticamente insesgado.

**¿Qué pasa si la prueba de Markov se rechaza?**
El modelo de orden 1 sigue siendo una aproximación útil, pero hay memoria más larga.
Soluciones: estimar por temporada (homogeneidad), una cadena de orden 2 (estados = pares
(ayer, hoy), 9 estados), o modelos no homogéneos.

**¿Por qué se reemplaza una ecuación por la normalización?**
Las ecuaciones de balance (Pᵀ − I)πᵀ = 0 son linealmente dependientes (rango k−1 porque
las filas de P suman 1); sin la normalización hay infinitas soluciones (cualquier múltiplo).

**¿Por qué λ₁ = 1 siempre?**
P·1 = 1 (filas suman 1), así que 1 es autovalor con autovector derecho (1,…,1). Por
Perron–Frobenius, en una cadena regular es el único de módulo 1 y los demás tienen |λ| < 1.

**¿Qué diferencia hay entre μᵢ = 1/πᵢ y 1/(1−pᵢᵢ)?**
μᵢ es el tiempo entre dos **llegadas** a i (incluye el tiempo fuera). 1/(1−pᵢᵢ) es cuánto
dura una **estancia** en i una vez que se entra (distribución geométrica).

**¿Qué es la distancia de variación total?**
½ Σⱼ |aⱼ − bⱼ|: la mayor diferencia posible entre las probabilidades que dos distribuciones
asignan a un mismo evento. d(n) toma el peor estado inicial.

**¿Por qué excluyen transiciones entre días no consecutivos?**
Si filtramos marzo y diciembre, el 31-mar y el 1-dic quedan "pegados" pero no son días
seguidos; contarlos introduciría transiciones falsas. `consecutive_mask` y `valid` lo evitan.

**¿Por qué los números de las diapositivas no coinciden con la app?**
Las diapositivas usan una matriz de ejemplo para explicar el concepto; la app calcula P con
los datos reales (ver §8.3).

**¿Por qué Streamlit y no Vercel?**
Streamlit necesita un servidor Python con WebSockets persistentes; Vercel es serverless.
Se despliega en Streamlit Community Cloud o Render.

**¿Por qué umbrales por volatilidad en divisas?**
USD/EUR rara vez se mueve ±1.5 % en un día; casi todos los días quedarían "laterales" y las
filas bajista/alcista no tendrían datos. ±z·σ se adapta a la escala de cada activo.

**¿Cómo funciona la simulación?**
Transformada inversa: con u ~ U(0,1), el próximo estado es el primer j tal que la
probabilidad acumulada de la fila actual supera u. Semilla fija (42) para reproducibilidad.
