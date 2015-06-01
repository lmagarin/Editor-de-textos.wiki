Editor de textos en Java

Con este proyecto pretendemos desarrollar un sencillo editor de textos
Permitirá:
Buscar
Cortar/Copiar/Pegar

# Paso 1: ventana principal o front-end
JFrame. Hay que modificar:
título
botón x
 setIconImage() 
 
contentPane.setLayout(new BorderLayout(0, 0));
BorderLayout: Gestiona sus componentes en cinco regiones:  BorderLayout.NORTH, BorderLayout.SOUTH, BorderLayout.EAST, BorderLayout.WEST y BorderLayout.CENTER.
Se añaden la barra de menú, los menús y sus elementos: JMenuBar, JMenu, JMenuItem, JSeparator.  
Para el área de trabajo, añadimos un JScrollPane que contendrá el JTextArea (varias líneas)
Cambio los atributos lineWrap y wrapStyleWord a true para el control de líneas/palabras. Es más elegante ;).
JTextArea permite utilizar los tres métodos del portapapeles: copy/cut/paste. Esto nos lo dan hecho

# Paso 2: Añadirle comportamiento o back-end
Para aislar en entorno gráfico del comportamiento, creo la clase Gestion, donde definiremos los métodos del comportamiento.

		
 
