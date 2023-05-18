### Arquitectura de la aplicación migrada

#### Modelo de dominio

![domain_model drawio](https://user-images.githubusercontent.com/111289423/233880799-22b150c4-610c-43f1-a2e8-62f07d42e5d9.png)

#### Modelo de despliegue

![deployment_diagram drawio](https://github.com/dctafur/MISW4204-202312-ConversionTool/assets/111289423/55af00e7-8e28-4add-9306-bd0fc2cd7229)

### Consideraciones

* **Arquitectura basada en contenedores:** Google Cloud Run se basa en contenedores Docker. Esto significa que para realizar la migración de la aplicación a una plataforma como servicio fue necesario empaquetar los componentes de la aplicación en un contenedor Docker antes de implementarla en Cloud Run.

* **Escalabilidad automática:** Cloud Run ofrece una capacidad de escalamiento automático según la demanda de tráfico. Fue necesario garantizar que la aplicación sea compatible con la escalabilidad horizontal, es decir, que pueda manejar múltiples instancias en ejecución simultáneamente. También, dado que las instancias pueden detenerse automáticamente cuando no hay tráfico, la aplicación puede manejar estas interrupciones.

* **Tiempo de inicio:** Al utilizar Cloud Run, la aplicación se inicia en cada solicitud. Esto puede tener un impacto en el tiempo de respuesta inicial de la aplicación, especialmente si se tienen dependencias pesadas o necesita tiempo para inicializarse. Es por esto que la aplicación fue optimizada para reducir el tiempo de inicio tanto como sea posible.

* **Límites y cuotas:** Google Cloud Run tiene límites y cuotas en varios recursos, como la cantidad máxima de solicitudes concurrentes, el tiempo máximo de ejecución y la cantidad de memoria asignada a cada instancia.

* **Integración con otros servicios de Google Cloud:** Cloud Run se integra con otros servicios de Google Cloud, como Cloud Logging, Cloud Monitoring y Cloud Pub/Sub. En este caso se aprovecharon estas integraciones para obtener registros y métricas de la aplicación, y para permitir una comunicación eficiente con otros servicios definidos en la arquitectura.

* **Costos:** Como con cualquier servicio en la nube, es importante tener en cuenta los costos asociados con el uso de Google Cloud Run. Los costos se basan en la cantidad de tiempo de CPU y memoria utilizados, así como en la cantidad de solicitudes realizadas.

* **Seguridad:** Al implementar aplicaciones en la nube, es fundamental considerar las mejores prácticas de seguridad. Durante esta migración fue primordial proteger adecuadamente los contenedores Docker, así como**** aplicar políticas de acceso y autenticación adecuadas, y seguir las recomendaciones de seguridad de Google Cloud.