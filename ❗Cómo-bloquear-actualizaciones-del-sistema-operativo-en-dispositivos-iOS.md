****Cómo bloquear actualizaciones del sistema operativo en dispositivos iOS**** ****mediante la política de configuración de Intune****
---------------------------------------------------------------------------------------------------------------------------------------

Debemos crear una política de configuración que posponga las actualizaciones del sistema operativo en el dispositivo del usuario final para bloquearlas o instalar cualquier versión específica. Podemos restringir que los usuarios actualicen sus dispositivos hasta un máximo de 90 días. Veamos cómo crear una restricción de dispositivo para bloquear las actualizaciones del sistema operativo.
*   **Inicie sesión**  en el  [**Centro de administración de Microsoft Endpoint Manager**](https://intune.microsoft.com)  https://intune.microsoft.com.
*   Haga clic en  **Dispositivos**  >   **iOS/iPadOS**  > **Perfiles de configuración**
*   Haga clic en **Crear perfiles**

-----



*   En Tipos de perfil, seleccione **Plantilla**

<img width="503" height="260" alt="image" src="https://github.com/user-attachments/assets/2b1063ce-e47f-4420-ab86-f53bad9414ce" />

  
*   Ahora seleccione **Restricciones del dispositivo** y haga clic en **Crear**
  
<img width="560" height="754" alt="image" src="https://github.com/user-attachments/assets/36551896-4fd0-4dcd-8977-a9c70549fb47" />


*   Ahora seleccione **añade un nombre a la politica**
  
<img width="782" height="433" alt="image" src="https://github.com/user-attachments/assets/4fdc6710-0bbd-4d06-ab76-b46f95624ce4" />
  

<img width="801" height="688" alt="image" src="https://github.com/user-attachments/assets/b46209a6-aa0e-4408-9bfe-11fbd3741ae0" />

En la página Configuración, haga clic en la pestaña General, desplácese hasta la parte inferior y busque " **Aplazar actualizaciones de software"** ; active el botón " **Sí"** . Esto habilitará la opción **"Retrasar la visibilidad predeterminada de las** actualizaciones de software". Introduzca el número de días que desea aplazar las actualizaciones del sistema operativo para los usuarios. El valor debe estar entre **1 y 90 días** .
  

<img width="798" height="450" alt="image" src="https://github.com/user-attachments/assets/9fdf1693-d1fa-410b-b5af-31ea727818f8" />


Haga clic en **"Siguiente"** para ir a la pantalla **"Revisar y crear"** . Revise todas las configuraciones y asignaciones y haga clic en **"Crear"** . Esto creará la política necesaria y la asignará a los usuarios del grupo de asignación.