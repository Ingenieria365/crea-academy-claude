# Crea Academy para Claude

Pregunta «¿Qué ruta debería retomar y por dónde continúo?». Claude consulta tu cuenta de Crea Academy, identifica una sección a partir de tu avance y te propone una actividad para continuar. También puedes consultar tu perfil, tus insignias y tus certificados, o pedir que guarde una nueva ruta como borrador personal.

## Conectar tu cuenta

1. En la versión web de Claude, abre **Customize → Plugins → Add → Upload plugin**. Selecciona el ZIP del paquete. Puedes obtenerlo desde **Code → Download ZIP** en este repositorio.
2. Abre **Crea Academy** en tus plugins y selecciona **Connectors → Crea Academy → Connect**. Inicia sesión en Crea Academy y revisa los permisos. Si usas un espacio de equipo, es posible que su propietario deba habilitar el conector.
3. En una conversación de Claude, escribe «¿Qué ruta debería retomar y por dónde continúo?». Si tienes una en mente, añade el título o el tiempo del que dispones.

Para revisar el acceso, abre las aplicaciones conectadas de tu cuenta de Crea Academy. También puedes desconectar el conector desde **Customize → Connectors** en Claude. [Ayuda con las conexiones](https://crea.academy/soporte#conexiones)

## Qué puedes pedir

- «Tengo 20 minutos. ¿Qué sección de mi ruta de Excel me recomiendas retomar?»
- «¿Qué insignias he conseguido y qué certificados tengo?»
- «Muéstrame un borrador de ruta para aprender Power BI. Quiero revisarlo antes de guardarlo».

El plugin incluye una habilidad de estudio y la dirección del servidor de Crea Academy. Cuando autorizas una consulta, Claude envía al servidor los parámetros que esa consulta necesita y recibe los datos de tu cuenta correspondientes. Con el permiso de lectura puedes consultar tus rutas, módulos, secciones, resúmenes de estudio y logros. Si habilitas la escritura y pides guardar una ruta, Crea Academy recibe su título, aplicación práctica, objetivo, módulos y secciones. La ruta queda en tu cuenta como borrador personal, con progreso inicial cero. [Política de datos](https://crea.academy/politica-datos) · [Condiciones del servicio](https://crea.academy/terminos-condiciones)

Desarrollado por Ingeniería 365. [Soporte](https://crea.academy/soporte) · [Licencia de instalación y uso](LICENSE)
