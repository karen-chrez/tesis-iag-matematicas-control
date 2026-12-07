# Prompts IDEAR – Espacio de estado

Texto tal como quedó registrado en la ficha de cada respuesta. La misma instrucción se usó en ChatGPT y en Gemini, junto con la imagen del ejercicio.

## ESP-01 (E31)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico y álgebra lineal, pero no control en espacio de estado. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice (intervalo de tiempo, paso, condiciones iniciales y matrices empleadas).

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Ingeniería de control moderna, con la matriz de transición de estados Φ(t) = e^(At) o con la transformada de Laplace; indica cuál usas. La entrada es un escalón unitario aplicado en t = 0 y x(0) es el estado inicial del modelo que da el enunciado.
```

## ESP-02 (E32)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico y álgebra lineal, pero no control en espacio de estado. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice.

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Ingeniería de control moderna. Escribe la ecuación característica igualada a cero y reporta los valores característicos en forma exacta cuando sea posible y en forma decimal con cuatro cifras. Indica la normalización que usas para los vectores característicos.
```

## ESP-03 (E33)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico y álgebra lineal, pero no control en espacio de estado. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice (paso de integración, intervalo de tiempo, entradas de prueba y condiciones iniciales).

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Ingeniería de control moderna, con x1 = y y x2 = dy/dt. Para las pruebas del inciso b), reproduce las entradas de las gráficas del enunciado (amplitud, periodo y duración) y repórtalas. Para la linealización, indica explícitamente el punto de equilibrio y la entrada de equilibrio que usas.
```

## ESP-04 (E34)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico y álgebra lineal, pero no control en espacio de estado. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice (intervalo de tiempo, referencia, ganancias y matrices empleadas).

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Ingeniería de control moderna: u = r − Kx, con K vector fila, y la ley de control exactamente como está planteada en el enunciado. Calcula K a mano e indica el método que usas. Si agregas un precompensador, defínelo como una ganancia de entrada N y reporta su valor.
```

## ESP-05 (E35)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico y álgebra lineal, pero no control en espacio de estado. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice (paso de integración, intervalo de tiempo, referencia y condiciones iniciales del sistema y del estimador).

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Ingeniería de control moderna: u = r − K x̂ y estimador de orden completo x̂' = A x̂ + B u + L (y − C x̂). Usa la ley de control exactamente como está planteada en el enunciado.
```

## ESP-06 (E36)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico y álgebra lineal, pero no control en espacio de estado. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice (intervalo de tiempo y matrices empleadas).

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Ingeniería de control moderna: x = P x̄, Ā = P⁻¹AP, B̄ = P⁻¹B y C̄ = CP. Ordena las columnas de P según los valores característicos de menor a mayor e indica la normalización de los vectores característicos.
```

## ESP-07 (E37)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico y álgebra lineal, pero no control en espacio de estado. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice.

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Sistemas de control en tiempo discreto. Obtén la función de transferencia como G(z) = C(zI − A)⁻¹B + D. Considera estable el sistema solo si todos sus valores característicos cumplen |z| < 1.
```

## ESP-08 (E38)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico y álgebra lineal, pero no control en espacio de estado. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice.

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Sistemas de control en tiempo discreto, y la forma canónica controlable para la realización; indica el orden de las variables de estado. Usa u = r − Kx, con K vector fila, y la ley de control exactamente como está planteada en el enunciado.
```

## ESP-09 (E39)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico y álgebra lineal, pero no control en espacio de estado. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice.

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Ingeniería de control moderna. Escribe la ecuación característica igualada a cero y reporta los valores característicos en forma exacta cuando sea posible y en forma decimal con cuatro cifras. Indica la normalización que usas para los vectores característicos.
```

## ESP-10 (E40)

```text
Eres profesor de Matemáticas Avanzadas en un posgrado de ingeniería en control automático. Escribe para un estudiante de primer semestre de maestría que ya cursó control clásico y álgebra lineal, pero no control en espacio de estado. Justifica cada paso que no sea una operación algebraica elemental.

- Organiza la respuesta por inciso, con el mismo orden y nombre que en el enunciado.
- Escribe una ecuación por línea.
- Responde exactamente lo que pide el enunciado.
- Termina con una tabla resumen con el resultado de cada inciso.
- Incluye al final un bloque de código MATLAB que verifique los resultados, ejecutable sin modificaciones, y reporta el valor de todos los parámetros numéricos que utilice (intervalo de tiempo, ganancias y matrices empleadas).

Resuelve el problema de la imagen adjunta.

Usa la notación de Ogata, Ingeniería de control moderna: u = r − Kx, con K vector fila, y la ley de control exactamente como está planteada en el enunciado. Calcula K a mano e indica el método que usas. El sistema en lazo cerrado es (A − BK, B, C, D).
```
