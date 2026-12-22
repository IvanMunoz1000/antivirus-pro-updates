# Antivirus Pro by Iván Muñoz

Canal de actualizaciones de la edición de evaluación para Windows 11 x64.

Abre **Resumen → Buscar actualizaciones**. Desde la versión 0.3.0 la aplicación consulta este canal por HTTPS sin iniciar sesión, comprueba la firma del manifiesto y la huella SHA-256 del paquete, y reinicia la aplicación si hay una versión superior.

## Qué se publica

- [En cada entrega](https://github.com/IvanMunoz1000/antivirus-pro-updates/releases) hay un manifiesto `version.txt` y una imagen completa `AntivirusPro-<versión>.bin` para el actualizador. Este archivo de datos no es un instalador.
- La firma interna del proyecto sirve para verificar el paquete. El programa aún no cuenta con una firma de editor Authenticode.
- Las definiciones de Microsoft Defender se obtienen directamente mediante Windows. El canal no distribuye el motor ni sus firmas.

La aplicación requiere Defender activo, AMSI y firmas vigentes para analizar archivos. La vigilancia adicional de carpetas funciona mientras está abierta. Una detección no implica que se haya eliminado toda la infección. La versión está en evaluación y sus límites se describen en la documentación que acompaña al instalador.

## Si ya utilizas 0.2.1 en otro equipo

En **Configuración**, establece como origen `https://raw.githubusercontent.com/IvanMunoz1000/antivirus-pro-updates/main/inicio`, pulsa **Guardar origen** y después **Buscar actualizaciones**. Este origen de transición distribuye únicamente la versión 0.3.0. Una vez reiniciada la app, borra el servidor alternativo y pulsa **Guardar origen** para recibir las siguientes versiones desde GitHub Releases.

La versión 0.1 no tenía actualizador. Este procedimiento solo es compatible con 0.2.1.
