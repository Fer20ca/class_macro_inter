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

**Resultado clave:** El hogar suaviza consumo. Si el ingreso presente es transitoriamente alto ($y_1$ sube), el hogar ahorra el excedente prestando al exterior → superavit de CA. Si el ingreso cae, desahorra → deficit.

> **Prediccion 1:** Sin inversion, la CA es **prociclica**: $\text{corr}(CA, Y) > 0$

### 1.2 Economia con inversion

Ahora las firmas producen $y_t = A_t f(k_t)$ e invierten $i_t$. La cuenta corriente se descompone en:

$$CA_t = S_t - I_t$$

Un shock positivo de productividad genera **dos efectos contrapuestos**:

| Canal | Efecto sobre CA | Mecanismo |
|-------|----------------|-----------|
| **Ahorro (+)** | Mejora CA | Ingreso sube → hogar ahorra parte del boom |
| **Inversion (-)** | Deteriora CA | PMgK sube → firmas invierten masivamente, demandan fondos externos |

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

### 2.2 Fuentes de datos

**Datos anuales (para todos los paises):** World Bank WDI via la libreria `wbgapi`.

| Variable | Codigo WDI | Unidad |
|----------|-----------|--------|
| PIB real | `NY.GDP.MKTP.KD` | US$ constantes 2015 |
| Cuenta corriente / PIB | `BN.CAB.XOKA.GD.ZS` | % del PIB |
| Balanza comercial / PIB | `NE.RSB.GNFS.ZS` | % del PIB |
| Inversion bruta / PIB | `NE.GDI.TOTL.ZS` | % del PIB |
| Ahorro bruto / PIB | `NY.GNS.ICTR.ZS` | % del PIB |
| Consumo total / PIB | `NE.CON.TOTL.ZS` | % del PIB |

**Datos trimestrales (para el ejemplo de Peru):** Se provee un CSV pre-armado (`peru_trimestral.csv`) con datos del BCRP interpolados. Para sus propios paises, pueden obtener datos trimestrales de:

- **BCRP** (Peru): https://estadisticas.bcrp.gob.pe → Series trimestrales → PIB por tipo de gasto
- **FRED** (EEUU): https://fred.stlouisfed.org → buscar "GDP", "Current Account"
- **OECD.Stat** (miembros OECD): https://stats.oecd.org → Quarterly National Accounts
- **Bancos centrales** de cada pais (BCCh para Chile, BOK para Corea, etc.)

### 2.3 Periodo: 1994Q1 - 2023Q4 (trimestral) / 1990-2023 (anual)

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
- $\lambda$ controla el balance: mas alto → tendencia mas suave → mas variacion asignada al ciclo

### 3.2 Eleccion de $\lambda$

| Frecuencia de datos | $\lambda$ recomendado | Referencia |
|---------------------|----------------------|------------|
| **Trimestral** | **1600** | Hodrick & Prescott (1997) |
| Anual | 6.25 | Ravn & Uhlig (2002) |
| Mensual | 129600 | Ravn & Uhlig (2002) |

En el ejemplo de Peru usamos datos trimestrales, asi que $\lambda = 1600$. Si usan datos anuales para otros paises, cambien a $\lambda = 6.25$.

### 3.3 En la practica

Se aplica al **logaritmo** del PIB real, no al nivel. Asi el componente ciclico $c_t = \ln y_t - \tau_t$ se interpreta como **desviacion porcentual** respecto a la tendencia.

```python
import numpy as np
from statsmodels.tsa.filters.hp_filter import hpfilter

# Datos trimestrales: lambda = 1600
log_gdp = np.log(df['gdp_real'])
cycle, trend = hpfilter(log_gdp, lamb=1600)

# Si fuera anual: lamb=6.25
```

**Ejemplo:** Si `cycle[2008Q3] = -0.04`, significa que en el tercer trimestre de 2008 el PIB estaba 4% por debajo de su tendencia (recesion).

---

## Parte IV: Ejercicio Resuelto — Peru (datos trimestrales)

### Celda 1: Importar librerias

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from statsmodels.tsa.filters.hp_filter import hpfilter

