El patrón de Sagas utilizado fue el de orquestación, ya que el flujo de procesamiento de imágenes sigue una secuencia bien definida de pasos:

1. Cargar imagen
1. Anonimizar imagen
1. Validar anonimización
1. Crear DataFrame

La saga recibe un evento o comando inicial que desencadena el flujo. Cada paso se ejecuta de manera secuencial, y una vez que un paso se completa con éxito, la saga dispara el siguiente comando. Este mecanismo asegura que el procesamiento de la imagen se lleve a cabo de manera ordenada y controlada.Este comportamiento se maneja desde el archivo de [saga_procesamiento_imagenes](https://github.com/JulianP911/MISW4406-Entrega-4-y-5/blob/main/src/saludTech/modulos/sagas/aplicacion/coordinadores/saga_procesamiento_imagenes.py)

El patrón de orquestación es adecuado para este caso porque proporciona un alto grado de control sobre la secuencia de operaciones. Al centralizar la lógica en un orquestador, se puede manejar explícitamente la coordinación de cada paso, asegurando que el sistema mantenga la consistencia y responda de manera predecible ante fallos.

En caso de que un comando falle en algún punto del flujo, la saga dispara automáticamente la compensación correspondiente para revertir los efectos de los pasos previos. Esto significa que cada acción tiene una operación de deshacer asociada, lo que permite que el sistema vuelva a un estado consistente sin dejar procesos incompletos ni datos en un estado incorrecto. Este enfoque reduce la posibilidad de inconsistencias y mejora la resiliencia del sistema ante errores en el procesamiento de imágenes.


Las transacciones utilizadas, conformadas por comando, evento, error y compensación, fueron las siguientes:  

```python
Transaccion(
    index=1,
    comando=CargarImagenMedica,
    evento=ArchivoPublicado,
    error=ArchivoPublicacionFallidaGestorArchivos,
    compensacion=EliminarImagenMedica,
),
Transaccion(
    index=2,
    comando=ComandoAnonimizarImagen,
    evento=ImagenAnonimizada,
    error=ImagenAnonimizacionFallida,
    compensacion=DeshacerAnonimizacionImagenMedica,
),
Transaccion(
    index=3,
    comando=ValidarAnonimizacionImagenMedica,
    evento=ImagenAnonimizadaValidada,
    error=ImagenAnonimizadaValidacionFallida,
    compensacion=DeshacerValidacionAnonimizacionImagenMedica,
)
