## Analice el tráfico generado en la LAN al verificar la conectividad de un PC a otro y de un PC al gateway. Adicionalmente, entre dos PCs pertenecientes a VLANs distintas. Justifique su análisis utilizando capturas con el simulador de Cisco Packet Tracer (vista simulación).

Al realizar la simulación vemos que hay una efectiva conectividad entre los PCs, además vemos cómo funciona el protocolo STP, donde se elige de manera inteligente qué puertos bloquear, con el propósito de que todos los dispositivos en una [VLAN] puedan enviar tramas a todos los demás dispositivos en esa VLAN, y que al mismo tiempo las tramas no viajen en bucle a través de la red de manera indefinida.

![image](https://user-images.githubusercontent.com/87861344/195969774-74288e0d-2bb3-4637-8b60-e3d0abb43ae9.png)

