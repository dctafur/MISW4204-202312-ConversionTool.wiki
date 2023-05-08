### Arquitectura de la aplicación migrada

#### Modelo de dominio

![domain_model drawio](https://user-images.githubusercontent.com/111289423/233880799-22b150c4-610c-43f1-a2e8-62f07d42e5d9.png)

#### Modelo de despliegue

![deployment_model drawio](https://user-images.githubusercontent.com/111289423/236689537-f2ad816f-477a-4cc5-82d3-cd8ae9f11b4d.png)

Consideraciones
Escalabilidad horizontal: A medida que aumenta el tráfico, se deben agregar instancias de máquinas virtuales adicionales para distribuir la carga y mantener un rendimiento óptimo. Para lograr esto, se puede utilizar un balanceador de carga que distribuya el tráfico de manera uniforme entre las instancias.

Escalabilidad vertical: Si el rendimiento de una instancia se ve afectado por la cantidad de tráfico, es posible que necesite aumentar la capacidad de la instancia. GCP permite agregar recursos adicionales, como CPU y memoria, a las instancias de máquinas virtuales existentes para mejorar su rendimiento.

Selección de tipo de instancia: Es importante seleccionar el tipo de instancia de máquina virtual que mejor se adapte a las necesidades de la aplicación. Por ejemplo, es posible que se requieran instancias de alta CPU o alta memoria según los requisitos de la aplicación.

Zonas y regiones: Es importante elegir la región y la zona correctas para alojar las instancias de máquinas virtuales. Esto puede afectar el rendimiento de la aplicación y la latencia para los usuarios finales.

Monitoreo y automatización: Es necesario monitorear el rendimiento de la aplicación y las instancias de máquinas virtuales para garantizar que se estén utilizando de manera eficiente y se cumplan los requisitos de rendimiento. Además, se pueden utilizar herramientas de automatización para escalar automáticamente la infraestructura en función de las demandas del tráfico.