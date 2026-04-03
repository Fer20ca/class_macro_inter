# Practice Session: Regularidades Ciclicas de la Cuenta Corriente

## Macroeconomia Internacional | Universidad del Pacifico

---

## Objetivo

En esta practica van a confrontar las **predicciones teoricas** del modelo intertemporal de cuenta corriente (Obstfeld-Rogoff, Cap. 1-2) con **datos reales** de 8 paises. El ejercicio combina teoria, manejo de datos en Python y discusion economica.

Al finalizar, deben entregar:
1. Una tabla comparativa de regularidades empiricas para los 8 paises
2. Graficos de series de tiempo y scatter plots
3. Una discusion de donde la teoria acierta, donde falla, y por que

---

## Parte I: Marco Teorico

### 1.1 Economia de dotaciones (sin inversion)

Consideren una economia pequena y abierta de dos periodos. El hogar representativo recibe dotaciones exogenas $y_1$ y $y_2$, y puede ahorrar/endeudarse al exterior a tasa $r^*$. El hogar maximiza:

$$U = u(c_1) + \beta u(c_2)$$

sujeto a:

$$c_1 + \frac{c_2}{1+r^*} = y_1 + \frac{y_2}{1+r^*}$$

La cuenta corriente en el periodo 1 es:

$$CA_1 = y_1 - c_1 = S_1$$

**Resultado clave:** El hogar suaviza consumo. Si el ingreso presente es transitoriamente alto ($y_1$ sube), el hogar ahorra el excedente prestando al exterior $\Rightarrow$ superavit de CA. Si el ingreso cae, desahorra $\Rightarrow$ deficit.

> **Prediccion 1:** Sin inversion, la CA es **prociclica**: $\text{corr}(CA, Y) > 0$

### 1.2 Economia con inversion

Ahora las firmas producen $y_t = A_t f(k_t)$ e invierten $i_t$. La cuenta corriente se descompone en:

$$CA_t = S_t - I_t$$

Un shock positivo de productividad genera **dos efectos contrapuestos**:

| Canal | Efecto sobre CA | Mecanismo |
|-------|----------------|-----------|
| **Ahorro (+)** | Mejora CA | Ingreso sube $\rightarrow$ hogar ahorra parte del boom |
| **Inversion (-)** | Deteriora CA | PMgK sube $\rightarrow$ firmas invierten masivamente, demandan fondos externos |

Si la respuesta de inversion domina a la de ahorro (lo cual ocurre cuando los shocks son persistentes), la CA se deteriora en booms.

> **Prediccion 2:** Con inversion, la CA tiende a ser **contraciclica**: $\text{corr}(CA, Y) < 0$

### 1.3 Resumen de regularidades teoricas

| # | Regularidad | Prediccion | Fuente teorica |
|---|------------|-----------|----------------|
| R1 | CA prociclica sin inversion | $\text{corr}(CA, Y) > 0$ | Consumption smoothing puro |
| R2 | CA contraciclica con inversion | $\text{corr}(CA, Y) < 0$ | Canal inversion domina al de ahorro |
| R3 | Balanza comercial contraciclica | $\text{corr}(TB, Y) < 0$ | Absorcion crece mas que produccion en booms |
| R4 | Inversion prociclica | $\text{corr}(I, Y) > 0$ | PMgK sube en booms |
| R5 | Inversion mas volatil que consumo | $\sigma(I) > \sigma(C)$ | Inversion es forward-looking, consumo se suaviza |
| R6 | Ahorro e inversion comueven | $\text{corr}(S, I) > 0$ | Puzzle Feldstein-Horioka |
| R7 | CA mas contraciclica en emergentes | Emergentes: $\text{corr}(CA,Y)$ mas negativa | Shocks de tendencia (Aguiar-Gopinath 2007) |

---

## Parte II: Datos y Herramientas

### 2.1 Paises

| Pais | Codigo | Grupo | Justificacion |
|------|--------|-------|---------------|
| Estados Unidos | `USA` | Desarrollado | Deficit cronico, centro de global imbalances |
| Alemania | `DEU` | Desarrollado | Superavit cronico, motor exportador |
| Japon | `JPN` | Desarrollado | Superavit por alto ahorro y envejecimiento |
| China | `CHN` | Emergente grande | Acumulacion masiva de reservas |
| Peru | `PER` | Emergente pequeno | Economia pequena y abierta, commodities |
| Chile | `CHL` | Emergente pequeno | Commodities + fondos soberanos |
| Corea del Sur | `KOR` | Emergente graduado | Transicion de emergente a desarrollado |
| Turquia | `TUR` | Emergente fragil | CA muy contraciclica, sudden stops |

### 2.2 Variables (World Bank - WDI)

| Variable | Codigo WDI | Unidad |
|----------|-----------|--------|
| PIB real | `NY.GDP.MKTP.KD` | US$ constantes 2015 |
| Cuenta corriente / PIB | `BN.CAB.XOKA.GD.ZS` | % del PIB |
| Balanza comercial / PIB | `NE.RSB.GNFS.ZS` | % del PIB |
| Inversion bruta / PIB | `NE.GDI.TOTL.ZS` | % del PIB |
| Ahorro bruto / PIB | `NY.GNS.ICTR.ZS` | % del PIB |
| Consumo total / PIB | `NE.CON.TOTL.ZS` | % del PIB |

### 2.3 Periodo: 1990-2023

---

## Parte III: El Filtro Hodrick-Prescott

### 3.1 ¿Que es y para que sirve?

Queremos separar el **componente ciclico** del PIB (las fluctuaciones de corto plazo) de su **tendencia** de largo plazo. El filtro HP hace exactamente eso.

Dada una serie $\{y_t\}_{t=1}^T$, el filtro HP descompone:

$$y_t = \tau_t + c_t$$

donde $\tau_t$ es la tendencia y $c_t$ es el ciclo. La tendencia se obtiene resolviendo:

$$\min_{\{\tau_t\}} \left\{ \sum_{t=1}^{T} (y_t - \tau_t)^2 + \lambda \sum_{t=2}^{T-1} [(\tau_{t+1} - \tau_t) - (\tau_t - \tau_{t-1})]^2 \right\}$$

**Interpretacion intuitiva:**
- El primer termino penaliza que la tendencia se aleje de los datos (quiere que $\tau_t \approx y_t$)
- El segundo termino penaliza los cambios en la pendiente de la tendencia (quiere que $\tau_t$ sea suave)
- $\lambda$ controla el balance: mas alto $\rightarrow$ tendencia mas suave $\rightarrow$ mas variacion asignada al ciclo