plt.style.use('seaborn-v0_8-whitegrid')
plt.rcParams['figure.figsize'] = (12, 5)
plt.rcParams['font.size'] = 11
```

### Celda 2: Cargar datos trimestrales de Peru

El archivo `peru_trimestral.csv` contiene datos trimestrales de Peru (1994Q1-2023Q4) con las siguientes variables: PIB real, cuenta corriente/PIB, balanza comercial/PIB, inversion/PIB, ahorro/PIB y consumo/PIB.

```python
peru = pd.read_csv('peru_trimestral.csv', index_col='quarter')

print(f"Periodo: {peru.index[0]} a {peru.index[-1]}")
print(f"Observaciones: {len(peru)} trimestres")
print(f"\nPrimeras filas:")
peru.head(8)
```

**Output esperado:**
```
Periodo: 1994Q1 a 2023Q4
Observaciones: 120 trimestres
```

### Celda 3: Aplicar filtro HP (lambda = 1600 para trimestrales)

```python
# Aplicar HP al log del PIB real
peru['log_gdp'] = np.log(peru['gdp_real'])
peru['gdp_cycle'], peru['gdp_trend'] = hpfilter(peru['log_gdp'], lamb=1600)

print(f"sigma(ciclo) = {peru['gdp_cycle'].std()*100:.2f}%")
```

### Celda 4: Visualizar la descomposicion HP

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Panel izquierdo: PIB real vs tendencia
x = range(len(peru))
axes[0].plot(x, peru['log_gdp'], 'b-', linewidth=1.5, label='ln(PIB real)')
axes[0].plot(x, peru['gdp_trend'], 'r--', linewidth=2, label='Tendencia HP')
axes[0].set_title('Peru: PIB Real y Tendencia HP (trimestral)')
axes[0].set_xlabel('Trimestre')
axes[0].set_ylabel('ln(PIB real)')
axes[0].legend()
# Marcar cada 20 trimestres en el eje x
tick_pos = list(range(0, len(peru), 20))
axes[0].set_xticks(tick_pos)
axes[0].set_xticklabels([peru.index[i] for i in tick_pos], rotation=45)

# Panel derecho: componente ciclico
colors = ['green' if v > 0 else 'red' for v in peru['gdp_cycle']]
axes[1].bar(x, peru['gdp_cycle'] * 100, color=colors, alpha=0.7, width=1)
axes[1].axhline(y=0, color='black', linewidth=0.5)
axes[1].set_title('Peru: Componente Ciclico del PIB (%)')
axes[1].set_xlabel('Trimestre')
axes[1].set_ylabel('Desviacion % respecto a tendencia')
axes[1].set_xticks(tick_pos)
axes[1].set_xticklabels([peru.index[i] for i in tick_pos], rotation=45)

plt.tight_layout()
plt.savefig('peru_hp_filter.png', dpi=150, bbox_inches='tight')
plt.show()
```

### Celda 5: Calcular estadisticos ciclicos

```python
cycle = peru['gdp_cycle']

# Correlaciones con el ciclo del PIB
corr_CA = cycle.corr(peru['ca_gdp'])
corr_TB = cycle.corr(peru['tb_gdp'])
corr_I  = cycle.corr(peru['inv_gdp'])
corr_S  = cycle.corr(peru['sav_gdp'])

# Feldstein-Horioka
corr_SI = peru['sav_gdp'].corr(peru['inv_gdp'])

# Volatilidades
vol_cycle = cycle.std() * 100
vol_I = peru['inv_gdp'].std()
vol_C = peru['cons_gdp'].std()

print("=" * 55)
print("  PERU: Regularidades Empiricas (trimestral, HP 1600)")
print("=" * 55)
print()
print("  CORRELACIONES CON EL CICLO DEL PIB")
print("  -----------------------------------")
print(f"  corr(CA/GDP, ciclo)  = {corr_CA:+.3f}  ", end="")
print("CONTRACICLICA" if corr_CA < 0 else "PROCICLICA")
print(f"  corr(TB/GDP, ciclo)  = {corr_TB:+.3f}  ", end="")
print("CONTRACICLICA" if corr_TB < 0 else "PROCICLICA")
print(f"  corr(I/GDP,  ciclo)  = {corr_I:+.3f}  ", end="")
print("PROCICLICA" if corr_I > 0 else "CONTRACICLICA")
print(f"  corr(S/GDP,  ciclo)  = {corr_S:+.3f}  ", end="")
print("PROCICLICA" if corr_S > 0 else "CONTRACICLICA")
print()
print("  FELDSTEIN-HORIOKA")
print("  -----------------------------------")
print(f"  corr(S/GDP, I/GDP)   = {corr_SI:+.3f}")
print()
print("  VOLATILIDADES")
print("  -----------------------------------")
print(f"  sigma(ciclo PIB)     = {vol_cycle:.2f}%")
print(f"  sigma(I/GDP)         = {vol_I:.2f}")
print(f"  sigma(C/GDP)         = {vol_C:.2f}")
print(f"  Ratio vol(I)/vol(C)  = {vol_I/vol_C:.2f}")
```

