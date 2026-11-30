# Guion de exposición
## Cadenas de Markov en tiempo discreto — dos casos reales, un mismo modelo
### DAT 262 · Procesos Estocásticos y Series de Tiempo · UMSA

Este es **el único guion** de la exposición. Acompaña a la presentación
`Presentacion_Cadenas_de_Markov_DAT262.pptx` (40 diapositivas; el mismo texto está en las
**notas del orador** de cada diapositiva) y a las dos aplicaciones web.

**Cómo usarlo**

- 🎤 **Leer**: texto para decir en voz alta, tal cual.
- 🖥️ **En el sistema**: qué apartado de la aplicación corresponde a la diapositiva (para la demo o
  para responder preguntas).
- Duración estimada de la lectura: **≈ 20 minutos** (2831 palabras a ~140
  palabras por minuto), más ~6 minutos de demostración en vivo.
- La sección 2 explica **cada apartado del sistema** («en el apartado tal, hace esto»); la
  sección 3 reúne los **datos de desarrollo** (IA usada, Python, APIs) para las preguntas del
  docente. Esa información **no** está en las diapositivas ni en el sistema.

---

## Índice

1. Guion por diapositiva
2. El sistema, apartado por apartado (y recorrido de la demostración)
3. Datos de desarrollo (para el docente)
4. Preguntas probables y respuestas

---

## 1. Guion por diapositiva


### ▸ Apertura


#### Diapositiva 1 · Portada

<img class="slide" src="docs/diapositivas/slide-01.jpg" alt="Diapositiva 1">

🎤 **Leer** (≈ 32 s):

> Buenos días. Nuestro trabajo se llama «Cadenas de Markov en tiempo discreto», pero no lo vamos a presentar como un ejercicio de clase, sino como dos herramientas para dos clientes reales. La primera ayuda a la Alcaldía de La Paz a anticipar días de lluvia intensa; la segunda ayuda a una plataforma de criptomonedas, del tipo de Binance, a medir el riesgo de días bajistas. Las dos usan exactamente la misma matemática del Capítulo 3.


#### Diapositiva 2 · Ruta de la presentación

<img class="slide" src="docs/diapositivas/slide-02.jpg" alt="Diapositiva 2">

🎤 **Leer** (≈ 20 s):

> El recorrido tiene seis partes. Primero, el problema real y los objetivos. Segundo, la teoría de cadenas de Markov que necesitamos. Tercero, el método común. Después, cada caso con su panel de decisión y una demostración en vivo. Y cerramos con la comparación y las conclusiones.


### ▸ El problema real


#### Diapositiva 3 · Problemática: decidir hoy lo que pasará mañana

<img class="slide" src="docs/diapositivas/slide-03.jpg" alt="Diapositiva 3">

🎤 **Leer** (≈ 48 s):

> Pensemos en dos personas que cada tarde deben tomar una decisión. La primera trabaja en gestión de riesgos de la Alcaldía de La Paz: hoy llovió fuerte; ¿moviliza las cuadrillas y la maquinaria para mañana o no? Y para la temporada, ¿cuántos días de lluvia intensa debe presupuestar? La segunda trabaja en riesgo de un exchange de criptomonedas: hoy Bitcoin cayó; ¿viene otra caída?, ¿sube los márgenes y avisa a los usuarios apalancados? Mirar la serie de datos no responde estas preguntas. Lo que falta es un modelo que convierta el historial en probabilidades accionables, estimado con datos reales, verificado y con cada cálculo a la vista para que la decisión sea auditable.


#### Diapositiva 4 · Dos casos reales, un mismo modelo

<img class="slide" src="docs/diapositivas/slide-04.jpg" alt="Diapositiva 4">

🎤 **Leer** (≈ 44 s):

> Estos son nuestros dos clientes. En el caso uno, la Alcaldía vigila el estado «lluvia intensa», cinco milímetros o más en un día, porque las lluvias fuertes, y sobre todo varias seguidas, provocan mazamorras, deslizamientos y desbordes, como la granizada de 2002 o el megadeslizamiento de 2011. En el caso dos, la plataforma vigila el estado «bajista», un día con caída mayor a 1.5 %, porque provoca liquidaciones y satura el soporte. Para los dos usamos la misma cadena de Markov de tres estados, que responde cuatro preguntas: ¿qué pasará mañana?, ¿y esta semana?, ¿cuántos días al mes? y ¿cuánto dura una racha?


#### Diapositiva 5 · Objetivos

<img class="slide" src="docs/diapositivas/slide-05.jpg" alt="Diapositiva 5">

🎤 **Leer** (≈ 41 s):

> El objetivo general es desarrollar dos herramientas web de apoyo a decisiones, una de alerta temprana de lluvias y otra de riesgo cripto, que modelan los datos como cadenas de Markov de tres estados y explican paso a paso la teoría del Capítulo 3. Los objetivos específicos siguen el capítulo: discretizar, estimar la matriz con intervalos de confianza y validar la propiedad de Markov, calcular probabilidades a n pasos y traducirlas a indicadores de decisión, obtener la distribución estacionaria y los tiempos, clasificar estados y medir la convergencia, y validar todo contra los ejemplos del libro.


