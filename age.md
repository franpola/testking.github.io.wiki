# Altas, bajas y modificaciones
 
# 1. Funcionarios, personal laboral, residentes..
  
<details><summary>Altas</summary>

   1. **[AD]**   Crear usuario en OU  
   2. **[EX]**   Crear buzón en Exchange  
   3. **[GLPI]** Importar usuario LDAP
   4. **[GLPI]** Documentar en GLPI asociado

</details>   

<details><summary>Bajas</summary>

   1. **[AD]**  Verificar campo descripcion (fecha, notas..)
   2. **[AD]**  Quitar todos los permisos en "Miembro de"
   3. **[AD]**  Deshabilitar cuenta si no lo estuviera
   4. **[Ex]**  Se Deshabilita el buzón
   5. **[AD]**  Se mueve objeto a /CuentasdeBaja
   6. **[GLPI]** Documentar en GLPI asociado

</details>  

# 2. Personal externo, estancias..

## Altas
  
   1. **[AD]**   Crear usuario en OU
   2. **[ZMB]**  Crear buzón en Zimbra
   3. **[EX]**   Crear contacto en Exchange
   4. **[AD]**   Actualizar en AD /Descripcion , /Fecha expiracion y /Correo electronico
   5. **[GLPI]** Importar usuario LDAP
   6. **[GLPI]** Documentar en GLPI asociado
  
## Bajas  
  
   1. **[AD]** Verificar campo descripcion (fecha, notas..)
   2. **[AD]**  Quitar todos los permisos en "Miembro de"
   3. **[AD]**  Deshabilitar cuenta si no lo estuviera
   4. **[ZMB]**   Se elimina el buzón
   5. **[AD]**  Se mueve el objeto a /CuentasdeBaja
   6. **[GLPI]** Documentar en GLPI asociado

  
  
# 3. Modificaciones. Cambio de tipo de empleado.

## Para pases entre @isciii y @externos
 
  1. **[ZMB]** Crear buzon  
  2. **[EX]**  Exportar buzon a pst
  3. **[OTL]** Configurar buzon [ZMB] y añadir PST
  4. **[EX]**  Deshabilitar buzon
  5. **[EX]**  Crear contacto [ZMB]
  6. **[AD]**  Actualizar en AD /Descripcion , /Fecha expiracion y /Correo electronico
  7. **[GLPI]** Documentar en GLPI asociado
