# AX OS · devlog

Bitácora pública de **AX OS**, un sistema operativo que estoy escribiendo desde cero en C y ensamblador x86.
Acá van los avances, capturas y lo que voy aprendiendo en cada hito. El código fuente vive en un repo privado.

![AX OS v0.3.0](capturas/2026-12-14-hito-3-consola.png)

## Hitos

| # | Hito | Estado |
|---|---|---|
| 0 | Entorno y repositorio | ✅ |
| 1 | Primer arranque ("Hola" con GRUB) | ✅ |
| 2 | Pantalla, printf y puerto serie | ✅ |
| 3 | GDT, IDT, interrupciones, timer y teclado | ✅ |
| 4 | Memoria: paginación y heap | 🟡 siguiente |
| 5 | Procesos, scheduler y syscalls | ⚪ |
| 6 | Disco, sistema de archivos y shell | ⚪ |

## Entradas

- [14 dic 2026 · Día 1, parte 3: el kernel aprende a escuchar](entradas/2026-12-14-hito-3.md)
- [14 dic 2026 · Día 1, parte 2: drivers, scroll y un printf propio](entradas/2026-12-14-hitos-1-y-2.md)
- [14 dic 2026 · Día 1: el kernel dice hola](entradas/2026-12-14-dia-1.md)

---
Hecho por [Angel Tarcaya](https://angeltarcaya.vercel.app).