### 3.2 Eleccion de $\lambda$

| Frecuencia de datos | $\lambda$ recomendado | Referencia |
|---------------------|----------------------|------------|
| Trimestral | 1600 | Hodrick & Prescott (1997) |
| **Anual** | **6.25** | Ravn & Uhlig (2002) |
| Mensual | 129600 | Ravn & Uhlig (2002) |

Nosotros usamos datos anuales, asi que $\lambda = 6.25$.

### 3.3 En la practica

Se aplica al **logaritmo** del PIB real, no al nivel. Asi el componente ciclico $c_t = \ln y_t - \tau_t$ se interpreta como **desviacion porcentual** respecto a la tendencia.

**Codigo Python:**

```python
import numpy as np
from statsmodels.tsa.filters.hp_filter import hpfilter

# Aplicar al log del PIB real
log_gdp = np.log(df['gdp_real'])
cycle, trend = hpfilter(log_gdp, lamb=6.25)

# cycle = componente ciclico (desviacion % respecto a tendencia)
# trend = tendencia suave de largo plazo
```

**Ejemplo visual:** Si `cycle[2007] = 0.03`, significa que en 2007 el PIB estaba 3% por encima de su tendencia (boom). Si `cycle[2009] = -0.04`, el PIB estaba 4% por debajo (recesion).

---

## Parte IV: Ejercicio Resuelto — Peru

A continuacion se presenta el ejercicio completo para Peru como ejemplo. Ustedes deben replicarlo para los 7 paises restantes.

### Celda 1: Importar librerias

```python
import wbgapi as wb
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from statsmodels.tsa.filters.hp_filter import hpfilter

plt.style.use('seaborn-v0_8-whitegrid')
plt.rcParams['figure.figsize'] = (12, 5)
plt.rcParams['font.size'] = 11
```

### Celda 2: Funcion para descargar datos de un pais

```python
def descargar_datos(pais_codigo, inicio=1990, fin=2023):
    """
    Descarga datos del World Bank WDI para un pais.
    Retorna un DataFrame con anio como indice y variables como columnas.
    """
    indicators = {
        'NY.GDP.MKTP.KD':    'gdp_real',
        'BN.CAB.XOKA.GD.ZS': 'ca_gdp',
        'NE.RSB.GNFS.ZS':    'tb_gdp',
        'NE.GDI.TOTL.ZS':    'inv_gdp',
        'NY.GNS.ICTR.ZS':    'sav_gdp',
        'NE.CON.TOTL.ZS':    'cons_gdp',
    }
    
    raw = wb.data.DataFrame(
        list(indicators.keys()),
        economy=pais_codigo,
        time=range(inicio, fin + 1)
    )
    
    # Transponer: filas = anios, columnas = variables
    df = raw.T
    df.columns = [indicators[c] for c in raw.index]
    df.index = [int(str(i).replace('YR', '')) for i in df.index]
    df.index.name = 'year'
    df = df.sort_index().astype(float)
    
    return df
```

### Celda 3: Descargar datos de Peru

```python
peru = descargar_datos('PER')
print(f"Periodo: {peru.index.min()} - {peru.index.max()}")
print(f"Observaciones: {len(peru)}")
print(f"\nDatos faltantes por variable:")
print(peru.isna().sum())
peru.head()
```

**Output esperado:**
```
Periodo: 1990 - 2023
Observaciones: 34
Datos faltantes por variable: 0 en todas
```

### Celda 4: Aplicar filtro HP y calcular componente ciclico

```python
def aplicar_hp(df, lamb=6.25):
    """
    Aplica filtro HP al log del PIB real.
    Agrega columnas 'log_gdp', 'gdp_trend', 'gdp_cycle' al DataFrame.
    """
    df = df.copy()
    df['log_gdp'] = np.log(df['gdp_real'])
    df['gdp_cycle'], df['gdp_trend'] = hpfilter(df['log_gdp'], lamb=lamb)
    return df

peru = aplicar_hp(peru)
```

### Celda 5: Visualizar la descomposicion HP

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Panel izquierdo: PIB real y tendencia
axes[0].plot(peru.index, peru['log_gdp'], 'b-', linewidth=2, label='ln(PIB real)')
axes[0].plot(peru.index, peru['gdp_trend'], 'r--', linewidth=2, label='Tendencia HP')
axes[0].set_title('Peru: PIB Real y Tendencia HP')
axes[0].set_xlabel('Ano')
axes[0].set_ylabel('ln(PIB real)')
axes[0].legend()

# Panel derecho: Componente ciclico
axes[1].bar(peru.index, peru['gdp_cycle'] * 100, 
            color=['green' if x > 0 else 'red' for x in peru['gdp_cycle']],
            alpha=0.7)
axes[1].axhline(y=0, color='black', linewidth=0.5)
axes[1].set_title('Peru: Componente Ciclico del PIB (%)')
axes[1].set_xlabel('Ano')
axes[1].set_ylabel('Desviacion % respecto a tendencia')

plt.tight_layout()
plt.savefig('peru_hp_filter.png', dpi=150, bbox_inches='tight')
plt.show()
```

### Celda 6: Calcular estadisticos ciclicos

```python
def calcular_estadisticos(df, nombre_pais):
    """
    Calcula las correlaciones ciclicas y volatilidades para un pais.
    Retorna un diccionario con todos los estadisticos.
    """
    cycle = df['gdp_cycle']
    
    stats = {
        'pais': nombre_pais,
        # --- Correlaciones con el ciclo del PIB ---
        'corr_CA_Y':  cycle.corr(df['ca_gdp']),
        'corr_TB_Y':  cycle.corr(df['tb_gdp']),
        'corr_I_Y':   cycle.corr(df['inv_gdp']),
        'corr_S_Y':   cycle.corr(df['sav_gdp']),
        # --- Feldstein-Horioka ---
        'corr_S_I':   df['sav_gdp'].corr(df['inv_gdp']),
        # --- Volatilidades ---
        'vol_cycle':  cycle.std() * 100,          # en %
        'vol_CA':     df['ca_gdp'].std(),
        'vol_TB':     df['tb_gdp'].std(),
        'vol_I':      df['inv_gdp'].std(),
        'vol_C':      df['cons_gdp'].std(),
        'ratio_vol_I_C': df['inv_gdp'].std() / df['cons_gdp'].std(),
    }
    return stats

