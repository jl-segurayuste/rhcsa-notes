# Contribuir

Las correcciones son bienvenidas: un comando que ya no funciona, una opción que cambió entre
versiones de RHEL o una explicación que se puede entender mal. Ábrelas como issue o como pull
request.

## Qué ayuda más

- **Indica la versión.** Si algo funciona distinto en RHEL 8, 9 o 10, di en cuál lo has
  comprobado. Donde los comandos cambian entre versiones, los apuntes muestran las variantes
  (`yum`/`dnf`, `ifcfg-*`/keyfile de NetworkManager, `podman generate systemd`/Quadlet…).
- **Pruébalo antes.** Ejecuta el comando en una máquina virtual de prueba (RHEL, AlmaLinux o
  Rocky Linux) y, si puedes, incluye la salida real.
- **Sigue el temario oficial.** El contenido se organiza por los objetivos del EX200; los cambios
  del examen actual (RHEL 10) están en
  [`docs/00-objetivos.md`](docs/00-objetivos.md#cambios-en-el-examen-actual-ex200-sobre-rhel-10).

## Normas

- Nada de preguntas reales del examen: Red Hat prohíbe divulgarlas. Los ejercicios de
  `examenes-practica/` son de práctica, al estilo del EX200.
- Nada de datos reales: ni IPs, ni nombres de máquinas, ni dominios propios. Usa los de ejemplo
  habituales (`servidor1.example.com`, `192.168.1.0/24`).
- Escribe en español, en Markdown y con bloques de código marcados con su lenguaje (`bash`,
  `ini`…).

## Antes de mandar un PR

El CI comprueba que los enlaces entre ficheros y las anclas de sección apuntan a algo que existe.
Para comprobarlo en local con [lychee](https://github.com/lycheeverse/lychee):

```bash
lychee --offline --include-fragments --no-progress './**/*.md'
```
