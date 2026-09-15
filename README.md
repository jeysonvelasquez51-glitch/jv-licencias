# jv-licencias

Canal de **renovaciones** de la suscripción de **Justicia Virtual · LegalTools**.

## Qué hay aquí

Un archivo por equipo, en `renovaciones/`, nombrado por la **huella** de esa máquina:

```
renovaciones/
  3b748f164274f00f6e86b0e64c13d5c3.jv
  a91c07e5….jv
```

Este repositorio **no contiene código** ni datos legibles.

## Por qué van cifrados

Cada archivo va cifrado con la clave maestra. No es porque la licencia sea secreta para
su dueño —es suya—, sino porque **el árbol de archivos de un repositorio público es
listable**: sin cifrar, cualquiera podría descargarlas todas y leer la cartera de
clientes con sus nombres y sus fechas. Así solo se ve cuántos son.

Solo un equipo con licencia auténtica —**aunque esté vencida**— puede descifrar la suya.
Por eso una licencia vencida sigue siendo válida como llave: hace falta para abrir la
renovación que la sustituye.

## Cómo llega al usuario

Sin que él haga nada. La herramienta busca su archivo al abrir, cuando la licencia está
por vencer o ya venció, lo descifra y lo instala. Si no hay renovación publicada, no pasa
nada: se sigue trabajando el margen de gracia y se reintenta en cada apertura.

## Cómo se publica

Desde el repositorio de trabajo:

```bat
python herramientas\emitir_licencia.py renovar-mes          REM a todos los activos
python herramientas\emitir_licencia.py renovar-mes --equipo 3B74-8F16-…
```

Eso deja los `.jv` en `renovaciones/`; luego se confirman y se suben.

> El repositorio tiene que ser **público**: las herramientas lo leen sin credenciales.
