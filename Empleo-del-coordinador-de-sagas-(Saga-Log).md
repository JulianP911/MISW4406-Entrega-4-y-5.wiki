Contar con un coordinador de sagas que implemente un registro detallado estilo Saga Log es fundamental para garantizar la trazabilidad, consistencia y recuperación de fallos en procesos distribuidos. En arquitecturas basadas en microservicios, donde múltiples transacciones deben ejecutarse en secuencia para completar un flujo de negocio, el coordinador supervisa cada paso, registrando su estado y facilitando la detección y compensación de errores. Un Saga Log permite auditar el historial de cada transacción, agilizar la depuración de fallos y asegurar que, incluso en caso de fallos parciales, el sistema pueda restaurarse a un estado consistente sin comprometer la integridad de los datos. Es por esto que dentro de la arquitectura elaborada integramos este funcionalidad definiendo lo siguiente:

1. Definición del dto **SagaLog** para el almacenamiento de la trazabilidad de cada transacción con sus atributos relacionados de auditoría:

![image](https://github.com/user-attachments/assets/55170904-9e29-49a6-9707-5b00829a16c1)

2. Definición del repositorio **SagaLogSQLRepositorio** para guardar estado y obtener el estado:

![image](https://github.com/user-attachments/assets/eadf3c58-f45c-42fd-b503-132942cef606)

3. Consumo de las funcionalidades dentro del coordinador de sagas para el manejo de auditoria de transacciones:

![image](https://github.com/user-attachments/assets/c7fe7b20-cd66-42db-9440-18c51f79059c)