**Output esperado:**
```
=======================================================
  PERU: Regularidades Empiricas (trimestral, HP 1600)
=======================================================

  CORRELACIONES CON EL CICLO DEL PIB
  -----------------------------------
  corr(CA/GDP, ciclo)  = -0.059  CONTRACICLICA
  corr(TB/GDP, ciclo)  = -0.144  CONTRACICLICA
  corr(I/GDP,  ciclo)  = +0.293  PROCICLICA
  corr(S/GDP,  ciclo)  = +0.228  PROCICLICA

  FELDSTEIN-HORIOKA
  -----------------------------------
  corr(S/GDP, I/GDP)   = +0.457

  VOLATILIDADES
  -----------------------------------
  sigma(ciclo PIB)     = 2.38%
  sigma(I/GDP)         = 2.84
  sigma(C/GDP)         = 4.27
  Ratio vol(I)/vol(C)  = 0.66
```

### Celda 6: Grafico CA y ciclo del PIB

```python
fig, ax1 = plt.subplots(figsize=(12, 5))
x = range(len(peru))

ax1.bar(x, peru['gdp_cycle'] * 100, alpha=0.3, color='steelblue', label='Ciclo PIB (%)')
ax1.set_ylabel('Ciclo PIB (%)', color='steelblue')
ax1.tick_params(axis='y', labelcolor='steelblue')
ax1.axhline(y=0, color='gray', linewidth=0.5)

ax2 = ax1.twinx()
ax2.plot(x, peru['ca_gdp'], 'r-', linewidth=2, label='CA/PIB (%)')
ax2.set_ylabel('Cuenta Corriente / PIB (%)', color='red')
ax2.tick_params(axis='y', labelcolor='red')
ax2.axhline(y=0, color='red', linewidth=0.5, linestyle='--')

plt.title(f'Peru: Ciclo del PIB vs Cuenta Corriente (corr = {corr_CA:.3f})')
tick_pos = list(range(0, len(peru), 20))
ax1.set_xticks(tick_pos)
ax1.set_xticklabels([peru.index[i] for i in tick_pos], rotation=45)
lines1, labels1 = ax1.get_legend_handles_labels()
lines2, labels2 = ax2.get_legend_handles_labels()
ax1.legend(lines1 + lines2, labels1 + labels2, loc='lower left')

plt.tight_layout()
plt.savefig('peru_ca_cycle.png', dpi=150, bbox_inches='tight')
plt.show()
```

### Celda 7: Interpretacion para Peru

| Regularidad | Prediccion teorica | Dato Peru | ¿Coincide? |
|------------|-------------------|-----------|-----------|
| R2: CA contraciclica | corr < 0 | -0.059 | **Si** (debil) |
| R3: TB contraciclica | corr < 0 | -0.144 | **Si** |
| R4: Inversion prociclica | corr > 0 | +0.293 | **Si** |
| R5: I mas volatil que C | ratio > 1 | 0.66 | **No** (C mas volatil) |
| R6: Feldstein-Horioka | corr(S,I) > 0 | +0.457 | **Si** |

