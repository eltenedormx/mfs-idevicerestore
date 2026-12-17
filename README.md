# mfs-idevicerestore

Compilaciones de Windows (x64, UCRT64) de [idevicerestore](https://github.com/libimobiledevice/idevicerestore) desde su rama principal, para MacFirmwareStudio.

- Cada lunes (o a mano desde *Actions → build-idevicerestore → Run workflow*) se compila la pila libimobiledevice desde código oficial.
- Si el código oficial cambió, se publica una *release* con `idevicerestore-win64.zip` y su `.sha256`.
- MacFirmwareStudio consulta la última release al abrir, comprueba el SHA-256 y reemplaza `tools\idevicerestore.exe`.

Proyecto independiente. Licencia de idevicerestore: LGPL-2.1.
