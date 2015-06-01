# Editor de textos en Java

Con este proyecto pretendemos desarrollar un sencillo editor de textos
Permitirá:
Buscar
Cortar/Copiar/Pegar

##  Paso 1: Crear ventana principal o front-end
JFrame. Hay que modificar:
* título: 
`setTitle();`
* botón cerrar X: `setDefaultCloseOperation(JFrame.DO_NOTHING_ON_CLOSE);`
* añadir un BorderLayout que gestiona los componentes en cinco regiones:  `BorderLayout.NORTH, BorderLayout.SOUTH, BorderLayout.EAST, BorderLayout.WEST y BorderLayout.CENTER`.
` contentPane.setLayout(new BorderLayout(0, 0));`
* añadir la barra de menú, los menús y sus elementos: `JMenuBar, JMenu, JMenuItem, JSeparator`.  
* añadir JTextArea  (varias líneas). Cambio los atributos lineWrap y wrapStyleWord a true para el control de líneas/palabras. Es más elegante ;). JTextArea permite utilizar los tres métodos del portapapeles: copy/cut/paste. Esto nos lo dan hecho:
`setTextArea(new JTextArea());`
`getTextArea().setWrapStyleWord(true);`
`getTextArea().setLineWrap(true);`
`scrollPane.setViewportView(getTextArea());`
* añadir JTextArea a un JScrollPane. Para el área de trabajo, añadimos un JScrollPane que contendrá el JTextArea: `scrollPane.setViewportView(getTextArea());`

##  Paso 2: Añadirle comportamiento o back-end
Para aislar en entorno gráfico del comportamiento, creo la clase Gestion, donde definiremos los métodos del comportamiento.

		
 
