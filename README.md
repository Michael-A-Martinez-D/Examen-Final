Enlace del video: https://youtu.be/KG4sin2Wqcw

# Práctica: Ataque y Mitigación de HSRP

El proposito de este laboratorio es demostrar que HSRP sin autenticación es vulnerable. Un atacante en la LAN envía mensajes Hello falsos y fuerza a los routers a cambiar de rol, y con eso se cae la salida de los usuarios. Después se aplican controles de mitigación y se repite el ataque para comprobar que ya no tiene efecto.


---

| Fase | Descripción |
|---|---|
| 1 | Conectividad base y HSRP funcionando (R1 Active, R2 Standby) |
| 2 | Ataque con paquetes HSRP falsos desde Kali |
| 3 | Mitigación: autenticación MD5 en HSRP y restricción en el switch |
| 4 | Repetición del ataque y verificación |

---

## Topología

![Topologia](imagenes/topologia.png)

### Herramientas y versiones

| Componente | Detalle |
|---|---|
| Plataforma | PNetLab |
| Routers R1 / R2 | i86bi_Linux-L3-AdvEnterpriseK9-M2_157_3_May_2018.bin (HSRP) |
| Switch | viosl2-adventerprisek9-m.ssa.high_iron_20200929 |
| Atacante | Kali Linux, script `hsrp_attack.py` |
| Captura | tcpdump y Wireshark |
| PC de usuario | Linux generico |

---

## Direccionamiento (red base 14.10.0.0/16)

| Dispositivo | IP |
|---|---|
| IP virtual HSRP (gateway) | 14.10.10.1 |
| R1 (Active) | 14.10.10.2 |
| R2 (Standby) | 14.10.10.3 |
| Kali (atacante) | 14.10.10.50 |
| PC de usuario | 14.10.10.10 |

### Conectividad base

![Conectividad 1](imagenes/conectividad_red.png)
![Conectividad 2](imagenes/conectividad_red%20%282%29.png)

---

## Ataque

El script `hsrp_attack.py` se ejecuta desde Kali y envía Hello HSRP falsos (UDP 1985) para que los routers pierdan su rol.

```bash
sudo tcpdump -i eth0 udp port 1985 -vv -w hsrp_ataque.pcap
sudo python3 hsrp_attack.py
```

### Resultados

**Los routers pasan a Speak/Standby**

![Routers pasan a standby 1](imagenes/pruebas/router_pasan_a_standby_o_speak.png)
![Routers pasan a standby 2](imagenes/pruebas/router_pasan_a_standby_o_speak%282%29.png)

**El ping del usuario falla durante el ataque**

![Ping falla](imagenes/pruebas/ping_falla_durante_ataque.png)

**Captura de paquetes HSRP** 

![Captura HSRP](imagenes/pruebas/captura_de_paquetes_hsrp.png)

---

## Mitigación

### Autenticación MD5 en HSRP (R1 y R2)

```
interface e0/0
 standby 1 authentication md5 key-string Hsrp2025Seguro!
```

### Restricción en el switch

Se bloquea el tráfico HSRP que no viene de los puertos de los routers. Configuración aplicada: ACL

```
ip access-list extended BLOQUEAR-HSRP
 deny udp any host 224.0.0.2 eq 1985
 permit ip any any
interface g0/3
 ip access-group BLOQUEAR-HSRP in
```
---

## Verificación tras la mitigación

Se repitió el mismo ataque con la captura activa:

```bash
sudo tcpdump -i eth0 udp port 1985 -vv -w hsrp_mitigado.pcap
sudo python3 hsrp_attack.py
```

En R1 se comprobó con `show standby brief` durante el ataque y, opcionalmente, con `debug standby events` .

**R1 se mantiene Active durante el ataque**

![HSRP se mantiene 1](imagenes/pruebas/hsrp_se_mantiene_despues_de_mitigacion_durante_ataque.png)
![HSRP se mantiene 2](imagenes/pruebas/hsrp_se_mantiene_despues_de_mitigacion_durante_ataque%282%29.png)

**El ping del usuario no tiene pérdidas**

![Ping se mantiene](imagenes/pruebas/ping_se_mantiene_despues_de_mitigacion_durante_ataque.png)

---

## 7. Comparación antes y después

| Prueba | Sin mitigación | Con mitigación |
|---|---|---|
| Estado de R1 durante el ataque | Pasa a Speak/Standby | Se mantiene Active |
| Ping del usuario a 14.10.10.1 | Falla | Sin pérdidas |
| Paquetes falsos de Kali | Aceptados | Descartados (autenticación) o bloqueados (switch) |