**Discusion:**
- La **CA es contraciclica**: en los booms peruanos (2004-2013, boom de commodities), la inversion en mineria exploto y la CA se deterioro. Consistente con el modelo con inversion.
- La **TB es contraciclica** y mas fuerte que la CA, porque la CA incluye el ingreso neto de factores (remesas de utilidades mineras) que atenua el efecto.
- El **consumo es mas volatil que la inversion** (ratio < 1): caracteristica tipica de economias emergentes, documentada por Aguiar & Gopinath (2007). Esto sugiere que Peru enfrenta shocks de tendencia (cambios en el crecimiento potencial), no solo transitorios.

---

## Parte V: Tarea — Replicar para los 7 paises restantes

Para los demas paises, pueden usar datos anuales del World Bank (mas faciles de obtener):

### Celda 8: Funcion para descargar datos anuales del World Bank

```python
import wbgapi as wb

def descargar_datos_anuales(pais_codigo, inicio=1990, fin=2023):
    """Descarga datos anuales del WDI para un pais."""
    indicators = {
        'NY.GDP.MKTP.KD':    'gdp_real',
        'BN.CAB.XOKA.GD.ZS': 'ca_gdp',
        'NE.RSB.GNFS.ZS':    'tb_gdp',
        'NE.GDI.TOTL.ZS':    'inv_gdp',
        'NY.GNS.ICTR.ZS':    'sav_gdp',
        'NE.CON.TOTL.ZS':    'cons_gdp',
    }
    raw = wb.data.DataFrame(
        list(indicators.keys()), economy=pais_codigo,
        time=range(inicio, fin + 1)
    )
    df = raw.T
    df.columns = [indicators[c] for c in raw.index]
    df.index = [int(str(i).replace('YR', '')) for i in df.index]
    df.index.name = 'year'
    return df.sort_index().astype(float)
```

### Celda 9: Funcion de estadisticos (sirve para anuales y trimestrales)

```python
def calcular_estadisticos(df, nombre, lamb=6.25):
    """
    Calcula regularidades ciclicas.
    lamb=6.25 para anuales, lamb=1600 para trimestrales.
    """
    df = df.copy()
    df['log_gdp'] = np.log(df['gdp_real'])
    cycle, _ = hpfilter(df['log_gdp'], lamb=lamb)
    df['gdp_cycle'] = cycle
    
    return {
        'pais': nombre,
        'corr_CA_Y':  cycle.corr(df['ca_gdp']),
        'corr_TB_Y':  cycle.corr(df['tb_gdp']),
        'corr_I_Y':   cycle.corr(df['inv_gdp']),
        'corr_S_Y':   cycle.corr(df['sav_gdp']),
        'corr_S_I':   df['sav_gdp'].corr(df['inv_gdp']),
        'vol_cycle':  cycle.std() * 100,
        'vol_I':      df['inv_gdp'].std(),
        'vol_C':      df['cons_gdp'].std(),
        'ratio_I_C':  df['inv_gdp'].std() / df['cons_gdp'].std(),
    }
```

### Celda 10: Loop para todos los paises

```python
paises = {
    'USA': 'EEUU',        'DEU': 'Alemania',
    'JPN': 'Japon',       'CHN': 'China',
    'PER': 'Peru',        'CHL': 'Chile',
    'KOR': 'Corea',       'TUR': 'Turquia',
}

resultados = []
for codigo, nombre in paises.items():
    try:
        df = descargar_datos_anuales(codigo)
        stats = calcular_estadisticos(df, nombre, lamb=6.25)  # anual
        resultados.append(stats)
        print(f"OK: {nombre}")
    except Exception as e:
        print(f"ERROR: {nombre} -> {e}")

tabla = pd.DataFrame(resultados).set_index('pais')
```

### Celda 11: Tabla maestra

```python
cols = {'corr_CA_Y': 'corr(CA,Y)', 'corr_TB_Y': 'corr(TB,Y)',
        'corr_I_Y': 'corr(I,Y)', 'corr_S_Y': 'corr(S,Y)',
        'corr_S_I': 'corr(S,I)', 'vol_cycle': 'σ(ciclo)%',
        'ratio_I_C': 'σ(I)/σ(C)'}
print(tabla[list(cols.keys())].rename(columns=cols).round(3).to_string())
```

### Celda 12: Grafico comparativo

