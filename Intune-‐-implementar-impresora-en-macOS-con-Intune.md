Este script permite implementar impresoras en dispositivos macOS mediante Intune. Utiliza el comando lpadmin para registrar impresoras IPP (Internet Printing Protocol) en el sistema.

##  Parámetros a personalizar

Antes de desplegar el script, asegúrate de modificar los siguientes valores:

Puedes encontrar el script en el repo ---> [REPO](https://grupovincle.sharepoint.com/sites/EventosClientes/_layouts/15/versions.aspx?FileName=Doc%20%20Jornadas%20Vincle%2F2025%2FBrief%5Fstatus%2FBrief%20Jornadas%202025%2Epptx&list=83ec5582-ae07-4c0e-a7f3-a6c9711d7a28&ID=1740&col=Number&order=a)

| Parámetro           | Qué poner                                                            |
|---------------------|----------------------------------------------------------------------|
| `CHANGE_ME_NAME`    | Nombre **único** de la impresora (sin espacios preferiblemente)      |
| `CHANGE_ME_IP`      | Dirección IP o hostname del servidor de impresión                    |
| `"CHANGE_ME_NAME"`  | Nombre **visible** para el usuario en el panel de impresoras         |

##  Notas

- El parámetro `-m everywhere` indica que el sistema intentará detectar automáticamente el modelo y driver correcto (AirPrint compatible).
- `-E` habilita la impresora y permite recibir trabajos de impresión de inmediato.
- El script debe ejecutarse con **permisos de administrador** (`sudo`), por lo que debe implementarse con privilegios elevados.

## Implementación en Intune

Sube este script como parte de una **política de script de shell para macOS** desde Intune:

1. Ve a **Microsoft Intune Admin Center**.
2. Navega a: **Dispositivos > Scripts > Agregar**.
3. Plataforma: **macOS**.
4. Tipo: **Script de shell (.sh)**.
5. Adjunta este archivo.
6. Activa:
   - Ejecutar script como root.
   - Ocultar salida del script si es necesario.
7. Asigna la política al grupo de dispositivos macOS correspondiente.

<img width="741" height="519" alt="image" src="https://github.com/user-attachments/assets/62b3b627-e3ce-4df7-91ba-fadf921bdc0b" />