stats_peru = calcular_estadisticos(peru, 'Peru')

# Mostrar resultados
print("=" * 55)
print(f"  PERU: Regularidades Empiricas (1990-2023)")
print("=" * 55)
print(f"")
print(f"  CORRELACIONES CON EL CICLO DEL PIB")
print(f"  -----------------------------------")
print(f"  corr(CA/GDP, ciclo)  = {stats_peru['corr_CA_Y']:+.3f}  ", end="")
print("CONTRACICLICA" if stats_peru['corr_CA_Y'] < 0 else "PROCICLICA")
print(f"  corr(TB/GDP, ciclo)  = {stats_peru['corr_TB_Y']:+.3f}  ", end="")
print("CONTRACICLICA" if stats_peru['corr_TB_Y'] < 0 else "PROCICLICA")
print(f"  corr(I/GDP,  ciclo)  = {stats_peru['corr_I_Y']:+.3f}  ", end="")
print("PROCICLICA" if stats_peru['corr_I_Y'] > 0 else "CONTRACICLICA")
print(f"  corr(S/GDP,  ciclo)  = {stats_peru['corr_S_Y']:+.3f}  ", end="")
print("PROCICLICA" if stats_peru['corr_S_Y'] > 0 else "CONTRACICLICA")
print(f"")
print(f"  FELDSTEIN-HORIOKA")
print(f"  -----------------------------------")
print(f"  corr(S/GDP, I/GDP)   = {stats_peru['corr_S_I']:+.3f}")
print(f"")
print(f"  VOLATILIDADES")
print(f"  -----------------------------------")
print(f"  sigma(ciclo PIB)     = {stats_peru['vol_cycle']:.2f}%")
print(f"  sigma(I/GDP)         = {stats_peru['vol_I']:.2f}")
print(f"  sigma(C/GDP)         = {stats_peru['vol_C']:.2f}")
print(f"  Ratio vol(I)/vol(C)  = {stats_peru['ratio_vol_I_C']:.2f}")
```

**Output esperado para Peru:**

```
=======================================================
  PERU: Regularidades Empiricas (1990-2023)
=======================================================

  CORRELACIONES CON EL CICLO DEL PIB
  -----------------------------------
  corr(CA/GDP, ciclo)  = -0.249  CONTRACICLICA
  corr(TB/GDP, ciclo)  = -0.058  CONTRACICLICA
  corr(I/GDP,  ciclo)  = +0.444  PROCICLICA
  corr(S/GDP,  ciclo)  = +0.159  PROCICLICA
  
  FELDSTEIN-HORIOKA
  -----------------------------------
  corr(S/GDP, I/GDP)   = +0.564
  
  VOLATILIDADES
  -----------------------------------
  sigma(ciclo PIB)     = 2.46%
  sigma(I/GDP)         = 2.84
  sigma(C/GDP)         = 4.27
  Ratio vol(I)/vol(C)  = 0.66
```

### Celda 7: Grafico de CA y ciclo del PIB

```python
fig, ax1 = plt.subplots(figsize=(12, 5))

# Eje izquierdo: ciclo del PIB (barras)
ax1.bar(peru.index, peru['gdp_cycle'] * 100, alpha=0.3, color='steelblue', label='Ciclo PIB (%)')
ax1.set_xlabel('Ano')
ax1.set_ylabel('Ciclo PIB (%)', color='steelblue')
ax1.tick_params(axis='y', labelcolor='steelblue')
ax1.axhline(y=0, color='gray', linewidth=0.5)

# Eje derecho: CA/PIB (linea)
ax2 = ax1.twinx()
ax2.plot(peru.index, peru['ca_gdp'], 'r-o', linewidth=2, markersize=4, label='CA/PIB (%)')
ax2.set_ylabel('Cuenta Corriente / PIB (%)', color='red')
ax2.tick_params(axis='y', labelcolor='red')
ax2.axhline(y=0, color='red', linewidth=0.5, linestyle='--')

# Titulo y leyenda
plt.title(f'Peru: Ciclo del PIB vs Cuenta Corriente (corr = {stats_peru["corr_CA_Y"]:.3f})')
lines1, labels1 = ax1.get_legend_handles_labels()
lines2, labels2 = ax2.get_legend_handles_labels()
ax1.legend(lines1 + lines2, labels1 + labels2, loc='lower left')

plt.tight_layout()
plt.savefig('peru_ca_cycle.png', dpi=150, bbox_inches='tight')
plt.show()
```

### Celda 8: Interpretacion para Peru

**¿Que encontramos?**

| Regularidad | Prediccion teorica | Dato Peru | Coincide? |
|------------|-------------------|-----------|-----------|
| R2: CA contraciclica | corr < 0 | -0.249 | **Si** |
| R3: TB contraciclica | corr < 0 | -0.058 | **Debil, pero si** |
| R4: Inversion prociclica | corr > 0 | +0.444 | **Si** |
| R5: I mas volatil que C | ratio > 1 | 0.66 | **No** (C mas volatil) |
| R6: Feldstein-Horioka | corr(S,I) > 0 | +0.564 | **Si** |

**Discusion:**
- La CA es contraciclica: en los booms peruanos (2004-2013, boom de commodities), la inversion en mineria exploto y la CA se deterioro. Esto es consistente con el modelo con inversion.
- La balanza comercial es solo debilmente contraciclica porque Peru es exportador de materias primas: en booms globales, los precios de exportacion suben, atenuando el deficit.
- El consumo es mas volatil que la inversion (ratio < 1): esto es una caracteristica de **economias emergentes** documentada por Aguiar & Gopinath (2007). Los shocks de tendencia hacen que el consumo responda fuertemente.

---

## Parte V: Tarea — Replicar para los 7 paises restantes

### Celda 9: Loop para todos los paises

```python
paises = {
    'USA': 'Estados Unidos',
    'DEU': 'Alemania',
    'JPN': 'Japon',
    'CHN': 'China',
    'PER': 'Peru',
    'CHL': 'Chile',
    'KOR': 'Corea del Sur',
    'TUR': 'Turquia',
}

resultados = []

for codigo, nombre in paises.items():
    try:
        df = descargar_datos(codigo)
        df = aplicar_hp(df)
        stats = calcular_estadisticos(df, nombre)
        resultados.append(stats)
        print(f"OK: {nombre}")
    except Exception as e:
        print(f"ERROR en {nombre}: {e}")