```python
fig, ax = plt.subplots(figsize=(10, 6))
colores = ['#e74c3c' if x < 0 else '#2ecc71' for x in tabla['corr_CA_Y']]
bars = ax.barh(tabla.index, tabla['corr_CA_Y'], color=colores, edgecolor='white')
ax.axvline(x=0, color='black', linewidth=1)
ax.set_xlabel('corr(CA/GDP, Ciclo PIB)')
ax.set_title('Ciclicidad de la Cuenta Corriente por Pais')
for bar, val in zip(bars, tabla['corr_CA_Y']):
    ax.text(val + 0.02 * np.sign(val), bar.get_y() + bar.get_height()/2,
            f'{val:.3f}', va='center', fontsize=10)
plt.tight_layout()
plt.savefig('comparacion_CA.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

## Parte VI: Preguntas de Discusion

1. **¿Se cumple R2 (CA contraciclica)?** ¿Para cuantos paises la correlacion es negativa? ¿Es mas fuerte en emergentes?

2. **¿Donde falla la teoria?** Identifiquen al menos 2 paises donde los resultados no coincidan. Propongan explicaciones (controles de capital, moneda de reserva, fondos soberanos, union monetaria).

3. **¿Se cumple Feldstein-Horioka?** ¿La correlacion S-I es positiva para todos? ¿Que implica sobre movilidad de capital?

4. **Deficit de CA: ¿bueno o malo?** Comparen Peru (deficit por inversion minera) con Turquia (deficit por consumo con credito).

5. **Global imbalances:** ¿Los desbalances de EEUU/China/Alemania se explican con shocks ciclicos o requieren factores estructurales?

---

## Parte VII: Simulacion y Estatica Comparativa

En esta seccion van a **simular** una economia pequena y abierta con una funcion ya programada. No necesitan resolver ningun modelo complejo: la funcion les entrega las trayectorias directamente. Su tarea es **cambiar parametros, graficar y observar como cambia el equilibrio**.

### 7.1 La idea

Extendemos el modelo de dos periodos a **muchos periodos** (T = 50). En cada periodo, la productividad recibe un golpe aleatorio:

$$\ln A_t = \rho \cdot \ln A_{t-1} + \varepsilon_t$$

Donde:
- $\rho$ controla la **persistencia**: si $\rho = 0.9$, un shock bueno hoy todavia se siente el 90% manana. Si $\rho = 0.1$, desaparece rapido.
- $\varepsilon_t$ es ruido aleatorio con desviacion $\sigma_\varepsilon$. Representa sorpresas (buen clima, crisis, etc.).

```python
np.random.seed(42)  # mismos numeros para todos
eps = np.random.normal(0, sigma_eps, T)
ln_A = np.zeros(T)
for t in range(1, T):
    ln_A[t] = rho * ln_A[t-1] + eps[t]
A = np.exp(ln_A)
```

### 7.2 La funcion simuladora (copiar y pegar)

```python
def simular_economia(alpha=0.33, beta=0.96, delta=0.10, r_star=0.04,
                     rho=0.90, sigma_eps=0.02, T=50, seed=42,
                     con_inversion=True):
    """
    Simula una economia pequena y abierta por T periodos.
    con_inversion=True: economia con produccion y capital.
    con_inversion=False: economia de dotaciones puras.
    """
    np.random.seed(seed)
    eps = np.random.normal(0, sigma_eps, T)
    ln_A = np.zeros(T)
    for t in range(1, T):
        ln_A[t] = rho * ln_A[t-1] + eps[t]
    A = np.exp(ln_A)

    k_ss = (alpha / (1/beta - 1 + delta)) ** (1/(1-alpha))
    y_ss = k_ss ** alpha
    c_ss = y_ss - delta * k_ss

    k = np.zeros(T+1); y = np.zeros(T); c = np.zeros(T)
    i = np.zeros(T); b = np.zeros(T+1)
    k[0] = k_ss; b[0] = 0

    for t in range(T):
        y[t] = (A[t] * k[t]**alpha) if con_inversion else (y_ss * A[t])
        if con_inversion:
            k_opt = (alpha * A[t] / (r_star + delta)) ** (1/(1-alpha))
            k[t+1] = 0.5 * k_opt + 0.5 * (1-delta) * k[t]
            i[t] = k[t+1] - (1-delta) * k[t]
        else:
            k[t+1] = k[t]; i[t] = 0
        c[t] = (1/(1+beta)) * (y[t] + r_star*b[t] + beta*y_ss)
        b[t+1] = (1+r_star)*b[t] + y[t] - c[t] - i[t]

    CA = b[1:] - b[:-1]; TB = y - c - i; S = y + r_star*b[:-1] - c
    return pd.DataFrame({'Y':y,'C':c,'I':i,'S':S,'CA':CA,'TB':TB,
        'CA_Y':CA/y*100,'TB_Y':TB/y*100,'I_Y':i/y*100,'S_Y':S/y*100})
