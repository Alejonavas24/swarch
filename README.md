Manuel Alejandro Navas Bohorquez

1) Mantenibilidad / Modificabilidad:
     facilidad para cambiar funcionalidades con bajo costo y bajo riesgo.
2) Escalabilidad
     capacidad de manejar más carga (usuarios/requests) manteniendo niveles aceptables de servicio. al ser monolito, el escalado horizontal suele ser la rteplicacion del monolito en m,as maquinas. La BD MySQL puede convertirse en el cuello de botella principal.
3) Rendimiento
    el flujo por capas agrega “saltos” lógicos, pero el costo real normalmente viene de la base de datos. Tener repositories y services claros ayuda a optimizar consultas y reducir round-trips.
4) Desplegabilidad
     facilidad para construir, desplegar, configurar y operar el sistema. con dos componentes bien definidos (monolito y BD) es sencillo empaquetar El monolito es una sola unidad de despliegue, lo que simplifica el pipeline inicial.
5) Posibilidad de ser testeado
      facilidad para verificar comportamiento mediante pruebas . la capa services permite pruebas unitarias sin web/UI; repositories facilitan pruebas de integración con BD. La separación en capas hace más viable usar mocks en límites bien definidos.

   <img width="327" height="1137" alt="mermaid-diagram (1)" src="https://github.com/user-attachments/assets/17e9679e-1234-4cb1-bb16-6726b21ccf3b" />
