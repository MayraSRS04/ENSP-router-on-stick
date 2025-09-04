📘 README – Router-on-a-Stick Lab en eNSP (Huawei)
Este proyecto replica el laboratorio de interconexión de VLANs en el simulador Huawei eNSP. Se utilizan tres switches CE y un router AR1 con subinterfaces dot1Q. La VLAN 11 se usa para administración.

🧱 Topología
- Router AR1
- Subinterfaces:
- GE0/0/0.10 → 192.168.10.1/24
- GE0/0/0.11 → 172.16.0.1/24
- GE0/0/0.20 → 10.0.0.1/24
- GE0/0/0.21 → 192.168.20.1/24
- Switches Huawei (ESW1, ESW2, ESW3)
- VLANs: 10, 11, 20, 21
- Vlanif11:
- ESW1 → 172.16.0.100
- ESW2 → 172.16.0.101
- ESW3 → 172.16.0.102
- Hosts
- Igual que en GNS3



⚙️ Configuración destacada
- Subinterfaces en AR1 con encapsulation dot1q
- Troncales con port trunk allow-pass vlan
- SVIs en VLAN 11 con Vlanif
- SSH habilitado con stelnet, rsa, y local-user
- Usuario admin con acceso remoto
- Pruebas de conectividad y administración

💬 Reflexiones
Este lab permitió comparar sintaxis y comportamiento entre Cisco y Huawei. Se identificaron diferencias en trunking, gestión de SVIs y configuración de SSH. Se documentaron soluciones a errores comunes y se reforzó la lógica de diseño inter-VLAN.