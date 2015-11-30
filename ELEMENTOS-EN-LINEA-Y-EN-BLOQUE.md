En HTML los elementos pueden ser clasificados de varias maneras, por ejemplo: según el doctype, según su estructura, según su función, entre otras.

Por ahora sólo vamos a mencionar que según su estructura pueden sub-dividirse en otros 3 grupos: básicos, de cabecera y de cuerpo.

Los básicos son aquellos que conforman primariamente el HTML. Sin éstos no existe el HTML como tal, por ejemplo para un documento normal son: html, head, body.

Los de cabecera son aquellos que están dentro de la etiqueta <head> y contienen información relevante para el funcionamiento del documento, por ejemplo: title, base, meta, link, style, script, object, entre otros.

Los de cuerpo son aquellos que están dentro de la etiqueta <body> y estructuran el contenido de un documento. Estos pueden dividirse principalmente en elementos en bloque (block elements) y en elementos en línea (inline elements). (Existen elementos que tienen dobles clasificaciones, así también existen elementos que son subordinados).

La diferencia entre ambos está dada por el Modelo de contenido, por el Formato y la Direccionalidad, en esta reseña nos vamos a centrar en las dos primeras:

Modelo de contenido: los elementos en bloque pueden contener elementos en línea y a otros elementos en bloque. A su vez los elementos en línea pueden contener otros datos y elementos en línea, pero no elementos en bloque. En esta distinción está relacionada la idea de que los elementos en bloque crean estructuras “más grandes” que los elementos en línea.

Formato: Los elementos en bloque tienen por defecto un formato diferente que el de los elementos en línea. Generalmente, los elementos en bloque comienzan en una nueva línea, y los elementos en línea no. Es decir, cada vez que existe un elemento en bloque, existe un salto de línea asociado a él.

(ambas diferenciaciones están casi textualmente sacadas de “HTML 4.01 Specification”).

Los elementos en línea son:

a		define un anchor (anclaje) (o hipervínculo)

abbr		define una forma abreviada de una palabra o de una frase

acronym		una abreviatura que incluye las letras iniciales de una frase

b	se desaconseja el uso	indica que el texto debe ser representado con bold (o negrita).

basefont	desaprobado	permite cambiar algunas propiedades del texto

bdo		bi-directional override – anulación del algoritmo bidireccional (en referencia a la dirección de la escritura).

big	se desaconseja el uso	muestra el texto marcado con un tamaño de fuente más grande.

br		line Break – Ruptura (o salto) de línea

cite		marca una referencia a una fuente, o el autor de un texto citado.

code		sirve para marcar el código de un programa.

dfn		sirve para marcar el término que se quiere definir.

em		emphasis – énfasis

font	desaprobado	indica el tamaño, color, o fuente del texto que contiene.

i	se desaconseja el uso	muestra el texto marcado con un estilo en cursiva o itálica (no tiene un uso semántico, sólo visual).

img		imagen

input		elemento que se utiliza para capturar la información del usuario (dependiendo del contexto varía).

kbd		marca el texto que debe introducir el usuario.

label		el elemento label (etiqueta) asocia un rótulo o etiqueta a un campo de un formulario.

q		(short quotations) cita corta.

s	desaprobado	(strike-through) tachado (no tiene un uso semántico, sólo visual).

samp		sirve identificar una muestra de los caracteres que forman la salida o el resultado de algún proceso (por ejemplo de un programa de computación).

select		crea un contenedor mediante el cual los usuarios pueden seleccionar de una lista de opciones.

small	se desaconseja el uso	aplica al texto marcado un tamaño de fuente más pequeño.

span		(abarcar). Es un contenedor genérico en línea. Sirve para para aplicar estilo al texto o agrupar elementos en línea

strike	desaprobado	muestra el texto tachado con una linea horizontal.

strong		sirve para marcar con especial énfasis las partes más importantes de un texto.

sub		crea un subíndice posicionando el texto marcado por debajo de la linea.

sup		crea un superíndice posicionando el texto marcado por encima de la linea.

textarea		similar a input crea un control de entrada de texto multilínea.

tt	se desaconseja el uso	sirve para representar como texto de teletipo (teletype) o ancho fijo.

u	desaprobado	muestra el texto subrayado.

var		marca variables de programas y similares.


Los elementos en bloque son:

address		es el elemento encargado de contener la información de contacto con los autores del documento.

blockquote		(cita en bloque). Crea citas en bloque, marca las citas a otros autores o documentos.

center	desaprobado	el elemento center (centro) crea una caja en bloque con el contenido centrado. En realidad es equivalente a un div con align=”center”.

dir	desaprobado	el elemento DIR fue diseñado para crear listas multicolumna de directorios.

div		(de “division” – división). Es un elemento en bloque genérico y sirve para crear secciones o agrupar contenidos.

dl		(de “definition list” – lista de definición). Crea una lista de definiciones.

fieldset		el elemento fieldset (grupo de campos) permite organizar en grupos los campos de un formulario.

form		actúa como contenedor de controles.

h1		crea un encabezado o título de primer nivel para una sección del documento.

h2		crea un encabezado o título de segundo nivel para una sección del documento.

h3		crea un encabezado o título de tercer nivel para una sección del documento.

h4		crea un encabezado o título de cuarto nivel para una sección del documento.

h5		crea un encabezado o título de quinto nivel para una sección del documento.

h6		crea un encabezado o título de sexto nivel para una sección del documento.

hr		crea una linea de separación horizontal.

isindex	desaprobado	este elemento crea un control de entrada de texto de una línea.

menu	desaprobado	en su origen fue pensado para crear menús.

noframes		(de ‘sin marcos’). Aporta contenidos alternativos a los marcos. Las aplicaciones de usuario que no soporten marcos, o que estén configuradas para no mostrarlos, deben mostrar en su lugar el contenido de este elemento.

noscript		contenedor de contenido alternativo para la representación no basada en scripts.

ol		(lista ordenada). Crea una lista ordenada.

p		párrafo

pre		(preformateado). Permite que el texto conserve el formato y sea mostrado tal cual.

table		tabla

ul		(de ‘unordered list’, lista no ordenada). Crea una lista no ordenada.
existen más elementos, pero los listados son los más comunes.