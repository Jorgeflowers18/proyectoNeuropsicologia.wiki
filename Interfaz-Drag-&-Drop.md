###  Definición
Las interfaces DRAG & DROP permiten el arrastre de los archivos desde un directorio hasta un zona para soltar el archivo dentro de una página web, posibilitando la carga del o los archivos correspondientes.

Esta técnica facilita la interacción del usuario con la aplicación, es empleado tanto en tecnologías Android e iOS como en HTML:5, y se aplica a elementos contenedores de imágenes, títulos y párrafos.

Actualmente esta función no solo aplica para la carga de archivos, si no que también es empleado en plataformas empleadas para la creación de sitios web y de esta manera facilitando el diseño de la misma como en el caso de Wix donde permite al usuario arrastrar botones, agregar imágenes, editar bordes o el tamaño de las cosas sin necesidad de tener conocimientos básicos de programación.

Mediante la programación los pasos para configurar una interfaz Drag & Drop consiste en:

1. Definir la zona donde se podrá soltar el archivo

Es necesario configurar un evento drop en el objeto sobre el cual se soltará el objeto arrastrado. Este evento llamará una función global ondrop que recibe los datos del objeto arrastrado. El siguiente código muestra cómo se hace con un elemento <div>

`<div id="drop_zone" ondrop="dropHandler(event);">`
  `<p>Arrastra y suelta uno o más archivos a esta zona ...</p>`
`</div>`

Normalmente, una aplicación incluirá una función de gestión de eventos dragover en el elemento objetivo del arrastre y esa función desactivará el comportamiento de arrastre por defecto del browser. Para añadir esta función necesita incluir una función global ondragover:

`<div id="drop_zone" ondrop="dropHandler(event);" ondragover="dragOverHandler(event);">
  <p>Arrastra y suelta uno o más archivos a esta zona ...</p>
</div>`

Por último, puede que una aplicación quiera personalizar el estilo del elemento objetivo del arrastre para indicar visualmente que es una zona drag and drop. En este ejemplo, el elemento objetivo usa el siguiente estilo:

`#drop_zone {
  border: 5px solid blue;
  width:  200px;
  height: 100px;
}`

2. Procesar la acción del drop

El evento drop se ejecuta cuando el usuario suelta el o los archivos. En el siguiente manejador, si el navegador sorporta la interfaz DataTransferItemList , el método getAsFile() se utiliza para acceder cada fichero; de lo contrario la propiedad DataTransfer de la interfaz files es usada para acceder cada archivo.

`function dropHandler(ev) {
  console.log('Fichero(s) arrastrados');

  // Evitar el comportamiendo por defecto (Evitar que el fichero se abra/ejecute)
  ev.preventDefault();

  if (ev.dataTransfer.items) {
    // Usar la interfaz DataTransferItemList para acceder a el/los archivos)
    for (var i = 0; i < ev.dataTransfer.items.length; i++) {
      // Si los elementos arrastrados no son ficheros, rechazarlos
      if (ev.dataTransfer.items[i].kind === 'file') {
        var file = ev.dataTransfer.items[i].getAsFile();
        console.log('... file[' + i + '].name = ' + file.name);
      }
    }
  } else {
    // Usar la interfaz DataTransfer para acceder a el/los archivos
    for (var i = 0; i < ev.dataTransfer.files.length; i++) {
      console.log('... file[' + i + '].name = ' + ev.dataTransfer.files[i].name);
    }
  }

  // Pasar el evento a removeDragData para limpiar
  removeDragData(ev)
}`

3. Prevenir el comportamiento default de arrastrado en el navegador

El siguiente evento dragover llama a  preventDefault() para deshabilitar (turn off) la respuesta estandar drag-and-drop del browser.

`function dragOverHandler(ev) {
  console.log('File(s) in drop zone');

  // Prevent default behavior (Prevent file from being opened)
  ev.preventDefault();
}`

4. Limpieza

Se elimina los datos que fueron soltados en la zona de carga.

`function removeDragData(ev) {
  console.log('Removing drag data')

  if (ev.dataTransfer.items) {
    // Use DataTransferItemList interface to remove the drag data
    ev.dataTransfer.items.clear();
  } else {
    // Use DataTransfer interface to remove the drag data
    ev.dataTransfer.clearData();
  }
}`