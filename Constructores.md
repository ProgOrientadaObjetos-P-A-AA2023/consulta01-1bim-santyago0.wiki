# CONSTRUCTORES EN PYTHON

Existe otro tipo de método que se puede añadir a una clase, el método constructor, este es el mas importante; su nombre hace referencia a inicializar los atributos del objeto creado a partir de la clase que lo posea. Este método no es necesario que exista dentro de una clase. Establece, como en los otros métodos, el parámetro self, y también se pueden especificar otros parámetros siguiendo las mismas reglas que cualquier otra función.

Pero si es necesario para indicarle a Python que cuando se instancia un objeto a dicha clase, debe asignarle los argumentos que le demos en el momento de la instancia.

* Este método se escribe “__init__” . Una clase que posea este método creara el objeto con los argumentos para los atributos que se pasen al momento de la instancia.
* El método __init__ no retorna datos. Cuando decimos que no retorna ningún dato significa que a diferencia de otros métodos este no puede retornar valores luego de ejecutado.
* Este método es llamado automáticamente al instanciar un objeto a la clase que tenga el constructor por lo que su uso es muy común y practico.
* A diferencia de otros lenguajes, en los que está permitido implementar más de un constructor, en Python solo se puede definir un constructor

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-santyago0/assets/116389839/b0152f05-e1d1-46a6-ba88-0d66430734b7)

# Bibliografía

Clases en Python 3: Fundamentos de OOP y Ejemplos ☑. (2019, January 4). Pythones. https://pythones.net/clases-y-metodos-python-oop/

Programación orientada a objetos (POO) en Python. (2020, March 26). J2LOGO. https://j2logo.com/python/tutorial/programacion-orientada-a-objetos/