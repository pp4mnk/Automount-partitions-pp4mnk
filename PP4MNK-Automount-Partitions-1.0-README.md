# AUTOMOUNT PARTITIONS PP4MNK 1.0
Puppy Linux / TRIXIE64 XFCE FUSILLI — GPL-3.0-or-later

## Español
Pequeña utilidad Python 3 + GTK 3 para seleccionar qué particiones deben montarse al iniciar el escritorio Puppy. No cambia /etc/fstab, no necesita GVFS, UDisks2 ni systemd.

### Instalación
1. Descarga el archivo PET y ábrelo desde ROX o el gestor de paquetes Puppy.
2. En menú Sistema busca AUTOMOUNT PARTITIONS PP4MNK. También puedes ejecutar `automount-partitions-pp4mnk` en la terminal.
3. En el selector de arriba a la derecha elige Español o English.
4. Marca las particiones deseadas y pulsa Guardar. Se guardará también el idioma.
5. Pulsa Montar ahora para comprobar el resultado sin reiniciar (opcional). Reinicia y comprueba /mnt.

El programa no cambia ni desmonta nada por el mero hecho de seleccionar o desmarcar una casilla. Las particiones marcadas se guardan por UUID; si su nombre cambia, el siguiente inicio usará el nuevo nombre de dispositivo para el directorio bajo /mnt. Las ya montadas (incluida la partición de datos de Puppy) se dejan tal como están. Las particiones sin UUID, UUID duplicado, EFI, swap, formatos no reconocidos o ausentes no se montan por este programa. No usa opciones de fuerza ni de desmontaje diferido. El botón Desmontar de esta sesión actúa únicamente sobre las particiones montadas mediante esta ventana, solicita confirmación y rechaza submontajes y dispositivos loop conocidos.

### Requisitos
Python 3, PyGObject (python3-gi), GTK 3 (gir1.2-gtk-3.0), util-linux (lsblk, mount, umount), permisos root y /root/Startup ejecutado por Puppy. Los controladores para cada sistema de archivos deben estar disponibles. No instala dependencias automáticamente ni obliga a montar NTFS hibernado. Las indicaciones de los comandos subyacentes pueden aparecer en el idioma del sistema.
- Configuración: /etc/automount-partitions-pp4mnk.json
- Inicio: /root/Startup/automount-partitions-pp4mnk
- Registro: /var/log/automount-partitions-pp4mnk.log
- Programa: /usr/local/bin/automount-partitions-pp4mnk

El montaje se realiza al iniciar X/escritorio (no durante la fase temprana del kernel), en segundo plano, con límite de espera de 15 segundos para cada comando mount. No requiere montaje de todos los discos. Guarda los cambios de Puppy en tu savefile/savefolder antes de reiniciar si usas modo de guardado manual. La configuración persiste incluso si desmontas manualmente una unidad; para dejar de montarla al inicio, desmárcala y guarda.

### Desinstalación
Desinstala el PET desde Puppy Package Manager. El archivo de preferencias y el registro pueden quedar para reinstalaciones; si deseas eliminarlos, ejecuta:
```sh
rm -f /etc/automount-partitions-pp4mnk.json /var/log/automount-partitions-pp4mnk.log
```
No toca particiones montadas ni borra directorios con datos. 

## English
A small Python 3 / GTK 3 tool that lets you select which partitions Puppy mounts upon desktop startup. It does not modify /etc/fstab and requires no GVFS, UDisks2 or systemd.

Install the PET, open SYSTEM → AUTOMOUNT PARTITIONS PP4MNK, choose English or Español, tick the partitions, then click Save. Language and UUID selection are remembered. Mount now optionally tests the selected partitions. Restart Puppy to verify startup mounting. In manual save mode remember to save your Puppy session first.

Existing mounts are not remounted. EFI, swap, unsupported or unavailable filesystems, and duplicate or missing UUIDs are skipped. Mounts use /mnt/<current device name>, and mount options nosuid,nodev. No forced or lazy unmount. Unmount this session only attempts to unmount partitions mounted by this window, subject to safety checks.

Requires root, Python 3, python3-gi, gir1.2-gtk-3.0, util-linux and Puppy desktop Startup support. Filesystem drivers are required separately. Uninstall using Puppy Package Manager; preferences and log can be removed manually using the paths listed above.

### Scope of testing
Automated tests use simulated lsblk results and mocked mount commands. The package and checksum have been verified; the actual GUI and startup mount must be tested on a running Trixie64 Puppy installation. No real partitions were mounted in the build environment.

© PP4MNK — GPL-3.0-or-later.
