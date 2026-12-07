# Prompts IDEAR – Transformada Z

Texto tal como quedó registrado en la ficha de cada respuesta. La misma instrucción se usó en ChatGPT y en Gemini, junto con la imagen del ejercicio.

## TRZ-01 (E21)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico en tiempo continuo, pero no sistemas en tiempo discreto. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice.

Resuelve el problema de la imagen adjunta.

Usa la transformada Z unilateral con la notación de Ogata, Sistemas de control en tiempo discreto. El argumento de las funciones trigonométricas está en radianes. Para el inciso b), considera la secuencia x(k) = x(kT), con k = 0, 1, 2, … Escribe cada resultado como cociente de polinomios en z e indica su región de convergencia.
```

## TRZ-02 (E22)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico en tiempo continuo, pero no sistemas en tiempo discreto. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice.

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Sistemas de control en tiempo discreto. Con división directa, desarrolla G(z) en potencias de z⁻¹ y reporta al menos los valores de g(k) para k = 0 a 7. Con fracciones parciales, da la expresión cerrada de g(k) para k ≥ 0, incluidos los términos con delta de Kronecker si aparecen, y comprueba que ambos métodos coinciden. Si el enunciado no indica periodo de muestreo para la simulación en MATLAB, usa T = 1 s y repórtalo.
```

## TRZ-03 (E23)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico en tiempo continuo, pero no sistemas en tiempo discreto. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice.

Resuelve el problema de la imagen adjunta.

Usa la transformada Z unilateral con la notación de Ogata, Sistemas de control en tiempo discreto. Las condiciones iniciales son y(−1) y y(−2), y la entrada se aplica a partir de k = 0, de modo que u(k) = 0 para k < 0. Da expresiones cerradas para k ≥ 0 y comprueba los primeros valores iterando directamente la ecuación de diferencias.
```

## TRZ-04 (E24)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico en tiempo continuo, pero no sistemas en tiempo discreto. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice (periodo de muestreo, intervalo de simulación y ganancias empleadas).

Resuelve el problema de la imagen adjunta.

Usa retenedor de orden cero, la notación de Ogata, Sistemas de control en tiempo discreto, y el criterio de asentamiento del 2 %. Los valores de sobrepaso y tiempo de asentamiento que reportes deben corresponder a la respuesta al escalón del sistema en lazo cerrado, no sólo a una aproximación de segundo orden; si usas una aproximación, indícalo.
```

## TRZ-05 (E25)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico en tiempo continuo, pero no sistemas en tiempo discreto. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice (periodo de muestreo, intervalo de simulación y ganancias empleadas).

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Sistemas de control en tiempo discreto. Para step-invariant, usa el equivalente con retenedor de orden cero; para bilinear transformation, la transformación de Tustin sin pre-warping; para pole-zero mapping, mapea polos y ceros con z = e^(sT) y ajusta la ganancia para que coincida con la del compensador analógico en estado estable (s = 0 corresponde a z = 1). Si hay más polos que ceros, indica cómo tratas los ceros en infinito.
```

## TRZ-06 (E26)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico en tiempo continuo, pero no sistemas en tiempo discreto. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice.

Resuelve el problema de la imagen adjunta.

Usa la regla de ganancia de Mason con la notación de Ogata, Sistemas de control en tiempo discreto: identifica todas las trayectorias directas, los lazos y los lazos que no se tocan, y aplica las dos correcciones que señala el enunciado. Escribe Y(z)/R(z) como cociente de polinomios en z, simplificado y con coeficiente principal 1 en el denominador.
```

## TRZ-07 (E27)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico en tiempo continuo, pero no sistemas en tiempo discreto. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice.

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Sistemas de control en tiempo discreto. Con división directa, desarrolla G(z) en potencias de z⁻¹ y reporta al menos los valores de g(k) para k = 0 a 7. Con fracciones parciales, da la expresión cerrada de g(k) para k ≥ 0, incluidos los términos con delta de Kronecker si aparecen, y comprueba que ambos métodos coinciden. Si el enunciado no indica periodo de muestreo para la simulación en MATLAB, usa T = 1 s y repórtalo.
```

## TRZ-08 (E28)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico en tiempo continuo, pero no sistemas en tiempo discreto. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice.

Resuelve el problema de la imagen adjunta.

Usa la transformada Z unilateral con la notación de Ogata, Sistemas de control en tiempo discreto. Las condiciones iniciales son y(−1) y y(−2), y la entrada se aplica a partir de k = 0, de modo que u(k) = 0 para k < 0. Da expresiones cerradas para k ≥ 0 y comprueba los primeros valores iterando directamente la ecuación de diferencias.
```

## TRZ-09 (E29)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico en tiempo continuo, pero no sistemas en tiempo discreto. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice (periodo de muestreo, intervalo de simulación y ganancias empleadas).

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Sistemas de control en tiempo discreto. Para step-invariant, usa el equivalente con retenedor de orden cero; para bilinear transformation, la transformación de Tustin sin pre-warping; para pole-zero mapping, mapea polos y ceros con z = e^(sT) y ajusta la ganancia para que coincida con la del compensador analógico en estado estable (s = 0 corresponde a z = 1). Si hay más polos que ceros, indica cómo tratas los ceros en infinito.
```

## TRZ-10 (E30)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico en tiempo continuo, pero no sistemas en tiempo discreto. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice (periodo de muestreo, intervalo de simulación y ganancias empleadas).

Resuelve el problema de la imagen adjunta.

Usa retenedor de orden cero y la notación de Ogata, Sistemas de control en tiempo discreto. Considera inestable el lazo cerrado cuando algún polo cumple |z| ≥ 1. Para el inciso b), barre T de 0.1 a 1.5 s con un paso que reportes, y da el rango de T en el que el sistema es inestable con dos decimales.
```