tabla = pd.DataFrame(resultados).set_index('pais')
```

### Celda 10: Tabla maestra de resultados

```python
# Formatear tabla
cols_show = {
    'corr_CA_Y': 'corr(CA,Y)',
    'corr_TB_Y': 'corr(TB,Y)',
    'corr_I_Y':  'corr(I,Y)',
    'corr_S_Y':  'corr(S,Y)',
    'corr_S_I':  'corr(S,I)',
    'vol_cycle':  'σ(ciclo) %',
    'ratio_vol_I_C': 'σ(I)/σ(C)',
}

tabla_display = tabla[list(cols_show.keys())].rename(columns=cols_show)
print(tabla_display.round(3).to_string())
```

### Celda 11: Grafico comparativo — CA ciclicidad por pais

```python
fig, ax = plt.subplots(figsize=(10, 6))

colores = ['#e74c3c' if x < 0 else '#2ecc71' for x in tabla['corr_CA_Y']]
bars = ax.barh(tabla.index, tabla['corr_CA_Y'], color=colores, edgecolor='white')
ax.axvline(x=0, color='black', linewidth=1)
ax.set_xlabel('Correlacion (CA/GDP, Ciclo PIB)')
ax.set_title('Ciclicidad de la Cuenta Corriente por Pais')

# Anotar valores
for bar, val in zip(bars, tabla['corr_CA_Y']):
    ax.text(val + 0.02 * np.sign(val), bar.get_y() + bar.get_height()/2,
            f'{val:.3f}', va='center', fontsize=10)

# Linea divisoria emergentes vs desarrollados
ax.axhline(y=2.5, color='gray', linewidth=0.5, linestyle='--')
ax.text(0.3, 2.6, 'Desarrollados', fontsize=9, color='gray')
ax.text(0.3, 2.4, 'Emergentes', fontsize=9, color='gray')

plt.tight_layout()
plt.savefig('comparacion_ciclicidad_CA.png', dpi=150, bbox_inches='tight')
plt.show()
```

### Celda 12: Scatter Feldstein-Horioka (cross-section)

```python
fig, ax = plt.subplots(figsize=(8, 6))

ax.scatter(tabla['corr_S_I'], tabla['corr_CA_Y'], s=100, c='steelblue', edgecolor='black', zorder=5)

for pais in tabla.index:
    ax.annotate(pais, (tabla.loc[pais, 'corr_S_I'], tabla.loc[pais, 'corr_CA_Y']),
                textcoords="offset points", xytext=(8, 4), fontsize=9)

ax.axhline(y=0, color='gray', linewidth=0.5)
ax.axvline(x=0, color='gray', linewidth=0.5)
ax.set_xlabel('corr(S/GDP, I/GDP) — Feldstein-Horioka')
ax.set_ylabel('corr(CA/GDP, Ciclo PIB) — Ciclicidad CA')
ax.set_title('Relacion entre Feldstein-Horioka y Ciclicidad de la CA')

