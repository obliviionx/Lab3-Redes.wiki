## Configure la comunicación interVLANs en la topología de red. ¿En qué interfaz del router se debe configurar? ¿Cuántas subinterfaces se deben crear y configurar? ¿Qué protocolo de encapsulamiento se debe configurar?

La comunicación interVLANs se configuran en el router de la siguiente manera:

<img width="382" alt="Captura de Pantalla 2022-10-14 a la(s) 11 09 52 p m" src="https://user-images.githubusercontent.com/93276000/195968116-942269c0-be86-40f8-892f-1210f694cc78.png">

Usamos la interfaz del router fa0/1.

Configuramos 5 subiterfaces:
- Vlan 35
- Vlan 20
- Vlan 40
- Vlan 55 
- Vlan 99 native

por ultimo, el protocolo de encapsulamiento que se usa es el dot1q.