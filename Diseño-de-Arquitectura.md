## Diagrama
<img src="https://github.com/user-attachments/assets/4a2c7b7d-4cbf-4b1b-b0fb-38ffd2b74da7" alt="drawing" width="700"/>

## Descripción

Tenemos una arquitectura cloud, donde conectamos una capa de sensores y el exterior (cloud) a través de un gateway. La capa inferior está compuesta de sensores y actuadores que interactúan entre sí. Los wearables interactuarán a través de Bluetooth con los sensores para realizar ciertas acciones, bien de forma manual o bien de forma automática según el caso de uso. Estos sensores mandarán información al cloud a través del gateway, que en este caso será una Raspberry conectada directamente a internet. Además, el sistema realizará peticiones a la API del servicio de buses de A Coruña para integrar esta información con los dispositivos. Por último, los dispositivos remotos podrán comunicarse con los sensores y actuadores a través de un smartphone para, por ejemplo, abrir una puerta de forma remota.