```

### 7.3 Ejercicio A: Dotaciones vs Inversion

```python
dot = simular_economia(con_inversion=False, seed=42)
inv = simular_economia(con_inversion=True, seed=42)

fig, axes = plt.subplots(2, 2, figsize=(14, 10))
for df, label, style in [(dot,'Dotaciones','b--'), (inv,'Con inversion','r-')]:
    axes[0,0].plot(df['Y'], style, lw=2, label=label)
    axes[0,1].plot(df['C'], style, lw=2, label=label)
    axes[1,0].plot(df['I'], style, lw=2, label=label)
    axes[1,1].plot(df['CA_Y'], style, lw=2, label=label)
for ax, title in zip(axes.flat, ['Producto','Consumo','Inversion','CA/PIB (%)']):
    ax.set_title(title); ax.legend(); ax.set_xlabel('Periodo')
axes[1,1].axhline(y=0, color='gray', lw=0.5)
plt.suptitle('Dotaciones vs Inversion (mismos shocks)', fontsize=14)
plt.tight_layout(); plt.show()

# Correlaciones
for nombre, df in [('Dotaciones', dot), ('Con inversion', inv)]:
    cyc, _ = hpfilter(np.log(df['Y']), lamb=6.25)
    corr = np.corrcoef(cyc, df['CA_Y'])[0,1]
    print(f"{nombre:20s}: corr(CA,Y) = {corr:+.3f}")
```

### 7.4 Ejercicio B: Efecto de la persistencia ($\rho$)

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 5))
for rho_val, color in [(0.3,'#2ecc71'), (0.7,'#3498db'), (0.95,'#e74c3c')]:
    df = simular_economia(rho=rho_val, con_inversion=True, seed=42)
    cyc, _ = hpfilter(np.log(df['Y']), lamb=6.25)
    corr = np.corrcoef(cyc, df['CA_Y'])[0,1]
    axes[0].plot(df['CA_Y'], color=color, lw=2, label=f'ρ={rho_val} (corr={corr:+.3f})')
    axes[1].plot(df['I_Y'], color=color, lw=2, label=f'ρ={rho_val}')
axes[0].set_title('CA/PIB (%)'); axes[1].set_title('Inversion/PIB (%)')
for ax in axes: ax.legend(); ax.set_xlabel('Periodo')
axes[0].axhline(y=0, color='gray', lw=0.5)
plt.suptitle('Efecto de la persistencia del shock', fontsize=14)
plt.tight_layout(); plt.show()
```

**Pregunta:** ¿Como cambia la ciclicidad de la CA con la persistencia? ¿Por que?

### 7.5 Ejercicio C: Efecto de $\alpha$ (intensidad de capital)

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 5))
for a, color in [(0.15,'#2ecc71'), (0.33,'#3498db'), (0.50,'#e74c3c')]:
    df = simular_economia(alpha=a, con_inversion=True, seed=42)
    cyc, _ = hpfilter(np.log(df['Y']), lamb=6.25)
    corr = np.corrcoef(cyc, df['CA_Y'])[0,1]
    axes[0].plot(df['CA_Y'], color=color, lw=2, label=f'α={a} (corr={corr:+.3f})')
    axes[1].plot(df['I_Y'], color=color, lw=2, label=f'α={a}')
