# Automatización de Credenciales y Montaje de Unidades de Red con Intune

Este repositorio contiene scripts y utilidades para automatizar la gestión de credenciales y el montaje de unidades de red en entornos Windows, utilizando Microsoft Intune y empaquetado como Win32App.

## Contenido
- Scripts PowerShell para instalar y desinstalar credenciales de red.
- Utilidad `IntuneWinAppUtil.exe` para empaquetar los scripts en formato Win32App.
- Instrucciones para importar una plantilla ADMX y conectar la unidad de red mediante directiva.

¿Qué hacen estos scripts?

[cmdkeyinstall.ps1](https://github.com/blakpat/Intune/blob/main/Intune%20-%20Mapear%20unidades%20de%20red%20Azure%20Blob%20Storage/Scripts/cmdkeyinstall.ps1)

Función: Inserta de forma segura una credencial en el sistema operativo para permitir el acceso automático a una unidad de red alojada en la nube.
Acción principal: Utiliza el comando cmdkey para guardar el usuario y la contraseña necesarios para la conexión.
Registro: Crea un log local indicando si la operación fue exitosa.

[cmdkeyUnistall.ps1](https://github.com/blakpat/Intune/blob/main/Intune%20-%20Mapear%20unidades%20de%20red%20Azure%20Blob%20Storage/Scripts/cmdkeyUnistall.ps1)

Función: Elimina la credencial previamente almacenada y borra la carpeta de logs generada por el script de instalación.
Acción principal: Utiliza el comando cmdkey /delete para eliminar la credencial y borra la carpeta de logs.
Registro: Genera un log temporal en el escritorio del usuario con el resultado de la operación.


⚠️ Modifica los scripts donde el valor  _**CHANGE_ME**_


## Flujo de trabajo

1. **Empaquetado de scripts**
   - Utiliza `IntuneWinAppUtil.exe` para empaquetar el scrip cmdkeyinstall.ps1 `.ps1` en un instalador Win32App compatible con Intune.
   - Ejemplo de estructura:
     - `cmdkeyinstall.ps1` (instalación y empaquetado)
     - `cmdkeyUnistall.ps1` (contenido en la misma carpeta)
     - `IntuneWinAppUtil.exe` (contenido en la misma carpeta)

2. **Configuración de la aplicación en Intune**
   - **Comando de instalación:**
     ```powershell
     powershell.exe -ExecutionPolicy Bypass -WindowStyle Hidden -File cmdkeyinstall.ps1
     ```
   - **Comando de desinstalación:**
     ```powershell
     powershell.exe -ExecutionPolicy Bypass -WindowStyle Hidden -File cmdkeyUnistall.ps1
     ```
   - **Tiempo de instalación necesario (minutos):** 60
   - **Permitir que la desinstalación esté disponible:** Sí
   - **Comportamiento de instalación:** Usuario
   - **Comportamiento de reinicio de dispositivo:** Ninguna acción específica
   - **Reglas de detección:**
     -Ruta y Archivo: `C:\GPO_FileShared` `LogFile.log`

## Ejecución

- La instalación y desinstalación se gestionan automáticamente a través de Intune, sin intervención manual del usuario.
- Los scripts deben ejecutarse con permisos de usuario, según la configuración recomendada.

**3. Importación de plantilla ADMX**

   - Importa la plantilla ADMX correspondiente en Intune para configurar la conexión de la unidad de red mediante directiva. (Esta en el repo)
      1. [DriveMapping.admx](https://github.com/blakpat/Intune/blob/main/Intune%20-%20Mapear%20unidades%20de%20red%20Azure%20Blob%20Storage/Template%20ADMX%20for%20intune/DriveMapping.admx)
      2. [DriveMapping.adml](https://github.com/blakpat/Intune/blob/main/Intune%20-%20Mapear%20unidades%20de%20red%20Azure%20Blob%20Storage/Template%20ADMX%20for%20intune/DriveMapping.adml)

**Si falla al subir esos ficheros se debe subir primero estos de aqui:**

[Windows.adml](https://github.com/blakpat/Intune/blob/main/Intune%20-%20Mapear%20unidades%20de%20red%20Azure%20Blob%20Storage/Template%20ADMX%20for%20intune/Windows.adml)

[Windows.admx](https://github.com/blakpat/Intune/blob/main/Intune%20-%20Mapear%20unidades%20de%20red%20Azure%20Blob%20Storage/Template%20ADMX%20for%20intune/Windows.admx)

<img width="502" height="223" alt="image" src="https://github.com/user-attachments/assets/c9fbf0bf-cb37-4ca0-a941-a90387716419" />

**3.1 Plantillas administrativas importadas**

* Tras cargar nuestros archivos ADMX y ADML en Intune, podemos crear un nuevo perfil de configuración del dispositivo. Para ello, debemos seleccionar la opción "plantilla" en Windows 10 y versiones posteriores.

<img width="566" height="193" alt="image" src="https://github.com/user-attachments/assets/0b2132fc-a3b4-4b7c-934f-a68c218b4ded" />

* Localizamos en la ventana la opción: "Plantillas administrativas importadas (Vista previa)"

<img width="570" height="698" alt="image" src="https://github.com/user-attachments/assets/670196dc-28f7-4b92-8148-61fef01aa7e1" />

* Después de seleccionar esta nueva plantilla, podemos comenzar a configurar todas las letras de unidad que nos gustaría montar seleccionando la letra de unidad adecuada y configurando la ruta remota.

<img width="704" height="761" alt="image" src="https://github.com/user-attachments/assets/ddd743c3-4983-4177-9852-858dbf6a48c6" />

* Debemos habilitar la característica y añadir la url de nuestro Blob Storage.

<img width="563" height="409" alt="image" src="https://github.com/user-attachments/assets/586083f1-4f2f-4a55-9106-55331d8c8610" />


_**Cuando tengas todo solo tienes que asignar la app creada y  la directiva.**_

---

> **Nota:** Adapta los nombres de los scripts y rutas según tu entorno.