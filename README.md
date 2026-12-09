[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=mm26210084-hub/ProyectoFinal)

# Proyecto Final — Análisis Matemático y Biológico de un Sistema de EDO Identificado mediante Regresión Simbólica

Repositorio académico de la asignatura **Modelado Matemático**, correspondiente a la **Maestría en Ciencias de la Ingeniería** del Tecnológico Nacional de México / Instituto Tecnológico de Tijuana. El proyecto analiza un sistema de tres ecuaciones diferenciales ordinarias (EDO) no lineales identificado mediante regresión simbólica (Eureqa) y parametrizado en MATLAB (`ProyectoFinal.mlx`), el cual describe un bioproceso de **biorremediación aeróbica en cultivo discontinuo (*batch*)**.

**Docente:** Dr. Paul Antonio Valle Trujillo  
**Departamento:** Ingeniería Eléctrica y Electrónica  
**Institución:** Tecnológico Nacional de México / Instituto Tecnológico de Tijuana  
**Asignatura:** Modelado Matemático  
**Programa:** Maestría en Ciencias de la Ingeniería  
**Alumno:** Jesús René Correa Martínez  
**No. de control:** 26210084  
**Correo institucional:** mm26210084@tectijuana.edu.mx

---

<a id="contenido"></a>
## Contenido

