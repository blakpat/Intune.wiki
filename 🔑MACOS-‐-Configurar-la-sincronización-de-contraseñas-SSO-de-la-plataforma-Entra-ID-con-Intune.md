# Esta guia permite crear desde cero la integración de validación de SSO en MAC.

[![Versión](https://img.shields.io/badge/version-1-blue)](https://example.com)



📑 Table of Contents  

1. [1. Alta de dispositivos en Apple Business](#)
    * [1.1. Registro de dispositivos usando el ID de compras](#)

2. [2. Vinculación del MDM de Apple Business en Intune](#)
    * [2.1. Enlace del MDM con Intune](#)

3. [3. Configuración de conectores y Apple VPP](#)
    * [3.1. Acceso a conectores y token](#)
    * [3.2. Acceso a Apple VPP](#)

4. [4. Creación y carga del token en Intune](#)
    * [4.1. Descarga de certificado desde Apple Business](#)
    * [4.2. Subida del certificado a Intune](#)
    * [4.3. Verificación del token en Intune](#)

5. [5. Configuración de validación de contraseña en macOS](#)
    * [5.1. Políticas aplicadas desde Intune](#)

6. [6. Configuración de la aplicación Intune Portal]()

## 1. Alta de dispositivos en Apple Business

* Se registran los dispositivos usando el ID de las compras o  o con la app de gestión desde un iphone **⚠(Pendiente de crear la documentación)**

## 1.1. Registro de dispositivos usando el ID de compras


![image](https://github.com/user-attachments/assets/c383a053-8353-4271-b4f8-1d5de93d9067)


## 2. Vinculación del MDM de Apple Business en Intune

* Se enlaza el MDM desde Apple Business con Intune.

![image](https://github.com/user-attachments/assets/57252053-44f8-48da-b3aa-ad4605214775)


##  2.1. Enlace del MDM con Intune

![image](https://github.com/user-attachments/assets/55725be0-71e7-45f8-b1d6-6c37cf31385f)

![image](https://github.com/user-attachments/assets/4cfd8736-5c54-404d-ad81-23ca57c04399)


![image](https://github.com/user-attachments/assets/f8aacac6-1313-4f43-929b-f0ff1c688ca5)

## 3. Configuración de conectores y Apple VPP


![image](https://github.com/user-attachments/assets/541b362b-579c-4d02-aba1-d33f24da7504)


## 3.1. Acceso a conectores y token


## 3.2. Acceso a Apple VPP


## 4. Creación y carga del token en Intune

![image](https://github.com/user-attachments/assets/1b986a34-de69-4387-aa9a-1ad9a46c2538)


## 4.1. Descarga de certificado desde Apple Business


## 4.2. Subida del certificado a Intune


![image](https://github.com/user-attachments/assets/ef4cf7a9-9e38-46ac-a44e-83a8843f4708)

## 4.3. Verificación del token en Intune

![image](https://github.com/user-attachments/assets/823ef213-566e-46df-bb99-5eaf0cd60c35)


## 5. Configuración de validación de contraseña en macOS

* Vamos a crear  un nuevo perfil de configuración:

![image](https://github.com/user-attachments/assets/90d8732c-7470-4a5b-8e85-6be1916405c5)

* Le asignamos un nombre a la directiva:

![image](https://github.com/user-attachments/assets/7b20677b-fba9-44f0-8060-bdc20e5a27b4)

* Buscamos la sección ->  **Autenticación** --> Inicio de sesión Único extensible (SSO) y seleccionamos lo siguiente:

![image](https://github.com/user-attachments/assets/a78b9ce6-9fea-4729-b03b-d2daf97a9364)
![image](https://github.com/user-attachments/assets/72f9be58-04f8-43ac-9fdb-480f6f7f3fd6)

| **Elemento**                        | **Valor**                                                                                                                                       |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| **Nombre**                         | Inicio de sesión único extensible (SSO)                                                                                                         |
| **Descripción**                    | Configure una extensión de aplicación que habilite el inicio de sesión único (SSO) para los dispositivos.                                      |
| **Direcciones URL**                | https://login.microsoftonline.com<br>https://login.microsoft.com<br>https://sts.windows.net<br>https://login.partner.microsoftonline.cn<br>https://login.chinacloudapi.cn<br>https://login.microsoftonline.us<br>https://login-us.microsoftonline.com |
| **Comportamiento de pantalla bloqueada** | No controlar                                                                                                                                    |
| **SSO de plataforma**              | -                                                                                                                                               |
| **Método de autenticación**        | Contraseña                                                                                                                                      |
| **Usar claves de dispositivo compartido** | Habilitado                                                                                                                                    |
| **Token de registro**             | {{DEVICEREGISTRATION}}                                                                                                                          |
| **Identificador de equipo**        | UBF8T346G9                                                                                                                                       |
| **Identificador de extensión**     | com.microsoft.CompanyPortalMac.ssoextension                                                                                                     |
| **Tipo**                           | Redirigir                                                                                                                                       |

* También creamos la siguiente directiva:

![image](https://github.com/user-attachments/assets/53d53426-46ef-4200-bf24-35d5a1a24520)

* Se han aplicado las políticas correspondientes en Intune.

![image](https://github.com/user-attachments/assets/65eed557-4109-48d7-b4b2-4370edc537be)


## 6. Instalación en equipo

Si has llegado hasta aquí doy por hecho que tienes el PC vinculado en AppleBussinnes si no **"ojo piojo"**  vete ➡️➡️ [aquí.]() Si tu equipo MAC es nuevo ves directamente a estea sección del post ➡️➡️ [AQUI.]() Cuando tengamos vinculado el equipo en Apple Busimes deberemos  realizar la instalación del equipo.

Cuando encendamos el equipo nuevo o recién formateado veremos esta ventana.

Le indicaremos "Enroll" esto descargará las políticas asociadas al equipo.

![image](https://github.com/user-attachments/assets/09bd5502-f310-4b70-bd54-3b9b94b0fe09)



## ⚠️Importante!

Al crear el usuario en Entra AD debe ser robusta, te explico por qué.
¡Como ves en la imagen nos pide poner una contraseña para la cuenta local del equipo, la cuenta sincronizará con Entra ID, de primera mano va a usar la política de contraseñas por defecto de MAC y la contraseña que pongas debe ser igual a la que pongas en el AD!! Si pones en el AD una fácil no te dejará ponerla en MAC. 

![image](https://github.com/user-attachments/assets/a55fadfb-3ba8-4a02-962f-e9dcf864bcb8)


Una vez creado el usuario iniciamos sesión con la cuenta creada, tendremos que esperar unos minutos a que aplique las políticas, yo siempre me espero 10m y luego reinicio. Después verás un mensaje en forma de notificación que te indicara registrar el dispositivo en Entra AD, coloca el correo del compi y contraseña

![image](https://github.com/user-attachments/assets/7c0de463-f7aa-4a5d-b4ad-c827f198161f)

Si va todo bien verás la siguiente pestaña:

![image](https://github.com/user-attachments/assets/7dde03cd-088d-413d-892c-e453dc2115bd)


Después de unos segundos te pedirá la contraseña del usuario.

![image](https://github.com/user-attachments/assets/eb185cc5-17fc-458c-a8dc-b62982444fee)


Y listo ya lo tendríamos vinculado.


## ⚠️Notas importantes

Al restablecer la contraseña del equipo deberemos reiniciar el equipo y acceder con la vieja contraseña, una vez dentro saltará un POPUP de Entra AD que requiere actualizar la sincronización de la contraseña.


