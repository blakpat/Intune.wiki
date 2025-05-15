Este documento detalla el proceso para desplegar tres políticas en Microsoft Intune para habilitar la autenticación Wi-Fi mediante RADIUS y certificados, haciendo uso de las soluciones externas EasyScep y EasyRadius del Marketplace de Azure.

-------------

📑 Índice

* [Objetivo]()

* [Aplicaciones externas utilizadas]()

* [Políticas a desplegar en Intune]()

    * [17.3GPO Radius Perfil Wifi]()

    * [17.1GPO Radius Cloud Certificado SCEP]()

    * [17.1GPO Radius Cloud Certificado CA]()

* [Configuración del perfil RADIUS en UniFi]()

* [Verificación y pruebas]()

* [Cumplimiento con ISO/IEC 27001]()

* [Notas]()


## 🎯 Objetivo

Implementar un sistema seguro de conexión Wi-Fi empresarial usando autenticación RADIUS con certificados gestionados desde Intune. La solución combina:

* Políticas de Intune para certificados y red Wi-Fi

* Servidor RADIUS y NDES vía EasyRadius y EasyScep

* Infraestructura de red gestionada desde UniFi

* Cumplimiento con ISO/IEC 27001

![image](https://github.com/user-attachments/assets/afd7a75a-6ed4-4390-8877-4fc2b08f72f4)

## ☁️ Aplicaciones Externas Utilizadas

Se emplean las siguientes aplicaciones desde el Azure Marketplace para simplificar la integración:

🔐 [EasyScep](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/justsoftwareaps1663178247196.saas-easy-scep-per-seat?tab=Overview
) 
* Servicio en la nube que actúa como NDES para emisión de certificados SCEP

* Compatible con Intune

* Simplifica la configuración del flujo de certificados de usuario/dispositivo

 [EasyRadius](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/justsoftwareaps1663178247196.saas-easy-radius-per-seat?tab=Overview) 
Servidor RADIUS alojado en Azure

* Integra directamente con certificados emitidos por EasyScep

* Compatible con EAP-TLS para WPA2/3-Enterprise

* Incluye interfaz de administración y logging centralizado

> Ambas aplicaciones están preconfiguradas para trabajar juntas y permiten una configuración rápida sin necesidad de infraestructura local.

## 🧩 Políticas a desplegar en Intune

## 1.GPO Radius Perfil Wifi

* Tipo: Perfil de configuración de Wi-Fi

* Nombre SSID: (especificar nombre)

* Tipo de autenticación: Machine

* Método EAP: EAP-TLS

* Validación de certificado de servidor: Activada

* Nombre del servidor RADIUS: CA

* Certificados requeridos: Certificado de usuario (emitido por GPO SCEP)

![image](https://github.com/user-attachments/assets/f6dcc88e-bea6-48cf-b5b0-af705d2a569d)


> ⚠️ Importante: Asignar este perfil solo a dispositivos unidos a Azure AD que requieran acceso al Wi-Fi empresarial.

## 2.GPO Radius Cloud Certificado SCEP

* Certificate type Device

* Subject name format CN={{AAD_Device_ID}},OU=Windows,OU=Devices,O=TU DOMINIO,C=XX

* Certificate validity period 1 Years

* Key storage provider (KSP) Enroll to Trusted Platform Module (TPM) KSP if present, otherwise Software KSP

* Key usage Digital signature

* Key size (bits) 2048

* Hash algorithm SHA-2

* Root Certificate GPO Radius Cloud Certificado CA

* Extended key usage Client Authentication 1.3.6.1.5.5.7.3.2

* Renewal threshold (%)20

* SCEP Server URLs (URL in EASYSCEP menu principal)

![image](https://github.com/user-attachments/assets/dab852c5-0444-40e3-a421-3095d9b13f97)

## 3.GPO Radius Cloud Certificado CA

* Tipo: Certificado raíz confiable

* Uso: Confiar en el certificado del servidor RADIUS

* Fuente: CA interna o externa que firma los certificados del servidor RADIUS

* Formato: .cer

![image](https://github.com/user-attachments/assets/bf11e2af-b693-42d5-92e1-3148b1b1bcc5)


## 🌐 Configuración del Servidor RADIUS en UniFi
**Pasos:**
1. Accede a UniFi Network Controller.

2. Navega a:
Settings → WiFi → [Nombre de la red] → Security.

3. Cambia el método de seguridad a: WPA2/WPA3 Enterprise.

4. Introduce los parámetros del servidor RADIUS:

   * IP del servidor RADIUS

   * Puerto: 2124 o 1812 (Revisar en EasyScep que puerto tiene)

   * Shared Secret: (debe coincidir con el configurado en el servidor RADIUS)

5. Marca “Use a RADIUS Server for 802.1X Authentication”.

6. Guarda y aplica los cambios.

![image](https://github.com/user-attachments/assets/5ce1de7a-e7a3-44f8-b8a5-ef45e1f21981)

![image](https://github.com/user-attachments/assets/7499d046-2c10-4a4c-bdd5-08959691afc1)


## ✅ Resultado

**Podemos ver el resultado de las conexiones en el portal de EasyRadius**

![image](https://github.com/user-attachments/assets/64ddbf31-6b0a-49e9-a8e9-cc2f0734d484)

# 📘 Cumplimiento con ISO/IEC 27001


Este despliegue está alineado con los siguientes controles de seguridad de la norma ISO/IEC 27001:

| Control ISO 27001 | Cumplimiento |
| --- | --- |
| **A.5.15** Control de acceso | EAP-TLS + certificados gestionados en Intune |
| **A.5.17** Gestión de identidades | Azure AD centraliza el acceso a portales |
| **A.5.18** Gestión de credenciales | Sin contraseñas adicionales, solo identidad federada |
| **A.8.20** Seguridad en redes | WPA2/WPA3-Enterprise + RADIUS con certificados |
| **A.8.28** Gestión de certificados | EasyScep gestiona el ciclo de vida de los certificados |
| **A.7.4** Registro de eventos | Logs de EasyRadius y Azure AD para trazabilidad |



