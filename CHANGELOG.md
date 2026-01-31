# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/).

## [Unreleased]

### Added

- **Fecha de vencimiento (Due Date) para notas**: Nueva funcionalidad que permite asignar una fecha y hora de vencimiento a cada nota.

  **Descripcion de la funcionalidad:**
  Los usuarios ahora pueden establecer una fecha limite para sus notas, lo que facilita el seguimiento de tareas pendientes y recordatorios importantes. La fecha de vencimiento es completamente opcional y puede ser agregada tanto al crear una nueva nota como al editar una existente.

  **Como usar la funcionalidad:**
  1. Al crear o editar una nota, se muestra un nuevo campo etiquetado "Fecha de vencimiento (opcional)" debajo del area de contenido.
  2. El campo utiliza un selector de fecha y hora (`datetime-local`) que permite elegir el dia y la hora exacta de vencimiento.
  3. Para agregar una fecha de vencimiento, simplemente selecciona la fecha y hora deseada en el selector.
  4. Para eliminar una fecha de vencimiento existente, borra el valor del campo y guarda la nota.
  5. Si no se selecciona ninguna fecha, la nota se guarda sin fecha de vencimiento.

  **Como se visualiza:**
  - En las tarjetas de notas (`NoteCard`), las notas con fecha de vencimiento muestran un indicador visual con:
    - Un icono de calendario en color ambar/dorado
    - El texto "Vence:" seguido de la fecha y hora formateada (ejemplo: "Vence: 15 feb 2026, 14:30")
  - Este indicador aparece entre el contenido de la nota y la barra inferior con la fecha de actualizacion y los botones de accion.
  - Las notas sin fecha de vencimiento no muestran este indicador.

  **Detalles tecnicos:**
  - El campo `dueDate` se almacena como timestamp (numero en milisegundos) en el tipo `Note` (`src/types.ts`)
  - El valor es opcional (`dueDate?: number`)
  - Se persiste junto con el resto de datos de la nota en `localStorage`
  - La conversion entre el formato del input (`datetime-local`) y el timestamp se maneja automaticamente
