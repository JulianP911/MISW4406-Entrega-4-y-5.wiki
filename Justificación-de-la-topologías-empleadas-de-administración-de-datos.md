Para la arquitectura desarrolla para el proyecto se decidió emplear un topología de administración de datos tipo **descentralizada**, es decir, que cada microservicio definido: **modelosIA, validador_anonimizador, anonimizador y gestor_archivos** tiene su propia base de datos permitiendo varios aspectos relevantes que se explicarán seguidamente:

* **Independencia y Escalabilidad**: Cada microservicio tiene la capacidad de gestionar su propia base de datos lo que permite escalar cada componente de forma independiente según la carga de trabajo que este experimentado sin la necesidad de depender de otro microservicio.

* **Aislamiento de Fallos y Mantenimiento**: Al experimentar una problema en la base de datos de un microservicio este no afecta a los demás dado el aislamiento que tiene, garantizando un mayor grado de disponibilidad y resiliencia del sistema.

* **Optimización del Modelo de Datos**: Cada microservicio tiene la capacidad de almacenar los datos en un esquema optimizado para sus necesidades específicas definidas.

* **Menor Acoplamiento y Mayor Autonomía**: Minimiza las dependencias en consultas transaccionales distribuidas, promoviendo un diseño más modular y mantenible a lo largo de tiempo.

A continuación, se adjunta una imagen de referencia de como está implementada la topología de administración de datos en SaludTech:

<img width="957" alt="Screenshot 2025-03-02 at 10 50 15 AM" src="https://github.com/user-attachments/assets/ac7eb051-8249-4190-aaf9-55390e0bddca" />