### ▸ Parte 1 · Marco teórico


#### Diapositiva 6 · Parte 1 · Marco teórico

<img class="slide" src="docs/diapositivas/slide-06.jpg" alt="Diapositiva 6">

🎤 **Leer** (≈ 13 s):

> Pasamos a la teoría. Todo lo que viene es del Capítulo 3, Procesos Markovianos, y cada fórmula la vamos a ver después funcionando en el panel de decisión de nuestros clientes.


#### Diapositiva 7 · Proceso estocástico

<img class="slide" src="docs/diapositivas/slide-07.jpg" alt="Diapositiva 7">

🎤 **Leer** (≈ 28 s):

> Un proceso estocástico es una familia de variables aleatorias indexadas por el tiempo. Si fijamos un día, tenemos una variable aleatoria: por ejemplo, la lluvia del 5 de enero. Si fijamos el resultado, tenemos una trayectoria: la serie completa que observamos. Nuestros datos históricos son una sola trayectoria. Como el tiempo son días y los estados son tres categorías, tenemos una cadena en tiempo discreto.


#### Diapositiva 8 · ¿Qué es una cadena de Markov?

<img class="slide" src="docs/diapositivas/slide-08.jpg" alt="Diapositiva 8">

🎤 **Leer** (≈ 28 s):

> La idea central: el futuro depende del pasado solo a través del presente. Para la Alcaldía significa que, si sabe cómo llovió hoy, no necesita la historia de toda la semana para estimar mañana. Eso es la propiedad de Markov o ausencia de memoria. Si las probabilidades no cambian con el tiempo, la cadena es homogénea; este supuesto será clave en el caso del clima.


#### Diapositiva 9 · Diagrama de transición: la cadena del clima de La Paz

<img class="slide" src="docs/diapositivas/slide-09.jpg" alt="Diapositiva 9">

🎤 **Leer** (≈ 30 s):

> Este es el diagrama real estimado con los datos de La Paz. Cada círculo es un estado y cada flecha es la probabilidad de pasar de un estado a otro en un día. Después de un día seco hay 72 % de probabilidad de seguir seco; y de lluvia intensa, el 48 % de las veces sigue lluvia intensa. Esa persistencia es justamente lo que hace útil una alerta.


#### Diapositiva 10 · Matriz de transición

<img class="slide" src="docs/diapositivas/slide-10.jpg" alt="Diapositiva 10">

🎤 **Leer** (≈ 33 s):

> La matriz P reúne todas las probabilidades de un paso, y cada fila suma uno. No la conocemos: la estimamos contando cuántas veces el estado i fue seguido por el estado j y dividiendo entre el total de salidas de i. Ese es el estimador de máxima verosimilitud. Además calculamos un intervalo de confianza al 95 %: si una fila tiene pocos datos, el intervalo es ancho y la alerta basada en esa fila es menos confiable.

🖥️ **En el sistema:** Pestaña ② Matriz P: conteos Nᵢⱼ, matriz P, cálculo paso a paso de una fila e intervalos de confianza.


#### Diapositiva 11 · Predecir a n pasos: Chapman–Kolmogorov

<img class="slide" src="docs/diapositivas/slide-11.jpg" alt="Diapositiva 11">

🎤 **Leer** (≈ 30 s):

> Para pronosticar a varios días, elevamos la matriz a la potencia n. Chapman–Kolmogorov dice que, para ir de i a j en dos días, sumamos todos los caminos intermedios, que es multiplicar matrices. Con la distribución de hoy, pi cero, obtenemos la de cualquier día futuro: pi n igual a pi cero por P a la n. Así se calcula el pronóstico de siete días del panel de la Alcaldía.

🖥️ **En el sistema:** Pestaña ④ Predicción Pⁿ y el gráfico «Pronóstico probabilístico» del Panel de decisión.


#### Diapositiva 12 · Clasificación de estados

<img class="slide" src="docs/diapositivas/slide-12.jpg" alt="Diapositiva 12">

🎤 **Leer** (≈ 29 s):

> Estas definiciones nos dicen si existe un único equilibrio. Si todos los estados se comunican y no hay ciclos forzados, la cadena es ergódica. En nuestros dos casos todas las probabilidades estimadas son positivas, así que la matriz es regular y por lo tanto ergódica. En términos prácticos: el sistema no se queda atrapado en un estado, siempre puede volver a llover o a caer el mercado.

🖥️ **En el sistema:** Pestaña ⑥ Convergencia y ergodicidad › «Clasificación de estados».


#### Diapositiva 13 · Distribución estacionaria

<img class="slide" src="docs/diapositivas/slide-13.jpg" alt="Diapositiva 13">

🎤 **Leer** (≈ 33 s):

> La distribución estacionaria pi es la que no cambia al dar un paso: pi por P igual a pi. El teorema de convergencia garantiza que, si la cadena es irreducible y aperiódica, todas las filas de P a la n tienden a pi: el sistema olvida dónde empezó. Para el cliente, pi es el nivel habitual con el que comparamos la alerta de cada día. En la app la calculamos de tres formas y comprobamos que coinciden.

