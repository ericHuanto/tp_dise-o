# Despliegue
Todo corre en una VM Ubuntu de Azure con Docker Compose. Desde Internet solo se expone el BFF por el puerto 80 y SSH por el 22.

- **BFF:** recibe HTTP, renderiza las vistas y llama por gRPC a Donaciones y Logística. Mapea el 8080 interno al 80 de la VM.
- **Donaciones y Logística:** servidores gRPC sin puertos publicados; Logística también consulta a Donaciones por gRPC.
- **MySQL:** un esquema por servicio (los tres, incluido el BFF, entran por JDBC con su propio usuario). Solo escucha en 127.0.0.1, por eso un cliente SQL llegaría solo mediante un túnel SSH.
- **Jobs:** contenedores descartables que el `cron` del host lanza con `docker compose run --rm`.
- **Externos:** los GPS publican en el broker MQTT público; Donaciones envía las notificaciones por correo, SMS y WhatsApp.
# Diagrama de Despliegue

![Diagrama de despliegue](diagramas/despliegue/diagrama_de_despliegue_bff_vFinal.png)

## 🤔 ¿Por qué una única VM?
A pesar de las limitaciones que implica desplegar todo en una única VM, optamos por esta alternativa principalmente por dos razones. En primer lugar, dado el alcance del trabajo y la baja carga esperada, no se justificaba distribuir los servicios en varios nodos. En segundo lugar, simplifica considerablemente la operación: un único script de despliegue, un único crontab para los jobs y un solo lugar donde revisar los logs, además de un menor costo en Azure.

Concentrar todo en una VM nos permitió ganar simplicidad sin resignar del todo lo que habríamos aprendido con un despliegue distribuido, ya que igualmente mantuvimos la separación entre componentes. Cada servicio corre en su propio contenedor, se comunican a través de una red interna de Docker y desde el exterior solo se expone el BFF. Como las direcciones de los servicios se configuran por variables de entorno, migrar a varias VMs no requeriría cambios en el código.
