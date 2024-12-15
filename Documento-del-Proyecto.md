<div class="markdown-heading"><h1 class="heading-element">natillas-hub</h1></div><ul>
<li>Grupo 2 (mañana)</li>
<li>Curso escolar: 2024/2025</li>
<li>Asignatura: Evolución y gestión de la configuración</li></ul>

Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item
-- | -- | -- | -- | -- | -- | --
[García Lama, Gonzalo](https://github.com/GonxKZ)| 48 | 15 | 1343 | 22 | [#3](https://github.com/natillas-hub/uvlhub/issues/3), [#6](https://github.com/natillas-hub/uvlhub/issues/6), [#14](https://github.com/natillas-hub/uvlhub/issues/14), [#22](https://github.com/natillas-hub/uvlhub/issues/22) | Download in different formats, Download All*, Advanced Filtering
[García Lergo, Horacio](https://github.com/horgarler)| 50 | 16 | 2323 | 20 | [#2](https://github.com/natillas-hub/uvlhub/issues/2), [#4](https://github.com/natillas-hub/uvlhub/issues/4), [#5](https://github.com/natillas-hub/uvlhub/issues/5), [#15](https://github.com/natillas-hub/uvlhub/issues/15), [#21](https://github.com/natillas-hub/uvlhub/issues/21) | View user Profile, Create Fakenodo
[García Ortiz, Carlos](https://github.com/Cargarort3)</li>| 55 | 12 | 964 | 16 | [#1](https://github.com/natillas-hub/uvlhub/issues/1), [#5](https://github.com/natillas-hub/uvlhub/issues/5), [#20](https://github.com/natillas-hub/uvlhub/issues/20), [#25](https://github.com/natillas-hub/uvlhub/issues/25), [#32](https://github.com/natillas-hub/uvlhub/issues/32) | Remember my Password, Create Fakenodo, Advanced Filtering*, Staging Area*
[González Ganfornina, Joaquín](https://github.com/joagongan)</li>| 41 | 9 | 592 | 16 | [#3](https://github.com/natillas-hub/uvlhub/issues/3), [#7](https://github.com/natillas-hub/uvlhub/issues/7), [#19](https://github.com/natillas-hub/uvlhub/issues/19) | Download in different formats, Staging Area
[Molina García, Rafael](https://github.com/rafmolgar2)</li>| 38 | 16 | 904 | 14 | [#1](https://github.com/natillas-hub/uvlhub/issues/1), [#7](https://github.com/natillas-hub/uvlhub/issues/7), [#24](https://github.com/natillas-hub/uvlhub/issues/24) | Remember my Password, Staging Area
[Vargas Muñiz, Alejandro](https://github.com/alevarmun1)</li>| 40 | 12 | 737 | 12 | [#2](https://github.com/natillas-hub/uvlhub/issues/2), [#4](https://github.com/natillas-hub/uvlhub/issues/4), [#23](https://github.com/natillas-hub/uvlhub/issues/23), [#32](https://github.com/natillas-hub/uvlhub/issues/32), [#38](https://github.com/natillas-hub/uvlhub/issues/38), [#41](https://github.com/natillas-hub/uvlhub/issues/41)| View user Profile, Download All
TOTAL | 272 | 80 | 6863 | 100 | 18 | 7

<p>⚠️ <b>Para acceder a un listado más detallado de los <em>Working Items</em>, <em>Tests</em> e Incidencias que ha realizado cada miembro del equipo hacer click aquí: <a href="https://hdvirtual.us.es/discovirt/index.php/s/iWc7jWZjEpzYRCE">Documento de Registros</a></b></p><br>

<p>La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:</p>
<ul>
<li><b>Horas:</b> Número de horas empleadas en el proyecto</li>
<li><b>Commits:</b> Commits realizados por cada miembro del equipo</li>
<li><b>LoC (líneas de código):</b> Líneas producidas por el equipo</li>
<li><b>Test:</b> Test realizados por el equipo</li>
<li><b>Issues:</b> Issues gestionadas dentro del proyecto</li>
<li><b>Work Item:</b> WI de los que se han hecho cargo los miembros del proyecto</li>
</ul>

<div class="markdown-heading"><h2 class="heading-element">Resumen ejecutivo (800 palabras aproximadamente)</h2></div>
<p>La presente sección contendrá información relevante sobre la ejecución del proyecto. En esta sección se describirá el trabajo realizado por el grupo, así como las decisiones que se han tomado para llevarlo a cabo.

Primero, debemos hablar de la documentación relevante que se ha realizado para la gestión del proyecto. Dicha documentación ha sido creada por el grupo, y se ha seguido su contenido durante el desarrollo del proyecto.

Primero, se creó el Acta Fundacional, donde encontramos información relevante sobre el proyecto, como el nombre del proyecto, sus integrantes, el objetivo del mismo, los recursos utilizados y los acuerdos del equipo. Además, se define un apartado de gestión de conflictos por si los miembros del grupo no cumplen con su trabajo.

Para la gestión del código, se idearon una política de Issues, una política de ramas, una política de revisión de pull requests y una política de commits. Además de esto, en dicho documento, se contempla la gestión de cambios y la gestión de incidencias y se definen brevemente los workflows usados para integración continua. Finalmente, en este documento se explica resumidamente cómo desplegar el proyecto.

También se elaboró un diario de grupo, en el que se describen las decisiones importantes y la información relevante de las reuniones del realizadas.

Finalmente, se creó un documento de registros, en el que se incluye información relevante sobre los Working Items, como su nivel de prioridad, los asignados para dicho Working Item y notas del desarrollo. En este documento, también se incluye información sobre los tests realizados por cada uno de los miembros del grupo y sobre las incidencias ocurridas durante el desarrollo del proyecto.

En cuanto a Integración Continua, además de los workflows originales, se añadió el workflow "Upload coverage test results to Coveralls". Este workflow se encarga de que cuando se realiza una pull request lanza todos los tests con pytest y sube los datos del coverage a coverall, mostrándonos además si ha subido o bajado.

En cuanto a los workflows de despliegue y construcción, se crearon el de desplegar el proyecto en Render y el de subida de imagen a DockerHub.


Durante el desarrollo del proyecto, se han realizado los siguientes Working Items:
- Staging area
- Advanced filtering
- Create Fakenodo
- Download all
- Download in different formats
- View user profile
- Remember my password

Además, para cada working item se realizaron tests unitarios, de carga y de interfaz. En el caso de que ocurriera un error durante el desarrollo de dicho Working Item, se seguía el proceso definido en la "Gestión de incidencias".</p>

<div class="markdown-heading"><h2 class="heading-element">Descripción del sistema (1.500 palabras aproximadamente)</h2></div>
<p>Se explicará el sistema desarrollado desde un punto de vista funcional y 
arquitectónico. Se hará una descripción tanto funcional como técnica de 
sus componentes y su relación con el resto de subsistemas. Habrá una 
sección que enumere explícitamente cuáles son los cambios que se han 
desarrollado para el proyecto.</p>

<div class="markdown-heading"><h2 class="heading-element">Visión global del proceso de desarrollo (1.500 palabras aproximadamente)</h2></div>
<p>Debe dar una visión general del proceso que ha seguido enlazándolo con las 
herramientas que ha utilizado. Ponga un ejemplo de un cambio que se 
proponga al sistema y cómo abordaría todo el ciclo hasta tener ese 
cambio en producción. Los detalles de cómo hacer el cambio vendrán en el
 apartado correspondiente.</p>

<div class="markdown-heading"><h2 class="heading-element">Entorno de desarrollo (800 palabras aproximadamente)</h2></div>
<p>Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las 
versiones usadas y qué pasos hay que seguir para instalar tanto su 
sistema como los subsistemas relacionados para hacer funcionar el 
sistema al completo. Si se han usado distintos entornos de desarrollo 
por parte de distintos miembros del grupo, también debe referenciarlo 
aquí.</p>

<div class="markdown-heading"><h2 class="heading-element">Ejercicio de propuesta de cambio</h2></div>
<p>Supongamos un caso práctico con el siguiente enunciado:<br>
<b>· Tras una reunión, se decide ampliar el proyecto dos semanas antes de la entrega final del M3 y añadir el Working Item <a href="https://github.com/diverso-lab/uvlhub/issues/31">Anonymize dataset (L)</a> y se decide asignar al compañero A su implementación y, al usuario B, los tests unitarios correspondientes. Asumimos que ambos usuarios tienen ya instalado y configurado el repositorio dentro de la rama develop.</b></p>
<p>- Lo primero sería ir al apartado de la wiki <a href="https://github.com/natillas-hub/uvlhub/wiki/Diario-del-Equipo">Diario del Equipo</a> y añadir el acta de dicha reunión, donde se añaden los detalles de esta decisión. Además, se añadirá una tabla para dicho WI en el documento de <a href="https://hdvirtual.us.es/discovirt/index.php/s/iWc7jWZjEpzYRCE">Registros</a>. Una vez esté todo bien documentado, se creará la Issue #XX en GitHub siguiendo las indicaciones estipuladas en la <a href="https://github.com/natillas-hub/uvlhub/wiki/Pol%C3%ADtica-de-Issues">Política de Issues</a> y se le asignará a los miembros A y B del equipo, añadiendo también información de lo que se necesita realizar, el milestone correspondiente (M3) y etiquetas correspondientes que categoricen el trabajo. En este caso se escogerían:<ul>
<li><b>code ⇒</b> dado que involucra código</li>
<li><b>Priority: High ⇒</b> ya que nos encontramos cerca de la entrega y no quedan más Issues por hacer</li>
<li><b>Complexity: Low ⇒</b> ya que se evaluó como tarea con baja carga de trabajo</li>
<li><b>test ⇒</b> dado que involucra la inclusión de tests</li></ul>

- El usuario A ejecuta localmente en su entorno de desarrollo los siguientes comandos, siguiendo las indicaciones establecidas en <a href="https://github.com/natillas-hub/uvlhub/wiki/Pol%C3%ADtica-de-Ramas">Política de Ramas</a>:<br>
```
git pull                   # Para actualizar la rama develop en caso de que hubiese cambios
git checkout -b feat/XX    # Siendo XX el id de la Issue correspondiente
```

- Después de realizar la tarea, el usuario A deberá comprobar que todos los cambios que ha realizado son correctos, que el código se encuentra libre de comentarios y anotaciones innecesarias y comprobar con la herramienta de Flake8 si está libre de malos olores. Cuando todo esté comprobado, este ejecuta los siguientes comandos para crear el commit con sus cambios, siguiendo las indicaciones establecidas en <a href="https://github.com/natillas-hub/uvlhub/wiki/Pol%C3%ADtica-de-Commits">Política de Commits</a>:<br>
```
git add .
git commit -m "feat(#XX): Add anonymize dataset feature"    # Siendo XX el id de la Issue correspondiente
git push --set-upstream origin feat/XX                      # Ya que la rama no se encuentra en origen
```

- El compañero B realiza los mismos pasos que en los últimos dos puntos (a salvo del git push, el cual ya no necesitaría el --set-upstream dado que ya existe la rama en origen). Supongamos que, al hacer los tests, el compañero B encuentra un error en el código. Puesto que aún se sigue trabajando en la Issue, no es necesario realizar otra Issue, tan sólo se comenta en la Issue ya realizada o, en su defecto, este mismo compañero realiza un fix para este error, el cual commiteará de la siguiente forma: 
```
git add .
git commit -m "fix(#XX): Fix anonymize dataset error"       # Siendo XX el id de la Issue correspondiente
git push
```

- Una vez todo esté terminado, se genera la pull request Feat/XX siguiendo las directrices de la <a href="https://github.com/natillas-hub/uvlhub/wiki/Pol%C3%ADtica-de-Pull-Requests">Política de Pull Requests</a>, asignando como revisor por lo menos a un tercer miembro C del equipo ajeno a dicha tarea. Este deberá importar localmente la rama y lanzar los test:
```
git pull                   # Para actualizar la rama develop en caso de que hubiese cambios
git checkout feat/XX       # Siendo XX el id de la Issue correspondiente
sudo systemctl start mariadb
sudo mysql -u root -p

# Aquí introducir contraseña y las líneas de código correspondientes para hacer
#    Drop y Create de las tablas de nuevo, ya que se han cambiado algunos modelos

flask db upgrade
rosemary db:seed
```
- En otra terminal, se debe arrancar el proyecto
```
flask run --host=0.0.0.0 --reload --debug
```
- Se accede a localhost:5000 y se comprueba manualmente que todo funciona, después, se vuelve a la primera terminal y ejecuta el siguiente comando, asegurándose así de que todos los tests funcionan como deberían.
```
rosemary test MODULO   # donde MODULO, es el módulo al que pertenezcan los tests
```
- El compañero C vuelve a la pull request en GitHub, la marca como revisada y añade un comentario si lo encuentra necesario. Revisa que todo esté correcto y hacer merge de la pull request.<br>
- Por último, se cierra la Issue en GitHub y se actualiza el documento de <a href="https://hdvirtual.us.es/discovirt/index.php/s/iWc7jWZjEpzYRCE">Registros</a> marcando el WI como closed y rellenando con información y anotaciones sobre el desarrollo, en caso de haber encontrado algún problema u obstáculo también se deberá dejar constancia sobre el mismo y explicar qué decisiones se han tomado al respecto. 
</p>

<div class="markdown-heading"><h2 class="heading-element">Conclusiones y trabajo futuro</h2></div>
Se enunciarán algunas conclusiones y se presentará un apartado sobre las 
mejoras que se proponen para el futuro (curso siguiente) y que no han 
sido desarrolladas en el sistema que se entrega