🖥️ **En el sistema:** Pestaña ⑤ Distribución estacionaria π › «Tres métodos, mismo resultado».


#### Diapositiva 14 · Teorema ergódico y tiempos característicos

<img class="slide" src="docs/diapositivas/slide-14.jpg" alt="Diapositiva 14">

🎤 **Leer** (≈ 30 s):

> El teorema ergódico dice que pi es la fracción del tiempo en cada estado. De ahí salen dos tiempos muy útiles para planificar: el tiempo medio de retorno, uno sobre pi, y la duración media de una racha, uno sobre uno menos p i i. En La Paz, entre dos días de lluvia intensa pasan en promedio 5.69 días, y en los datos observamos 5.73. Teoría y datos coinciden.

🖥️ **En el sistema:** Pestaña ⑤ › «Tiempos característicos: teoría vs lo observado».


#### Diapositiva 15 · ¿Qué tan rápido se olvida el pasado?

<img class="slide" src="docs/diapositivas/slide-15.jpg" alt="Diapositiva 15">

🎤 **Leer** (≈ 33 s):

> Esto responde hasta cuántos días adelante sirve un pronóstico. La distancia entre P a la n y el equilibrio decae como lambda dos a la n, el segundo autovalor de la matriz. En el clima, lambda dos es 0.59 y la memoria dura unos 8 días; en Bitcoin es 0.04 y se olvida en 2 días. Para la Alcaldía, el pronóstico basado en hoy es útil una semana; para el exchange, solo uno o dos días.

🖥️ **En el sistema:** Pestaña ⑥ › «Velocidad de convergencia» (d(n) y |λ₂|ⁿ).


#### Diapositiva 16 · ¿Se cumple Markov? Contraste de Anderson–Goodman

<img class="slide" src="docs/diapositivas/slide-16.jpg" alt="Diapositiva 16">

🎤 **Leer** (≈ 26 s):

> Antes de usar el modelo para decidir, hay que comprobar su supuesto principal: que no tenga memoria. Contamos ternas de ayer, hoy y mañana; para cada estado de hoy armamos una tabla ayer por mañana y aplicamos una prueba chi cuadrado. Si el p-valor es menor a 0.05, el día de ayer aporta información y el modelo es solo una aproximación.

🖥️ **En el sistema:** Pestaña ③ Propiedad de Markov.


### ▸ Método común


#### Diapositiva 17 · Método: el mismo procedimiento para los dos casos

<img class="slide" src="docs/diapositivas/slide-17.jpg" alt="Diapositiva 17">

🎤 **Leer** (≈ 27 s):

> Los dos casos siguen los mismos seis pasos: obtener datos de una API pública con caché local, discretizar en tres estados, contar transiciones solo entre días consecutivos, estimar la matriz con sus intervalos, validar los supuestos y analizar. El análisis termina en un panel de decisión. Son dos carpetas independientes con el mismo motor matemático; solo cambian los datos y la regla de discretización.


#### Diapositiva 18 · Discretización: de números continuos a 3 estados

<img class="slide" src="docs/diapositivas/slide-18.jpg" alt="Diapositiva 18">

🎤 **Leer** (≈ 26 s):

> La cadena necesita estados discretos. En el clima clasificamos cada día por milímetros de lluvia: seco, lluvia leve o lluvia intensa desde 5 milímetros. En el mercado, por el retorno diario: bajista, lateral o alcista con un umbral de 1.5 %. Los umbrales se mueven desde la barra lateral; así cada cliente puede ajustar qué considera un evento de riesgo.

🖥️ **En el sistema:** Barra lateral › «2 · Niveles de lluvia» / «2 · Regímenes de mercado»; pestaña ① Datos y estados.


### ▸ Caso 1 · Alerta de lluvias (Alcaldía de La Paz)


#### Diapositiva 19 · Caso 1 · Alerta temprana de lluvias intensas

<img class="slide" src="docs/diapositivas/slide-19.jpg" alt="Diapositiva 19">

🎤 **Leer** (≈ 37 s):

> Primer caso. Nuestro cliente es Gestión de Riesgos del Gobierno Autónomo Municipal de La Paz. La ciudad está sobre laderas inestables y ríos embovedados; la lluvia intensa, sobre todo varios días seguidos, provoca mazamorras y deslizamientos, y las cuadrillas deben moverse antes del evento, no después. El objetivo es estimar cada día la probabilidad de lluvia intensa mañana, en la semana y en el mes, y traducirla a un nivel de alerta bajo, medio o alto. Usamos 1 096 días de lluvia de La Paz de Open-Meteo.

🖥️ **En el sistema:** App de clima › encabezado del caso (cliente, problemática y preguntas).


#### Diapositiva 20 · Pantalla principal: el caso, los datos y la confianza

<img class="slide" src="docs/diapositivas/slide-20.jpg" alt="Diapositiva 20">

🎤 **Leer** (≈ 32 s):

