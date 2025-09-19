[![Versión](https://img.shields.io/badge/version-1.1-blue)](https://example.com)

Este procedimiento describe cómo instalar y configurar de forma silenciosa las herramientas **kubectl.exe**, **k9s.exe** y el archivo **config** en los equipos de usuario utilizando **Microsoft Intune**.

---

## Tabla de Contenidos

1. [🛠️ Herramientas a Instalar](#️-herramientas-a-instalar)  
2. [📦 Empaquetado con IntuneWinAppUtil](#-empaquetado-con-intunewinapputil)  
3. [🧩 Funcionamiento del Script `KubeInstall.ps1`](#-funcionamiento-del-script-kubeinstallps1)  
4. [📊 Resultado final](#-resultado-final)  
5. [⚠️ Notas Importantes](#️-notas-importantes)  



##  Herramientas a Instalar

* `kubectl.exe`: CLI oficial de Kubernetes.  
* `k9s.exe`: Interfaz de terminal para gestionar clústeres Kubernetes.  
* Archivo `config`: Configuración del clúster para el usuario.  



##  Archivos Requeridos

* `KubeInstall.ps1`: Script principal de instalación.  
* Ejecutables: `kubectl.exe`, `k9s.exe`.  
* Archivo de configuración: `config`.  



##  Empaquetado con IntuneWinAppUtil

1. Coloca todos los archivos en una carpeta.  
2. Usa la herramienta **IntuneWinAppUtil** para generar el paquete `.intunewin`.  

<img width="479" height="70" alt="image" src="https://github.com/user-attachments/assets/fbafec5c-7206-4aa9-901d-43625cac3103" />


⚙️Configuración en Intune
--------------------------

### Comando de instalación
`powershell.exe -ExecutionPolicy Bypass -WindowStyle Hidden -File KubeInstall.ps1`

### Comando de desinstalación

> Configurar según el método de desinstalación que se requiera._

### Comportamiento de instalación

* **Silencioso para el usuario** (sin ventanas emergentes ni interacción).
### Reglas de detección

<img width="562" height="344" alt="image" src="https://github.com/user-attachments/assets/643e75bb-00fb-45b3-ba01-d6e1d6706a90" />


Funcionamiento del Script KubeInstall.ps1
--------------------------------------------

1. **Definición de variables**:  
   * URL base de descarga desde Azure Blob Storage.  
   * Ruta del directorio `.kube` del usuario.  
   * Ruta `SysNative` para copiar ejecutables a `System32`.  

2. **Creación del directorio `.kube`** si no existe.  

3. **Descarga del archivo `config`** desde el blob:  
   * Se guarda en el directorio `.kube`.  

4. **Descarga de ejecutables**:  
   * `kubectl.exe` y `k9s.exe` se descargan a una carpeta temporal.  

5. **Copia de ejecutables a `System32`**:  
   * Se utiliza la ruta `SysNative` para evitar redirección a `SysWOW64` en sistemas de 64 bits.  
   * Requiere permisos de administrador.  

6. **Manejo de errores**:  
   * Si ocurre un error, se captura el mensaje y se marca la ejecución como fallida.  

<img width="1104" height="619" alt="image" src="https://github.com/user-attachments/assets/958ab440-d182-44c3-9cf3-92e285481da1" />

⚠️ Notas Importantes
--------------------

* El uso de `SysNative` garantiza que los ejecutables se ubiquen correctamente en `System32`, incluso si el script se ejecuta en modo de 32 bits.  
* El script requiere **permisos de administrador** para copiar archivos a `System32`.  
