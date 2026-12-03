# Guion de exposición
## Cadenas de Markov en tiempo discreto — dos casos reales, un mismo modelo
### DAT 262 · Procesos Estocásticos y Series de Tiempo · UMSA

Este es **el único guion** de la exposición. Tiene dos partes:

1. **Diapositivas 1 a 15** (`Presentacion_Cadenas_de_Markov_DAT262.pptx`): el problema, los objetivos
   y la teoría. El mismo texto está en las **notas del orador** de cada diapositiva.
2. **Los sistemas**: desde la diapositiva 15 («Ahora vamos a los sistemas») se trabaja **dentro de
   las dos aplicaciones**. Para cada paso el guion indica 📍 **a qué apartado del sistema vamos**,
   🖱️ **qué hacemos en él** y 🎤 **qué decimos**.

**Tiempo estimado:** diapositivas ≈ 7 min (924 palabras a ~140 por minuto) y
sistemas ≈ 11 min (texto más los clics). Total ≈ 18 minutos.

Las secciones 3 y 4 (datos de desarrollo y preguntas probables) son para responder al docente; no
se leen.

---

## Índice

1. Parte 1 · Diapositivas (1–15)
2. Parte 2 · Los sistemas, apartado por apartado
3. Datos de desarrollo (para el docente)
4. Preguntas probables y respuestas

---

## 1. Parte 1 · Diapositivas (1–15)

### ▸ Apertura

#### Diapositiva 1 · Portada

<img class="slide" src="docs/diapositivas/slide-01.jpg" alt="Diapositiva 1">

🎤 **Decir** (≈ 29 s):

> Buenos días. Nuestro trabajo se llama «Cadenas de Markov en tiempo discreto», pero no lo vamos a presentar como un ejercicio de clase, sino como dos herramientas para dos clientes reales: la Alcaldía de La Paz, que necesita anticipar días de lluvia intensa, y una plataforma de criptomonedas tipo Binance, que necesita medir el riesgo de días bajistas. Las dos usan exactamente la misma matemática del Capítulo 3.

#### Diapositiva 2 · Problemática: decidir hoy lo que pasará mañana

<img class="slide" src="docs/diapositivas/slide-02.jpg" alt="Diapositiva 2">

🎤 **Decir** (≈ 33 s):

> Pensemos en dos personas que cada tarde deben decidir algo. La primera trabaja en gestión de riesgos de la Alcaldía: hoy llovió fuerte, ¿moviliza las cuadrillas para mañana? La segunda trabaja en riesgo de un exchange: hoy Bitcoin cayó, ¿viene otra caída?, ¿sube los márgenes? Mirar la serie de datos no responde eso. Lo que falta es un modelo que convierta el historial en probabilidades, estimado con datos reales y con cada cálculo a la vista.

#### Diapositiva 3 · Dos casos reales, un mismo modelo

<img class="slide" src="docs/diapositivas/slide-03.jpg" alt="Diapositiva 3">

🎤 **Decir** (≈ 30 s):

> En el caso uno vigilamos el estado «lluvia intensa», cinco milímetros o más en un día, porque varias lluvias fuertes seguidas provocan mazamorras y deslizamientos. En el caso dos vigilamos el estado «bajista», una caída mayor a 1.5 %, porque provoca liquidaciones. Para los dos usamos la misma cadena de tres estados, que responde cuatro preguntas: ¿qué pasa mañana?, ¿y esta semana?, ¿cuántos días al mes? y ¿cuánto dura una racha?

#### Diapositiva 4 · Objetivos

<img class="slide" src="docs/diapositivas/slide-04.jpg" alt="Diapositiva 4">

🎤 **Decir** (≈ 26 s):

> El objetivo general es construir dos herramientas web de apoyo a decisiones que modelan los datos como cadenas de Markov de tres estados. Los objetivos específicos siguen el capítulo: discretizar, estimar la matriz y validar la propiedad de Markov, predecir a n pasos, obtener el equilibrio y los tiempos, medir la convergencia y validar todo contra los ejemplos del libro.

### ▸ Marco teórico (Capítulo 3)

#### Diapositiva 5 · Proceso estocástico

<img class="slide" src="docs/diapositivas/slide-05.jpg" alt="Diapositiva 5">

🎤 **Decir** (≈ 30 s):

