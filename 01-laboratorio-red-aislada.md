# 01 · Laboratorio y red aislada

## Hipervisor y máquinas

- Hipervisor: VirtualBox
- Máquina atacante: Kali Linux
- Máquina objetivo: VulnHub — Stapler: 1 (IP de laboratorio: 192.168.201.6)

## Configuración de red

- Kali: Adaptador 1 = NAT (solo para actualizar el sistema) · Adaptador 2 = Host-Only (red de laboratorio)
- Objetivo: único adaptador Host-Only, sin NAT, sin acceso a internet

## Verificación de aislamiento

```
$ ping -c 3 8.8.8.8     # ejecutado DESDE la víctima
connect: Network is unreachable
```

*(Inserta aquí la captura de pantalla correspondiente en `capturas/`)*

## Instantánea limpia

Se tomó una instantánea ("Lab limpio") inmediatamente después de confirmar el aislamiento y antes de iniciar cualquier prueba, para poder restaurar el estado inicial si algo se rompe.

*(Inserta aquí la captura de la instantánea en VirtualBox)*
