### Refinamiento diagrama TO-BE - SaludTech

Basándose en los resultados y conclusiones del experimento, el diagrama TO-BE de SaludTech fue refinado para incorporar comandos de compensación en cada transacción, garantizando la capacidad de recuperación ante fallos a lo largo de todo el proceso core. Además, se estableció un mecanismo robusto de auditoría de transacciones, permitiendo un seguimiento detallado del flujo de operaciones, diferenciando entre transacciones exitosas, fallidas y en compensación. Esta mejora no solo optimiza la trazabilidad y consistencia del sistema, sino que también fortalece la resiliencia y confiabilidad de la arquitectura frente a escenarios de error. A continuación, se presenta el diagrama TO-BE:

![EventStorming - TO-BE - SaludTech](https://github.com/user-attachments/assets/66b2dad6-1807-4083-8b88-7e4bdd2a48a8)

### Puntos de vista - SaludTech

A partir de los resultados y conclusiones del experimento, los puntos de vista de C&C y módulos fueron refinados para integrar el manejo de sagas y el patrón BFF (Backend for Frontend), asegurando que la arquitectura refleje con precisión las soluciones implementadas. Esta actualización responde a la necesidad de cumplir con los escenarios de calidad definidos, específicamente en términos de escalabilidad, disponibilidad y configurabilidad. Asimismo, se decidió eliminar el componente de seguridad y cumplimiento, dado que su alcance no era relevante dentro del scope trabajado, permitiendo así una mayor claridad y alineación con los objetivos del diseño arquitectónico.

A continuación, se presenta el punto de vista C&C:

![Punto de vista - C C](https://github.com/user-attachments/assets/41916314-d5b5-4529-9667-b24bc5a1ceb3)

A continuación, se presenta el punto de vista Módulos:

![Punto de vista - Modulos](https://github.com/user-attachments/assets/b2d65b3a-db77-44d9-a2b9-19e14cb9c2ab)