> Pasamos a la teoría, toda del Capítulo 3, y cada fórmula la vamos a ver después funcionando en el sistema. Un proceso estocástico es una familia de variables aleatorias indexadas por el tiempo. Si fijamos un día, tenemos una variable aleatoria; si fijamos el resultado, tenemos una trayectoria: la serie que observamos. Como el tiempo son días y los estados son tres categorías, tenemos una cadena en tiempo discreto.

#### Diapositiva 6 · ¿Qué es una cadena de Markov?

<img class="slide" src="docs/diapositivas/slide-06.jpg" alt="Diapositiva 6">

🎤 **Decir** (≈ 23 s):

> La idea central: el futuro depende del pasado solo a través del presente. Para la Alcaldía significa que, si sabe cómo llovió hoy, no necesita la historia de toda la semana para estimar mañana. Esa es la propiedad de Markov. Y si las probabilidades no cambian con el tiempo, la cadena es homogénea.

#### Diapositiva 7 · Diagrama de transición: la cadena del clima de La Paz

<img class="slide" src="docs/diapositivas/slide-07.jpg" alt="Diapositiva 7">

🎤 **Decir** (≈ 27 s):

> Este es el diagrama real estimado con los datos de La Paz. Cada círculo es un estado y cada flecha es la probabilidad de pasar a otro en un día. Después de un día seco hay 72 % de seguir seco, y después de lluvia intensa, 48 % de seguir con lluvia intensa. Esa persistencia es justamente lo que hace útil una alerta.

#### Diapositiva 8 · Matriz de transición

<img class="slide" src="docs/diapositivas/slide-08.jpg" alt="Diapositiva 8">

🎤 **Decir** (≈ 25 s):

> La matriz P reúne todas esas probabilidades y cada fila suma uno. No la conocemos: la estimamos contando cuántas veces el estado i fue seguido por el j y dividiendo entre el total de salidas de i; es el estimador de máxima verosimilitud. Con un intervalo de confianza al 95 % sabemos si una fila tiene pocos datos.

#### Diapositiva 9 · Predecir a n pasos: Chapman–Kolmogorov

<img class="slide" src="docs/diapositivas/slide-09.jpg" alt="Diapositiva 9">

🎤 **Decir** (≈ 24 s):

> Para pronosticar varios días, elevamos la matriz a la potencia n. Chapman–Kolmogorov dice que para ir de i a j en dos días sumamos todos los caminos intermedios, que es multiplicar matrices. Con la distribución de hoy, pi cero, obtenemos la de cualquier día futuro: pi n igual a pi cero por P a la n.

#### Diapositiva 10 · Clasificación de estados

<img class="slide" src="docs/diapositivas/slide-10.jpg" alt="Diapositiva 10">

🎤 **Decir** (≈ 23 s):

> Estas definiciones nos dicen si existe un único equilibrio. Si todos los estados se comunican y no hay ciclos forzados, la cadena es ergódica. En nuestros dos casos todas las probabilidades estimadas son positivas, así que la matriz es regular y la cadena es ergódica: el sistema nunca se queda atrapado en un estado.

#### Diapositiva 11 · Distribución estacionaria

<img class="slide" src="docs/diapositivas/slide-11.jpg" alt="Diapositiva 11">

🎤 **Decir** (≈ 25 s):

> La distribución estacionaria pi es la que no cambia al dar un paso: pi por P igual a pi. Si la cadena es irreducible y aperiódica, todas las filas de P a la n tienden a pi: el sistema olvida dónde empezó. Para el cliente, pi es el nivel habitual con el que comparamos la alerta de cada día.

#### Diapositiva 12 · Teorema ergódico y tiempos característicos

<img class="slide" src="docs/diapositivas/slide-12.jpg" alt="Diapositiva 12">

🎤 **Decir** (≈ 27 s):

> El teorema ergódico dice que pi es la fracción del tiempo en cada estado. De ahí salen el tiempo medio de retorno, uno sobre pi, y la duración media de una racha, uno sobre uno menos p i i. En La Paz, entre dos días de lluvia intensa pasan en promedio 5.69 días, y en los datos observamos 5.73: teoría y datos coinciden.

#### Diapositiva 13 · ¿Qué tan rápido se olvida el pasado?

<img class="slide" src="docs/diapositivas/slide-13.jpg" alt="Diapositiva 13">

🎤 **Decir** (≈ 21 s):

> Esto responde hasta cuántos días sirve un pronóstico. La distancia al equilibrio decae como lambda dos a la n, el segundo autovalor de la matriz. En el clima lambda dos es 0.59 y la memoria dura unos 8 días; en Bitcoin es 0.04 y se olvida en 2 días.