axes[0].set_title('CA/PIB (%)'); axes[1].set_title('Inversion/PIB (%)')
for ax in axes: ax.legend(); ax.set_xlabel('Periodo')
plt.suptitle('Efecto de la intensidad de capital (α)', fontsize=14)
plt.tight_layout(); plt.show()
```

**Pregunta:** ¿En que pais es la CA mas contraciclica: uno de servicios (α bajo) o uno minero (α alto)?

### 7.6 Ejercicio D: Efecto de $r^*$ (tasa mundial)

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 5))
for r, color in [(0.02,'#2ecc71'), (0.04,'#3498db'), (0.08,'#e74c3c')]:
    df = simular_economia(r_star=r, con_inversion=True, seed=42)
    cyc, _ = hpfilter(np.log(df['Y']), lamb=6.25)
    corr = np.corrcoef(cyc, df['CA_Y'])[0,1]
    axes[0].plot(df['CA_Y'], color=color, lw=2, label=f'r*={r:.0%} (corr={corr:+.3f})')
    axes[1].plot(df['I_Y'], color=color, lw=2, label=f'r*={r:.0%}')
axes[0].set_title('CA/PIB (%)'); axes[1].set_title('Inversion/PIB (%)')
for ax in axes: ax.legend(); ax.set_xlabel('Periodo')
plt.suptitle('Efecto de la tasa de interes mundial', fontsize=14)
plt.tight_layout(); plt.show()
```

**Pregunta:** Cuando la Fed sube tasas, ¿que predice el modelo para los emergentes?

### 7.7 Tabla de estatica comparativa

Completen con sus resultados:

| Parametro | Cambio | Efecto sobre I | Efecto sobre CA | corr(CA,Y) | Intuicion |
|-----------|--------|---------------|----------------|------------|-----------|
| $\rho$ | ↑ | ¿? | ¿? | ¿? | Shock dura mas → ... |
| $\alpha$ | ↑ | ¿? | ¿? | ¿? | Capital importa mas → ... |
| $r^*$ | ↑ | ¿? | ¿? | ¿? | Endeudarse cuesta mas → ... |
| $\sigma_\varepsilon$ | ↑ | ¿? | ¿? | ¿? | Shocks mas grandes → ... |
| $\beta$ | ↑ | ¿? | ¿? | ¿? | Hogar mas paciente → ... |

### 7.8 Ejercicio Final: Calibrar un pais real

#### Paso 1: Calibracion "a ojo"

Elijan un pais y ajusten parametros hasta que las correlaciones simuladas se acerquen a los datos:

```python
# Ejemplo: calibrando Peru
peru_sim = simular_economia(
    alpha=0.40, beta=0.96, delta=0.08,
    r_star=0.05, rho=0.85, sigma_eps=0.03,
    con_inversion=True, seed=42
)
cyc, _ = hpfilter(np.log(peru_sim['Y']), lamb=6.25)
print(f"Modelo:  corr(CA,Y) = {np.corrcoef(cyc, peru_sim['CA_Y'])[0,1]:+.3f}")
print(f"Datos:   corr(CA,Y) = -0.059")
```

#### Paso 2: Calibracion con literatura

Busquen la **tabla de calibracion** del paper correspondiente a su pais. Solo necesitan leer esa seccion (tipicamente 1-2 paginas), no el paper completo.

**Papers recomendados por pais:**

