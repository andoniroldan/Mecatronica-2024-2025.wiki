## Montaje de un Coche con Orugas en FreeCAD

Para el pryecto de la asignatura de Mecatrónica de un robot bombero, se utilizó **FreeCAD** para montar un coche con orugas, compuesto por varias piezas que ya estaban creadas pero separadas en formato STL. El objetivo era ensamblar estas piezas y hacer algunos ajustes, como la creación de agujeros para montar una base superior y otras funciones necesarias para el funcionamiento del coche. A continuación, se explica el proceso detallado, así como los problemas encontrados y las soluciones aplicadas.

### Proceso de Montaje

1. **Importación de Piezas:**
   Las piezas individuales del coche, tales como el chasis, las orugas y los ejes, fueron diseñadas previamente y se encontraban en formato **STL**. Estas piezas fueron importadas a FreeCAD para iniciar el proceso de ensamblaje.

2. **Posicionamiento y Alineación:**
   Se utilizó el entorno de trabajo de **Part Design** para colocar las piezas en su disposición final.

### Problema con los Agujeros en Piezas STL

Una de las dificultades encontradas al trabajar con las piezas en formato STL fue la **incapacidad de realizar agujeros directamente sobre ellas**, ya que las piezas STL están representadas como mallas (**meshes**), no como sólidos. FreeCAD permite manipular estas mallas, pero no tiene las mismas capacidades para operar sobre ellas que lo tendría con un objeto sólido.

#### Solución al Problema de los Agujeros

Para poder hacer agujeros en las piezas STL, se llevó a cabo el siguiente proceso:

1. **Convertir de Mesh a Objeto:**
   Primero, las piezas STL fueron convertidas de malla a objeto. Esto se logró utilizando la herramienta de **Part → Create shape from Mesh** en FreeCAD. Este paso convierte la malla triangular en una forma geométrica (Shape) que puede ser editada más fácilmente.

2. **Convertir a Sólido:**
   Posteriormente, la forma obtenida se convirtió en un **sólido** utilizando la opción **Part → Convert to Solid**. Esta conversión es esencial porque solo los objetos sólidos pueden ser modificados de manera convencional en FreeCAD, permitiendo realizar operaciones como el corte o la creación de agujeros.

3. **Creación de Agujeros:**
   Con el objeto convertido a sólido, ya fue posible realizar operaciones como la creación de agujeros. Se usaron las herramientas estándar de **Part Design** para crear los agujeros necesarios para enlazar la base superior con los bumpers del coche.

4. **Revisión y Exportación:**
   Después de realizar los agujeros y verificar que las piezas encajaran correctamente, el ensamblaje completo fue revisado en FreeCAD. Finalmente, las piezas modificadas se exportaron nuevamente en formato STL para su impresión 3D.

### Medición y Diseño Adicional para Montaje de Componentes

Este proyecto forma parte del **proyecto principal de la asignatura de Mecatrónica**, en el que se está diseñando y construyendo un **robot bombero**. Además del montaje del coche con orugas, una de las tareas clave fue el diseño de una estructura adicional que sirviera como base para montar diversos componentes electrónicos que controlarán el robot y le permitirán realizar tareas de extinción de incendios. Esta parte fue especialmente importante ya que la planificación de los espacios disponibles en el chasis fueron fundamentales para asegurarse de que los componentes encajaran correctamente.

#### Necesidades del Diseño

Para el robot bombero, es esencial contar con un sistema de control que integre componentes como:

- **Arduino**: para la lógica de control del robot.
- **Controlador de motores**: para gestionar el movimiento de las orugas producido por los motores del robot.
- **Batería**: fuente de energía para todos los componentes electrónicos.
- **Cámara FPV (First Person View)**: para permitir que el robot se controle de forma remota y que su operario pueda ver en tiempo real lo que está ocurriendo en el entorno.

Para montar estos componentes de forma adecuada, se necesitaba una **plataforma adicional** que encajara sobre el chasis principal del coche con orugas. Esta plataforma debía cumplir con varios requisitos:

1. **Suficiente espacio** para alojar todos los componentes electrónicos sin que interfieran entre sí.
2. **Accesibilidad** para poder realizar ajustes o reparaciones en los componentes.
3. **Estabilidad** para evitar que los componentes se movieran o sufrieran daños durante el funcionamiento del robot.
1. **Precisión** para atornillar los componentes electrónicos a la base.

#### El Proceso de Medición

El primer paso para diseñar la plataforma superior fue realizar una **medición precisa** del espacio disponible en el chasis del coche con orugas. Gracias a la posibilidad de trabajar con piezas ya ensambladas en FreeCAD, se obtuvieron las dimensiones exactas de la base del robot, lo que permitió planificar con precisión dónde ubicar cada componente.

- Se midieron las distancias entre los bumper (trasero y delantero) para asegurar que la plataforma superior encajara correctamente.
- También se tomaron en cuenta las posiciones de las orugas y otros componenetes, para asegurarse de que la nueva plataforma no los bloqueara o hiciera interferencias con los mecanismos móviles.

#### Planificación del Diseño de la Parte Superior

Una vez obtenidas las medidas del chasis, se comenzó a planificar el diseño de la parte superior donde se montarían los componentes electrónicos:

- **Arduino**: Se decidió que el Arduino se colocaría en una posición accesible para facilitar su programación y mantenimiento. Además, se necesitaba espacio suficiente para asegurar una ventilación adecuada.
  
- **Controlador de motores**: Este componente debía contar con suficiente espacio para evitar sobrecalentamientos, ya que en las pruebas se observó que adquiría temperaturas muy altas. También fue importante tener en cuenta las conexiones eléctricas entre el controlador de motores, el arduino y los motores, resolviéndolo haciendo agujeros en la base por los que pasar los cables.

- **Batería**: La batería se colocaría en la parte delantera para equilibrar el peso del robot con el depósito de agua, que esta colocado más atras del centro de gravedad y proporcionar una distribución de peso eficiente para subir cuestas pronunciadas.

- **Cámara FPV**: La cámara fue colocada en una posición que permitiera una vista clara y sin obstrucciones del entorno. Además, se planteó un sistema de sujeción estable para evitar que la cámara se moviera durante las maniobras del robot.

Este proceso de medición y planificación no solo permitió definir el espacio disponible en el chasis, sino que también proporcionó una visión clara de cómo cada componente debía conectarse con los demás. Al integrar estos detalles, fue posible anticipar los desafíos de diseño y evitar interferencias entre los distintos sistemas del robot.

#### Impacto en el Diseño Final

Gracias a las mediciones precisas obtenidas en FreeCAD, se pudieron determinar las dimensiones exactas de la plataforma superior, lo que permitió definir con precisión las piezas necesarias para montar los componentes electrónicos.

Este proceso es un ejemplo claro de cómo las herramientas de CAD, como FreeCAD, no solo sirven para diseñar y ensamblar piezas mecánicas, sino también para planificar y adaptar el diseño de un robot a sus necesidades funcionales. La medición precisa y la planificación anticipada son fundamentales para garantizar que el robot bombero pueda cumplir con sus tareas de manera eficiente y segura.
Un buen trabajo en FreeCAD además prevendrá el malgasto de material PLA.

### Conclusión

El uso de FreeCAD para montar el coche con orugas fue una experiencia educativa en la que se aprendió a trabajar con piezas y el manejo de las mallas STL y su conversión a sólidos. La conversión de mallas a sólidos resultó ser crucial para realizar modificaciones como la creación de agujeros, que son fundamentales para el ensamblaje funcional de las piezas. Además, el proceso de medición y planificación de la parte adicional para montar los componentes electrónicos demostró ser una de las aplicaciones más útiles de FreeCAD, ayudando a garantizar la correcta integración del sistema en el proyecto del **robot bombero**. Este proceso resalta la importancia de comprender las diferencias entre mallas y sólidos al trabajar con software de modelado 3D y cómo la medición precisa es clave para el diseño de robots funcionales y eficientes.
