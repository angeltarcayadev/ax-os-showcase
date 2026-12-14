# AX OS · devlog

Bitácora pública de **AX OS**, un sistema operativo que estoy escribiendo desde cero en C y ensamblador x86.
Acá van los avances, capturas y lo que voy aprendiendo en cada hito. El código fuente vive en un repo privado.

![AX OS arrancando en QEMU](capturas/2026-12-14-hola-mundo.png)

## Hitos

| # | Hito | Estado |
|---|---|---|
| 0 | Entorno y repositorio | 🟡 en curso |
| 1 | Primer arranque ("Hola" con GRUB) | 🟡 arranca en QEMU |
| 2 | Pantalla, printf y puerto serie | ⚪ |
| 3 | GDT, IDT, interrupciones, timer y teclado | ⚪ |
| 4 | Memoria: paginación y heap | ⚪ |
| 5 | Procesos, scheduler y syscalls | ⚪ |
| 6 | Disco, sistema de archivos y shell | ⚪ |

## Entradas

- [14 dic 2026 · Día 1: el kernel dice hola](entradas/2026-12-14-dia-1.md)

---
Hecho por [Angel Tarcaya](https://angeltarcaya.vercel.app).
