Dividimos el diagrama en tres capas. 

La capa inferior representa la generación de los datos, que se realiza en este caso con nodos INJECT que mandan la información a nodos MQTT OUT. Estos nodos están configurados para que la información vaya al topic de un broker público.

La capa intermedia representa la recepción y muestra de los datos. Se utilizan los nodos MQTT IN para obtener las lecturas publicados por los nodos MQTT OUT. Los nodos DASHBOARD permiten visualizar la información a través de gráficas.

La capa superior muestra la consulta a la API de OpenWeatherMap a través de un nodo INJECT. La lectura de este resultado se manda a un nodo DASHBOARD.

Diagrama de los elementos en Flow Fuse:
![Diagrama en Flow Fuse](https://github.com/user-attachments/assets/9709019e-00e0-4704-9dfd-972b94e8c3b9)

Dashboard de los datos en Flow fuse:
![Dashboard Flow Fuse](https://github.com/user-attachments/assets/8c5d6ce2-436b-460a-8844-dd96abb6a6b2)