#### Diapositiva 14 · ¿Se cumple Markov? Contraste de Anderson–Goodman

<img class="slide" src="docs/diapositivas/slide-14.jpg" alt="Diapositiva 14">

🎤 **Decir** (≈ 26 s):

> Antes de usar el modelo para decidir, hay que comprobar su supuesto principal: que no tenga memoria. Contamos ternas ayer, hoy y mañana, armamos una tabla por cada estado de hoy y aplicamos chi cuadrado. Si el p-valor es menor a 0.05, el día de ayer sí aporta información y el modelo es solo una aproximación. Con esto termina la teoría.

### ▸ Transición a los sistemas

#### Diapositiva 15 · Ahora vamos a los sistemas

<img class="slide" src="docs/diapositivas/slide-15.jpg" alt="Diapositiva 15">

🎤 **Decir** (≈ 27 s):

> Ahora vamos a los sistemas. Todo lo que acabamos de ver lo vamos a encontrar funcionando con datos reales. Empezamos con el sistema de clima para la Alcaldía de La Paz: el caso, cómo los milímetros se vuelven tres estados, el panel de decisión y, en las pestañas, cada fórmula de la teoría. Después pasamos al sistema de cripto y cerramos comparando los dos.

🖱️ **Qué hacemos:** salir de la presentación y cambiar a la ventana del navegador con el Sistema 1 (`localhost:8501`). Desde aquí se sigue la Parte 2.

---

## 2. Parte 2 · Los sistemas (después de la diapositiva 15)

Desde aquí **ya no se usan diapositivas**: se cambia a la ventana del navegador y todo se explica
dentro de las aplicaciones. Antes de exponer, dejar abiertas dos pestañas del navegador:

- **Sistema 1 · Clima** → `streamlit run markov-clima/app/ui/app.py` → http://localhost:8501
- **Sistema 2 · Cripto** → `streamlit run markov-cripto/app/ui/app.py --server.port 8502` → http://localhost:8502

En la barra lateral de las dos apps, **Origen de datos = Local (data.json)** (funciona sin internet y
da exactamente los números de este guion).

Cada paso tiene tres partes:

- 📍 **Dónde**: el apartado del sistema en el que estamos.
- 🖱️ **Qué hacemos**: lo que se hace en pantalla.
- 🎤 **Qué decimos**: el texto para decir en voz alta.

---

### Sistema 1 · Clima: alerta temprana de lluvias intensas (≈ 7 min)

#### Paso 1 · Encabezado del caso

📍 **Dónde:** Sistema 1 › parte superior: «🌧️ Alerta temprana de lluvias intensas — La Paz».

🖱️ **Qué hacemos:** cambiar a la pestaña del navegador `localhost:8501` y señalar el recuadro
del cliente y las cuatro preguntas.

![Encabezado clima](docs/capturas/clima_hero.jpg)

🎤 **Qué decimos:**

> Este es el primer sistema. Arriba dice para quién es: Gestión de Riesgos de la Alcaldía de La Paz;
> cuál es el problema: la lluvia intensa en laderas y ríos embovedados; y las cuatro preguntas que
> responde: mañana, esta semana, cuántos días al mes y cuánto dura una racha.

#### Paso 2 · Barra lateral: de milímetros a tres estados

📍 **Dónde:** barra lateral «⚙️ Parámetros» › «1 · Datos» y «2 · Niveles de lluvia».

🖱️ **Qué hacemos:** señalar *Origen de datos* y *Rango de fechas*; después los dos umbrales:
*Umbral seco = 0 mm* y *Umbral lluvia intensa = 5 mm*.

![Barra lateral clima](docs/capturas/clima_sidebar.jpg)

🎤 **Qué decimos:**

> Los datos son 1 096 días reales de lluvia de La Paz, de Open-Meteo. La cadena necesita estados
> discretos, y aquí está la regla: sin lluvia es «seco», menos de 5 milímetros es «lluvia leve» y
> desde 5 milímetros es «lluvia intensa». Es el proceso estocástico de la diapositiva 5: cada día es
> una variable que toma uno de tres valores.

#### Paso 3 · Situación histórica y confiabilidad del modelo

📍 **Dónde:** debajo del encabezado: «Situación histórica» y «Confiabilidad del modelo».

🖱️ **Qué hacemos:** señalar el «≈ 5 de cada 30 días con lluvia intensa» y los tres avisos de
confiabilidad.

![Situación y confiabilidad](docs/capturas/clima_header.jpg)