1. [Resumen](#resumen)
2. [Objetivos](#objetivos)
3. [Descripción del sistema biológico](#sistema-biologico)
4. [Formulación matemática del modelo](#modelo)
5. [Interpretación matemática y biológica](#interpretacion)
6. [Identificación y parámetros estimados](#parametros)
7. [Consistencia matemática y plausibilidad biológica](#consistencia)
8. [Relación cualitativa con los datos experimentales](#datos)
9. [Limitaciones y conclusiones](#conclusiones)
10. [Estructura del repositorio](#estructura)
11. [Requisitos](#requisitos)
12. [Reproducibilidad](#reproducibilidad)
13. [Aviso sobre el uso de inteligencia artificial](#aviso)

---

<a id="resumen"></a>
## Resumen

Se presenta el análisis matemático y biológico de un modelo dinámico no lineal de tres variables de estado identificado a partir de series temporales experimentales suavizadas y normalizadas ($t \in [0, 26]\ \text{h}$, $\Delta t = 2\ \text{h}$). El sistema representa la biodegradación aeróbica de un compuesto orgánico contaminante por una población bacteriana especializada (como *Pseudomonas putida*) en un reactor discontinuo (*batch*).

El estudio abarca la caracterización mecanística y fenomenológica de cada término polinómico, el análisis dimensional y estadístico de los ocho parámetros estimados, la verificación de la invariancia del ortante positivo ($\mathbb{R}_{>0}^3$), la detección de artefactos matemáticos fuera de la ventana experimental y la comparación cualitativa contra las trayectorias discretas observadas.

**Palabras clave:** regresión simbólica; sistemas dinámicos no lineales; biorremediación aeróbica; cultivo discontinuo; invariancia positiva; identificabilidad estructural; MATLAB.

[Volver al contenido](#contenido)

---

<a id="objetivos"></a>
## Objetivos

### Objetivo general

Evaluar la consistencia matemática, la plausibilidad biológica y el alcance predictivo de un sistema de ecuaciones diferenciales ordinarias identificado mediante regresión simbólica para un bioproceso de biorremediación aeróbica en cultivo discontinuo.

### Objetivos específicos

- Describir las variables de estado normalizadas $x(t)$, $y(t)$ y $z(t)$ en el contexto de la cinética bioquímica en reactor *batch*.
- Clasificar los términos de las ecuaciones diferenciales según su naturaleza mecanística, fenomenológica o hipotética.
- Sistematizar los ocho parámetros estimados ($p_1, \dots, p_8$), verificando su homogeneidad dimensional y significancia estadística.
- Comprobar la no negatividad de las soluciones (invarianza del ortante positivo) e identificar inconsistencias bioquímicas en el comportamiento transitorio y asintótico.
- Contrastar cualitativamente la dinámica del modelo con las series temporales suavizadas en el intervalo $t \in [0, 26]\ \text{h}$.

---

<a id="sistema-biologico"></a>
## Descripción del sistema biológico

El sistema corresponde a un bioproceso de **biorremediación aeróbica en cultivo discontinuo (*batch*)** sin alimentación externa, donde una población bacteriana especializada utiliza un contaminante orgánico (p. ej., fenol o hidrocarburos monoaromáticos) como fuente primaria de carbono y energía para obtener ATP, sosteniendo su crecimiento celular y excretando metabolitos secundarios.

Dado que los datos procesados en MATLAB se encuentran suavizados y normalizados respecto a sus máximos experimentales en el intervalo $[0, 1]$, las variables de estado son adimensionales:

| Variable | Magnitud biológica (adimensional) | Rol en el bioproceso |
|---|---|---|
| $x(t)$ | **Biomasa microbiana degradadora** | Concentración relativa de masa celular viable/total; exhibe adaptación inicial, crecimiento exponencial y estabilización estacionaria. |
| $y(t)$ | **Contaminante objetivo** | Sustrato xenobiótico limitante en fase líquida; disminuye monótonamente conforme es catabolizado. |
| $z(t)$ | **Subproducto metabólico acumulado** | Metabolito secundario extracelular sintetizado durante el catabolismo del contaminante. |

Tras el agotamiento casi total del contaminante ($t > 16\ \text{h}$), el sostenimiento de $x(t)$ y $z(t)$ sugiere una transición hacia el metabolismo de mantenimiento celular a expensas de compuestos intermedios presentes en el medio.

---

<a id="modelo"></a>
## Formulación matemática del modelo

El sistema autónomo de tres ecuaciones diferenciales ordinarias no lineales identificado en Eureqa y parametrizado en MATLAB se expresa como:

$$
\begin{aligned}
\frac{dx}{dt} &= p_1 x + p_2 x y z - p_3 x z^2, \\
\frac{dy}{dt} &= p_4 x^2 y^2 - y x^2 - p_5 z y^2, \\
\frac{dz}{dt} &= p_6 z + p_7 y z - p_8 z^2.
\end{aligned}
$$

### Condiciones iniciales

Las simulaciones parten de las condiciones iniciales normalizadas registradas en $t = 0\ \text{h}$:

- **Serie suavizada (referencia principal):** $x(0) = 0.134416$, $y(0) = 1.000000$, $z(0) = 0.039306$.
- **Serie sin suavizar:** $x(0) = 0.122675$, $y(0) = 1.000000$, $z(0) = 0.008078$.

---

<a id="interpretacion"></a>
## Interpretación matemática y biológica

### 1. Ecuación para la biomasa degradadora ($\frac{dx}{dt}$)

Factorizable como $x(p_1 + p_2 y z - p_3 z^2)$:
- $+p_1 x$ (*mecanística*): tasa específica basal de división celular bajo disponibilidad de nutrientes.
- $+p_2 x y z$ (*fenomenológica*): término trilineal empírico que captura la aceleración sigmoidal intermedia cuando coexisten biomasa y producto; carece de fundamento mecanístico directo.
- $-p_3 x z^2$ (*mecanística / fenomenológica*): inhibición no lineal (toxicidad acumulativa) ejercida por el subproducto $z$ sobre la viabilidad celular.

### 2. Ecuación para el contaminante ($\frac{dy}{dt}$)

Estructura enteramente *fenomenológica* compuesta por términos polinómicos de tercer y cuarto orden:
- $-x^2 y$ y $-p_5 z y^2$: representan la depleción del xenobiótico conforme aumentan la biomasa y el subproducto.
- $+p_4 x^2 y^2$ (*artefacto fenomenológico*): dado que $p_4 = 2.096400 > 0$, postula generación neta de contaminante cuando $p_4 x^2 y > x^2 + p_5 z y$. Actúa como un modulador empírico de fase que amortigua el consumo inicial cuando $y \approx 1$, simulando una fase de latencia o inhibición por alta concentración de sustrato.

### 3. Ecuación para el subproducto acumulado ($\frac{dz}{dt}$)

Factorizable como $z(p_6 + p_7 y - p_8 z)$, formando una ecuación logística generalizada acoplada al sustrato:
- $+p_6 z$ (*fenomenológica*): crecimiento autocatalítico respecto a $z$ que sostiene su nivel residual cuando $y \to 0$.
- $+p_7 y z$ (*hipotética / fenomenológica*): refleja el aporte directo del sustrato disponible a la formación del subproducto.
- $-p_8 z^2$ (*fenomenológica*): término de auto-saturación que frena la acumulación asintótica del metabolito en el medio.

---

<a id="parametros"></a>
## Identificación y parámetros estimados

Los parámetros $p_1, \dots, p_7$ son estadísticamente significativos ($p < 0.05$), mientras que $p_8$ presenta $p = 0.0977$ con un intervalo de confianza al $95\%$ de $[-0.01361, 0.15434]$ que incluye el cero, reflejando incertidumbre en la determinación del nivel estacionario asintótico del producto.

| Parám. | Valor | Nombre propuesto | Función matemática | Interpretación biológica | Unidades |
|---|---|---|---|---|---|
| $p_1$ | $0.095614$ | Tasa específica basal de crecimiento | Escala $+p_1 x$ en $\frac{dx}{dt}$. | *Mecanística / Fenomenológica:* Crecimiento basal independiente de variaciones instantáneas de $y$ y $z$. | $\text{h}^{-1}$ |
| $p_2$ | $0.228710$ | Coeficiente trilineal de aceleración | Escala $+p_2 x y z$ en $\frac{dx}{dt}$. | *Fenomenológica:* Modulador empírico que amplifica el crecimiento intermedio. | $\text{h}^{-1}$ |
| $p_3$ | $0.096039$ | Coeficiente de inhibición cuadrática | Escala $-p_3 x z^2$ en $\frac{dx}{dt}$. | *Mecanística / Fenomenológica:* Inhibición no lineal asociada a la acumulación del subproducto. | $\text{h}^{-1}$ |
| $p_4$ | $2.096400$ | Amortiguamiento inicial de sustrato | Escala $+p_4 x^2 y^2$ en $\frac{dy}{dt}$. | *Fenomenológica (artefacto):* Contrarresta $-x^2 y$ cuando $y$ es alto, imitando fase de latencia. | $\text{h}^{-1}$ |
| $p_5$ | $0.765820$ | Remoción acoplada al producto | Escala $-p_5 z y^2$ en $\frac{dy}{dt}$. | *Fenomenológica:* Captura la aceleración del consumo durante el avance del cultivo. | $\text{h}^{-1}$ |
| $p_6$ | $0.088266$ | Tasa específica intrínseca de acumulación | Escala $+p_6 z$ en $\frac{dz}{dt}$. | *Fenomenológica:* Sostiene la acumulación residual de $z$ cuando $y \to 0$. | $\text{h}^{-1}$ |
| $p_7$ | $0.189210$ | Conversión sustrato-producto | Escala $+p_7 y z$ en $\frac{dz}{dt}$. | *Hipotética / Fenomenológica:* Refleja el aporte del sustrato disponible a la formación de $z$. | $\text{h}^{-1}$ |
| $p_8$ | $0.070366$ | Auto-saturación del producto | Escala $-p_8 z^2$ en $\frac{dz}{dt}$. | *Fenomenológica:* Limita la acumulación de $z(t)$ hacia un nivel asintótico. | $\text{h}^{-1}$ |

> **Nota:** Los valores numéricos corresponden a estimaciones computacionales ajustadas a datos normalizados y no deben interpretarse automáticamente como constantes cinéticas medidas experimentalmente.

---

<a id="consistencia"></a>
## Consistencia matemática y plausibilidad biológica

1. **Consistencia dimensional:** Al estar las variables normalizadas ($[x]=[y]=[z]=1$, adimensionales) y $[t]=\text{h}$, todas las derivadas temporales tienen unidades de $\text{h}^{-1}$. Con las dimensiones asignadas en la tabla anterior (incluyendo el coeficiente unitario implícito de $-x^2 y$ en $\text{h}^{-1}$), cada ecuación es dimensionalmente homogénea.
2. **Invarianza del ortante positivo:** Cada ecuación es factorizable por su propia variable de estado ($\frac{dx}{dt}=xf_1$, $\frac{dy}{dt}=yf_2$, $\frac{dz}{dt}=zf_3$), haciendo que los hiperplanos $x=0$, $y=0$ y $z=0$ sean variedades invariantes. Por el teorema de existencia y unicidad para campos vectoriales localmente Lipschitzianos, toda trayectoria iniciada en $\mathbb{R}_{>0}^3$ permanece estrictamente positiva.
3. **Inconsistencias y limitaciones bioquímicas:**
   - **Generación espuria de contaminante:** Si $z$ es muy pequeño (como en la condición inicial sin suavizar $z(0)=0.008078$), se cumple $p_4 x^2 y^2 - x^2 y - p_5 z y^2 > 0$, prediciendo $\frac{dy}{dt}(0) > 0$ (síntesis neta de contaminante en un sistema cerrado).
   - **Inoculación sin subproducto previo:** Si $z(0)=0$, entonces $\frac{dz}{dt}=0$ para todo $t \ge 0$, impidiendo la formación de metabolito secundario.
   - **Comportamiento asintótico no fisiológico ($t \gg 26\ \text{h}$):** A tiempos largos, el sistema converge al equilibrio libre de biomasa y contaminante $E_2 = (0, 0, p_6/p_8) \approx (0, 0, 1.2544)$, lo que implica extinción celular completa y superación de la cota unitaria normalizada en $z(t)$.

---

<a id="datos"></a>
## Relación cualitativa con los datos experimentales

Dentro de la ventana muestreada $t \in [0, 26]\ \text{h}$, el modelo reproduce cualitativamente las tres dinámicas acopladas:

- **Biomasa $x(t)$:** Asciende de forma sigmoidal desde $x(0) \approx 0.1344$ hasta estabilizarse cerca de $1.0000$ entre $t=22\ \text{h}$ y $t=26\ \text{h}$, impulsada inicialmente por $+p_1 x + p_2 x y z$ y frenada al final por $-p_3 x z^2$.
- **Contaminante $y(t)$:** Presenta un descenso lento inicial ($0$ a $4\ \text{h}$) debido al amortiguamiento de $+p_4 x^2 y^2$, seguido de una degradación rápida entre $6\ \text{h}$ y $16\ \text{h}$ gobernada por $-x^2 y - p_5 z y^2$, alcanzando valores residuales ($<0.01$) a partir de $t=18\ \text{h}$.
- **Subproducto $z(t)$:** Crece sigmoidalmente desde $z(0) \approx 0.0393$ hasta $1.0000$ en $t=26\ \text{h}$, moderando su pendiente tras $t=16\ \text{h}$ por efecto de $-p_8 z^2$.

---

<a id="conclusiones"></a>
## Limitaciones y conclusiones

Aunque la regresión simbólica captura con precisión las trayectorias sigmoidales en el intervalo observado, el modelo resultante es esencialmente **fenomenológico** y presenta **no identificabilidad estructural**: distintas combinaciones polinómicas pueden ajustar los mismos datos sin representar flujos metabólicos reales. En consecuencia, no es extrapolable fuera de la ventana de $26\ \text{h}$ ni bajo condiciones iniciales alternativas (como $z(0)=0$).

### Trabajo futuro recomendado

1. Profundizar en el análisis de estabilidad local y bifurcaciones alrededor de los equilibrios del sistema.
2. Validar el modelo frente a conjuntos de datos experimentales independientes con distintas concentraciones iniciales de sustrato y sin producto inicial.
3. Trabajar con concentraciones físicas absolutas ($\text{mg}\cdot\text{L}^{-1}$) sin normalización previa para verificar el cierre del balance de carbono.
4. Contrastar el desempeño predictivo contra modelos mecanísticos clásicos (cinética de Monod y Haldane acoplada a Luedeking-Piret) mediante criterios de información (AIC/BIC).

---

<a id="estructura"></a>
## Estructura del repositorio

```text
MMP2/
├── README.md              # Documentación técnica y resumen del análisis matemático/biológico
├── ProyectoFinal.mlx      # Live Script de MATLAB con el procesamiento, simulación y estimación
└── AnalisisModelo.tex     # Documento fuente en LaTeX con el desarrollo analítico completo
```

*(Ajusta los nombres de los archivos `.mlx`, `.tex` o `.pdf` según correspondan exactamente a los archivos cargados en la raíz de tu repositorio).*

---

<a id="requisitos"></a>
## Requisitos

- **MATLAB** (R2022b o superior recomendado) o acceso a **MATLAB Online** para ejecutar el archivo `ProyectoFinal.mlx`.
- **Compilador LaTeX** (TeX Live, MiKTeX o Overleaf) con soporte para `fontspec`, `babel` (español) y `amsmath` si se desea compilar el documento fuente `.tex`.

---

<a id="reproducibilidad"></a>
## Reproducibilidad

1. Abrir el repositorio directamente en MATLAB Online mediante el botón superior o clonar el repositorio localmente.
2. Ejecutar `ProyectoFinal.mlx` para reproducir el suavizado/normalización de las series temporales ($t \in [0, 26]\ \text{h}$), la estimación paramétrica ($p_1, \dots, p_8$) y la integración numérica de las EDO.
3. Verificar analíticamente la factorización de las ecuaciones en los hiperplanos coordenados y la evaluación del punto de equilibrio asintótico $E_2 = (0, 0, p_6/p_8)$.

---

<a id="aviso"></a>
## Aviso sobre el uso de inteligencia artificial

La estructuración y redacción de este `README.md` y del documento analítico asociado contaron con asistencia de inteligencia artificial generativa como herramienta de apoyo editorial y síntesis técnica. Los modelos matemáticos, parámetros estimados e interpretaciones científicas fueron revisados y validados en el marco de la asignatura **Modelado Matemático**.

---

## Uso académico

Material elaborado para la asignatura **Modelado Matemático**, Maestría en Ciencias de la Ingeniería, Tecnológico Nacional de México / Instituto Tecnológico de Tijuana.
