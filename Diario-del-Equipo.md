<div class="markdown-heading"><h1 class="heading-element">natillas-hub</h1></div><ul>
<li>Grupo 2 (mañana)</li>
<li>Curso escolar: 2024/2025</li>
<li>Asignatura: Evolución y gestión de la configuración</li></ul>

<div class="markdown-heading"><h2 class="heading-element">Miembros del 
equipo:</h2><ul>
<li><a href="https://github.com/GonxKZ">García Lama, Gonzalo</a></li>
<li><a href="https://github.com/horgarler">García Lergo, Horacio</a></li>
<li><a href="https://github.com/Cargarort3">García Ortiz, Carlos</a></li>
<li><a href="https://github.com/joagongan">González Ganfornina, Joaquín</a></li>
<li><a href="https://github.com/rafmolgar2">Molina García, Rafael</a></li>
<li><a href="https://github.com/alevarmun1">Vargas Muñiz, Alejandro</a></ul></div>

Resumen de total de reuniones empleadas en el equipo

- Total de reuniones: 9
- Total de reuniones presenciales: 2
- Total de reuniones virtuales: 7
- Total de tiempo empleado en reuniones presenciales: 3 horas
- Total de tiempo empleado en reuniones virtuales: 11 horas


# Lista de Actas

## ACTA 2024-01
	
**Asistentes:** Alejandro, Carlos, Gonzalo, Horacio, Joaquín, Rafael<br><br>
### Acuerdos tomados:
- **Acuerdo 2024-11-09:**

Nos reunimos para reformar el acta fundacional en una versión más completa en cuanto a políticas de código y trabajo, además discutimos cómo distribuir los primeros Working Items con el objetivo de presentarlos el 13/11/2024 para la defensa del M2. Estos fueron los Working Items seleccionados y sus asignaciones:<ul>
<li>Remember my password(L): Carlos y Rafael</li>
<li>Multiple login(L): Horacio y Alejandro</li>
<li>Download in different formats(M): Joaquín y Gonzalo</li></ul>

También decidimos algunos aspectos genéricos del proyecto:<ul>
<li>Preparamos los workflows iniciales de python lint para código limpio, pytest para lanzamiento de tests, Codacy para análisis continuo de código y render para despliegue.</li></ul>

Temas como modificaciones al docker o añadir nuevos workflows los planteamos de cara a más adelante.

<hr>

## ACTA 2024-02
    
**Asistentes:** Alejandro, Horacio<br><br>
### Acuerdos tomados:
- **Acuerdo 2024-11-11:**

Ante algunos problemas con la implementación del working item “Multiple login(L)”, se decidió dejarlo de lado temporalmente, sus miembros asignados pasaron a intentar empezar a abordar el working item “Download all (M)” incluso sino se presentarán ninguno funcionalmente para la defensa.

<hr>

## ACTA 2024-03
    
**Asistentes:** Alejandro, Carlos, Gonzalo, Horacio, Joaquín, Rafael<br><br>
### Acuerdos tomados:
- **Acuerdo 2024-11-12:**

El día antes de la defensa conseguimos tener listos y desplegados 2 de los working items seleccionados, los otros 2 empezados se tienen en sus respectivas ramas de desarrollo para mostrar el avance de esa forma durante la defensa.

Además se aceptó la propuesta de Gonzalo de autoasignarse el working item “Advanced filtering (H)”.

<hr>

## ACTA 2024-04
    
**Asistentes:** Carlos, Gonzalo, Horacio<br><br>
### Acuerdos tomados:
- **Acuerdo 2024-11-26:**

Hemos decidido implementar un workflow similar a “Run tests” que subirá los resultados del coverage a la página web Coverall. Gonzalo se encargará de esta implementación.

<hr>

## ACTA 2024-05
    
**Asistentes:** Alejandro, Horacio<br><br>
### Acuerdos tomados:
- **Acuerdo 2024-11-27:**

Tras enfrentarse al Working Item “Multiple login(L)” y una tutoría, se volvió a evaluar su carga de trabajo y estimamos que no se correspondía a la establecida originalmente. Es por eso que, dado los criterios por los que se nos evalúan, decidimos cambiar este Working Item por otro del mismo nivel: “View user profile(L)”.

<hr>

## ACTA 2024-06
    
**Asistentes:** Alejandro, Carlos, Gonzalo, Horacio, Joaquín, Rafael<br><br>
### Acuerdos tomados:
- **Acuerdo 2024-11-30:**

Nos reunimos para reformar por última vez el acta fundacional, separando las políticas y planes de gestión de esta para añadirlos en su lugar a la wiki del proyecto.
Al mismo tiempo asignamos los woking items que quedaban:<ul>
<li>Fakenodo(H): Carlos y Horacio</li>
<li>Staging Area(L): Joaquín y Rafael</li></ul>

También nos dividimos tareas para la realización de tests de selenium y locust de los WI:<ul>
<li>Remember my password(L): Carlos</li>
<li>View user profile(L): Horacio</li>
<li>Download in different formats(M): Joaquín</li>
<li>Download all (M): Alejandro</li>
<li>Staging Area(H): Rafael</li>
<li>Advanced filtering (H): Gonzalo</li></ul>

<hr>

## ACTA 2024-07
    
**Asistentes:** Carlos, Horacio<br><br>
### Acuerdos tomados:
- **Acuerdo 2024-12-09:**

Se ha detectado un error en la implementación del working item “Download all (M)”, donde se descargan todos los datasets del usuario actual en lugar de todos los publicados en la página, la incidencia ha sido analizada y asignada a Carlos.

<hr>

## ACTA 2024-08
    
**Asistentes:** Alejandro, Carlos, Gonzalo, Horacio<br><br>
### Acuerdos tomados:
- **Acuerdo 2024-12-10:**

Se ha detectado un par de fallos en tests de selenium de “Download all (M)” y “Advanced filtering (H”), la incidencia ha sido analizada y asignada a Alejandro y Carlos.

<hr>

## ACTA 2024-09
    
**Asistentes:** Alejandro, Carlos, Horacio<br><br>
### Acuerdos tomados:
- **Acuerdo 2024-12-14:**

Hemos decidido añadir un último workflow que suba la imagen docker del proyecto a dockerhub. Alejandro se encargará de esta implementación

## ACTA 2024-10
    
**Asistentes:** Alejandro, Carlos, Rafael, Horacio<br><br>
### Acuerdos tomados:
- **Acuerdo 2024-12-15:**

Nos propusimos enviar finalmente todo el trabajo de develop a main, para finalizar la entrega con una última release. Sin embargo la subida de imagen a docker hub dio un fallo, que trás analizar la incidencia descubrimos que era por un pequeño error de falta de carácteres en el archivo. Alejandro se encargo de arreglar la incidencia en pocos minutos, y la imagen se subio junto con una release


## ACTA 2024-11
    
**Asistentes:** Alejandro, Carlos, Joaquín, Gonzalo, Horacio, Rafael<br><br>
### Acuerdos tomados:
- **Acuerdo 2024-12-15:**

Por cuestiones estéticas se ha decidido cambiar el texto correspondiente de establecer las preguntas de seguridad.

