# Supervisión de una instancia EC2 con CloudWatch y SNS

Laboratorio guiado realizado durante mi formación en **AWS re/Start**. La documentación está redactada con mis palabras y se apoya en capturas de mi propia práctica.

**Objetivo:** crear una alarma de Amazon CloudWatch que avise por correo cuando la CPU de una instancia EC2 supera un umbral, provocar esa subida a propósito y comprobar que el aviso llega.

**Servicios:** Amazon CloudWatch, Amazon SNS y Amazon EC2 (con acceso por AWS Systems Manager Session Manager).

## Escenario

Un consumo de CPU anormalmente alto puede ser una señal de que alguien ha tomado el control de una instancia, por ejemplo con malware que minera criptomonedas. El laboratorio simula esa situación con una herramienta de prueba de estrés sobre una instancia llamada `Stress Test`, y el objetivo es enterarme por correo en cuanto ocurra.

## Cómo encaja cada pieza

```mermaid
flowchart LR
    A["Instancia Stress Test"] --> B["Métrica CPUUtilization<br/>CloudWatch"]
    B --> C["Alarma LabCPUUtilizationAlarm<br/>CPU mayor que 60 %"]
    C --> D["Tema SNS MyCwAlarm"]
    D --> E["Correo electrónico"]
```

## Pasos

### 1. Preparar el aviso con SNS
Creé un tema de tipo **Standard** llamado `MyCwAlarm`. Un tema es el canal por el que SNS reparte los mensajes a quien esté suscrito.

![Formulario de creación del tema con tipo Standard](01-crear-tema.png)

![Tema MyCwAlarm creado, con su suscripción confirmada](02-tema-creado.png)

Añadí una suscripción por correo electrónico. Mientras no se confirma, el estado es "Pending confirmation" y no llega ningún aviso: hay que abrir el correo de AWS y pulsar el enlace de confirmación.

![Página de confirmación de la suscripción](03-suscripcion-confirmada.png)

Después, la suscripción aparece como **Confirmed**.

![Lista de suscripciones con estado Confirmed](04-suscripciones.png)

### 2. Mirar las métricas de la instancia
EC2 publica métricas de cada instancia en CloudWatch. Entré en las métricas por instancia y seleccioné `CPUUtilization` de `Stress Test`. Con la instancia en reposo, el uso de CPU estaba muy por debajo del 10 %.

![Métricas de EC2 por instancia](05-metricas-ec2.png)

![CPUUtilization de la instancia Stress Test](06-metrica-cpu.png)

### 3. Crear la alarma
Configuré la alarma sobre esa métrica: estadística **Average**, periodo de **1 minuto** y umbral estático **mayor que 60**. La línea roja del gráfico marca el umbral.

![Condiciones de la alarma](07-alarma-condiciones.png)

Como acción, cuando la alarma pase al estado **In alarm** enviará una notificación al tema `MyCwAlarm`.

![Acción de la alarma: notificar al tema SNS](08-alarma-acciones.png)

Le puse nombre (`LabCPUUtilizationAlarm`) y una descripción que explica qué vigila.

![Nombre y descripción de la alarma](09-alarma-detalles.png)

Al crearla, el estado inicial fue "Insufficient data": todavía no había datos suficientes para evaluar la condición.

![Alarma recién creada en estado Insufficient data](10-alarma-creada.png)

### 4. Provocar la subida de CPU
Me conecté a la instancia con Session Manager y lancé la herramienta de estrés con diez procesos durante 400 segundos:

```bash
sudo stress --cpu 10 -v --timeout 400s
```

![Prueba de estrés en marcha](11-prueba-estres.png)

En un segundo terminal ejecuté `top` para ver el consumo en directo. La CPU estaba al 100 % en procesos de usuario y los diez procesos `stress` se repartían la CPU disponible, con un 10 % cada uno aproximadamente.

![top mostrando la CPU al 100 %](12-top.png)

### 5. Ver cómo salta la alarma
Tras unos minutos, la alarma pasó a **In alarm**. El gráfico muestra la métrica cruzando la línea del 60 %.

![Alarma en estado In alarm](13-alarma-en-alarma.png)

Pocos minutos después de que la métrica registrara el pico, llegó el correo de aviso. Indica el nombre de la alarma, el cambio de estado de OK a ALARM y el valor que superó el umbral: casi un 99,6 % de CPU.

![Correo de aviso de la alarma](14-correo-alarma.png)

### 6. Comprobar que vuelve a la normalidad
Cuando terminó la prueba de estrés, la CPU bajó y la alarma regresó a **OK**.

![Alarma de nuevo en estado OK](15-alarma-ok.png)

### 7. Crear un panel
Por último, creé un panel de CloudWatch llamado `LabEC2Dashboard`.

![Creación del panel](16-panel-nuevo.png)

Le añadí un gráfico de líneas con la métrica `CPUUtilization` de la instancia.

![Selección de la métrica para el gráfico](17-grafica-panel.png)

El resultado es una vista rápida donde se ve el pico de CPU de la prueba.

![Panel con el gráfico de CPU](18-panel-final.png)

En las capturas he tapado el identificador de cuenta, los ARN, mi dirección de correo y el identificador de sesión, que incluye mi nombre de usuario.

## Qué aprendí

- Una alarma de CloudWatch pasa por tres estados: `Insufficient data`, `OK` e `In alarm`. Al crearla empieza sin datos suficientes.
- CloudWatch detecta y SNS entrega: sin una suscripción confirmada, el aviso no llega a nadie.
- La alarma solo dice que algo va mal, no por qué. El siguiente paso es entrar en la instancia y mirar qué procesos consumen la CPU, como hice con `top`.
- El periodo, la estadística y el número de datos que deben superar el umbral deciden la sensibilidad de la alarma.
- Un panel resume las métricas importantes en una sola pantalla.

## Mejoras posibles

- Exigir varios datos seguidos por encima del umbral, por ejemplo 3 de 5, para evitar falsas alarmas por picos breves.
- Avisar también cuando la alarma vuelve a OK, para saber que el problema ha terminado.
- Vigilar más indicadores, como el estado de la instancia o el tráfico de red. La memoria y el disco requieren instalar el agente de CloudWatch, porque EC2 no los envía por defecto.
- Suscribir a más de una persona, o enviar los avisos a un canal de chat del equipo, en lugar de a un solo correo.
- Si el aumento de CPU no tiene una causa conocida, tratarlo como un posible incidente de seguridad y revisar los procesos y los registros.
