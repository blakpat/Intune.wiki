Este documento detalla el proceso para bloquear dispositivos de almacenamiento USB (como pendrives, discos duros externos y tarjetas de memoria) en equipos Windows 10 y posteriores utilizando Microsoft Intune. La implementación de esta política contribuye a proteger la información corporativa, evitando fugas de datos y la introducción de malware a través de dispositivos removibles usando las (regulaciones STIGs).

## 📚 Tabla de Contenidos

1.  [Pasos para Configurar la Política](https://github.com/blakpat/Intune/wiki/%F0%9F%94%90Bloquear-USB-de-Almacenamiento-con-Microsoft-Intune#1--pasos-para-configurar-la-pol%C3%ADtica)
    * [Acceder a Microsoft Intune](#)
    * [Navegar a la Sección de Dispositivos](#)
    * [Crear un Nuevo Perfil de Configuración:](#)
    * [Configurar el Perfil:](#)
    *  [Asignar la Política](#)

2.  [Validación y Verificación](https://github.com/blakpat/Intune/wiki/%F0%9F%94%90Bloquear-USB-de-Almacenamiento-con-Microsoft-Intune#2-validaci%C3%B3n-y-verificaci%C3%B3n)
    - [Prueba de Conectividad:](#)

4.  [Resultado Esperado](#)

## 📝 Descripción General

Mediante la creación de un perfil de configuración de dispositivos en Intune, es posible definir una política que modifica la configuración del registro de Windows para bloquear el acceso a dispositivos de almacenamiento USB. Esto se traduce en una mayor seguridad, al impedir que usuarios no autorizados transfieran datos sensibles o introduzcan software malicioso.

# 1. 🚀 Pasos para Configurar la Política

 ## 1.1 Acceder a Microsoft Intune:

Inicie sesión en [Microsoft Intune](https://intune.microsoft.com/)  con sus credenciales de administrador. 🔑
Navegar a la Sección de Dispositivos:

En el panel principal, seleccione Devices. 🖥️

Haga clic en Windows.

![image](https://github.com/user-attachments/assets/ff304d7d-716c-41be-8b6e-cd78a5ee0488)

## 1.2 Crear un Nuevo Perfil de Configuración:

Seleccione Configuration profiles y luego haga clic en Create profile. ➕

En Platform, seleccione Windows 10 and later.

En Profile type, elija Templates y posteriormente Device restrictions.

Haga clic en Create.

![image](https://github.com/user-attachments/assets/5bfe6207-6e76-4de0-b299-fc45e2d89215)

## 1.3 Configurar el Perfil:

* Asigne un nombre descriptivo a la política (por ejemplo, "**Bloqueo de Almacenamiento USB**").

En la sección General, encontrará dos opciones:

* **Removable storage – Block:** Bloquea específicamente los dispositivos de almacenamiento removible, como USB flash drives y discos duros externos. 📀

* **USB connection – Block:** Bloquea todos los puertos USB (sin afectar la función de carga). ⚡

Para este escenario, seleccione **Removable storage – Block y USB connection.**

![image](https://github.com/user-attachments/assets/e33a85c7-1946-4003-8a7b-d63ed956590e)

![image](https://github.com/user-attachments/assets/d62b6139-018b-46a7-ba25-ab916d6a7814)

## 2. Validación y Verificación

* **Prueba de Conectividad:** Una vez aplicada la política, conecte un dispositivo USB a un equipo objetivo para confirmar que el acceso está bloqueado.

* **Monitoreo:** Verifique mediante el portal de Intune y los registros del sistema que la política se ha aplicado correctamente y está funcionando según lo esperado.