> Así se ve la aplicación. Arriba está el caso: el cliente, el problema y las cuatro preguntas que responde. Debajo, la situación histórica: cerca de 5 de cada 30 días tienen lluvia intensa. Luego, la confiabilidad del modelo: la cadena es ergódica, el resultado de la prueba de Markov y en cuántos días olvida el estado inicial. La primera pestaña es el Panel de decisión y las siete siguientes son el fundamento técnico del capítulo.

🖥️ **En el sistema:** App de clima › parte superior: «Situación histórica» y «Confiabilidad del modelo».


#### Diapositiva 21 · Panel de decisión: ¿activamos el plan mañana?

<img class="slide" src="docs/diapositivas/slide-21.jpg" alt="Diapositiva 21">

🎤 **Leer** (≈ 43 s):

> Este es el corazón del caso. El último dato real, el 22 de octubre de 2026, registró 8.2 milímetros: lluvia intensa. Con la matriz, la probabilidad de lluvia intensa mañana es 48.2 %, 2.7 veces lo habitual, así que el nivel es ALTO y el panel recomienda activar el Centro de Operaciones de Emergencia, desplegar cuadrillas y alertar a la población. Además, hay 76 % de probabilidad de al menos un día intenso en la semana, se esperan 5.9 días intensos en el próximo mes y una racha dura en promedio 1.9 días. Cada número sale de una fórmula del capítulo.

🖥️ **En el sistema:** Pestaña 🎯 Panel de decisión: nivel de alerta, «¿Cómo estará mañana?», 4 indicadores y escenarios.


#### Diapositiva 22 · Época de lluvias: el escenario crítico para planificar

<img class="slide" src="docs/diapositivas/slide-22.jpg" alt="Diapositiva 22">

🎤 **Leer** (≈ 40 s):

> La Alcaldía opera su plan de emergencias en la época de lluvias, de diciembre a marzo. Si estimamos la matriz solo con esos meses y hoy llueve fuerte, mañana hay 53 % de lluvia intensa, y en una semana 87 % de al menos un día intenso: casi seguro. Se esperan unos 9 días intensos cada 30, y hay 28 % de que una racha intensa dure tres días o más, que es cuando más se satura el suelo. La tabla de escenarios muestra qué cambia si hoy fuera seco o lluvia leve.

🖥️ **En el sistema:** Barra lateral › Temporada = «Época de lluvias (Dic–Mar)»; Estado de hoy = S3; Panel de decisión.


#### Diapositiva 23 · Datos y estados: la lluvia de La Paz es estacional

<img class="slide" src="docs/diapositivas/slide-23.jpg" alt="Diapositiva 23">

🎤 **Leer** (≈ 24 s):

> Esta es la serie diaria coloreada por estado y, abajo, la proporción por mes. De mayo a agosto casi todos los días son secos; de diciembre a marzo domina la lluvia. Por eso la Alcaldía no puede usar una sola regla para todo el año, y lo vamos a confirmar con la prueba de Markov.

🖥️ **En el sistema:** Pestaña ① Datos y estados: serie Rₜ y estacionalidad por mes.


#### Diapositiva 24 · Matriz de transición estimada

<img class="slide" src="docs/diapositivas/slide-24.jpg" alt="Diapositiva 24">

🎤 **Leer** (≈ 27 s):

> A la izquierda los conteos y a la derecha la matriz estimada con 1 095 transiciones. Un día seco se repite el 72 % de las veces. La lluvia intensa casi nunca pasa directo a seco, solo el 5 %: o se mantiene o se debilita a leve. Esta fila de lluvia intensa es exactamente la que usa la alerta del panel.

🖥️ **En el sistema:** Pestaña ② Matriz P.


#### Diapositiva 25 · Hallazgo clave: dentro de cada temporada el clima sí es Markov

<img class="slide" src="docs/diapositivas/slide-25.jpg" alt="Diapositiva 25">

🎤 **Leer** (≈ 30 s):

> Con todo el año, la prueba rechaza Markov. Pero estimando por temporada, en la época de lluvias el p-valor es 0.099 y ya no se rechaza. No es que el clima recuerde muchos días atrás: la matriz cambia con la estación. Para el cliente, la conclusión práctica es que la alerta debe calibrarse con la matriz de la época de lluvias, y la app lo permite con el filtro de temporada.

🖥️ **En el sistema:** Pestaña ③ Propiedad de Markov con Temporada = «Todo el año» y luego «Época de lluvias».


#### Diapositiva 26 · Equilibrio, tiempos y convergencia con datos reales

<img class="slide" src="docs/diapositivas/slide-26.jpg" alt="Diapositiva 26">

🎤 **Leer** (≈ 30 s):

> La pestaña cinco compara teoría y datos: el tiempo de retorno de la lluvia intensa es 5.69 días teórico contra 5.73 observado. La pestaña seis reproduce la figura 3.1 del texto con datos reales: sin importar cómo esté hoy, en unos 8 días las curvas llegan al equilibrio. Por eso el pronóstico del panel es útil para la semana y, más allá, se planifica con el promedio de la temporada.

