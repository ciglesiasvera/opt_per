# Optimización y Performance
# Ejercicio práctico para aplicar los conceptos aprendidos.

Ejercicio: Optimizar una función de procesamiento de datos

Verificación: 

1. ¿Cuándo deberías optimizar performance? 

Respuesta:

Debes optimizar performance cuando el código ya funciona correctamente y se ha identificado, 
mediante medición, que el tiempo de ejecución o el uso de recursos es un problema real 
(por ejemplo, lentitud perceptible, alto consumo de CPU o impacto en la experiencia del usuario).

En otras palabras:
    - primero que funcione
    - luego que sea claro
    - recién después, que sea rápido


2. ¿Qué trade-offs considerar entre velocidad y complejidad?

Respuesta:

El principal trade-off es que optimizar performance puede aumentar la complejidad del código, 
reduciendo su legibilidad y mantenibilidad. Un código más rápido pero difícil de entender 
puede generar errores, dificultar cambios futuros y aumentar el costo de mantenimiento.

Regla práctica:
    - si la mejora es marginal → no vale la pena
    - si el impacto es significativo → justifica la complejidad