| Pais | Paper | Donde encontrarlo |
|------|-------|-------------------|
| **Peru** | Castillo, Montoro & Tuesta (2013). "An Estimated DSGE Model with Partial Dollarization." *BCRP WP*. | Buscar en Google Scholar: "Castillo Montoro Tuesta dollarization BCRP" — PDF disponible en el sitio del BCRP |
| **Chile** | Medina & Soto (2007). "The Chilean Business Cycles Through the Lens of a Stochastic General Equilibrium Model." *BCCh WP No. 457*. | https://www.bcentral.cl → Publicaciones → Documentos de Trabajo |
| **EEUU** | King & Rebelo (1999). "Resuscitating Real Business Cycles." *Handbook of Macroeconomics*, Vol. 1B, Cap. 14. | Disponible libre en el sitio de Sergio Rebelo (Northwestern). Buscar "King Rebelo Resuscitating RBC PDF" |
| **Corea, Mexico, Argentina** | Neumeyer & Perri (2005). "Business Cycles in Emerging Economies: The Role of Interest Rates." *JME*, 35(1). | WP libre en sitio de Fabrizio Perri (Minneapolis Fed). Tabla 1: momentos empiricos; Tabla 2: calibracion por pais |
| **Peru, Argentina, Brasil** | Uribe & Yue (2006). "Country Spreads and Emerging Countries." *JIE*, 69(1). | NBER WP 10018, libre: https://www.nber.org/papers/w10018 — Tabla 2: estimaciones de $\rho$ y $\sigma$ de TFP por pais |
| **Argentina, Mexico** | Garcia-Cicco, Pancrazi & Uribe (2010). "Real Business Cycles in Emerging Countries?" *AER*, 100(5). | NBER WP 12629, libre. Tabla 3: calibracion detallada. Muestran que el RBC basico necesita fricciones financieras |
| **Turquia** | Fernandez & Gulan (2015). "Interest Rates, Leverage, and Business Cycles in Emerging Economies." *AEJ: Macro*, 7(3). | WP libre en SSRN. Incluye calibracion para Turquia y otros emergentes |
| **Alemania** | Born & Pfeifer (2014). "Policy Risk and the Business Cycle." *JME*, 68. | WP libre en SSRN. Calibracion para Alemania en contexto eurozona |
| **Japon** | Sugo & Ueda (2008). "Estimating a DSGE Model for Japan." *JJIE*, 22(4). | WP libre en sitio del Bank of Japan |

**Nota sobre conversion trimestral → anual:**

Si el paper reporta parametros trimestrales, conviertan:
- $\beta_{anual} = \beta_{trim}^4$
- $\delta_{anual} = 1 - (1-\delta_{trim})^4$
- $\rho_{anual} = \rho_{trim}^4$
- $\sigma_{anual} \approx \sigma_{trim} \times 2$

#### Entregable

1. **Tabla de parametros**: su calibracion vs la del paper
2. **Tabla de momentos**: datos empiricos vs modelo (a ojo) vs modelo (literatura)
3. **Discusion** (max 1 pagina): ¿que replica el modelo? ¿que no? ¿que fricciones faltan?

---

## Referencias

### Textos base
- Obstfeld, M. & Rogoff, K. (1996). *Foundations of International Macroeconomics*. MIT Press. Cap. 1-2.
- Hodrick, R. & Prescott, E. (1997). "Postwar U.S. Business Cycles: An Empirical Investigation." *JMCB*, 29(1), 1-16.
- Ravn, M. & Uhlig, H. (2002). "On Adjusting the HP Filter for the Frequency of Observations." *RES*, 84(2), 371-376.

### Hechos estilizados
- Feldstein, M. & Horioka, C. (1980). "Domestic Saving and International Capital Flows." *EJ*, 90(358), 314-329.
- Aguiar, M. & Gopinath, G. (2007). "Emerging Market Business Cycles: The Cycle Is the Trend." *JPE*, 115(1), 69-102.

### Calibraciones por pais
- King, R. & Rebelo, S. (1999). "Resuscitating Real Business Cycles." *Handbook of Macroeconomics*, 1B.
- Neumeyer, P. & Perri, F. (2005). "Business Cycles in Emerging Economies: The Role of Interest Rates." *JME*, 52(2), 345-380.
- Uribe, M. & Yue, V. (2006). "Country Spreads and Emerging Countries." *JIE*, 69(1), 6-36.
- Garcia-Cicco, J., Pancrazi, R. & Uribe, M. (2010). "Real Business Cycles in Emerging Countries?" *AER*, 100(5), 2510-2531.
- Castillo, P., Montoro, C. & Tuesta, V. (2013). "An Estimated DSGE Model with Partial Dollarization." *BCRP Working Paper*.
- Medina, J.P. & Soto, C. (2007). "Chilean Business Cycles Through the Lens of a SGEM." *BCCh WP* 457.
- Fernandez, A. & Gulan, A. (2015). "Interest Rates, Leverage, and Business Cycles in Emerging Economies." *AEJ: Macro*, 7(3), 153-188.
- Born, B. & Pfeifer, J. (2014). "Policy Risk and the Business Cycle." *JME*, 68, 68-85.
- Sugo, T. & Ueda, K. (2008). "Estimating a DSGE Model for Japan." *JJIE*, 22(4), 476-502.
