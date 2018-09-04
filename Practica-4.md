Universidad Nacional Autónoma de México Facultad de 
Técnicas de Programación
 Ingeniería Mecatrónica.
 Sobre Carga de operadores 
 No de práctica: 4

Objetivos de aprendizaje
I. Objetivos generales: Entender el funcionamiento de las sobrecargas y su
aplicación en un programa.
II. Objetivos específicos:
 Describir qué son las sobrecargas.
 Realizar la sobrecarga de métodos.
 Realizar la sobrecarga de operadores.

3. Introducción
Los métodos son bloques de código que contienen una serie de instrucciones. Un
programa hace que se ejecuten las instrucciones al llamar al método y especifica los
parámetros necesarios para su ejecución. Los parámetros de un método se definen
dentro de paréntesis y se separan por comas, los paréntesis vacíos indican que el
método no requiere parámetros.
En programación orientada a objetos, la sobrecarga de métodos se refiere a la
capacidad de tener dos o más métodos con el mismo nombre, pero con diferente
cantidad y/o tipo de parámetros. Es decir, tener diferentes definiciones para un
mismo método, y el compilador usará una u otra definición dependiendo de los
parámetros utilizados.
Por ejemplo, para el constructor de una clase con 3 atributos, podrían definirse
cuatro sobrecargas de la siguiente forma:
 Un constructor sin argumentos.
 Un constructor con un argumento, para asignarle valor al primer atributo.
 Un constructor con dos argumentos, para asignarle valor a dos de los
atributos.
 Un constructor con tres argumentos, para asignarle valor a cada uno de los
atributos.
Estos constructores, al igual que los métodos, llevan el mismo nombre pero,
dependiendo de los parámetros utilizados en la llamada al constructor o al método,
el compilador seleccionará la definición adecuada. A esto se le llama sobrecarga de
métodos.
De igual manera, también existe la sobrecarga de operadores, que al igual que con la
sobrecarga de métodos consiste en definir más de una implementación para un
mismo operador. Esto hace posible que al utilizar un tipo de datos (clase) definido
por el usuario parezca tan natural y lógico como utilizar un tipo de datos
fundamental. Por ejemplo, el usuario podría crear un nuevo tipo de datos (clase)
denominado “NúmeroComplejo” para representar un número complejo y
proporcionar métodos que realicen operaciones matemáticas en esos números
mediante operadores aritméticos estándar, como utilizar el operador “+” para sumar
dos números complejos.

I. Actividad 1

Implementar sobrecarga de métodos

Programe una clase que incluya un método que sea susceptible de tener un
comportamiento distinto al proporcionar diferentes parámetros. Definir 3
sobrecargas para ese método.
Elabore un programa en donde se verifique el uso de las diferentes sobrecargas
del método.


using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

          namespace Pract4
          {
    class SobreCarga

    {   string name;
        public SobreCarga(string n)
        {
            name = n;
        }
        public string nombrar()
        {
            return "Mi nombre es " + this.name;
        }
        public string nombrar(string apellido)
        {
            return "Mi nombre es " + name + " " + apellido;
        }
        public string nombrar( int edad)
        {
            return "Mi nombre es " + name + " y tengo "+ edad +" años" ;
        }

    }
}

II. Actividad 2

Implementar sobrecarga de operadores

Programe una clase que permita realizar operaciones entre los objetos
generados de ésta. Definir al menos dos métodos que utilicen los operadores
aritméticos y/o de comparación (+, -, *, >, etc.) para realizar una serie de
instrucciones y así crear un nuevo objeto con el resultado de la operación. El
funcionamiento debe parecer natural y acorde al operador utilizado.
Realizar un programa en donde se muestre, con 3 ejemplos, el uso de la
sobrecarga de operadores realizada.

      namespace Pract4
      {
    class Matriz
    {
        int[] n;
        int[] m;
        public Matriz(int[] a, int[] b)
        {
            n = a;
            m = b;

        }
        public int nlength()
        {
            return n.Length;
        }
        public int mlength()
        {
            return m.Length;
        }
        public static Matriz operator +(Matriz a, Matriz b)
        {
            if (a.nlength() == b.nlength() && a.mlength() == b.mlength())
            {
                for (int i = 0; i < a.nlength(); i++)
                {
                    a.n[i] = a.n[i] + b.n[i];
                }
                for (int i = 0; i < a.mlength(); i++)
                {
                    a.m[i] = a.m[i] + b.m[i];
                }
            }
            return a;
        }
        public static Matriz operator -(Matriz a, Matriz b)
        {
            if (a.nlength() == b.nlength() && a.mlength() == b.mlength())
            {
                for (int i = 0; i < a.nlength(); i++)
                {
                    a.n[i] = a.n[i] - b.n[i];
                }
                for (int i = 0; i < a.mlength(); i++)
                {
                    a.m[i] = a.m[i] - b.m[i];
                }
            }
            return a;
        }
        public void print( Matriz r )
        {
            Console.WriteLine("n= ");
            for (int i = 0; i < r.nlength()  ; i++)
            {
                Console.Write(r.n[i]);
            }
            Console.WriteLine("\nm= ");
            for (int i = 0; i < r.mlength(); i++)
            {
                Console.Write(r.m[i]);
            }
        }
    }
    }
    namespace Pract4
    {
    class Program
    {
        static void Main(string[] args)
        {
            SobreCarga p1 = new SobreCarga("Julion");
            Console.WriteLine(p1.nombrar());
            Console.WriteLine(p1.nombrar("Alvarez"));
            Console.WriteLine(p1.nombrar(40));

            int[] n = { 7, 8, 9, 6, 1, 5 };
            int[] m = { 6, 4, 2, 8};


            Matriz a = new Matriz(n,m);
            Matriz b = new Matriz(n,m);
            Matriz c = a + b;

            c.print(c);
            Console.ReadKey();
        }
     }
     }

6. Bibliografía
 CEBALLOS SIERRA, Francisco Javier. Microsoft C#. Curso de
programación. México, Alfaomega, 2007
 DEITEL, Harvey y Deitel, PAUL. C# Cómo programar. España, Pearson,
2007
 LÓPEZ ROMÁN, Leobardo. Metodología de la programación orientada a
objetos. México, Alfaomega, 2007
