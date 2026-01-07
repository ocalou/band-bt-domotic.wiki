## Nodo Light Sensor

Se inició mosquitto con el fichero de configuración especificado

<img width="1038" alt="imagen" src="https://github.com/user-attachments/assets/4333aef6-e796-4a03-9fbe-edc5618c9589" />

Se inició node-red en el cloudlet (en el portátil).

<img width="1048" alt="imagen" src="https://github.com/user-attachments/assets/2410a3c2-e35c-4252-9bf3-6fb801d51a50" />

Configuramos el código para que, en vez de usar `test.mosquitto.org`, utilice la IP del Cloudlet/portátil.

<img width="564" alt="imagen" src="https://github.com/user-attachments/assets/af23df06-13f1-4e70-bc86-5cb33ed63315" />

<img width="417" alt="imagen" src="https://github.com/user-attachments/assets/47e812e5-6516-40e6-867f-7d6b78b26768" />

Vemos que los datos se mandan correctamente desde el ESP32.

<img width="794" alt="imagen" src="https://github.com/user-attachments/assets/1ec45887-8043-4c13-8fc0-9316f260b7cb" />


## Nodo humedad del suelo
Al igual que en el Nodo Light Sensor, se inició mosquitto con el fichero de configuración especificado y se inició node-red en el portátil.

A continuación, se estableció la configuración necesaria en el código para que se utilizase la IP del Cloudlet/portátil.
<img width="600" height="140" alt="imagen" src="https://github.com/user-attachments/assets/5e022267-cf0e-4664-9232-4cbb6b8510d0" />

<img width="600" alt="imagen" src="https://github.com/user-attachments/assets/416bd9ba-9a14-4eb4-b2a7-a7cb1366897e" />

Comprobamos que las lecturas de humedad en el suelo se mandan correctamente desde el ESP32.

Comprobación de que se reciben las lecturas de los valores de humedad en el suelo en node-red.
<img width="700" height="350" alt="imagen" src="https://github.com/user-attachments/assets/ae4e3ba5-37d4-4684-94d3-200a4fd9aa2e" />

