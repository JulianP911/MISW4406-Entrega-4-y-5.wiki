 A continuación, se presenta un tabla con la información de los tipos de eventos/comandos empleados con su uso/justificación para la comunicación entre los microservicios desarrollados:

|Microservicio|Comando de dominio|Comando de Integración|Uso|
|-------------|------------------|----------------------|--|
|Gestor de archivos|ArchivoPublicadoDominio|ArchivoPublicadoIntegracion|Comandos para la persistencia de la imagen médica y enviar comando al anonimizador.|
|Anonimizador|ImagenAnonimizadaDominio|ImagenAnonimizadaIntegracion|Comandos usados para persistir la acción sobre la imagen médica y notificar al validador que ya se hizo el anonimizado.|
|Validador de anonimizado|ImagenValidadaDominio|ImagenValidadaIntegracion|Comandos usados para persistir si ya fue validado una imagen médica y colocar a disposición la imagen para los modelos de IA.|
|Modelos IA|CrearDataframeDominio|CrearDataframeIntegracion|Comandos usados para persistir el dataframe de la imagen médica y enviar el dataframe al gestor de historias clínicas.|