plt.tight_layout()
plt.savefig('scatter_fh_ca.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

## Parte VI: Preguntas de Discusion

Respondan las siguientes preguntas basandose en sus resultados empiricos:

1. **¿Se cumple la Regularidad R2 (CA contraciclica)?** ¿Para cuantos de los 8 paises la correlacion CA-ciclo es negativa? ¿Es la contriciclicidad mas fuerte en emergentes que en desarrollados?

2. **¿Donde falla la teoria y por que?** Identifiquen al menos 2 paises donde los resultados no coincidan con las predicciones. Propongan explicaciones:
   - ¿Controles de capital? (China)
   - ¿Moneda de reserva? (EEUU)
   - ¿Politica fiscal contracilica? (Chile, fondos soberanos)
   - ¿Union monetaria? (Alemania, no tiene politica cambiaria propia)

3. **¿Se cumple Feldstein-Horioka?** ¿La correlacion S-I es positiva para todos los paises? ¿Que implica esto sobre la movilidad internacional de capital?

4. **Deficit de CA: ¿bueno o malo?** Comparen Peru (deficit por inversion en mineria) con Turquia (deficit por consumo con credito). ¿Que nos dice la composicion de la CA sobre la sostenibilidad de los desequilibrios?

5. **Global imbalances:** ¿Los desbalances persistentes de EEUU (deficit) y Alemania/China/Japon (superavit) se explican con shocks ciclicos? ¿O requieren factores estructurales (savings glut, demanda de activos seguros, demografia)?

---

## Parte VII: Simulacion y Estatica Comparativa

En esta seccion van a **simular** una economia pequena y abierta con una funcion ya programada. No necesitan resolver ningun modelo complejo: la funcion les entrega directamente las trayectorias de consumo, inversion, producto y cuenta corriente. Su tarea es **cambiar parametros, graficar y observar como cambia el equilibrio**.

### 7.1 La idea

Vamos a extender el modelo de dos periodos que ya conocen a **muchos periodos** (T = 50), simulando una secuencia de shocks de productividad. La economia resuelve periodo a periodo usando las mismas condiciones de primer orden que ya derivaron:

- **Euler:** el consumo crece si el retorno es alto, cae si es bajo
- **Inversion optima:** PMgK = costo de oportunidad ($1 + r^*$)
- **Cuenta corriente:** $CA_t = S_t - I_t$

La funcion recibe los parametros y les devuelve las series de tiempo. Ustedes solo cambian parametros y observan.

### 7.2 ¿Que es una "simulacion con shocks"?

En el modelo de dos periodos, la productividad futura $A_2$ era un numero fijo. Ahora, en cada periodo $t$, la productividad recibe un **golpe aleatorio**:

$$\ln A_t = \rho \cdot \ln A_{t-1} + \varepsilon_t$$

Donde:
- $\rho$ controla la **persistencia**: si $\rho = 0.9$, un shock bueno hoy todavia se siente el 90% manana, el 81% pasado manana, etc. Si $\rho = 0.1$, el shock desaparece rapidamente.
- $\varepsilon_t$ es un numero aleatorio (ruido) con desviacion estandar $\sigma_\varepsilon$. Representa las "sorpresas" que golpean a la economia cada periodo (buen clima, descubrimiento de recursos, crisis politica, etc.).
- $A_{t-1}$ es la productividad del periodo anterior. El shock de hoy se "monta" sobre el nivel de ayer.

En Python, generar esta secuencia es simplemente:

```python
np.random.seed(42)  # para que todos obtengamos los mismos numeros
eps = np.random.normal(0, sigma_eps, T)  # T sorpresas aleatorias
ln_A = np.zeros(T)
for t in range(1, T):
    ln_A[t] = rho * ln_A[t-1] + eps[t]
A = np.exp(ln_A)  # pasar de logaritmo a nivel
```

### 7.3 La funcion simuladora (copiar y pegar)

Esta funcion implementa el modelo completo. **No necesitan modificarla**, solo usarla.

```python
import numpy as np
import matplotlib.pyplot as plt
from statsmodels.tsa.filters.hp_filter import hpfilter

def simular_economia(alpha=0.33, beta=0.96, delta=0.10, r_star=0.04,
                     rho=0.90, sigma_eps=0.02, T=50, seed=42,
                     con_inversion=True):
    """
    Simula una economia pequena y abierta por T periodos.
    
    Parametros:
    -----------
    alpha      : participacion del capital en la produccion (0 a 1)
    beta       : factor de descuento (paciencia del hogar, 0 a 1)
    delta      : tasa de depreciacion del capital (0 a 1)
    r_star     : tasa de interes internacional
    rho        : persistencia del shock de productividad (0 a 1)
    sigma_eps  : tamano de los shocks (volatilidad)
    T          : numero de periodos a simular
    seed       : semilla aleatoria (para reproducibilidad)
    con_inversion : True = economia con inversion, False = economia de dotaciones
    
    Retorna:
    --------
    DataFrame con las series de tiempo de todas las variables
    """
    np.random.seed(seed)
    
    # --- Generar shocks de productividad ---
    eps = np.random.normal(0, sigma_eps, T)
    ln_A = np.zeros(T)
    for t in range(1, T):
        ln_A[t] = rho * ln_A[t-1] + eps[t]
    A = np.exp(ln_A)
    
    # --- Estado estacionario (punto de partida) ---
    k_ss = ((alpha) / (1/beta - 1 + delta)) ** (1 / (1 - alpha))
    y_ss = k_ss ** alpha
    i_ss = delta * k_ss
    c_ss = y_ss - i_ss
    
    # --- Arrays para guardar resultados ---
    k = np.zeros(T + 1)
    y = np.zeros(T)
    c = np.zeros(T)
    i = np.zeros(T)
    b = np.zeros(T + 1)  # activos externos netos
    
    k[0] = k_ss
    b[0] = 0  # empieza sin deuda
    
    # --- Simular periodo a periodo ---
    for t in range(T):
        # Produccion
        if con_inversion:
            y[t] = A[t] * k[t] ** alpha
        else:
            # Economia de dotaciones: producto = dotacion con shock
            y[t] = y_ss * A[t]
        
        # Inversion optima: PMgK = r* + delta
        if con_inversion:
            # Capital optimo para manana (de la CPO de la firma)
            k_opt = (alpha * A[t] / (r_star + delta)) ** (1 / (1 - alpha))
            # Suavizar el ajuste (el capital no salta al optimo de golpe)
            k[t+1] = 0.5 * k_opt + 0.5 * ((1 - delta) * k[t])
            i[t] = k[t+1] - (1 - delta) * k[t]
        else:
            k[t+1] = k[t]
            i[t] = 0
        
        # Consumo: suavizacion simple (consume una fraccion de la riqueza)
        ingreso_permanente = y[t] + (r_star * b[t])
        c[t] = (1 / (1 + beta)) * (ingreso_permanente + beta * y_ss)
        
        # Activos externos: lo que sobra despues de consumir e invertir
        b[t+1] = (1 + r_star) * b[t] + y[t] - c[t] - i[t]
    
    # --- Calcular variables macro ---
    CA = b[1:] - b[:-1]        # cuenta corriente
    TB = y - c - i              # balanza comercial
    S = y + r_star * b[:-1] - c # ahorro nacional
    
    # --- Empaquetar en DataFrame ---
    import pandas as pd
    df = pd.DataFrame({
        'periodo': range(T),
        'A': A,
        'Y': y,
        'C': c,
        'I': i,
        'S': S,
        'CA': CA,
        'TB': TB,
        'CA_Y': CA / y * 100,
        'TB_Y': TB / y * 100,
        'I_Y': i / y * 100,
        'S_Y': S / y * 100,
        'B': b[:-1],
    }).set_index('periodo')
    
    return df
```

### 7.4 Ejercicio A: Comparar economia de dotaciones vs economia con inversion

Simulen ambas economias con los **mismos shocks** (misma semilla aleatoria) y comparen:

```python
# Simular ambas economias
dot = simular_economia(con_inversion=False, seed=42)  # dotaciones
inv = simular_economia(con_inversion=True, seed=42)    # con inversion

# --- Grafico 1: Producto y Cuenta Corriente ---
fig, axes = plt.subplots(2, 2, figsize=(14, 10))

# Panel (a): Producto
axes[0,0].plot(dot['Y'], 'b--', label='Dotaciones', linewidth=2)
axes[0,0].plot(inv['Y'], 'r-', label='Con inversion', linewidth=2)
axes[0,0].set_title('Producto (Y)')
axes[0,0].legend()

# Panel (b): Consumo
axes[0,1].plot(dot['C'], 'b--', label='Dotaciones', linewidth=2)
axes[0,1].plot(inv['C'], 'r-', label='Con inversion', linewidth=2)
axes[0,1].set_title('Consumo (C)')
axes[0,1].legend()

# Panel (c): Inversion
axes[1,0].plot(dot['I'], 'b--', label='Dotaciones (= 0)', linewidth=2)
axes[1,0].plot(inv['I'], 'r-', label='Con inversion', linewidth=2)
axes[1,0].set_title('Inversion (I)')
axes[1,0].legend()

# Panel (d): Cuenta Corriente / PIB
axes[1,1].plot(dot['CA_Y'], 'b--', label='Dotaciones', linewidth=2)
axes[1,1].plot(inv['CA_Y'], 'r-', label='Con inversion', linewidth=2)
axes[1,1].axhline(y=0, color='gray', linewidth=0.5)
axes[1,1].set_title('Cuenta Corriente / PIB (%)')
axes[1,1].legend()

for ax in axes.flat:
    ax.set_xlabel('Periodo')

plt.suptitle('Comparacion: Dotaciones vs Inversion (mismos shocks)', fontsize=14, y=1.01)
plt.tight_layout()
plt.savefig('comparacion_dot_vs_inv.png', dpi=150, bbox_inches='tight')
plt.show()

# --- Correlaciones ---
print("=" * 50)
print("  CORRELACIONES CA/Y con ciclo del PIB")
print("=" * 50)

for nombre, df in [('Dotaciones', dot), ('Con inversion', inv)]:
    cycle, _ = hpfilter(np.log(df['Y']), lamb=6.25)
    corr = np.corrcoef(cycle, df['CA_Y'])[0, 1]
    signo = "PROCICLICA" if corr > 0 else "CONTRACICLICA"
    print(f"  {nombre:20s}: corr = {corr:+.3f}  ({signo})")
```

**¿Que deberian observar?**

- En la economia de **dotaciones**, la CA y el producto se mueven **juntos** (prociclica): cuando el producto sube, la CA mejora.
- En la economia con **inversion**, la CA y el producto se mueven en **direcciones opuestas** (contraciclica): cuando el producto sube (boom), la inversion explota y la CA se deteriora.

**Esa es la regularidad central del curso:** la inversion es lo que voltea el signo de la ciclicidad de la cuenta corriente.

### 7.5 Ejercicio B: ¿Que pasa si cambio la persistencia del shock?

Ahora mantengan la economia con inversion pero cambien $\rho$ (persistencia del shock):

```python
fig, axes = plt.subplots(1, 3, figsize=(16, 5))
rhos = [0.3, 0.7, 0.95]
colores = ['#2ecc71', '#3498db', '#e74c3c']

for rho_val, color in zip(rhos, colores):
    df = simular_economia(rho=rho_val, con_inversion=True, seed=42)
    cycle, _ = hpfilter(np.log(df['Y']), lamb=6.25)
    corr = np.corrcoef(cycle, df['CA_Y'])[0, 1]
    
    # CA/PIB
    axes[0].plot(df['CA_Y'], color=color, linewidth=2, 
                 label=f'ρ = {rho_val} (corr = {corr:+.3f})')
    # Inversion
    axes[1].plot(df['I_Y'], color=color, linewidth=2, label=f'ρ = {rho_val}')
    # Producto
    axes[2].plot(df['Y'], color=color, linewidth=2, label=f'ρ = {rho_val}')

axes[0].set_title('Cuenta Corriente / PIB (%)')
axes[0].axhline(y=0, color='gray', linewidth=0.5)
axes[1].set_title('Inversion / PIB (%)')
axes[2].set_title('Producto (Y)')

for ax in axes:
    ax.legend(fontsize=9)
    ax.set_xlabel('Periodo')

plt.suptitle('Efecto de la persistencia del shock (ρ)', fontsize=14, y=1.01)
plt.tight_layout()
plt.savefig('efecto_persistencia.png', dpi=150, bbox_inches='tight')
plt.show()
```

**Pregunta:** ¿Como cambia la correlacion CA-PIB a medida que el shock es mas persistente? ¿Por que?

**Intuicion esperada:** Con shocks mas persistentes ($\rho$ alto), un boom de productividad hoy senala que la productividad seguira alta manana. Eso hace que la inversion responda **mucho mas** (porque el PMgK sera alto por varios periodos), amplificando el canal de inversion y haciendo la CA **mas contraciclica**.

### 7.6 Ejercicio C: ¿Que pasa si cambio la participacion del capital?

Comparen una economia con $\alpha$ bajo (poca importancia del capital, como un pais de servicios) vs $\alpha$ alto (mucha importancia del capital, como un pais industrial/minero):

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 5))
alphas = [0.15, 0.33, 0.50]
colores = ['#2ecc71', '#3498db', '#e74c3c']

