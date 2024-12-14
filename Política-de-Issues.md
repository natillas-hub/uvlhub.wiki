Los títulos de las Issues deberán seguir la estructura ‘TIPO: TAREA’ donde:

**TIPO** será una de las siguientes conforme a la naturaleza del commit:
   * FEAT: Para cada nueva funcionalidad que se tenga que realizar.
   * TEST: Tests que cubrirán las funcionalidades agregadas.
   * FIX: Para correcciones de errores de features previamente realizadas.
   * DOCS: Para subidas o actualizaciones de documentos del repositorio.

<hr>

**TAREA** será una corta frase escrita en inglés con las siguientes directrices:
No usar puntos finales ni suspensivos al final del título.

Las descripciones deben estar bien desarrolladas y deben incluir toda la información necesaria para que cualquier miembro pueda realizar la tarea sin recurrir a otros servicios.

La documentación y los workflows se subirán o modificarán directamente a main mediante un commit sin necesidad de ninguna issue y luego se trasladarán a develop mediante un merge.

<hr>
Además, se hará uso de etiquetado para categorizar estas Issues y para asignarles prioridades y señalizar las estimaciones de carga de trabajo. Estas son:

* ### Para marcar el tipo de tarea:
   * **code ⇒** Involucra hacer código
   * **enhancement ⇒** Se aplica una mejora a un código existente
   * **fix ⇒** Se solicita un arreglo de un código existente
   * **test ⇒** Involucra realizar tests
   * **documentation ⇒** Involucra subida de documentación

* ### Para marcar la carga de trabajo (de mayor a menor):
   * **Complexity: High 🔼**
   * **Complexity: Medium ▶️**
   * **Complexity: Low 🔽**

* ### Para marcar la urgencia (de mayor a menor):
   * **Priority: High ⚠️**
   * **Priority: Medium**
   * **Priority: Low**
