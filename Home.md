# 📘 Definición del problema

Los estudiantes suelen tener dificultades para recordar fechas de entrega, priorizar tareas y organizar sus pendientes académicos.  
Esto genera estrés, olvidos y una mala gestión del tiempo.

La aplicación **App de Gestión de Tareas** busca ofrecer una herramienta sencilla para registrar tareas, asignar fechas de entrega y recibir recordatorios que ayuden a mejorar la productividad.

---

# 🎯 Objetivos

## Objetivo general
Desarrollar una aplicación móvil que permita a los estudiantes organizar sus tareas y gestionar recordatorios de manera efectiva.

## Objetivos específicos
1. Permitir al usuario registrar tareas con título, descripción y fecha de entrega.  
2. Enviar recordatorios de tareas pendientes.  
3. Permitir marcar las tareas como completadas.  
4. Mostrar un historial de tareas realizadas.  
5. Sincronizar la información con Firebase para almacenamiento en la nube.

---

# ⚙️ Requerimientos funcionales

1. El sistema debe permitir agregar tareas.  
2. El sistema debe permitir editar una tarea existente.  
3. El sistema debe permitir eliminar tareas.  
4. El sistema debe mostrar todas las tareas activas.  
5. El sistema debe permitir marcar tareas como completadas.  
6. El sistema debe mostrar las tareas completadas en un historial.  
7. El sistema debe permitir establecer fechas de entrega.  
8. El sistema debe enviar notificaciones de recordatorio.  
9. El sistema debe almacenar los datos en Firebase.  
10. El sistema debe permitir visualizar las tareas por fecha o materia.

---

# ⚙️ Requerimientos no funcionales

1. La interfaz debe ser intuitiva y fácil de usar.  
2. La aplicación debe ser rápida y ligera.  
3. Los datos deben guardarse de forma segura en Firebase.  
4. La app debe ser compatible con Android 8.0 o superior.  
5. La app debe mantener la información sincronizada en tiempo real.

---

# 👤 Historias de usuario

1. **HU01:** Como estudiante, quiero agregar una tarea con fecha de entrega para organizar mi semana.  
2. **HU02:** Como estudiante, quiero recibir un recordatorio de mis tareas próximas.  
3. **HU03:** Como estudiante, quiero marcar tareas como completadas para llevar control.  
4. **HU04:** Como estudiante, quiero ver todas mis tareas pendientes en una lista.  
5. **HU05:** Como estudiante, quiero poder editar el contenido de una tarea.  
6. **HU06:** Como estudiante, quiero eliminar tareas que ya no necesito.  
7. **HU07:** Como estudiante, quiero ver un historial de tareas completadas.  
8. **HU08:** Como estudiante, quiero que mis datos se guarden en la nube.  
9. **HU09:** Como estudiante, quiero una interfaz sencilla.  
10. **HU10:** Como estudiante, quiero poder buscar mis tareas por nombre o fecha.  
11. **HU11:** Como estudiante, quiero recibir una alerta si una tarea está próxima a vencer.  
12. **HU12:** Como estudiante, quiero poder iniciar sesión (en versiones futuras).  
13. **HU13:** Como estudiante, quiero filtrar tareas por materia.  
14. **HU14:** Como estudiante, quiero que la app funcione sin internet temporalmente.  
15. **HU15:** Como estudiante, quiero ver la fecha actual en la pantalla principal.

---

# 🎨 Mockups (Figma)

🔗 [Ver diseño completo en Figma](https://www.figma.com/design/9tR7vJjz5e8VUhHC6jvRva/Sin-t%C3%ADtulo?node-id=0-1&t=4HZahEEs3aZSj7XE-1)

**Pantallas incluidas:**
1. Pantalla de inicio (lista de tareas)
2. Pantalla de agregar tarea
3. Pantalla de historial de tareas completadas

---

# 📅 Próximos pasos

- Implementar la app en Android Studio  
- Conectar con Firebase Firestore  
- Aplicar el patrón MVVM
