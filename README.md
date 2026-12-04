# TutorBot – Gestión automatizada de tutorías académicas

Bot de Telegram construido en **n8n** que conecta estudiantes con tutores según la materia y la disponibilidad, usando **Google Sheets** como base de datos. Gestiona la tutoría desde la solicitud hasta su finalización, evita la doble reserva y avisa al tutor y al estudiante en cada cambio de estado.

## Integrantes

- Edison Alberto Aparicio Pérez
- Juan David Figueroa

## Tecnologías

- **n8n Cloud**: orquestación de la lógica (flujos y nodos Code en JavaScript)
- **Telegram Bot API**: interfaz conversacional
- **Google Sheets**: base de datos `TutorBot_DB`

## Arquitectura

```
Telegram ──► n8n (Flujo 1: Conversación) ──► Google Sheets (TutorBot_DB)
                 │
                 ├─ Flujo 2: Recordatorios (diario)
                 └─ Flujo 3: Reporte semanal para coordinación
```

**Flujo 1 – Conversación**

```
Telegram Trigger → Leer SESSIONS → Leer ESTUDIANTES → Leer TUTORES
→ Leer DISPONIBILIDAD → Leer TUTORIAS → Motor (Code)
   ├─ Enviar Respuesta (Telegram)
   ├─ Datos sesion → Guardar SESSIONS
   ├─ Estudiante nuevo → Guardar ESTUDIANTES
   ├─ Tutoria nueva → Guardar TUTORIAS
   ├─ Actualizar tutoria → Actualizar TUTORIAS
   └─ Notificaciones → Enviar aviso (Telegram)
```

El nodo **Motor** concentra la lógica: lee el estado de la sesión del usuario, decide la respuesta (máquina de estados del wizard) y devuelve qué hay que guardar o notificar. Las ramas siguientes solo ejecutan esa decisión.

![Flujo principal](docs/capturas/00_flujo_principal.png.jpeg)

## Modelo de datos (TutorBot_DB)

| Hoja | Columnas |
| --- | --- |
| TUTORES | id_tutor, nombre, especialidad_materias, estado, telegram_chat_id |
| DISPONIBILIDAD | id_dispo, id_tutor, dia_semana, hora_inicio, hora_fin, estado |
| TUTORIAS | id_tutoria, id_estudiante, id_tutor, materia, fecha, hora, estado, id_dispo, creado_en |
| SESSIONS | telegram_user, pantalla_actual, paso_actual, datos_parciales |
| ESTUDIANTES | id_estudiante, nombre, fecha_registro |
| REPORTES | fecha, total, asignadas, confirmadas, finalizadas, canceladas, pendientes, detalle |

**Estados de una tutoría:** Solicitada → Asignada → Confirmada → Finalizada (o Cancelada).

**Cómo se evita la doble reserva:** la disponibilidad es semanal. Antes de ofrecer una franja, el Motor verifica en TUTORIAS que el tutor no tenga otra tutoría activa en esa fecha y hora, y que el estudiante tampoco. La verificación se repite justo antes de guardar.

## Uso

**Estudiante**

| Mensaje | Acción |
| --- | --- |
| `/start` | Registro (pide el nombre) o menú principal |
| `1` | Solicitar tutoría: materia → fecha (YYYY-MM-DD) → horario → confirmar |
| `2` | Ver mis tutorías y su estado |
| `3` | Cancelar una tutoría |
| `0` | Volver al menú en cualquier momento |

**Tutor** (su chat id debe estar en la columna `telegram_chat_id` de TUTORES)

| Comando | Acción |
| --- | --- |
| `/agenda` | Ver sus próximas tutorías |
| `/confirmar T001` | Pasa la tutoría a Confirmada y avisa al estudiante |
| `/finalizar T001` | Pasa la tutoría a Finalizada y avisa al estudiante |

## Instalación

1. Crear un bot con @BotFather y guardar el token (no se sube al repositorio).
2. Subir `TutorBot_DB.xlsx` a Google Drive y abrirlo como Google Sheets. Aplicar Formato → Número → Texto sin formato a todas las hojas.
3. En n8n crear las credenciales de Telegram y de Google Sheets (Sign in with Google).
4. Importar los archivos de `/workflows` (Workflows → Import from File).
5. En cada nodo de Google Sheets seleccionar el documento TutorBot_DB y su hoja.
6. Publicar los flujos con el botón **Publish**.