for alpha_val, color in zip(alphas, colores):
    df = simular_economia(alpha=alpha_val, con_inversion=True, seed=42)
    cycle, _ = hpfilter(np.log(df['Y']), lamb=6.25)
    corr = np.corrcoef(cycle, df['CA_Y'])[0, 1]
    
    axes[0].plot(df['CA_Y'], color=color, linewidth=2, 
                 label=f'α = {alpha_val} (corr = {corr:+.3f})')
    axes[1].plot(df['I_Y'], color=color, linewidth=2, label=f'α = {alpha_val}')

axes[0].set_title('Cuenta Corriente / PIB (%)')
axes[0].axhline(y=0, color='gray', linewidth=0.5)
axes[1].set_title('Inversion / PIB (%)')

for ax in axes:
    ax.legend()
    ax.set_xlabel('Periodo')

plt.suptitle('Efecto de la participacion del capital (α)', fontsize=14, y=1.01)
plt.tight_layout()
plt.savefig('efecto_alpha.png', dpi=150, bbox_inches='tight')
plt.show()
```

**Pregunta:** ¿En que tipo de pais es la CA mas contraciclica: uno con $\alpha$ alto o bajo? Relacionen esto con Peru (mineria, intensiva en capital) vs un pais de servicios.

### 7.7 Ejercicio D: ¿Que pasa si cambio la tasa de interes mundial?

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 5))
tasas = [0.02, 0.04, 0.08]
colores = ['#2ecc71', '#3498db', '#e74c3c']

for r_val, color in zip(tasas, colores):
    df = simular_economia(r_star=r_val, con_inversion=True, seed=42)
    cycle, _ = hpfilter(np.log(df['Y']), lamb=6.25)
    corr = np.corrcoef(cycle, df['CA_Y'])[0, 1]
    
    axes[0].plot(df['CA_Y'], color=color, linewidth=2, 
                 label=f'r* = {r_val:.0%} (corr = {corr:+.3f})')
    axes[1].plot(df['I_Y'], color=color, linewidth=2, label=f'r* = {r_val:.0%}')

axes[0].set_title('Cuenta Corriente / PIB (%)')
axes[0].axhline(y=0, color='gray', linewidth=0.5)
axes[1].set_title('Inversion / PIB (%)')

for ax in axes:
    ax.legend()
    ax.set_xlabel('Periodo')

plt.suptitle('Efecto de la tasa de interes mundial (r*)', fontsize=14, y=1.01)
plt.tight_layout()
plt.savefig('efecto_r_star.png', dpi=150, bbox_inches='tight')
plt.show()
```

**Pregunta:** Cuando $r^*$ sube, ¿que pasa con la inversion y la CA? Relacionen esto con episodios reales de endurecimiento monetario global (por ejemplo, cuando la Fed sube tasas y los emergentes sufren salidas de capital).