🖥️ **En el sistema:** Pestañas ⑤ y ⑥.


#### Diapositiva 27 · Demostración en vivo: alerta de lluvias

<img class="slide" src="docs/diapositivas/slide-27.jpg" alt="Diapositiva 27">

🎤 **Leer** (≈ 34 s):

> Ahora lo vemos funcionando. Abrimos la aplicación de clima con datos locales. Primero, el Panel de decisión con el dato real del 22 de octubre: alerta alta. Luego la tabla de escenarios y las acciones. Después cambiamos la temporada a época de lluvias y vemos el 87 % semanal y que Markov ya no se rechaza. Mostramos de dónde sale cada número en la matriz y en la predicción, y terminamos con la convergencia y la simulación Monte Carlo.

🖥️ **En el sistema:** Seguir el «Recorrido de la demostración» de este guion (sección 2).


### ▸ Caso 2 · Riesgo cripto (plataforma tipo Binance)


#### Diapositiva 28 · Caso 2 · Monitor de riesgo de mercado cripto

<img class="slide" src="docs/diapositivas/slide-28.jpg" alt="Diapositiva 28">

🎤 **Leer** (≈ 37 s):

> Segundo caso. Nuestro cliente es una plataforma de intercambio de criptomonedas, del tipo de Binance, y sus usuarios. En el último año Bitcoin pasó de unos 113 mil a 81 mil dólares, un 28 % menos, con días de menos 14 %. Después de una caída, los usuarios apalancados se liquidan en cadena y el soporte se satura; y todos preguntan lo mismo: ¿viene otra caída? El objetivo es medir cada día la probabilidad de días y rachas bajistas como insumo para la gestión de riesgo.

🖥️ **En el sistema:** App de mercado › encabezado del caso.


#### Diapositiva 29 · Pantalla principal con Bitcoin

<img class="slide" src="docs/diapositivas/slide-29.jpg" alt="Diapositiva 29">

🎤 **Leer** (≈ 26 s):

> Es la misma interfaz y el mismo motor, ahora con Bitcoin. El 22 % de los días son bajistas, el 60 % laterales y el 18 % alcistas. La prueba de Markov da p igual a 0.922, así que no hay memoria adicional del día anterior. Los datos vienen de CoinGecko, de la caché local o del archivo de respaldo.

🖥️ **En el sistema:** App de mercado › parte superior.


#### Diapositiva 30 · Panel de decisión: después de una caída, ¿viene otra?

<img class="slide" src="docs/diapositivas/slide-30.jpg" alt="Diapositiva 30">

🎤 **Leer** (≈ 34 s):

> Supongamos que hoy fue un día bajista. La probabilidad de otro día bajista mañana es 25.9 %, 1.18 veces lo habitual, que es 22 %: el nivel es MEDIO, y el panel recomienda revisar márgenes y avisar a los usuarios apalancados. En la semana hay 82 % de al menos un día bajista y se esperan unos 6.6 días bajistas por mes. Las rachas son cortas: duran 1.4 días en promedio y solo 6.7 % llegan a tres días.

🖥️ **En el sistema:** Pestaña 🎯 Panel de decisión con Estado de hoy = S1 Bajista.


#### Diapositiva 31 · Hallazgo honesto: el mercado casi no tiene memoria

<img class="slide" src="docs/diapositivas/slide-31.jpg" alt="Diapositiva 31">

🎤 **Leer** (≈ 45 s):

> Y aquí está el hallazgo más importante, que hay que decirlo con honestidad: sea cual sea el estado de hoy, la probabilidad de un día bajista mañana está entre 20 y 26 %. Las filas de la matriz son casi iguales, lambda dos es 0.04 y en dos días el pronóstico ya es el promedio. Es decir, el modelo no sirve para adivinar el precio, lo que es coherente con la hipótesis de mercados eficientes. Su valor real para la plataforma es dimensionar el riesgo: cuántos días bajistas esperar, cada cuánto y cuánto duran las rachas, para fijar márgenes, fondos de seguro y capacidad de soporte.

🖥️ **En el sistema:** Panel de decisión › «Escenarios» y «Pronóstico probabilístico».


#### Diapositiva 32 · Bitcoin: las tres filas de P son casi iguales

<img class="slide" src="docs/diapositivas/slide-32.jpg" alt="Diapositiva 32">

🎤 **Leer** (≈ 18 s):

> Aquí lo vemos en el detalle técnico: el precio, los retornos coloreados por estado y el histograma con los cortes; y la matriz con filas parecidas. Sea cual sea el estado de hoy, mañana es lateral con 53 a 66 % de probabilidad.

🖥️ **En el sistema:** Pestañas ① Datos y estados y ② Matriz P con Bitcoin.


#### Diapositiva 33 · El problema de los umbrales en divisas

<img class="slide" src="docs/diapositivas/slide-33.jpg" alt="Diapositiva 33">

🎤 **Leer** (≈ 28 s):

