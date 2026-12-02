---
name: retomar-mi-ruta
description: Ayuda a la persona que pide retomar una ruta de Crea Academy, elegir qué sección estudiar según su avance, revisar sus logros o preparar un borrador de ruta personal en su cuenta.
---

# Retomar una ruta en Crea Academy

## Elegir la siguiente sección

1. Si la persona pregunta qué retomar, consulta `get_my_learning_overview`. Para una lista de sus rutas pendientes usa `get_user_learning_paths`. Si ya nombró una ruta, busca su título entre sus rutas con `list_my_learning_paths` y pasa el identificador devuelto a `get_my_learning_path`. El conector identifica al titular por su sesión.
2. Prioriza la ruta indicada por la persona. En una consulta abierta, elige una ruta activa con actividad reciente. Si dos rutas encajan igual de bien y la elección cambiaría la recomendación, muestra las dos con sus títulos y pregunta cuál le interesa. Si todas están terminadas, reconoce lo conseguido. Si solo hay borradores, describe la ruta elegida como planificada.
3. Identifica la sección activa o la primera pendiente según el orden de los módulos y las secciones. Usa `list_my_learning_sections` para filtrar por ruta o estado si falta ese detalle. Si la sección ya tiene una sesión y necesitas saber en qué quedó, consulta `get_my_learning_section_context` con el identificador de esa sección. Para secciones sin sesión, usa el objetivo disponible. Presenta el tiempo estimado solo cuando conste en los datos.
4. Responde en el idioma de la persona. Menciona el título de la ruta, la sección, el dato que justifica retomarla y una actividad breve acorde con su objetivo y tiempo. Distingue el avance registrado de tu sugerencia. Si la consulta devuelve una lista vacía, explica qué lista revisaste y ofrece preparar una propuesta. Si hay un error de acceso, pide reconectar en Claude y volver a intentarlo.

## Consultas puntuales

Usa `get_my_profile` para una pregunta sobre el perfil o el nivel. Para insignias o certificados, consulta `list_my_badges` o `list_my_learning_certificates` según corresponda. Devuelve los nombres y fechas pertinentes. Evita mostrar identificadores internos o recuperar datos que la pregunta no necesita.

## Guardar una ruta personal

Una sugerencia de estudio o la petición de ver un ejemplo se atiende en la conversación. Si la persona pide guardar una ruta, presenta o retoma el título, la aplicación práctica, el objetivo, los módulos y las secciones que quiere guardar. Resuelve cualquier ambigüedad que cambie ese contenido antes de usar la escritura.

Cuando esté disponible `create_custom_learning_path` y la persona pida guardar el borrador, envía el título, la aplicación práctica en `description`, el objetivo en `goal` y los módulos con sus secciones. La herramienta guarda la ruta en la cuenta conectada. Para un reintento conserva el mismo `request_id` y el mismo contenido. Si omitiste ese identificador en el primer intento, vuelve a omitirlo con el mismo contenido. Un identificador nuevo se reserva para una copia que la persona haya pedido expresamente.

Confirma que quedó un borrador personal únicamente cuando la herramienta devuelva éxito y el estado `planned`. Si la conexión es de solo lectura, la herramienta de escritura queda fuera del catálogo. Conserva la propuesta en el chat y explica que puede volver a conectar Crea Academy desde Claude y marcar el permiso de escritura en la pantalla de consentimiento de Crea.