🎤 **Qué decimos:**

> Esta franja resume la teoría en una línea. La situación histórica es la distribución
> estacionaria: cerca de 5 de cada 30 días tienen lluvia intensa. Y la confiabilidad responde tres
> preguntas: ¿la cadena es ergódica?, ¿se cumple Markov? y ¿en cuántos días olvida el estado
> inicial?

#### Paso 4 · 🎯 Panel de decisión: ¿activamos el plan mañana?

📍 **Dónde:** pestaña **🎯 Panel de decisión** › «Hoy: Lluvia intensa» y el nivel de alerta.

🖱️ **Qué hacemos:** dejar *Estado de hoy* como viene (el último dato real, 22/10/2026, 8.2 mm) y
señalar el nivel **ALTO** y las barras de «¿Cómo estará mañana?».

![Nivel de alerta](docs/capturas/p_alerta.jpg)

🎤 **Qué decimos:**

> Este es el corazón del sistema. El último dato real, el 22 de octubre, registró 8.2 milímetros:
> lluvia intensa. El sistema toma la fila de lluvia intensa de la matriz P: mañana hay 48.2 % de
> lluvia intensa, 2.7 veces lo habitual. Por eso el nivel es ALTO y recomienda activar el COE,
> desplegar cuadrillas y alertar a la población.

#### Paso 5 · Indicadores, pronóstico y escenarios

📍 **Dónde:** misma pestaña, bajando: los 4 indicadores, «Pronóstico probabilístico de los
próximos 7 días» y «Escenarios: ¿y si hoy fuera otro estado?».

🖱️ **Qué hacemos:** bajar despacio y detenerse en cada bloque.

![Indicadores](docs/capturas/p_kpis.jpg)

![Escenarios](docs/capturas/p_escenarios.jpg)

🎤 **Qué decimos:**

> Los cuatro indicadores responden las cuatro preguntas: 76 % de al menos un día intenso en la
> semana, unos 5.9 días intensos en el próximo mes, una racha dura 1.9 días y el próximo evento llega
> en unos 5.7 días. El pronóstico de abajo es pi cero por P a la n, Chapman–Kolmogorov: la alerta se
> diluye en una semana. Y en los escenarios vemos la diferencia: si hoy fuera seco, el nivel sería
> BAJO; con lluvia leve, MEDIO.

#### Paso 6 · Época de lluvias

📍 **Dónde:** barra lateral › **Temporada**; luego, el Panel de decisión.

🖱️ **Qué hacemos:** cambiar *Temporada* a **«Época de lluvias (Dic–Mar)»** y en *Estado de hoy (π₀)*
elegir **Lluvia intensa**. Señalar el 53 % de mañana, el 87 % semanal y el aviso de Markov arriba.

![Panel en época de lluvias](docs/capturas/p_kpis_lluvias.jpg)

🎤 **Qué decimos:**

> La Alcaldía trabaja su plan de emergencias de diciembre a marzo. Si estimamos la matriz solo con
> esos meses y hoy llueve fuerte, mañana hay 53 % de lluvia intensa y en la semana 87 %: casi seguro.
> Y miren arriba: con todo el año la prueba de Markov se rechazaba; en la época de lluvias ya no.

🖱️ Al terminar, volver *Temporada* a **«Todo el año»** para las pestañas siguientes.

#### Paso 7 · ① Datos y estados

📍 **Dónde:** pestaña **① Datos y estados**.

🖱️ **Qué hacemos:** mostrar la serie coloreada por estado y bajar al gráfico de estacionalidad.

![Serie](docs/capturas/c0_serie.jpg)

🎤 **Qué decimos:**

> Esta es la trayectoria del proceso: cada barra es un día, coloreado por su estado. Abajo se ve que
> de mayo a agosto casi todo es seco y de diciembre a marzo domina la lluvia. Por eso conviene
> estimar la matriz por temporada.

#### Paso 8 · ② Matriz P

📍 **Dónde:** pestaña **② Matriz P** › conteos, matriz estimada y «cálculo paso a paso de una fila».

🖱️ **Qué hacemos:** señalar el mapa de conteos, la matriz y el cálculo de una fila.

![Matriz P](docs/capturas/c1_matriz.jpg)

🎤 **Qué decimos:**

> Aquí está la diapositiva 8 con datos reales: contamos cuántas veces cada estado fue seguido por
> otro y dividimos entre el total de la fila. De 433 días secos, 313 siguieron secos: 0.72. Y la
> lluvia intensa casi nunca pasa directo a seco, solo 5 %.