### 7.8 Tabla resumen de estatica comparativa

Completen esta tabla con los resultados de sus ejercicios:

| Parametro | Cambio | Efecto sobre inversion | Efecto sobre CA | Efecto sobre corr(CA,Y) | Intuicion |
|-----------|--------|----------------------|----------------|------------------------|-----------|
| $\rho$ | ↑ (mas persistente) | ¿? | ¿? | ¿? | Shock dura mas → ... |
| $\alpha$ | ↑ (mas capital-intensivo) | ¿? | ¿? | ¿? | Capital importa mas → ... |
| $r^*$ | ↑ (tasa mundial sube) | ¿? | ¿? | ¿? | Endeudarse es mas caro → ... |
| $\sigma_\varepsilon$ | ↑ (shocks mas grandes) | ¿? | ¿? | ¿? | Mas volatilidad → ... |
| $\beta$ | ↑ (hogar mas paciente) | ¿? | ¿? | ¿? | Ahorra mas → ... |

### 7.9 Ejercicio Final: Calibrar un pais real (dos pasos)

Este es el ejercicio mas importante de la seccion. Elijan un pais de la Parte IV y calibren el modelo para replicar sus momentos empiricos.

#### Paso 1: Calibracion "a ojo" (exploracion libre)

Usando la funcion `simular_economia()`, experimenten con distintas combinaciones de parametros hasta que las correlaciones simuladas se acerquen a las que calcularon en la Parte IV para su pais.

```python
# Ejemplo: intentando calibrar Peru
# Datos empiricos de Peru (de la Parte IV):
#   corr(CA, Y) = -0.249
#   corr(TB, Y) = -0.058
#   corr(I, Y)  = +0.444

# Intento 1: calibracion base
peru_sim = simular_economia(
    alpha     = 0.40,   # Peru es intensivo en capital (mineria)
    beta      = 0.96,
    delta     = 0.08,
    r_star    = 0.05,   # emergente, tasa algo mayor
    rho       = 0.85,
    sigma_eps = 0.03,   # emergente, shocks mas grandes
    con_inversion = True,
    seed      = 42
)

# Calcular correlaciones del modelo
cycle_sim, _ = hpfilter(np.log(peru_sim['Y']), lamb=6.25)
corr_ca_sim = np.corrcoef(cycle_sim, peru_sim['CA_Y'])[0, 1]
corr_tb_sim = np.corrcoef(cycle_sim, peru_sim['TB_Y'])[0, 1]
corr_i_sim  = np.corrcoef(cycle_sim, peru_sim['I_Y'])[0, 1]

# Comparar modelo vs datos
print(f"{'Variable':25s} {'Modelo':>10s} {'Datos Peru':>12s}")
print("-" * 50)
print(f"{'corr(CA/GDP, ciclo)':25s} {corr_ca_sim:+10.3f} {-0.249:+12.3f}")
print(f"{'corr(TB/GDP, ciclo)':25s} {corr_tb_sim:+10.3f} {-0.058:+12.3f}")
print(f"{'corr(I/GDP, ciclo)':25s} {corr_i_sim:+10.3f} {+0.444:+12.3f}")
```

Ajusten los parametros iterativamente. Reporten:
- ¿Que parametros movieron y en que direccion?
- ¿Cuales fueron los mas dificiles de "acertar"?
- ¿Hay momentos que el modelo simplemente no puede replicar? ¿Por que?

#### Paso 2: Calibracion con literatura (justificacion formal)

Ahora comparen sus parametros "a ojo" con lo que la literatura academica ha estimado o calibrado para su pais. La calibracion en macroeconomia no es arbitraria: cada parametro debe poder justificarse con datos o con estimaciones previas.

**¿Donde buscar?** No necesitan leer papers completos. Busquen la **tabla de calibracion** --- tipicamente aparece en una seccion llamada "Calibration" o "Parameterization", usualmente de 1-2 paginas con una tabla clara de parametros y sus fuentes.

**Guia de papers por pais:**

| Pais | Paper recomendado | Que buscar |
|------|-------------------|------------|
| **Peru** | Castillo, Montoro & Tuesta (2013). "An Estimated Stochastic General Equilibrium Model with Partial Dollarization: A Bayesian Approach." *BCRP Working Paper*. | Tabla de parametros calibrados: $\alpha$, $\beta$, $\delta$ para Peru. Los autores son del Banco Central de Reserva del Peru. |
| **Chile** | Medina & Soto (2007). "The Chilean Business Cycles Through the Lens of a Stochastic General Equilibrium Model." *Banco Central de Chile Working Paper* No. 457. | Tabla de calibracion de un modelo SOE para Chile. Incluye persistencia y volatilidad de shocks. |
| **Turquia** | Tiryaki (2012). "Interest Rates and Real Business Cycles in Emerging Markets." *BDDK Working Paper*. | Calibracion para Turquia. Especialmente util para ver como $r^*$ (con spread de riesgo pais) afecta los ciclos. |
| **Corea del Sur** | Aguiar & Gopinath (2007). "Emerging Market Business Cycles: The Cycle Is the Trend." *JPE*, 115(1), 69-102. **Tabla 2.** | Momentos empiricos (volatilidades, correlaciones) para Canada, Mexico y otros. Corea aparece en la discusion. Parametros del modelo SOE-RBC en Tabla 3. |
| **Estados Unidos** | King & Rebelo (1999). "Resuscitating Real Business Cycles." *Handbook of Macroeconomics*, Vol. 1B. **Tabla 2.** | La calibracion clasica RBC para EEUU: $\alpha = 0.33$, $\beta = 0.984$ (trimestral), $\delta = 0.025$ (trimestral), $\rho = 0.979$, $\sigma = 0.0072$. Convertir a frecuencia anual. |
| **Alemania** | Born & Pfeifer (2014). "Policy Risk and the Business Cycle." *Journal of Monetary Economics*, 68. | Calibracion para Alemania dentro de un modelo de economia abierta en la zona euro. |
| **Japon** | Sugo & Ueda (2008). "Estimating a Dynamic Stochastic General Equilibrium Model for Japan." *Journal of the Japanese and International Economies*, 22(4). | Parametros estimados por Bayesianos para Japon, incluyendo persistencia de shocks y participacion del capital. |
| **China** | Chang, Chen, Waggoner & Zha (2016). "Trends and Cycles in China's Macroeconomy." *NBER Macroeconomics Annual*, 30(1). | Descomposicion tendencia-ciclo para China. Discusion de por que los modelos estandar no capturan bien a China (controles de capital, sector estatal). |