> La plataforma también opera con monedas como el euro para depósitos y retiros. Pero las divisas se mueven muy poco: con el umbral fijo de 1.5 %, en tres años casi no hay días bajistas ni alcistas y la matriz no se puede estimar. La app lo detecta y propone umbrales por volatilidad, media más o menos 0.5 sigma, con los que los estados quedan equilibrados.

🖥️ **En el sistema:** Activo = USD/EUR; Umbrales = Fijo y luego Volatilidad.


#### Diapositiva 34 · Comparación de activos

<img class="slide" src="docs/diapositivas/slide-34.jpg" alt="Diapositiva 34">

🎤 **Leer** (≈ 20 s):

> En todos los activos lambda dos es pequeño, 0.11 o menos: en un par de días la predicción ya es el promedio de largo plazo. Y USD/JPY rechaza Markov, lo que sugiere agrupamiento de volatilidad, un hecho conocido en finanzas: los días agitados tienden a juntarse.


#### Diapositiva 35 · Demostración en vivo: riesgo cripto

<img class="slide" src="docs/diapositivas/slide-35.jpg" alt="Diapositiva 35">

🎤 **Leer** (≈ 28 s):

> Segunda demostración. Abrimos la aplicación de mercado con Bitcoin y elegimos «Bajista» como estado de hoy: el nivel es medio. En los escenarios vemos que las filas son casi iguales. En la pestaña tres la prueba de Markov da 0.92 y en la seis la mezcla es en 2 días. Después cambiamos a USD/EUR para ver el aviso de estados vacíos y la solución por volatilidad.

🖥️ **En el sistema:** Seguir el «Recorrido de la demostración» de este guion (sección 2).


### ▸ Comparación y cierre


#### Diapositiva 36 · Dos fenómenos, un mismo modelo

<img class="slide" src="docs/diapositivas/slide-36.jpg" alt="Diapositiva 36">

🎤 **Leer** (≈ 31 s):

> Esta es la lección principal. El clima tiene memoria: la diagonal domina y una alerta anticipada tiene sentido; con lluvia intensa hoy, el riesgo de mañana es 2.7 veces el habitual. El mercado casi no tiene memoria: las filas son iguales, así que el valor está en dimensionar el riesgo, no en adivinar el precio. La utilidad de una cadena de Markov depende de cuánto se diferencian las filas de la matriz estimada.


#### Diapositiva 37 · ¿Por qué es un buen proyecto?

<img class="slide" src="docs/diapositivas/slide-37.jpg" alt="Diapositiva 37">

🎤 **Leer** (≈ 24 s):

> Seis razones. Usa datos reales y públicos. Cubre toda la teoría del capítulo. Cada fórmula se evalúa con números reales. Valida sus propios supuestos. Está verificado con 27 pruebas automáticas, que además detectaron una errata en la Aplicación 7.2 del texto. Y está aplicado a dos casos reales con un panel de decisión, usando el mismo motor.


#### Diapositiva 38 · Conclusiones y trabajo futuro

<img class="slide" src="docs/diapositivas/slide-38.jpg" alt="Diapositiva 38">

🎤 **Leer** (≈ 45 s):

> Para cerrar: una misma cadena de Markov de tres estados se convirtió en un panel de decisión para dos clientes reales. En La Paz, con lluvia intensa hoy el riesgo de mañana es 48 %, y en época de lluvias 87 % semanal: una alerta útil. En cripto, tras una caída la probabilidad de otra es 26 % frente a 22 %: poca memoria, pero el riesgo se puede dimensionar. Las limitaciones: series cortas en cripto, un solo punto geográfico, y que esto complementa, no reemplaza, los pronósticos oficiales. Como trabajo futuro: matrices mensuales, cadenas de orden dos y alertas automáticas por correo o SMS.


#### Diapositiva 39 · Referencias

<img class="slide" src="docs/diapositivas/slide-39.jpg" alt="Diapositiva 39">

🎤 **Leer** (≈ 20 s):

> Estas son las fuentes principales: el material de DAT 262, Anderson y Goodman para la prueba de Markov, Norris, Ross y Levin y Peres para la teoría, Gabriel y Neumann para la lluvia diaria, Fama y Cont para finanzas, y las librerías y APIs que usamos.


#### Diapositiva 40 · ¡Gracias!

<img class="slide" src="docs/diapositivas/slide-40.jpg" alt="Diapositiva 40">

🎤 **Leer** (≈ 9 s):

> Muchas gracias. Quedamos atentos a sus preguntas; si quieren, volvemos a cualquiera de las dos aplicaciones para mostrar un caso concreto.


---

## 2. El sistema, apartado por apartado

Las dos aplicaciones tienen **la misma estructura**: barra lateral, encabezado del caso, situación
histórica, confiabilidad del modelo, **🎯 Panel de decisión** y 7 pestañas técnicas. Solo cambian
los datos, la regla de estados y los textos del cliente. Los números de este apartado salen de los
datos locales (`data.json`) con los valores por defecto.

### 2.1 App de clima — Alerta temprana de lluvias intensas (Alcaldía de La Paz)

Se abre con `streamlit run markov-clima/app/ui/app.py` → http://localhost:8501