#### Paso 9 · ③ Propiedad de Markov

📍 **Dónde:** pestaña **③ Propiedad de Markov** › resultado de la prueba.

🖱️ **Qué hacemos:** señalar el χ², los grados de libertad y el p-valor.

![Prueba de Markov](docs/capturas/c2_resultado.jpg)

🎤 **Qué decimos:**

> Es el contraste de Anderson–Goodman de la diapositiva 14. Con todo el año el p-valor es menor a
> 0.001 y se rechaza; ya vimos que dentro de la época de lluvias sube a 0.099 y no se rechaza. No es
> que el clima recuerde muchos días: es que la matriz cambia con la estación.

#### Paso 10 · ④ Predicción Pⁿ

📍 **Dónde:** pestaña **④ Predicción Pⁿ** › fórmula y cálculo manual de P².

🖱️ **Qué hacemos:** mostrar la fórmula πₙ = π₀Pⁿ y el cálculo de un término de P².

![Predicción](docs/capturas/c3_manual.jpg)

🎤 **Qué decimos:**

> Esta es Chapman–Kolmogorov, la diapositiva 9: para ir de seco a lluvia intensa en dos días se
> suman los tres caminos posibles. El sistema muestra cada producto, así se puede auditar cualquier
> número del panel.

#### Paso 11 · ⑤ Distribución estacionaria π

📍 **Dónde:** pestaña **⑤ Distribución estacionaria π** › «tres métodos» y «tiempos característicos».

🖱️ **Qué hacemos:** señalar que los tres métodos coinciden y la tabla de teoría vs observado.

![Tres métodos](docs/capturas/c4_metodos.jpg)

![Tiempos](docs/capturas/c4_tiempos.jpg)

🎤 **Qué decimos:**

> Diapositivas 11 y 12. Calculamos pi de tres formas, sistema lineal, autovector y método de
> potencia, y coinciden. Y con el teorema ergódico: entre dos días de lluvia intensa pasan 5.69 días
> en teoría y 5.73 en los datos.

#### Paso 12 · ⑥ Convergencia y ergodicidad

📍 **Dónde:** pestaña **⑥ Convergencia y ergodicidad** › curvas de convergencia, d(n) y
clasificación de estados.

🖱️ **Qué hacemos:** mostrar cómo las curvas se juntan, el |λ₂| y la tabla de clasificación.

![Convergencia](docs/capturas/c5_convergencia.jpg)

🎤 **Qué decimos:**

> Diapositivas 10 y 13. Empiece como empiece, en unos 8 días todas las curvas llegan al equilibrio:
> lambda dos es 0.59. La cadena es irreducible, aperiódica y ergódica. Para la Alcaldía, el
> pronóstico basado en hoy sirve para una semana.

---

### Sistema 2 · Cripto: monitor de riesgo de mercado (≈ 4 min)

#### Paso 13 · Encabezado y regímenes de mercado

📍 **Dónde:** Sistema 2 › encabezado «🪙 Monitor de riesgo de mercado cripto» y barra lateral
«2 · Regímenes de mercado».

🖱️ **Qué hacemos:** cambiar a la pestaña del navegador `localhost:8502` (activo **Bitcoin
(BTC/USD)**). Señalar el cliente y *Umbrales = Fijo (±c %)* con −1.5 % y +1.5 %.

![Encabezado cripto](docs/capturas/cripto_hero.jpg)

🎤 **Qué decimos:**

> El segundo sistema es el mismo motor con otro cliente: una plataforma tipo Binance. Ahora los
> estados salen del retorno diario de Bitcoin: si cae más de 1.5 % es bajista, si sube más de 1.5 %
> es alcista y en medio es lateral.

#### Paso 14 · 🎯 Panel de decisión: después de una caída, ¿viene otra?

📍 **Dónde:** pestaña **🎯 Panel de decisión**.

🖱️ **Qué hacemos:** en la barra lateral, *Estado de hoy (π₀)* = **Bajista**. Señalar el nivel
**MEDIO** y los indicadores.

![Panel cripto](docs/capturas/k_alerta.jpg)

🎤 **Qué decimos:**

> Supongamos que hoy Bitcoin cayó. La probabilidad de otro día bajista mañana es 25.9 %, apenas 1.18
> veces lo habitual, que es 22 %: nivel MEDIO, revisar márgenes y avisar a los usuarios apalancados.
> En la semana hay 82 % de al menos un día bajista.