**Papers generales (multiples emergentes):**

| Paper | Paises cubiertos | Que aporta |
|-------|-----------------|------------|
| Neumeyer & Perri (2005). "Business Cycles in Emerging Economies: The Role of Interest Rates." *JME*, 35(1), 159-192. | Argentina, Brasil, Corea, Mexico, Filipinas | **Tabla 1**: volatilidades y correlaciones empiricas. **Tabla 2**: calibracion ($\alpha$, $\beta$, $\delta$, $\rho$, $\sigma$) por pais. Especialmente utiles los parametros de tasa de interes con spread. |
| Uribe & Yue (2006). "Country Spreads and Emerging Countries: Who Drives Whom?" *Journal of International Economics*, 69(1), 6-36. | Argentina, Brasil, Ecuador, Mexico, Peru, Filipinas, Sudafrica | **Tabla 2**: estimaciones VAR de $\rho$ y $\sigma$ de TFP para cada pais. Directamente usables en la funcion `simular_economia()`. |
| Garcia-Cicco, Pancrazi & Uribe (2010). "Real Business Cycles in Emerging Countries?" *AER*, 100(5), 2510-2531. | Argentina, Mexico | Muestran que el modelo RBC estandar necesita shocks de tendencia y fricciones financieras para replicar momentos de emergentes. Tabla 3 tiene calibraciones detalladas. |

#### ¿Como usar la tabla de un paper?

Ejemplo: supongamos que leen Neumeyer & Perri (2005) y encuentran para Mexico:

| Parametro | Valor (trimestral) | Valor (anual, convertido) |
|-----------|-------------------|--------------------------|
| $\alpha$ | 0.32 | 0.32 (no cambia) |
| $\beta$ | 0.98 | $0.98^4 = 0.922$ |
| $\delta$ | 0.05 | $1-(1-0.05)^4 = 0.185$ |
| $\rho_A$ | 0.95 | $0.95^4 = 0.815$ |
| $\sigma_\varepsilon$ | 0.008 | $0.008 \times 2 \approx 0.016$ (aprox.) |

**Nota sobre conversion trimestral → anual:**
- $\beta$: elevar a la 4ta potencia ($\beta_{anual} = \beta_{trim}^4$)
- $\delta$: usar $\delta_{anual} = 1 - (1-\delta_{trim})^4$
- $\rho$: elevar a la 4ta potencia ($\rho_{anual} = \rho_{trim}^4$)
- $\sigma$: aproximadamente multiplicar por $\sqrt{4} = 2$ (los shocks se acumulan)

Luego, introducen esos valores en la funcion:

```python
mexico_lit = simular_economia(
    alpha     = 0.32,
    beta      = 0.922,
    delta     = 0.185,
    r_star    = 0.04,
    rho       = 0.815,
    sigma_eps = 0.016,
    con_inversion = True,
    seed      = 42
)
```

Y comparan los momentos simulados con los datos reales de Mexico.

#### Entregable del Paso 2

Para su pais asignado, presenten:

1. **Tabla de parametros** con tres columnas: (a) su calibracion "a ojo", (b) la calibracion del paper, (c) la fuente.
2. **Tabla de momentos** comparando: (a) datos empiricos, (b) modelo con parametros "a ojo", (c) modelo con parametros de la literatura.
3. **Discusion** (maximo 1 pagina):
   - ¿Que tan cerca llega el modelo de los datos?
   - ¿Que momentos replica bien y cuales no?
   - ¿Que fricciones **faltan** en el modelo para capturar lo que no replica? (ej: terminos de intercambio para Peru, controles de capital para China, crisis de deuda para Turquia)

---

## Referencias

### Textos base
- Obstfeld, M. & Rogoff, K. (1996). *Foundations of International Macroeconomics*. MIT Press. Cap. 1-2.
- Hodrick, R. & Prescott, E. (1997). "Postwar U.S. Business Cycles: An Empirical Investigation." *JMCB*, 29(1), 1-16.
- Ravn, M. & Uhlig, H. (2002). "On Adjusting the Hodrick-Prescott Filter for the Frequency of Observations." *RES*, 84(2), 371-376.

### Hechos estilizados y regularidades
- Feldstein, M. & Horioka, C. (1980). "Domestic Saving and International Capital Flows." *EJ*, 90(358), 314-329.
- Aguiar, M. & Gopinath, G. (2007). "Emerging Market Business Cycles: The Cycle Is the Trend." *JPE*, 115(1), 69-102.

### Calibraciones por pais
- King, R. & Rebelo, S. (1999). "Resuscitating Real Business Cycles." *Handbook of Macroeconomics*, Vol. 1B. [EEUU]
- Neumeyer, P. & Perri, F. (2005). "Business Cycles in Emerging Economies: The Role of Interest Rates." *JME*, 35(1), 159-192. [Argentina, Brasil, Corea, Mexico, Filipinas]
- Uribe, M. & Yue, V. (2006). "Country Spreads and Emerging Countries: Who Drives Whom?" *JIE*, 69(1), 6-36. [Argentina, Brasil, Ecuador, Mexico, Peru, Filipinas, Sudafrica]
- Garcia-Cicco, J., Pancrazi, R. & Uribe, M. (2010). "Real Business Cycles in Emerging Countries?" *AER*, 100(5), 2510-2531. [Argentina, Mexico]
- Castillo, P., Montoro, C. & Tuesta, V. (2013). "An Estimated SGEM with Partial Dollarization: A Bayesian Approach." *BCRP Working Paper*. [Peru]
- Medina, J.P. & Soto, C. (2007). "The Chilean Business Cycles Through the Lens of a SGEM." *BCCh WP* No. 457. [Chile]
- Tiryaki, S.T. (2012). "Interest Rates and Real Business Cycles in Emerging Markets." *BDDK Working Paper*. [Turquia]
- Born, B. & Pfeifer, J. (2014). "Policy Risk and the Business Cycle." *JME*, 68. [Alemania]
- Sugo, T. & Ueda, K. (2008). "Estimating a DSGE Model for Japan." *JJIE*, 22(4). [Japon]
- Chang, C., Chen, K., Waggoner, D. & Zha, T. (2016). "Trends and Cycles in China's Macroeconomy." *NBER Macro Annual*, 30(1). [China]
