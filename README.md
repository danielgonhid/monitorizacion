# 📊 Monitorización en Linux

Apuntes y prácticas de monitorización del sistema para la asignatura **Herramientas DevOps** (2º ASIR).

Todas las pruebas están hechas en Ubuntu, en los equipos del aula.
Las de los apartados 2.3, 3 y 4, el ejercicio de `top` y `atop` son la excepción: están hechas en un [laboratorio Ubuntu con Docker](docs/0.md#02-entorno-de-las-pruebas).

---

## 📚 Índice

| # | Tema | Herramientas |
|---|------|--------------|
| 0 | [Introducción](docs/0.md) | — |
| 1 | [Procesos](docs/1.md) | `ps`, `top`, `htop`, `atop` |
| 2 | [Memoria, espacio y rendimiento del disco](docs/2.md) | `free`, `df`, `du` |
| 2.3 | [Rendimiento del disco](docs/2-3.md) | `iostat` |
| 3 | [Tráfico de la red](docs/3.md) | `tcpdump`, `tcptrack`, `iptraf`, `bmon` |
| 4 | [Puertos y tabla ARP](docs/4.md), con práctica | `ss`, `nmap`, `ip neigh`, `arp` |
| 5 | [Conclusiones y bibliografía](docs/5.md) | — |

---

## 🗂️ Estructura del repositorio

```
monitorizacion/
├── README.md     ← estás aquí
├── docs/
│   ├── 0.md      ← Introducción y entorno de pruebas
│   ├── 1.md      ← Procesos
│   ├── 2.md      ← Memoria, espacio y disco
│   ├── 2-3.md    ← Rendimiento del disco
│   ├── 3.md      ← Tráfico de la red
│   ├── 4.md      ← Puertos y tabla ARP, con la práctica
│   └── 5.md      ← Conclusiones y bibliografía
├── img/          ← capturas, nombradas X-Y.png
│                    (X = documento, Y = orden dentro del documento)
└── LICENSE
```

---

## ⚡ Chuleta rápida

| Quiero saber... | Comando |
|-----------------|---------|
| Todos los procesos del sistema | `ps aux` |
| Procesos de un usuario | `ps -u usuario` |
| Un proceso por nombre | `ps -C nombre` |
| Qué consume más CPU ahora mismo | `top` (y pulsar `P`) |
| Qué consume más RAM ahora mismo | `top` (y pulsar `M`) |
| Lo mismo, pero más visual | `htop` |
| Historial de consumo (qué pasó antes) | `atop -r` |
| Memoria RAM y swap | `free -h` |
| Espacio libre en los discos | `df -hT` |
| Cuánto ocupa una carpeta | `du -hs carpeta` |
| Si el disco va saturado | `iostat -dxs 1 5` |
| Qué paquetes pasan por la red | `sudo tcpdump -i eth0 -nn` |
| Quién está gastando la red | `sudo tcptrack -i eth0` |
| Cuánto ancho de banda se usa | `bmon` |
| Qué puertos tengo abiertos | `sudo ss -tulpn` |
| Qué puertos tiene abiertos otro equipo | `nmap equipo` |
| Qué equipos hay en la red | `sudo nmap -sn red/24` |
| La tabla ARP | `ip neigh` |

---

## 📄 Licencia

[GPL-3.0](LICENSE)