#### Paso 15 · Escenarios: el mercado casi no tiene memoria

📍 **Dónde:** misma pestaña › «Escenarios»; luego **③ Propiedad de Markov** y **⑥ Convergencia**.

🖱️ **Qué hacemos:** señalar que las tres filas dan casi lo mismo; abrir ③ (p = 0.922) y ⑥
(|λ₂| = 0.043).

![Escenarios cripto](docs/capturas/k_escenarios.jpg)

🎤 **Qué decimos:**

> Este es el hallazgo más importante: sea cual sea el estado de hoy, mañana es bajista entre 20 y
> 26 %. Las filas de la matriz son casi iguales, lambda dos es 0.04 y en dos días se olvida todo. El
> modelo no adivina el precio, como dice la hipótesis de mercados eficientes; su valor está en
> dimensionar el riesgo: cuántos días bajistas esperar y cuánto duran las rachas.

#### Paso 16 · Divisas: elegir bien los umbrales

📍 **Dónde:** barra lateral › *Activo* = **USD/EUR**; *Umbrales*.

🖱️ **Qué hacemos:** con *Umbrales = Fijo (±c %)* mostrar el aviso de estados casi vacíos; cambiar a
**Volatilidad (±z·σ)** y ver que los estados se equilibran.

![USD/EUR con volatilidad](docs/capturas/eur_overview.jpg)

🎤 **Qué decimos:**

> Las divisas se mueven muy poco: con 1.5 % casi no hay días bajistas ni alcistas y la matriz no se
> puede estimar. El sistema lo avisa y, con umbrales por volatilidad, los tres estados quedan
> equilibrados. Discretizar bien es parte del modelo.

---

### Cierre (≈ 1.5 min, con las dos apps a la vista)

📍 **Dónde:** las dos pestañas del navegador, una al lado de la otra (o alternando).

🖱️ **Qué hacemos:** volver al Panel de decisión del clima (alerta ALTA) y luego al de cripto
(filas casi iguales).

🎤 **Qué decimos:**

> Para cerrar. Una misma cadena de Markov de tres estados se convirtió en un panel de decisión para
> dos clientes reales. El clima tiene memoria: con lluvia intensa hoy, el riesgo de mañana es 2.7
> veces el habitual y la alerta anticipada tiene sentido. El mercado casi no tiene memoria: ahí el
> valor está en dimensionar el riesgo, no en predecir el precio. La utilidad del modelo depende de
> cuánto se diferencian las filas de la matriz.
>
> Las limitaciones: series cortas en cripto, un solo punto geográfico, y que esto complementa, no
> reemplaza, los pronósticos oficiales. Todo el motor está verificado con 27 pruebas automáticas que
> reproducen los ejemplos del libro. Las referencias están en el informe. Muchas gracias; quedamos
> atentos a sus preguntas.

> **Si falla internet:** las dos apps funcionan con `data.json` en el modo «Local». Si una API no
> responde en modo «En vivo», la app cae sola a los datos locales y lo avisa.


---

## 3. Datos de desarrollo (para el docente)

> Esta sección es para responder preguntas sobre **cómo se construyó** el sistema. No está en las
> diapositivas ni en la aplicación.

### 3.1 Inteligencia artificial utilizada

| Herramienta | Empresa | Para qué se usó |
|---|---|---|
| **Claude** (Claude Code) | Anthropic | Asistente de programación: motor de Markov, interfaz en Streamlit, pruebas automáticas, documentación y adaptación de la presentación. El historial de *git* registra los commits co-escritos con Claude. |
| **ChatGPT** | OpenAI | ⚠️ *Confirmar antes de exponer.* Uso de apoyo sugerido: consultas y explicaciones de conceptos teóricos y revisión de redacción. |
| **Gemini** | Google | ⚠️ *Confirmar antes de exponer.* Uso de apoyo sugerido: primera versión de diapositivas e imágenes ilustrativas (NotebookLM/Gemini). |

**Qué decir:** «Usamos la IA como asistente, no como fuente de verdad. Todas las fórmulas las
verificamos con 27 pruebas automáticas que reproducen los ejemplos resueltos del libro; esas pruebas
incluso detectaron una errata en la Aplicación 7.2.»

### 3.2 Por qué Python y qué se calcula con Python

Todo el sistema está en **Python 3** (probado con Python 3.13). Elegimos Python porque tiene el
mejor ecosistema científico (álgebra lineal con NumPy, estadística con SciPy), permite hacer una
aplicación web interactiva sin escribir JavaScript (Streamlit) y facilita las pruebas automáticas
(pytest).

