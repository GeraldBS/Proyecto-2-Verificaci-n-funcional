# Verificación del UART 16550 con UVM

Ambiente UVM 1.2 para el UART 16550 de OpenCores, simulado con Synopsys VCS. Proyecto 2 del curso Verificación funcional de circuitos integrados, TEC, II semestre 2026.

Integrantes: Wilbert Alonso Román Rodríguez, Gerald Blanco Sáenz y Leonardo Enrique Pérez Sandoval.

## Carpetas

- `rtl/` tiene el RTL del DUT sin modificar.
- `doc/` tiene la especificación del núcleo (`UART_spec.pdf`) y el historial del autor.
- `tb/` tiene el ambiente: interfaces, agentes Wishbone, serie y de módem, configuración, secuencias, RAL, scoreboard, cobertura, aserciones y `tb_top.sv`.
- `tests/` tiene `uart_base_test`, `uart_frame_sweep_test`, `uart_multi_ep_test` y las pruebas de humo en `tests/humo/`.
- `sim/` tiene `filelist.f`, `Makefile`, `regresion.sh` y los `.args` de los casos de esquina en `sim/tests/`.
- `docs/` tiene el plan de pruebas, el informe final (`informe_final.pdf`) y los resultados de la regresión final en `resultados_final/`.

## Cómo correrlo

Todo se corre desde `sim/`, después de cargar el entorno de Synopsys.

```sh
cd sim
make                       # compila y corre una semilla de la prueba base
make run SEED=42           # otra semilla sin recompilar
make run TEST=uart_frame_sweep_test SEED=3
make run SEED=5 ARGS="-f tests/rx_timeout.args"
```

Regresión completa:

```sh
./regresion.sh -j 12 base 300      # línea base, 300 semillas
./regresion.sh -j 12 -n esquinas   # casos de esquina de tests/semillas.txt, sin recompilar
```

`regresion.sh` deja los logs en `sim/logs/`, escribe `resumen.txt` con las corridas que pasaron y fallaron, fusiona la cobertura con URG en `cov_report/` y, si se corrió la base, genera `curva_base.csv`. Corriendo las esquinas con `-n` la cobertura se suma a la de la base. También están `make check` (30 semillas para validar), `make regress`, `make corner` y `make clean`.

Una corrida pasa si su log tiene `RESULT PASA`. Las diferencias conocidas del DUT salen como `DUT_BUG` con su identificador (AMB-03, AMB-09, AMB-10 y AMB-11) y no cuentan como error. Están explicadas en el informe.

## Origen del RTL

[uart16550 de OpenCores](https://opencores.org/projects/uart16550), espejo [freecores/uart16550](https://github.com/freecores/uart16550), commit `2b0ad80`. Licencia GNU LGPL (ver el encabezado de cada archivo de `rtl/`).
