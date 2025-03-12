# Script para Montar y Desmontar Unidad de Red mediante Intune

Este script en PowerShell permite montar y desmontar una unidad de red en Windows a través de Microsoft Intune. Se basa en la prueba de conexión al puerto 445 para verificar la accesibilidad al recurso compartido.

## Requisitos

* Windows 10/11 con permisos de administrador.

* Acceso a la red donde se encuentra el recurso compartido.

* Microsoft Intune configurado para ejecutar scripts de PowerShell.

## Parámetros del Script

**El script acepta un parámetro opcional:**

* Action "Mount" → Monta la unidad de red.

* Action "Unmount" → Desmonta la unidad de red y elimina las credenciales almacenadas.

## Configuración del Script

Dentro del script, se deben personalizar las siguientes variables:

`$DriveLetter = "Y"  # Letra de unidad asignada
$NetworkPath = "\\TU_URL\carpeta"  # Ruta de red
$CredentialTarget = "TU_URL"  # Nombre del servidor
$UserName = "localhost\TU_USUARIO"  # Usuario de la red
$Password = "TU_CLAVE"  # Contraseña (se recomienda manejar credenciales de forma segura)
$LogFile = "C:\2azure\LogFile.log"  # Ruta del archivo de log`

## Uso del Script

## Montar la Unidad de Red

Para montar la unidad de red, ejecutar:

`powershell.exe -ExecutionPolicy Bypass -File script.ps1 -Action "Mount"`

El script:

1. Verifica la conexión al servidor en el puerto 445.

1. Almacena las credenciales usando cmdkey.

1. Monta la unidad de red usando New-PSDrive.

1. Registra el resultado en un archivo de log.

## Desmontar la Unidad de Red

Para desmontar la unidad de red, ejecutar:

`powershell.exe -ExecutionPolicy Bypass -File script.ps1 -Action "Unmount"`

El script:

1. Desmonta la unidad de red usando Remove-PSDrive.

1. Elimina las credenciales almacenadas usando cmdkey /delete.

1. Registra el resultado en un archivo de log.

## Registro de Eventos

Todas las acciones del script se registran en el archivo C:\2azure\LogFile.log para auditoría y depuración.

Notas

* Asegúrate de que el firewall permita el tráfico en el puerto 445.

* Se recomienda manejar credenciales de forma segura en lugar de almacenarlas en texto plano dentro del script.

* Puede implementarse a través de Intune como un script de inicio o tarea programada.

Autor: [Blakpat]