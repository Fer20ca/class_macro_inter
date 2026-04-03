# Enunciado en LaTeX

```latex
\documentclass[11pt,a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}
\usepackage{amsmath,amssymb}
\usepackage{enumitem}
\usepackage[margin=2.5cm]{geometry}
\usepackage{booktabs}
\usepackage{hyperref}
\usepackage{xcolor}
\usepackage{tcolorbox}

\definecolor{codeblue}{RGB}{0,102,204}
\definecolor{codegray}{RGB}{245,245,245}

\newtcolorbox{ejemplo}{
  colback=codegray, colframe=codeblue!70, 
  title={\textbf{Ejemplo resuelto: Per\'u}},
  fonttitle=\bfseries, coltitle=white
}

\title{\textbf{Practice Session 01: Regularidades C\'iclicas de la Cuenta Corriente} \\ 
\large Macroeconom\'ia Internacional}
\author{Universidad del Pac\'ifico}
\date{Semestre 2026-I}

\begin{document}
\maketitle

% ============================================================
\section{Contexto}
% ============================================================

El enfoque intertemporal de la cuenta corriente (Obstfeld \& Rogoff, 1996) genera predicciones claras sobre c\'omo se comportan las variables macroecon\'omicas a lo largo del ciclo econ\'omico. En esta pr\'actica van a \textbf{confrontar esas predicciones con datos reales} de 8 pa\'ises, combinando teor\'ia, manejo de datos en Python y discusi\'on econ\'omica.

\subsection*{Regularidades te\'oricas a evaluar}

Del modelo de dos periodos con y sin inversi\'on, se derivan las siguientes predicciones:

\begin{center}
\begin{tabular}{clll}
\toprule
\textbf{\#} & \textbf{Regularidad} & \textbf{Predicci\'on} & \textbf{Fuente} \\
\midrule
R1 & CA proc\'iclica sin inversi\'on & $\text{corr}(CA, Y) > 0$ & Consumption smoothing \\
R2 & CA contrac\'iclica con inversi\'on & $\text{corr}(CA, Y) < 0$ & Canal inversi\'on domina \\
R3 & Balanza comercial contrac\'iclica & $\text{corr}(TB, Y) < 0$ & Absorci\'on crece en booms \\
R4 & Inversi\'on proc\'iclica & $\text{corr}(I, Y) > 0$ & PMgK sube en booms \\
R5 & Inversi\'on m\'as vol\'atil que consumo & $\sigma(I) > \sigma(C)$ & I es forward-looking \\
R6 & Ahorro e inversi\'on comueven & $\text{corr}(S, I) > 0$ & Feldstein-Horioka \\
R7 & CA m\'as contrac\'iclica en emergentes & & Aguiar-Gopinath (2007) \\
\bottomrule
\end{tabular}
\end{center}

% ============================================================
\section{Datos}
% ============================================================

\subsection*{Pa\'ises}

\begin{center}
\begin{tabular}{llll}
\toprule
\textbf{Pa\'is} & \textbf{C\'odigo} & \textbf{Grupo} & \textbf{Justificaci\'on} \\
\midrule
Estados Unidos & \texttt{USA} & Desarrollado & D\'eficit cr\'onico, centro de global imbalances \\
Alemania & \texttt{DEU} & Desarrollado & Super\'avit cr\'onico, motor exportador \\
Jap\'on & \texttt{JPN} & Desarrollado & Super\'avit por alto ahorro \\
China & \texttt{CHN} & Emergente grande & Acumulaci\'on masiva de reservas \\
Per\'u & \texttt{PER} & Emergente peque\~no & Econom\'ia peque\~na y abierta, commodities \\
Chile & \texttt{CHL} & Emergente peque\~no & Commodities + fondos soberanos \\
Corea del Sur & \texttt{KOR} & Emergente graduado & Transici\'on emergente $\to$ desarrollado \\
Turqu\'ia & \texttt{TUR} & Emergente fr\'agil & CA muy contrac\'iclica, sudden stops \\
\bottomrule
\end{tabular}
\end{center}

\subsection*{Variables (World Bank WDI, datos anuales)}

\begin{center}
\begin{tabular}{lll}
\toprule
\textbf{Variable} & \textbf{C\'odigo WDI} & \textbf{Unidad} \\
\midrule
PIB real & \texttt{NY.GDP.MKTP.KD} & US\$ constantes 2015 \\
Cuenta corriente / PIB & \texttt{BN.CAB.XOKA.GD.ZS} & \% del PIB \\
Balanza comercial / PIB & \texttt{NE.RSB.GNFS.ZS} & \% del PIB \\
Inversi\'on bruta / PIB & \texttt{NE.GDI.TOTL.ZS} & \% del PIB \\
Ahorro bruto / PIB & \texttt{NY.GNS.ICTR.ZS} & \% del PIB \\
Consumo total / PIB & \texttt{NE.CON.TOTL.ZS} & \% del PIB \\
\bottomrule
\end{tabular}
\end{center}

\textbf{Periodo:} 1990--2023. \textbf{Librer\'ia:} \texttt{wbgapi} (Python).

% ============================================================
\section{Filtro Hodrick-Prescott: breve gu\'ia}
% ============================================================

Para separar el componente c\'iclico del PIB de su tendencia, apliquen el filtro HP al \textbf{logaritmo} del PIB real:
\[
\ln y_t = \tau_t + c_t
\]
donde $\tau_t$ es la tendencia y $c_t$ es el ciclo (desviaci\'on \% respecto a la tendencia).

\textbf{Par\'ametro de suavizamiento:}
\begin{itemize}
    \item Datos \textbf{anuales}: $\lambda = 6.25$ (Ravn \& Uhlig, 2002)
    \item Datos \textbf{trimestrales}: $\lambda = 1600$ (Hodrick \& Prescott, 1997)
\end{itemize}

\textbf{En Python:}
\begin{verbatim}
from statsmodels.tsa.filters.hp_filter import hpfilter
import numpy as np

cycle, trend = hpfilter(np.log(df['gdp_real']), lamb=6.25)
\end{verbatim}

Si \texttt{cycle[2008] = -0.04}, significa que en 2008 el PIB estaba 4\% por debajo de su tendencia.

% ============================================================
\section{Ejemplo resuelto: Per\'u}
% ============================================================

\begin{ejemplo}
A continuaci\'on se muestra el procedimiento completo para Per\'u. Ustedes deben replicarlo para los \textbf{7 pa\'ises restantes}.
\end{ejemplo}

\subsection*{Paso 1: Descargar datos}

\begin{verbatim}
import wbgapi as wb
import pandas as pd
import numpy as np
from statsmodels.tsa.filters.hp_filter import hpfilter

indicators = {
    'NY.GDP.MKTP.KD':    'gdp_real',
    'BN.CAB.XOKA.GD.ZS': 'ca_gdp',
    'NE.RSB.GNFS.ZS':    'tb_gdp',
    'NE.GDI.TOTL.ZS':    'inv_gdp',
    'NY.GNS.ICTR.ZS':    'sav_gdp',
    'NE.CON.TOTL.ZS':    'cons_gdp',
}

raw = wb.data.DataFrame(
    list(indicators.keys()), economy='PER',
    time=range(1990, 2024)
)
df = raw.T
df.columns = [indicators[c] for c in raw.index]
df.index = [int(str(i).replace('YR','')) for i in df.index]
df = df.sort_index().astype(float)
\end{verbatim}

\subsection*{Paso 2: Aplicar filtro HP}

\begin{verbatim}
cycle, trend = hpfilter(np.log(df['gdp_real']), lamb=6.25)
df['gdp_cycle'] = cycle
\end{verbatim}

\subsection*{Paso 3: Calcular estad\'isticos}

\begin{verbatim}
corr_CA = cycle.corr(df['ca_gdp'])
corr_TB = cycle.corr(df['tb_gdp'])
corr_I  = cycle.corr(df['inv_gdp'])
corr_S  = cycle.corr(df['sav_gdp'])
corr_SI = df['sav_gdp'].corr(df['inv_gdp'])
\end{verbatim}

\subsection*{Paso 4: Resultados para Per\'u}

\begin{center}
\begin{tabular}{lrll}
\toprule
\textbf{Estad\'istico} & \textbf{Valor} & \textbf{Signo} & \textbf{Regularidad} \\
\midrule
$\text{corr}(CA/\text{PIB},\; \hat{y})$ & $-0.249$ & Contrac\'iclica & Coincide con R2 \\
$\text{corr}(TB/\text{PIB},\; \hat{y})$ & $-0.058$ & Contrac\'iclica (d\'ebil) & Coincide con R3 \\
$\text{corr}(I/\text{PIB},\; \hat{y})$ & $+0.444$ & Proc\'iclica & Coincide con R4 \\
$\text{corr}(S/\text{PIB},\; \hat{y})$ & $+0.159$ & Proc\'iclica & --- \\
$\text{corr}(S/\text{PIB},\; I/\text{PIB})$ & $+0.564$ & Positiva & Coincide con R6 \\
$\sigma(I/\text{PIB}) / \sigma(C/\text{PIB})$ & $0.66$ & $< 1$ & \textbf{No} coincide con R5 \\
\bottomrule
\end{tabular}
\end{center}

\textbf{Interpretaci\'on:} La cuenta corriente de Per\'u es contrac\'iclica: en los booms (2004--2013, auge de commodities), la inversi\'on en miner\'ia subi\'o y la CA se deterior\'o. Esto es consistente con el modelo con inversi\'on (R2). El consumo es m\'as vol\'atil que la inversi\'on ($\sigma(I)/\sigma(C) < 1$), caracter\'istica t\'ipica de emergentes documentada por Aguiar \& Gopinath (2007).

% ============================================================
\section{Preguntas}
% ============================================================

\begin{enumerate}[label=\textbf{(\alph*)}]

\item \textbf{Replicaci\'on.} Repliquen el procedimiento del ejemplo (Pasos 1--4) para los 7 pa\'ises restantes. Presenten los resultados en una \textbf{tabla maestra} con el formato del Paso 4, un pa\'is por fila. Incluyan un \textbf{gr\'afico de barras horizontales} con $\text{corr}(CA/\text{PIB},\; \hat{y})$ para los 8 pa\'ises, distinguiendo desarrollados de emergentes con colores.

\item \textbf{Evaluaci\'on de regularidades.} Con base en su tabla maestra:
\begin{enumerate}[label=(\roman*)]
    \item ?`Para cu\'antos pa\'ises se cumple R2 (CA contrac\'iclica)? ?`Es m\'as fuerte en emergentes que en desarrollados (R7)?
    \item ?`Se cumple R6 (Feldstein-Horioka) para todos? ?`Qu\'e implica sobre la movilidad internacional de capital?
    \item ?`D\'onde falla R5 (inversi\'on m\'as vol\'atil que consumo)? ?`Qu\'e tipo de pa\'ises muestran $\sigma(C) > \sigma(I)$?
