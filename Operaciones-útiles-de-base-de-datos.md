# Borrar completamente una cita

Primero tendrás que preparar la consulta que seleccionará las citas a borrar, por ejemplo:
-- Todas las citas con lugar confidencial
`select id from cita where indPrivacidad = 0`

Después se aplicará esta misma consulta para eliminar todas las referencias a la cita:
`delete from aso_cita_clase_edad_sexo where cita_id in (select id from cita where indPrivacidad = 0);

delete from aso_cita_observador where cita_id in (select id from cita where indPrivacidad = 0);

delete from cita_historico where cita_id in (select id from cita where indPrivacidad = 0);

delete from fichero where cita_id in (select id from cita where indPrivacidad = 0);`

Por último, finalmente se eliminan las citas:
`delete from cita where indPrivacidad = 0;`