| Librería | Para qué | Versión probada |
|---|---|---|
| NumPy | Matrices: conteos, P, potencias Pⁿ, sistemas lineales, autovalores, simulación | 2.5 |
| SciPy | Distribución χ² para el p-valor de la prueba de Markov | 1.18 |
| pandas | Series de tiempo: fechas, filtros por temporada, retornos diarios | 3.1 |
| Plotly | Gráficos interactivos (mapas de calor, barras, curvas) | 7.1 |
| Streamlit | Interfaz web (barra lateral, pestañas, tarjetas) | 1.67 |
| requests | Llamadas HTTP a las APIs | 2.34 |
| sqlite3 (estándar) | Caché local de las descargas | — |
| pytest | Pruebas automáticas | 9.2 |

**Qué calcula Python** (`app/core/markov_engine.py`, idéntico en los dos proyectos):

| Cálculo | Fórmula | Función |
|---|---|---|
| Conteo de transiciones (solo días consecutivos) | Nᵢⱼ | `transition_counts` |
| Matriz de transición (máxima verosimilitud) | p̂ᵢⱼ = Nᵢⱼ / Nᵢ· | `transition_matrix` |
| Intervalo de confianza 95 % | p̂ ± 1.96·√(p̂(1−p̂)/Nᵢ·) | `transition_ci` |
| Prueba de Markov (Anderson–Goodman) | χ² = Σ (N − E)²/E, gl = Σ(rᵢ−1)(cᵢ−1) | `markov_property_test` |
| Predicción a n pasos | πₙ = π₀·Pⁿ | `n_step`, `n_step_matrix`, `convergence` |
| Chapman–Kolmogorov paso a paso | p⁽²⁾ᵢⱼ = Σₘ pᵢₘ pₘⱼ | `chapman_kolmogorov_terms` |
| Distribución estacionaria (3 métodos) | πP = π, Σπ = 1 | `stationary`, `stationary_eig`, `stationary_power` |
| Tiempos de retorno y rachas | μᵢ = 1/πᵢ, 1/(1−pᵢᵢ) | `mean_return_times`, `mean_sojourn_times` |
| Clasificación, período, ergodicidad | d(i) = mcd{n : pᵢᵢ⁽ⁿ⁾ > 0} | `classify_states`, `period`, `ergodicity_report` |
| Velocidad de convergencia | d(n), \|λ₂\|, tiempo de mezcla | `power_distance`, `eigenvalues`, `mixing_time` |
| Simulación Monte Carlo | transformada inversa | `simulate` |
| **Indicadores del panel de decisión** | P(≥1 visita en H), días esperados, rachas, primer paso | `hit_probability`, `expected_visits`, `run_probability`, `mean_first_passage` |

### 3.3 De dónde se consumen los datos (APIs)

| Fuente | Endpoint | Parámetros | Qué entrega |
|---|---|---|---|
| **Open-Meteo** (Archive API) | `https://archive-api.open-meteo.com/v1/archive` | `latitude=-16.50`, `longitude=-68.15` (La Paz), `start_date`, `end_date`, `daily=precipitation_sum`, `timezone=auto` | Precipitación diaria en mm. Gratuita y sin clave; ~5 días de retraso. |
| **CoinGecko** | `https://api.coingecko.com/api/v3/coins/{bitcoin\|ethereum}/market_chart/range` | `vs_currency=usd`, `from` y `to` en segundos Unix | Precio en USD. El plan público solo da los últimos 365 días; se toma el precio de las 00:00 UTC de cada día. |
| **Frankfurter** | `https://api.frankfurter.dev/v1/{inicio}..{fin}` | `base=USD`, `symbols=EUR` (o GBP, JPY) | Tipos de cambio de referencia del Banco Central Europeo (días hábiles). |

- **Caché SQLite** (`app/database/cache.sqlite3`, esquema en `schema.sql`): tabla `series(key, date,
  value)` con los datos y tabla `meta(key, start_date, end_date, fetched_at)` con el rango ya
  descargado. Orden de búsqueda: **caché → API → `data.json`**.
- **Respaldo sin internet (`data.json`)**: clima, 1 096 días de La Paz (23/10/2023 – 22/10/2026);
  cripto, BTC y ETH 365 días (29/10/2025 – 28/10/2026) y divisas 3 años.

### 3.4 Arquitectura y pruebas

