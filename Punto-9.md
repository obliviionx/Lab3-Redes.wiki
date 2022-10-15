## Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada.

Para verificar la conectividad de las mismas VLANs debemos hacer un ping a la IP del PC en la misma VLAN, para este caso usamos la del servicio técnico, por lo que usaremos los PC 0, 4 y 8. Desde el PC 0 en la command prompt hacemos ping 190.38.55.3 y ping 190.38.55.4.

![image](https://user-images.githubusercontent.com/87861344/195968009-2674f503-2bbd-4395-9b27-2262e91b3046.png)

Por otro lado, para verificar la puerta de enlace utilizamos el comando ipconfig y comparamos con la de nuestra tabla. Lo que significa que es posible que los dispositivos de una red se comuniquen con los dispositivos de otra red. 
![image](https://user-images.githubusercontent.com/87861344/195968125-cb7598db-477f-4c73-b0ac-20077d042a8d.png)

Y como no hay una interconexión de las VLANs, al colocar el comando no nos va a salir información de los PCs conectados a diferentes VLANs.

![image](https://user-images.githubusercontent.com/87861344/195968369-89ea6f1b-ee55-42ee-a0aa-6b23f487df7c.png)




