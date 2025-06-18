## 📚 Tabla de Contenidos

1.  [Propósito](#)
2.  [Pasos](#)
     - [Crear el script FortiVPNDeploy.ps1](#)
     - [Subir el archivo .reg al blob de Azure](#)
    - [Empaquetar el script como .intunewin](#)
    - [Crear la aplicación en Intune](#)
3.  [Problemas encontrados y solución](#)
    - [❌ Problema: Clave insertada en ruta incorrecta](#)
    - [✅ Solución aplicada](#)
4.  [Resultado Esperado](#)

5. [📝 Resumen del script FortiVPNDeploy.ps1](#)


# Despliegue de Perfil VPN Forticlient  con PowerShell e Intune

## [👉Todo el Material aqui👈](https://github.com/blakpat/Intune/tree/main/Intune%20-%20Despliegue%20de%20Perfil%20VPN%20Forticlient%20con%20PowerShell%20e%20Intune)


## 🎯 Propósito

Automatizar la configuración de una conexión VPN en dispositivos Windows mediante un script de PowerShell distribuido con Microsoft Intune. El script descarga un archivo `.reg` desde un blob de Azure, lo guarda localmente y lo importa al registro de Windows en la rama de 64 bits.

## 🛠️ Pasos

## 1. Crear el script o editar [`FortiVPNDeploy.ps1`](#https://github.com/blakpat/Intune/blob/main/Intune%20-%20Despliegue%20de%20Perfil%20VPN%20Forticlient%20con%20PowerShell%20e%20Intune/FortiVPNDeploy.ps1) 
 ``` ﻿# URL del archivo .reg (reemplaza con la URL real)
$regUrl = "https://tu_azure_blob_storage/scripts/vpnconfig.reg"

# Ruta local
$folderPath = "C:\PerfilVPN"
$regFile = Join-Path $folderPath "vpnconfig.reg"
$logFile = Join-Path $folderPath "instalacion.log"

# Función para escribir en el log
function Log {
    param ([string]$message)
    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    "$timestamp - $message" | Out-File -FilePath $logFile -Append
    Write-Output $message
}

# Crear carpeta si no existe
if (-not (Test-Path $folderPath)) {
    New-Item -ItemType Directory -Path $folderPath | Out-Null
    Log "Carpeta $folderPath creada."
}

# Descargar el archivo .reg
try {
    Log "Descargando vpnconfig.reg desde $regUrl..."
    Invoke-WebRequest -Uri $regUrl -OutFile $regFile
    Log "vpnconfig.reg descargado correctamente."
} catch {
    Log "Error al descargar el archivo .reg: $_"
    exit
}

# Importar el archivo .reg usando reg.exe de 64 bits
if (Test-Path $regFile) {
    try {
        $regExe64 = "$env:SystemRoot\SysNative\reg.exe"
        Log "Importando configuración VPN desde $regFile con reg.exe de 64 bits..."
        Start-Process -FilePath $regExe64 -ArgumentList "import `"$regFile`"" -Wait -NoNewWindow
        Log "Importación completada correctamente con reg.exe de 64 bits."
    } catch {
        Log "Error al importar el archivo .reg con reg.exe de 64 bits: $_"
    }
} else {
    Log "El archivo $regFile no se encontró."
}
```

## 2. Subir el script a Intune como aplicación Win32
Para convertir en formato Win32 ultilizar la herramienta  [`IntuneWinAppUtil.exe`]

![image](https://github.com/user-attachments/assets/4fdde9ba-b81d-444f-bcca-df8f4c621a99)

1. Ir a **Microsoft Intune > Aplicaciones > Todas las aplicaciones > Agregar**.
3. Seleccionar **Aplicación Win32** y subir el archivo `.intunewin` generado.
4. En la sección **Información del programa**, completar los campos necesarios.

4. Configurar las siguientes opciones:

- **Programa**

   - **Ejecutar como**: `Sistema`
   - **Ocultar ventana de PowerShell**: `Sí`
   - **Permitir ejecución de scripts firmados**: `No`
   - **Ejecutar script en 64 bits**: `Sí`
   - **Comando de instalación**: `powershell.exe -ExecutionPolicy Bypass -WindowStyle Hidden -File FortiVPNDeploy.ps1`

- **Reglas de detección**
   - **Formato de las reglas**: `Configurar manualmente las reglas de detección`
   - **Tipo de regla**:`Registro` 
     - **Registro**:`Ruta de la clave` `HKEY_LOCAL_MACHINE\SOFTWARE\Fortinet\FortiClient\Sslvpn\Tunnels\VPN Profile`
     - **Nombre del valor**:`Server` 
     - **Método de detección**:`El valor existe` 


## Paso 3: Subir el archivo `.reg` al blob de Azure

Subir el archivo [.reg]

## Problemas encontrados y solución

### ❌Problema: Clave insertada en ruta incorrecta

Inicialmente, al ejecutar el script desde Intune, la clave del registro se insertaba en: 

**HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Fortinet\FortiClient\Sslvpn\Tunnels**

Esto ocurría porque el script se ejecutaba en un entorno de 32 bits, lo que activaba la redirección automática del registro hacia la rama `WOW6432Node`.

### ✅ Solución aplicada

Se utilizó `reg.exe` desde la ruta especial `SysNative`, que permite a procesos de 32 bits acceder a binarios de 64 bits:

```powershell
$regExe64 = "$env:SystemRoot\SysNative\reg.exe"
Start-Process -FilePath $regExe64 -ArgumentList "import `"$regFile`"" -Wait -NoNewWindow
```

![image](https://github.com/user-attachments/assets/d687d41f-c3e7-4c7b-ac8f-3b33743b6b1e)

## 📝 Resumen del script `FortiVPNDeploy.ps1`

Este script de PowerShell automatiza la configuración de una conexión VPN en dispositivos Windows gestionados por Intune. A continuación se describen sus funciones principales:

1. **Creación de carpeta local**  
   Crea la carpeta `C:\PerfilVPN` si no existe, para almacenar archivos relacionados con la configuración.

2. **Descarga del archivo `.reg`**  
   Descarga el archivo `vpnconfig.reg` desde una URL pública o protegida en Azure Blob Storage.

3. **Registro de actividad**  
   Registra cada paso del proceso en un archivo de log llamado `instalacion.log`, ubicado en la misma carpeta.

4. **Importación del archivo `.reg`**  
   Utiliza `reg.exe` desde la ruta especial `SysNative` para importar el archivo al registro de Windows en su versión de 64 bits, evitando así la redirección a `WOW6432Node`.

5. **Ejecución silenciosa**  
   El script está diseñado para ejecutarse sin mostrar ventanas al usuario, ideal para despliegues automatizados.

6. **Despliegue mediante Intune**  
   El script se empaqueta como una aplicación Win32 (`.intunewin`) y se distribuye a través de Microsoft Intune con privilegios de sistema y ejecución en 64 bits.