\end{enumerate}

\item \textbf{Discrepancias.} Identifiquen al menos \textbf{dos pa\'ises} donde los resultados no coincidan con las predicciones te\'oricas. Para cada uno, propongan una explicaci\'on basada en caracter\'isticas institucionales del pa\'is que el modelo no captura. Consideren:
\begin{itemize}
    \item Controles de capital (China)
    \item Rol de moneda de reserva (Estados Unidos)
    \item Pol\'itica fiscal contrac\'iclica y fondos soberanos (Chile)
    \item Uni\'on monetaria sin pol\'itica cambiaria propia (Alemania)
\end{itemize}

\item \textbf{Composici\'on de la cuenta corriente.} Comparen Per\'u y Turqu\'ia. Ambos han tenido d\'eficits de CA recurrentes. Usando los datos de inversi\'on y ahorro, argumenten:
\begin{enumerate}[label=(\roman*)]
    \item ?`El d\'eficit de Per\'u se explica m\'as por alta inversi\'on o por bajo ahorro?
    \item ?`Y el de Turqu\'ia?
    \item ?`Cu\'al es m\'as sostenible y por qu\'e?
\end{enumerate}

\item \textbf{Global imbalances.} Los desbalances persistentes de EEUU (d\'eficit cr\'onico), Alemania, China y Jap\'on (super\'avits cr\'onicos) no se revierten con el ciclo. ?`Se pueden explicar con shocks transitorios de productividad? ?`Qu\'e factores estructurales podr\'ian estar detr\'as? Discutan brevemente el rol del \textit{savings glut} asi\'atico y la demanda global de activos seguros.

\end{enumerate}

% ============================================================
\section{Simulaci\'on y est\'atica comparativa}
% ============================================================

En esta secci\'on van a usar una funci\'on de simulaci\'on que les entrega las trayectorias de una econom\'ia peque\~na y abierta. No necesitan resolver ning\'un modelo: la funci\'on est\'a lista para usar. Su tarea es \textbf{cambiar par\'ametros, graficar y describir c\'omo cambia el equilibrio}.

La funci\'on \texttt{simular\_economia()} (disponible en el archivo adjunto \texttt{PS\_regularidades\_CA.md}) simula $T=50$ periodos de una econom\'ia con shocks de productividad $\ln A_t = \rho \ln A_{t-1} + \varepsilon_t$. Acepta los siguientes par\'ametros:

\begin{center}
\begin{tabular}{lll}
\toprule
\textbf{Par\'ametro} & \textbf{Default} & \textbf{Significado} \\
\midrule
\texttt{alpha} & 0.33 & Participaci\'on del capital \\
\texttt{beta} & 0.96 & Factor de descuento (paciencia) \\
\texttt{delta} & 0.10 & Depreciaci\'on \\
\texttt{r\_star} & 0.04 & Tasa de inter\'es mundial \\
\texttt{rho} & 0.90 & Persistencia del shock \\
\texttt{sigma\_eps} & 0.02 & Volatilidad del shock \\
\texttt{con\_inversion} & \texttt{True} & \texttt{True}: con capital; \texttt{False}: dotaciones \\
\bottomrule
\end{tabular}
\end{center}

\begin{enumerate}[label=\textbf{(\alph*)}, resume]

\item \textbf{Dotaciones vs.\ inversi\'on.} Simulen ambas econom\'ias con \texttt{seed=42} (mismos shocks). Grafiquen producto, consumo, inversi\'on y CA/PIB en un panel $2 \times 2$. Calculen $\text{corr}(CA, Y)$ para cada caso. ?`En cu\'al es proc\'iclica y en cu\'al contrac\'iclica? ?`Por qu\'e?

\item \textbf{Persistencia ($\rho$).} Mantengan la econom\'ia con inversi\'on. Simulen para $\rho \in \{0.3,\; 0.7,\; 0.95\}$. Grafiquen CA/PIB e inversi\'on/PIB. ?`C\'omo cambia $\text{corr}(CA, Y)$ con la persistencia? Expliquen intuitivamente.

\item \textbf{Intensidad de capital ($\alpha$).} Simulen para $\alpha \in \{0.15,\; 0.33,\; 0.50\}$. ?`En qu\'e tipo de pa\'is (servicios vs.\ minero) es la CA m\'as contrac\'iclica?

\item \textbf{Tasa mundial ($r^*$).} Simulen para $r^* \in \{2\%,\; 4\%,\; 8\%\}$. ?`Qu\'e predice el modelo cuando la Fed sube tasas? Relacionen con episodios de endurecimiento monetario global y su efecto sobre emergentes.

\item \textbf{Tabla resumen.} Completen la siguiente tabla con sus resultados:

\begin{center}
\begin{tabular}{lcccc}
\toprule
\textbf{Par\'ametro} & \textbf{Cambio} & \textbf{Efecto sobre $I$} & \textbf{Efecto sobre CA} & \textbf{Intuici\'on} \\
\midrule
$\rho$ & $\uparrow$ & ?` ? & ?` ? & Shock dura m\'as $\to$ \ldots \\
$\alpha$ & $\uparrow$ & ?` ? & ?` ? & Capital importa m\'as $\to$ \ldots \\
$r^*$ & $\uparrow$ & ?` ? & ?` ? & Endeudarse cuesta m\'as $\to$ \ldots \\
$\sigma_\varepsilon$ & $\uparrow$ & ?` ? & ?` ? & Shocks m\'as grandes $\to$ \ldots \\
$\beta$ & $\uparrow$ & ?` ? & ?` ? & Hogar m\'as paciente $\to$ \ldots \\
\bottomrule
\end{tabular}
\end{center}

\end{enumerate}

% ============================================================
\section{Calibraci\'on de un pa\'is real}
% ============================================================

\begin{enumerate}[label=\textbf{(\alph*)}, resume]

\item \textbf{Calibraci\'on ``a ojo''.} Elijan uno de los 8 pa\'ises. Ajusten los par\'ametros de \texttt{simular\_economia()} hasta que las correlaciones simuladas se acerquen a las emp\'iricas que calcularon en la pregunta (a). Reporten qu\'e par\'ametros movieron y por qu\'e.

\item \textbf{Calibraci\'on con literatura.} Busquen en el paper asignado a su pa\'is (ver tabla abajo) la \textbf{tabla de calibraci\'on}. Solo necesitan leer esa secci\'on (1--2 p\'aginas), no el paper completo. Comparen los par\'ametros del paper con los que eligieron ``a ojo''.

\begin{center}
\small
\begin{tabular}{lp{9cm}}
\toprule
\textbf{Pa\'is} & \textbf{Paper de referencia} \\
\midrule
Per\'u & Castillo, Montoro \& Tuesta (2013). ``An Estimated DSGE Model with Partial Dollarization.'' \textit{BCRP WP}. \\
Chile & Medina \& Soto (2007). ``Chilean Business Cycles Through the Lens of a SGEM.'' \textit{BCCh WP 457}. \\
EEUU & King \& Rebelo (1999). ``Resuscitating Real Business Cycles.'' \textit{Handbook of Macro}, 1B. \\
Corea, M\'exico & Neumeyer \& Perri (2005). ``Business Cycles in Emerging Economies.'' \textit{JME}, 52(2), 345--380. \\
Per\'u, Argentina & Uribe \& Yue (2006). ``Country Spreads and Emerging Countries.'' \textit{JIE}, 69(1), 6--36. \\
Turqu\'ia & Fern\'andez \& Gulan (2015). ``Interest Rates, Leverage, and Business Cycles in Emerging Economies.'' \textit{AEJ: Macro}, 7(3), 153--188. \\
Alemania & Born \& Pfeifer (2014). ``Policy Risk and the Business Cycle.'' \textit{JME}, 68, 68--85. \\
Jap\'on & Sugo \& Ueda (2008). ``Estimating a DSGE Model for Japan.'' \textit{JJIE}, 22(4), 476--502. \\
\bottomrule
\end{tabular}
\end{center}

Si el paper reporta par\'ametros trimestrales, conviertan a anuales: $\beta_a = \beta_q^4$, \; $\delta_a = 1-(1-\delta_q)^4$, \; $\rho_a = \rho_q^4$.

\item \textbf{Entregable.} Presenten:
\begin{enumerate}[label=(\roman*)]
    \item Tabla de par\'ametros: su calibraci\'on vs.\ la del paper.
    \item Tabla de momentos: datos emp\'iricos vs.\ modelo (a ojo) vs.\ modelo (literatura).
    \item Discusi\'on (m\'ax.\ 1 p\'agina): ?`qu\'e replica el modelo? ?`Qu\'e no? ?`Qu\'e fricciones faltan para capturar lo que no replica?
\end{enumerate}

\end{enumerate}

% ============================================================
\section*{Entregables}
% ============================================================

\begin{enumerate}
    \item Notebook de Python (\texttt{.ipynb}) con todo el c\'odigo, gr\'aficos y tablas.
    \item Tabla maestra de regularidades emp\'iricas (8 pa\'ises).
    \item Respuestas a las preguntas (a)--(l).
    \item Calibraci\'on de un pa\'is con tabla comparativa y discusi\'on.
\end{enumerate}

\end{document}
```