#### Barra lateral «⚙️ Parámetros»

<table class="pair"><tr><td><img src="docs/capturas/clima_sidebar.jpg" alt="Barra lateral clima"></td><td>

- **1 · Datos**: origen *Local (data.json)* o *En vivo (Open-Meteo)*; rango de fechas; **Temporada**
  (todo el año, época de lluvias dic–mar, época seca may–ago, transición). La temporada filtra los
  meses y excluye las transiciones entre días no consecutivos.
- **2 · Niveles de lluvia**: umbral seco (0 mm) y umbral de lluvia intensa (5 mm). Definen
  S1/S2/S3.
- **3 · Pronóstico**: horizonte *n* (1–30 días) y **Estado de hoy** (π₀). Por defecto es el
  estado del **último dato real**; si se cambia, el panel muestra «Escenario: si hoy fuera…».

</td></tr></table>

#### Encabezado del caso

![Encabezado clima](docs/capturas/clima_hero.jpg)

Muestra **para quién es** (Gestión de Riesgos del GAMLP), **el problema** (laderas, mazamorras,
deslizamientos) y las **4 preguntas** que responde. *Qué decir:* «el sistema no es un ejercicio,
responde estas cuatro preguntas de la Alcaldía».

#### Situación histórica y confiabilidad del modelo

![Situación y confiabilidad](docs/capturas/clima_header.jpg)

- **Situación histórica**: número de transiciones y **π de cada estado** traducido a «≈ 5 de cada
  30 días con lluvia intensa». Calcula `analyze()` → `stationary()`.
- **Confiabilidad del modelo**: tres avisos automáticos: ¿cadena ergódica?
  (`ergodicity_report`), ¿se cumple Markov? (`markov_property_test`, p-valor) y en cuántos días
  olvida el estado inicial (`mixing_time`).

#### 🎯 Panel de decisión (primera pestaña)

![Nivel de alerta](docs/capturas/p_alerta.jpg)

- **Nivel de alerta para mañana**: toma la fila del estado de hoy en P y compara
  P(lluvia intensa mañana) = p_{i3} con el nivel habitual π₃.
  **ALTO** si es ≥ 1.5 veces lo habitual, **MEDIO** entre 1 y 1.5 veces, **BAJO** si es menor.
  Con el dato real del 22/10/2026 (8.2 mm): 48.2 % frente a 17.6 % → **2.74× → ALTO**, con las
  acciones de la Alcaldía para ese nivel.
- **¿Cómo estará mañana?**: la fila completa de P como barras (seco 5.2 %, leve 46.6 %,
  intensa 48.2 %).

![Indicadores](docs/capturas/p_kpis.jpg)

| Indicador | Qué responde | Cómo lo calcula Python |
|---|---|---|
| Próximos 7 días: 76.0 % | ¿Habrá al menos un día de lluvia intensa esta semana? | `hit_probability`: 1 − e_i·Q₃⁷·1, con Q₃ = P con la columna 3 en cero |
| Próximos 30 días: 5.9 días | ¿Cuántos días intensos presupuestar? | `expected_visits`: Σₙ₌₁³⁰ p_{i3}⁽ⁿ⁾ |
| Si empieza una racha: 1.9 días | ¿Cuánto dura? | 1/(1 − p₃₃); P(≥ 3 días) = p₃₃² con `run_probability` |
| Próximo evento: 5.69 días | ¿En cuántos días llega el siguiente? | `mean_first_passage`: m_ij = 1 + Σ_{k≠j} p_ik m_kj |

![Pronóstico](docs/capturas/p_pronostico.jpg)

- **Pronóstico probabilístico de los próximos n días**: cada barra es πₙ = π₀·Pⁿ; la línea
  punteada es el nivel habitual. Se ve cómo la alerta se diluye en ~8 días.

![Escenarios](docs/capturas/p_escenarios.jpg)

- **Escenarios**: qué pasaría si hoy fuera seco (2.8 % → BAJO), lluvia leve (18.7 % → MEDIO) o
  lluvia intensa (48.2 % → ALTO).
- **🔬 Cómo se calcula cada indicador**: desplegable con todas las fórmulas del panel.

![Fórmulas del panel](docs/capturas/p_formulas.jpg)

#### Pestañas técnicas (fundamento del Capítulo 3)

Cada pestaña empieza con un recuadro **«💼 Para qué le sirve al cliente»**.

