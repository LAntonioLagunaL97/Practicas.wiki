Universidad Nacional Autónoma de México Facultad de Técnicas de Programación Ingeniería Mecatrónica. Manejo de exceptiones No de práctica: 5

Objetivos de aprendizaje


I. Objetivos generales: Entender qué son las excepciones y cómo manejarlas.

II. Objetivos específicos:

 Identificar cuándo pueden ocurrir errores en tiempo de ejecución en un
programa.
 Aprender qué es una excepción.
 Aprender a utilizar los bloques para el manejo de excepciones.

3. Introducción
Los errores que se presentan durante la ejecución de un programa son conocidos
como excepciones.
Una excepción es un evento que interrumpe el flujo normal de las sentencias
durante la ejecución de un programa.
Para el manejo de excepciones, los lenguajes de programación proveen ciertas
palabras reservadas que nos permiten manejarlas y tomar acciones de recuperación
para evitar la interrupción definitiva del programa o, al menos, para realizar algunas
acciones adicionales antes de interrumpirlo.
Muchas clases de errores pueden generar excepciones: desde problemas de
hardware, como la avería de un disco duro, hasta los simples errores de
programación, como tratar de acceder a un elemento de un arreglo fuera de sus
límites.
El manejo de excepciones se compone de tres tipos de bloques de código. En el
primer bloque para el manejo de errores se coloca todo el código que es susceptible
de generar una excepción.
En el segundo bloque es donde se trata a la excepción; por ejemplo, puede
enviársele un mensaje de alerta al usuario sobre el error. De este tipo de bloques
puede tenerse más de uno, ya que puede ponerse un bloque distinto para manejar
cada tipo de excepción esperado de forma particular, o bien pueden manejarse todas
las excepciones en un solo bloque, de manera general.
El tercer tipo de bloque es opcional y en él se escriben las líneas de código de
finalización, que prácticamente son acciones de limpieza o de término del uso de
algún recurso. La característica de este tipo de bloque es que se ejecuta siempre,
haya surgido o no una excepción.

I. Actividad 1

Manejo general de excepciones

Programe una clase que incluya al menos un método que sea susceptible de
producir diferentes tipos de excepciones.
En cada método que pueda generar excepciones, incluya un bloque de código
para el manejo de excepciones que, cuando menos, alerte al usuario sobre la
ocurrencia de un error.


using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

      namespace ConsoleApp1
    {
    class Program
    {
        static void Main(string[] args)
        {

            int number1 = 3000;
            int number2 = 0;
            try
            {
                Console.WriteLine(number1 / number2);
            }
            catch (DivideByZeroException)
            {
                Console.WriteLine("Division of {0} by zero.", number1);
            }


            GeneradorDeNumeros Gnum = new GeneradorDeNumeros();

            Console.WriteLine(Convert.ToString(Gnum.GetNumero(10)));
            Console.ReadKey();
        }
    }
     }



II. Actividad 2

Manejo individual de excepciones

Elabore una segunda versión mejorada del programa anterior, que pueda
distinguir al menos dos tipos de excepciones, dentro de un mismo bloque de
código para el manejo de excepciones, y que sea capaz de llevar a cabo
acciones correctivas y/o de proporcionar notificaciones adecuadas y específicas
para poder resolverlas.
Esta segunda versión deberá incorporar, al menos en uno de sus métodos, los
tres tipos de bloques que existen para el manejo de excepciones.

      namespace ConsoleApp1
      {
    class GeneradorDeNumeros
    {
        int[] numeros = { 2, 4, 6, 8, 10, 12, 14, 16, 18, 20 };

        public int GetNumero(int indice)
        {
            if (indice < 0 || indice >= numeros.Length)
            {
                throw new IndexOutOfRangeException();
            }
            return numeros[indice];
        }
    }
        }



Bibliografía
 CEBALLOS SIERRA, Francisco Javier. Microsoft C#. Curso de
programación. México, Alfaomega, 2007
 DEITEL, Harvey y Deitel, PAUL. C# Cómo programar. España, Pearson,
2007
 LÓPEZ ROMÁN, Leobardo. Metodología de la programación orientada a
objetos. México, Alfaomega, 2007