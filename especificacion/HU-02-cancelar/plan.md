# HU-02 · Cancelar una reserva

**Como** estudiante **quiero** cancelar una reserva **para** liberar el laboratorio cuando ya no lo voy a usar.

## Criterios de aceptación

- **CA-06 · Cancelación a tiempo.** Dado un estudiante con una reserva registrada, cuando la cancela con la anticipación mínima requerida, entonces la reserva queda cancelada.
  [NECESITA ACLARACIÓN: ¿con cuánta anticipación mínima se puede cancelar una reserva?]
  [NECESITA ACLARACIÓN: después de cancelar, ¿qué pasa con el laboratorio y con el límite de reservas del estudiante?]
- **CA-07 · Cancelación tardía.** Dado un estudiante con una reserva registrada, cuando intenta cancelarla con menos anticipación que la mínima, entonces el sistema rechaza la cancelación con el mensaje «Ya no es posible cancelar la reserva».
- **CA-08 · Reserva de otra persona.** Dado una reserva registrada a nombre de un estudiante, cuando otro estudiante intenta cancelarla, entonces el sistema responde según lo que defina el cliente.
  [NECESITA ACLARACIÓN: ¿puede un estudiante cancelar la reserva de otro? ¿Qué mensaje se muestra?]
- **CA-09 · Reserva inexistente.** Dado un número de reserva que no está registrado, cuando un estudiante intenta cancelarlo, entonces el sistema rechaza la cancelación con el mensaje «La reserva no existe».

## Fuera de alcance

- Modificar el horario o el laboratorio de una reserva.