| Pestaña | Qué hace | Para qué le sirve a la Alcaldía | Captura |
|---|---|---|---|
| ① Datos y estados | Serie de lluvia coloreada por estado, estacionalidad por mes, regla de discretización y frecuencia de cada estado | Traduce mm a tres niveles operativos | `c0_serie`, `c0_estacional`, `c0_elementos` |
| ② Matriz P | Conteos Nᵢⱼ, P̂ = Nᵢⱼ/Nᵢ·, cálculo paso a paso de una fila, IC 95 % | La «tabla de comportamiento» de la lluvia: base de la alerta | `c1_matriz`, `c1_fila`, `c1_ic` |
| ③ Propiedad de Markov | Contraste de Anderson–Goodman (χ², gl = 12, p-valor) y tabla ayer–hoy–mañana | Verifica que basta con el estado de hoy | `c2_hipotesis`, `c2_resultado`, `c2_tabla` |
| ④ Predicción Pⁿ | Chapman–Kolmogorov, π₀·Pⁿ, recursión, Pⁿ, cálculo manual de P² | Planificar la semana (turnos, maquinaria) | `c3_formula`, `c3_recursion`, `c3_manual` |
| ⑤ Distribución estacionaria π | Ecuaciones de balance, 3 métodos, μᵢ = 1/πᵢ, rachas 1/(1−pᵢᵢ), teoría vs observado | Presupuesto de la temporada | `c4_sistema`, `c4_metodos`, `c4_tiempos` |
| ⑥ Convergencia y ergodicidad | πₙ → π, pérdida de memoria, d(n) y \|λ₂\|, clasificación de estados, Monte Carlo | Hasta cuántos días sirve el pronóstico | `c5_convergencia`, `c5_memoria`, `c5_dn`, `c5_clasif`, `c5_montecarlo` |
| 📘 Teoría DAT262 | Resumen de las 7 ideas del capítulo | — | `c6_teoria` |

![Ejemplo de pestaña técnica con su recuadro para el cliente](docs/capturas/c1_matriz.jpg)

### 2.2 App de mercado — Monitor de riesgo cripto (plataforma tipo Binance)

Se abre con `streamlit run markov-cripto/app/ui/app.py --server.port 8502` → http://localhost:8502

![Encabezado cripto](docs/capturas/cripto_hero.jpg)

Es el mismo sistema con estas diferencias:

- **Barra lateral**: **Activo** (BTC, ETH y divisas de referencia USD/EUR, USD/GBP, USD/JPY);
  **Regímenes de mercado** con 3 modos de umbral: *Fijo ±1.5 %*, *Volatilidad media ± z·σ* y
  *Terciles*. El estado vigilado es **S1 Bajista**.
- **Datos**: precio diario → retorno simple Rₜ = (Pₜ − Pₜ₋₁)/Pₜ₋₁ (`daily_returns`), histograma
  con los cortes.

![Panel cripto](docs/capturas/k_alerta.jpg)

- **Panel de decisión** (con «Estado de hoy = S1 Bajista»): P(bajista mañana) = 25.9 % frente a 22.0 %
  habitual → **1.18× → MEDIO**: revisar márgenes, avisar a usuarios apalancados, reforzar liquidez.

![Indicadores cripto](docs/capturas/k_kpis.jpg)
![Escenarios cripto](docs/capturas/k_escenarios.jpg)

- **Escenarios**: las tres filas dan 20–26 %: **el mercado casi no tiene memoria**. El valor para
  la plataforma está en los días y rachas esperados, no en adivinar el precio.

![USD/EUR con umbral por volatilidad](docs/capturas/eur_overview.jpg)

### 2.3 Recorrido de la demostración (clic por clic)

**Demo 1 — Clima (≈ 3 min)**

1. Abrir la app (datos locales). Señalar el **encabezado del caso** y las 4 preguntas.
2. **🎯 Panel de decisión**: «el último dato real, 22/10/2026, es lluvia intensa → alerta **ALTA**,
   48.2 %, 2.7 veces lo habitual». Leer los 4 indicadores.
3. Bajar a **Escenarios**: comparar seco / leve / intensa.
4. Barra lateral → **Temporada = «Época de lluvias (Dic–Mar)»** y **Estado de hoy = S3 Lluvia
   intensa**: 53.3 % mañana, **87.1 %** en la semana, ~9 días cada 30. Arriba, el aviso de Markov
   pasa a **no se rechaza (p = 0.099)**.
5. **② Matriz P** → «Cálculo paso a paso de una fila» con S3: de ahí sale el 53.3 %.
6. **⑥ Convergencia**: curvas que se juntan → el pronóstico vale ~5–8 días; mostrar Monte Carlo.

**Demo 2 — Cripto (≈ 3 min)**

1. Abrir la app (Bitcoin, datos locales). Señalar el encabezado del caso.
2. Barra lateral → **Estado de hoy = S1 Bajista**: nivel **MEDIO** (25.9 %).
3. **Escenarios**: filas casi iguales (20–26 %) → poca memoria.
4. **③ Propiedad de Markov**: p = 0.922. **⑥**: |λ₂| = 0.043, olvida en 2 días.
5. Activo = **USD/EUR**, Umbrales = **Fijo**: aparece el aviso de estado con pocos días → cambiar a
   **Volatilidad (±z·σ)**: estados equilibrados (26.7 % / 47.3 % / 25.9 %).

> Si falla internet: ambas apps usan `data.json` en el modo «Local». Si una API no responde en
> modo «En vivo», la app cae automáticamente a los datos locales y lo avisa.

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
- Ejecutar: `pip install -r requirements.txt`, `python -m pytest markov-clima/tests markov-cripto/tests`.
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
