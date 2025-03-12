## 📝 Descripción

Este script de PowerShell permite montar o desmontar una unidad de red en dispositivos gestionados a través de Intune Win32App. Utiliza el comando net use para establecer una conexión persistente a una carpeta compartida en la red.

## ✅ Requisitos
🔹 Microsoft Intune configurado para implementar aplicaciones Win32.

🔹 Acceso a la unidad de red a través de SMB.

🔹 Credenciales válidas para autenticar el acceso al recurso compartido.

## ⚙️ Estructura del Script

**El script permite dos acciones:**

**🚀 Mount:** Monta la unidad de red en la letra especificada.

**❌ Unmount:** Desmonta la unidad de red si está conectada.

## 🔧 Uso

**El script se debe ejecutar con el siguiente formato:**

`powershell.exe -ExecutionPolicy Bypass -File .\DeployDriveMapping.ps1 -Action "Mount"`

**Para desmontar la unidad:**

`powershell.exe -ExecutionPolicy Bypass -File .\DeployDriveMapping.ps1 -Action "Unmount"`

## 🛠️ Configuración en Intune

**1.** 📦 Convertir el script en un paquete .intunewin usando el IntuneWinAppUtil.exe.


**2.** 📤 Subir el paquete a Intune como una aplicación Win32.


**3.** 🔑 Configurar el script para ejecutarse con permisos elevados.


**4.**  🔍 Definir reglas de detección basadas en la existencia de la unidad de red


## 📜 Registro de Eventos

El script genera un archivo de log en **C:\2azure\LogFile.log** con la información de la ejecución.

## ℹ️ Notas Adicionales

⚠️ Asegúrate de reemplazar TU_URL, carpeta, usuario y TU_CONTRASEÑA con los valores adecuados.

🔗 El acceso SMB debe estar habilitado en la red.

👤 El usuario debe tener permisos para acceder a la unidad de red especificada.