```text
markov-clima/ y markov-cripto/   (proyectos independientes, misma estructura)
├── app/services/data_fetcher.py   descarga de la API + caché + data.json
├── app/database/                  caché SQLite
├── app/core/discretize.py         regla dato → estado (S1, S2, S3)
├── app/core/markov_engine.py      motor matemático (≈ 450 líneas, idéntico en ambos)
├── app/ui/app.py                  caso de aplicación, barra lateral y gráficos de datos
├── app/ui/components.py           panel de decisión + 7 pestañas (idéntico en ambos)
└── tests/                         pytest
```

- **27 pruebas automáticas** (13 en clima y 14 en cripto): reproducen los Ejemplos 3.1 y 3.2 y la
  Aplicación 7.2 del texto, verifican los 3 métodos de π, el teorema ergódico por simulación, la
  clasificación de estados, la detección de dependencia de orden 2 y los indicadores del panel
  (por ejemplo, que el tiempo medio de primer paso coincide con una simulación de 200 000 días).
- Ejecutar: `pip install -r requirements.txt` y luego, **cada proyecto por separado** (los dos usan el paquete `app`): `cd markov-clima && python -m pytest tests` y `cd markov-cripto && python -m pytest tests`.
- Despliegue: Streamlit Community Cloud o Render (Streamlit necesita un servidor Python
  permanente; Vercel no sirve porque es *serverless*).

---

## 4. Preguntas probables y respuestas

**¿El sistema realmente lo usa la Alcaldía o una plataforma como Binance?**
No. Son **casos de aplicación académicos**: modelamos un problema real de esas organizaciones con
datos públicos. La herramienta complementa, no reemplaza, los pronósticos oficiales ni el análisis
de riesgo profesional.

**¿Cómo se decide el nivel de alerta?**
Comparando la probabilidad de mañana con el nivel habitual π: ALTO si es al menos 1.5 veces π,
MEDIO entre 1 y 1.5 veces, BAJO si es menor. Los umbrales de nivel son una decisión del cliente y se
pueden ajustar.

**¿Por qué el pronóstico cripto casi no cambia según el estado de hoy?**
Porque las filas de P son casi iguales (|λ₂| = 0.04): el mercado casi no tiene memoria, coherente
con la hipótesis de mercados eficientes. Por eso el valor está en dimensionar riesgo (días y rachas
esperados), no en predecir el precio.

**¿Cómo se calcula la probabilidad de «al menos un día intenso en la semana»?**
Se hace absorbente el estado vigilado (se anula su columna en P); la masa que queda tras 7 pasos es
la probabilidad de no haberlo visitado: P = 1 − e_i·Q⁷·1.

**¿Qué es el «tiempo medio hasta el próximo evento»?**
El tiempo medio de primer paso: m_ij = 1 + Σ_{k≠j} p_ik m_kj, un sistema lineal de 2 ecuaciones. Si
hoy ya es el estado vigilado, coincide con el tiempo de retorno 1/π_j.

**¿Por qué 3 estados?**
Equilibrio entre detalle y datos: con k estados hay k(k−1) parámetros; más estados → menos datos
por fila → intervalos más anchos.

**¿Por qué p̂ᵢⱼ = Nᵢⱼ/Nᵢ·?**
Es el estimador de máxima verosimilitud: maximiza ∏ pᵢⱼ^Nᵢⱼ con la restricción Σⱼ pᵢⱼ = 1.

**¿Qué pasa si la prueba de Markov se rechaza?**
El modelo de orden 1 es una aproximación. En La Paz se resuelve estimando por temporada
(homogeneidad); otras opciones son cadenas de orden 2 o no homogéneas.

**¿Por qué λ₁ = 1 siempre?**
Porque las filas de P suman 1: P·1 = 1. Por Perron–Frobenius, en una cadena regular los demás
autovalores tienen módulo menor que 1 y |λ₂| fija la velocidad de convergencia.

**¿Qué diferencia hay entre 1/πᵢ y 1/(1−pᵢᵢ)?**
1/πᵢ es el tiempo entre dos **llegadas** a i; 1/(1−pᵢᵢ) es cuánto dura una **estancia** en i
(distribución geométrica).

**¿Qué IA usaron y cómo se aseguraron de que el resultado es correcto?**
Ver sección 3.1: la IA fue un asistente; la corrección se verificó con 27 pruebas automáticas
contra los ejemplos del libro y comparando teoría vs datos observados (π, retornos y rachas).
