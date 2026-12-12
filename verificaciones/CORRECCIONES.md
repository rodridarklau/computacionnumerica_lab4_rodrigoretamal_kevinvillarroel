# Correcciones del anexo de verificaciones manuscritas

**Laboratorio 4 de Computación Numérica · Sección 2**  
**Integrantes:** Rodrigo Retamal y Kevin Villarroel

Este documento complementa el [PDF manuscrito original](verificaciones_manuales_rodrigo_kevin.pdf) y su [tabla comparativa](README.md). Se conserva el PDF original sin modificaciones. Las páginas indicadas corresponden a la numeración del PDF, incluida su portada. Las correcciones se refieren a los pasos y rótulos observados; no modifican los resultados correctos del [informe digital](../informe.md) ni del código.

## 1. P1.4 — Unidad de precipitación y error (página 2)

La estimación de 82,91 debe expresarse en milímetros, no en metros. Con el dato recuperado y la estimación de Newton:

```math
\begin{aligned}
P_{\mathrm{real}}(48)&=82.4000\ \mathrm{mm},\\
P_{\mathrm{estimado}}(48)&=82.9100\ \mathrm{mm},\\
E_{\mathrm{real}}&=82.4000-82.9100=-0.5100\ \mathrm{mm},\\
|E_{\mathrm{real}}|&=0.5100\ \mathrm{mm},\\
E_{\mathrm{rel}}&=\frac{0.5100}{82.4000}\times100=0.6189\%.
\end{aligned}
```

La estimación adicional de P1.3 es +0.5000 mm: su magnitud se aproxima a la del error real, pero su signo es contrario. El comportamiento de la lluvia acumulada no garantiza la suavidad de orden elevado requerida para interpretar el término de error como una predicción fiable.

Referencia: [P1.4](../informe.md#p14-comparación-con-el-respaldo) y [tabla de estimación](../results/tablas/p1_estimacion.csv).

## 2. P2.1 — Combinación de filas de Vandermonde (página 3)

La combinación correcta es $F_4-3F_3+3F_2-F_1$. En el manuscrito aparece una multiplicación adicional por 3 en el término de $Q(2)$ y el numerador se anota como −1974.85. El desarrollo corregido, usando los caudales del enunciado, es:

```math
\begin{aligned}
6a_3&=Q(3)-3Q(2)+3Q(1)-Q(0)\\
&=5210.9500-3(5481.7700)+3(3442.5000)-1072.9900\\
&=-1979.8500,\\
a_3&=\frac{-1979.8500}{6}=-329.9750.
\end{aligned}
```

La combinación numérica de caudales está en m³/s; el coeficiente cúbico tiene unidades (m³/s)/día³, pues la separación de los nodos es de un día. El coeficiente final del manuscrito ya coincide con el correcto; la corrección afecta al paso intermedio.

Referencia: [coeficientes](../results/tablas/p2_coeficientes.csv) y [sistema triangular](../results/tablas/p2_vandermonde_triangular.csv).

## 3. P4.3 — Unidad de Simpson 3/8 (página 4)

Para el primer bloque de tres días, con $h=86400$ s:

```math
\begin{aligned}
V_{[0,3]}&=\frac{3(86400)}{8}[1072.99+3(3442.50)+3(5481.77)+5210.95]\\
&=1071038700.0000\ \mathrm{m^3}\\
&=1071.0387\ \text{millones de }\mathrm{m^3}.
\end{aligned}
```

Se utiliza la abreviatura **Mm³** con el significado de millones de m³ definido por el enunciado. La unidad de la cifra 1071.0387 debe escribirse como Mm³ (millones de m³), no como «M³». Se trata solo del primer bloque; el total de los cuatro bloques es 2666.2148 Mm³.

Referencia: [tabla Simpson 3/8](../results/tablas/p4_simpson_38.csv).

## 4. P4.5 — Unidad del volumen basal y exceso (página 4)

```math
\begin{aligned}
V_b&=268.15\ \mathrm{m^3/s}\times12\times86400\ \mathrm{s}\\
&=278017920.0000\ \mathrm{m^3}\\
&=278.0179\ \text{millones de }\mathrm{m^3},\\
V_{\mathrm{exceso}}&=2666.1292-278.0179=2388.1113\ \mathrm{Mm^3},\\
\text{Porcentaje}&=\frac{2388.1113}{1544.0000}\times100=154.6704\%.
\end{aligned}
```

El volumen basal de 278.0179 se expresa en Mm³, no en m³. El resultado del exceso y el porcentaje del manuscrito son coherentes con la unidad corregida.

Referencia: [tabla de exceso](../results/tablas/p4_exceso.csv).

## 5. P5.3 — Teorema Fundamental del Cálculo (página 5)

El signo integral no debe permanecer después de evaluar la antiderivada. Si la acumulación es absolutamente continua e $i(t)=P'(t)$ donde existe la derivada:

```math
\int_0^{96\ \mathrm h} i(t)\,dt
=\int_0^{96\ \mathrm h} P'(t)\,dt
=P(96)-P(0)
=155.8000-0.0000
=155.8000\ \mathrm{mm}.
```

En P3 se aproxima la intensidad de lluvia en mm/h mediante diferencias centrales. Integrar la intensidad respecto del tiempo en horas recupera una lámina en mm. En P4 se integra el caudal en m³/s respecto del tiempo en segundos y se obtiene un volumen en m³.

## Alcance de las correcciones

El manuscrito original contiene verificaciones representativas y desarrollos parciales; este complemento aclara las discrepancias identificadas, pero no convierte el anexo en una resolución manual completa de los 21 incisos.

**Asistencia de IA:** ChatGPT (GPT-6.2) apoyó el cotejo del manuscrito y la redacción de esta nota. Las operaciones se contrastaron con los datos del enunciado, las tablas de resultados y el informe. Este complemento corresponde a una revisión asistida y no a una nueva comprobación manuscrita personal.