## Pruebas realizadas

| Caso | Resultado |
| --- | --- |
| Registro de estudiante | Fila creada en ESTUDIANTES y menú mostrado |
| Solicitar tutoría con cupo | Tutoría Asignada y aviso al tutor |
| Fecha sin tutores disponibles | Opción de dejarla Solicitada para coordinación |
| Doble reserva | La franja ocupada no se vuelve a ofrecer |
| Tutor confirma / finaliza | Estado actualizado y aviso al estudiante |
| Cancelar | Estado Cancelada y la franja queda libre |

## Capturas
![Registro](docs/capturas/01_registro.png.png)
![Solicitar tutoría](docs/capturas/02_solicitar.png.png)
![Aviso al tutor](docs/capturas/03_aviso_tutor.png.jpeg)
![Mis tutorías](docs/capturas/04_mis_tutorias.png.jpeg)
![Doble reserva evitada](docs/capturas/05_doble_reserva.png.png)
![Hoja TUTORIAS](docs/capturas/06_hoja_tutorias.png.png)
![Recordatorio automático](docs/capturas/07_recordatorio.png.jpeg)
![Reporte semanal](docs/capturas/08_reporte.png)

## Base de datos

Google Sheets compartido: https://docs.google.com/spreadsheets/d/1z9IV863jhdwCrpeTjuuhMkyNEE88K11_sHwhi8G2HE0/edit?usp=sharing




---

## Update: Examen 1 – Reporte de tutorías por materia

**Objetivo:** que la coordinación académica vea qué materias concentran más solicitudes de tutoría en la semana, sin revisar los registros uno por uno.

**Cómo se usa:** el coordinador entra al menú principal y elige `4. Coordinación` → `1. Reporte de tutorías por materia`. También puede escribir `/reporte` directamente. Solo los chat id de la lista `COORDINADORES` (nodo **Motor**) ven y pueden usar esta opción; a cualquier otro usuario el `4` le devuelve el menú normal.

### Lógica implementada

| Paso | Nodo | Qué hace |
| --- | --- | --- |
| 1 | Motor (Code) | Valida que el `telegram_user` sea coordinador, muestra el menú Coordinación y marca `reporte_materia = true` |
| 2 | Reporte materia? (Code) | Deja pasar la ejecución solo cuando se pidió el reporte |
| 3 | Leer TUTORIAS semana (Google Sheets) | Lee la hoja TUTORIAS |
| 4 | Agrupar por materia (Code) | Filtra la semana actual (lunes a domingo, hora de Bogotá) sin tutorías canceladas, agrupa por la columna `materia` y suma el total |
| 5 | Enviar reporte materia (Telegram) | Envía el resumen con formato al coordinador |

```
Motor ──► Reporte materia? ──► Leer TUTORIAS semana ──► Agrupar por materia ──► Enviar reporte materia
```

**Transformación de arrays:** las filas se filtran (`filter`) por fecha y estado, se consolidan en un objeto acumulador `{ materia: cantidad }` (`forEach`) y se convierten en líneas de texto ordenadas de mayor a menor (`Object.entries` → `sort` → `map`). Las materias que ofrecen los tutores activos aparecen aunque tengan 0 solicitudes, para que coordinación vea también las que no tienen demanda.

### Ejemplo de salida

```
📚 Resumen de Tutorías por Materia
Semana del 2026-11-30 al 2026-12-06
----------------------------
🧮 Matemáticas: 2
⚛️ Física: 1
💻 Programación: 1
🗄️ Bases de datos: 0
📊 Estadística: 0
----------------------------
📈 TOTAL SEMANA: 4
```

### Capturas

![Nodos nuevos del reporte en el canvas](docs/capturas/09_examen_nodos.png)
![Reporte por materia en Telegram](docs/capturas/10_examen_reporte.jpg)
![Fecha sin tutores: queda pendiente para coordinación](docs/capturas/11_examen_fecha_no_admitida.jpg)
![Mis tutorías con la nueva solicitud](docs/capturas/12_examen_mis_tutorias.jpg)
