<div align="center">

# 📦 STOCKROOM

### Gestión y trazabilidad de inventario para Grupo Dtech

**Proyecto de cátedra · Diseño y Programación de Software Multiplataforma**

![Asignatura DPS941](https://img.shields.io/badge/Asignatura-DPS941-12318F?style=for-the-badge)
![Web Next.js](https://img.shields.io/badge/Web-Next.js-182B50?style=for-the-badge&logo=nextdotjs)
![Móvil React Native](https://img.shields.io/badge/Móvil-React_Native-12318F?style=for-the-badge&logo=react)
![Datos Firebase](https://img.shields.io/badge/Datos-Firebase-FFC61E?style=for-the-badge&logo=firebase)


Una solución web y móvil para consultar existencias, asignar materiales a proyectos y registrar su recorrido desde bodega hasta su instalación o devolución.

</div>

---

## 🎓 Presentación académica

| Información | Detalle |
| --- | --- |
| **Estudiante** | Josue David Cortez Aguilar |
| **Carné** | CA242249 |
| **Asignatura** | Diseño y Programación de Software Multiplataforma |
| **Código** | DPS941 |
| **Proyecto** | Stockroom |
| **Organización de referencia** | Grupo Dtech |
| **Entrega** | Proyecto final multiplataforma |

## 🔗 Acceso a la entrega

| Recurso | Enlace | Contenido |
| --- | --- | --- |
| Aplicación web | [Abrir Stockroom](https://dps941-stockroom-web.vercel.app) | Plataforma web publicada en Vercel. |
| APK y video de defensa | [Abrir carpeta de entrega en OneDrive](https://udbedu-my.sharepoint.com/:f:/g/personal/ca242249_alumno_udb_edu_sv/IgADN_ZvmaBMQbmyIjSs6ak8Ad9pbrLCbL7nKDk4AtuIS2k?e=UOwt4y) | Carpeta destinada al instalador Android y al video de defensa. |
| Código web | [dps941-stockroom-web](https://github.com/j0su22/dps941-stockroom-web) | Código fuente e instrucciones de ejecución de la aplicación web. |
| Código móvil | [dps941-stockroom-mobile](https://github.com/j0su22/dps941-stockroom-mobile) | Código fuente, configuración e instrucciones de la aplicación móvil. |

Este repositorio centraliza la presentación y los accesos del proyecto. El código fuente se mantiene en los dos repositorios especializados, en su rama `main`.

## 🧭 Guía de revisión para el docente

1. Abrir la aplicación web publicada.
2. Descargar el archivo `.apk` desde la carpeta de OneDrive e instalarlo en un dispositivo Android.
3. Consultar el video de defensa disponible en la misma carpeta.
4. Revisar los repositorios web y móvil para consultar la implementación y su documentación técnica.

### Instalación en Android

Descargar y abrir el archivo `.apk`. Si Android solicita permiso para instalar aplicaciones desde el navegador o el administrador de archivos, habilitarlo para completar la instalación. Después, abrir **Stockroom** desde su icono.

El APK funciona sin Expo Go, Metro ni una computadora encendida. Requiere conexión a internet para autenticarse y sincronizar los datos con Firebase.

### Inicio de sesión y permisos

Las aplicaciones permiten iniciar sesión con correo y contraseña o con Google. Las cuentas nuevas reciben el rol **Técnico**; un administrador debe asignarlas a los proyectos correspondientes para que puedan realizar las operaciones permitidas.

Las contraseñas de las cuentas de demostración y las credenciales privadas no se publican en este repositorio.

## 🎯 Contexto y propósito

El control de equipos y consumibles mediante registros separados dificulta conocer las existencias reales, identificar al responsable de una salida y verificar qué materiales fueron instalados o devueltos.

Stockroom reúne estas operaciones en una base de datos compartida. La web facilita la administración y la aplicación móvil permite consultar y registrar operaciones desde el teléfono.

## 🧩 Funcionalidades

| Módulo | Función |
| --- | --- |
| Autenticación | Acceso con correo y contraseña o Google, registro y recuperación de contraseña. |
| Inventario | Consulta y búsqueda de equipos y consumibles, disponibilidad y detalle de cada referencia. |
| Movimientos | Registro de salidas, instalaciones y devoluciones con responsable y proyecto. |
| Operaciones de bodega en web | Entradas de inventario y traslados de ubicación según permisos. |
| Proyectos | Consulta de proyectos y asignación de técnicos por el administrador. |
| Trazabilidad | Historial de operaciones vinculado a los materiales y sus responsables. |
| Alertas | Identificación de existencias por debajo del mínimo configurado. |
| Reportes web | Consulta de indicadores, gráfica de movimientos y exportación CSV. |
| Usuarios y permisos | Administración de roles y estado de las cuentas desde la web. |

## 👥 Roles y permisos

| Rol | Responsabilidad |
| --- | --- |
| Administración | Supervisar la operación, gestionar usuarios y proyectos y realizar las operaciones autorizadas de inventario. |
| Bodega | Gestionar materiales y registrar los movimientos permitidos para su rol. |
| Técnico | Consultar sus proyectos y registrar las operaciones permitidas sobre sus asignaciones. |

La interfaz adapta las opciones al rol. Las reglas de Firestore validan las operaciones de escritura. El catálogo y otros datos operativos son compartidos entre los miembros activos; el sistema está planteado para una organización.

## 🔄 Flujo de inventario

Una **entrada** aumenta la disponibilidad. Una **salida** descuenta stock y genera una asignación. La **instalación** registra el uso del material asignado sin volver a descontarlo. Una **devolución en buen estado** repone disponibilidad; una devolución dañada se registra por separado y no aumenta el stock disponible.

Cada operación conserva su historial para facilitar la trazabilidad.

```mermaid
flowchart TD
    A["Salida de bodega"] --> B["Material asignado al técnico"]
    B --> C["Instalación en el proyecto"]
    B --> D["Devolución de material pendiente"]
    D --> E["Buen estado: repone disponibilidad"]
    D --> F["Dañado: no repone disponibilidad"]
```

## 🛠️ Arquitectura y tecnologías

| Componente | Tecnologías |
| --- | --- |
| Aplicación web | React, Next.js y TypeScript. |
| Aplicación móvil | React Native, Expo y TypeScript. |
| Identidad | Firebase Authentication. |
| Datos compartidos | Cloud Firestore. |
| Seguridad de datos | Reglas de Firestore y validaciones de negocio. |
| Publicación web | Vercel. |
| Compilación Android | EAS Build, con distribución mediante APK. |

Ambas aplicaciones utilizan el mismo proyecto Firebase. Los cambios de inventario se reflejan entre la web y el móvil mediante suscripciones a los datos compartidos.

## ✅ Validación de la entrega

- Web: comprobación de tipos, 18 pruebas automatizadas, lint y compilación de producción completados correctamente.
- APK Android: compilación del perfil `preview` completada e instalación comprobada en un teléfono.
- Inicio de sesión con Google comprobado en el APK independiente.
- Sincronización de inventario comprobada entre la web publicada y el APK, incluyendo salidas y devoluciones.

Las instrucciones técnicas, pruebas y configuración de cada plataforma se encuentran en su respectivo repositorio. Los archivos de entorno y las claves privadas se configuran por separado y no forman parte de este repositorio de presentación.

## 🗂️ Organización de los repositorios

| Repositorio | Propósito | Historial |
| --- | --- | --- |
| [dps941-stockroom](https://github.com/j0su22/dps941-stockroom) | Presentación académica y accesos de la entrega. | [Ver commits](https://github.com/j0su22/dps941-stockroom/commits/main) |
| [dps941-stockroom-web](https://github.com/j0su22/dps941-stockroom-web) | Implementación de la plataforma web. | [Ver commits](https://github.com/j0su22/dps941-stockroom-web/commits/main) |
| [dps941-stockroom-mobile](https://github.com/j0su22/dps941-stockroom-mobile) | Implementación de la aplicación Android con React Native. | [Ver commits](https://github.com/j0su22/dps941-stockroom-mobile/commits/main) |

## 📚 Documentación y diseño

| Plataforma | Documentación | Recursos de diseño |
| --- | --- | --- |
| Web | [README web](https://github.com/j0su22/dps941-stockroom-web#readme) | [Carpeta docs](https://github.com/j0su22/dps941-stockroom-web/tree/main/docs) |
| Móvil | [README móvil](https://github.com/j0su22/dps941-stockroom-mobile#readme) | [Carpeta docs](https://github.com/j0su22/dps941-stockroom-mobile/tree/main/docs) |

## 📄 Licencia

Consultar los archivos de licencia de los repositorios [web](https://github.com/j0su22/dps941-stockroom-web/blob/main/LICENSE) y [móvil](https://github.com/j0su22/dps941-stockroom-mobile/blob/main/LICENSE). El proyecto se distribuye bajo **Creative Commons Atribución–NoComercial–CompartirIgual 4.0 Internacional**. Las dependencias conservan sus propias licencias.

---

<div align="center">

**STOCKROOM · Grupo Dtech · DPS941**

Inventario compartido. Operaciones trazables. Acceso web y móvil.

</div>
