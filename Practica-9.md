***Universidad Nacional Autónoma de México***

***Facultad de Ingeniería***

***Técnicas de Programación - Ingeniería Mecatrónica***

***Interfaces***

***No de práctica: 9***

*Objetivos*
I. Objetivo general: Desarrollar programas que requieran la reutilización de
código a partir de dos o más clases que comparten algunas características en
común.

II. Objetivos específicos:
* Desarrollar interfaces.
* Implementar las interfaces.
* Visualizar la ventaja de reutilizar código a partir de una interfaz,.

**3. Introducción**
La herencia es una herramienta muy poderosa del paradigma de programación orientada a
objetos y en ocasiones se requiere heredar de más de una clase para ahorrar desarrollo de
código. Sin embargo, algunos lenguajes de programación, como C# y Java, no soportan
este comportamiento, por lo cual hacen uso del concepto de interfaz para poder simular la
herencia de múltiples clases.
Una interfaz contiene las definiciones de un grupo de métodos y propiedades relacionadas
que una clase puede implementar. En otras palabras, una interfaz solamente contiene las
definiciones de los métodos pero no incluye ningún tipo de código dentro de ellos.
Un ejemplo donde se podría utilizar una interfaz, sería al diseñar una clase llamada Ropa
donde se implementan los atributos de marca, color y precio, así como el método de
compra y ésta a su vez hereda a las subclases Pantalón, Playera y PlayeraPersonalizada.
Por otro lado, se tiene a otra clase llamada Teléfono, con propiedades similares a las de la
clase Ropa, y que a su vez hereda a las subclases Smartphone y TeléfonoOficina. Si se
deseara implementar un método en común denominado Devolución( ) para las subclases de
Ropa y Teléfono, podríamos concluir que a la subclase PlayeraPersonalizada no se le puede
aplicar dicho método (por ser un producto hecho a la medida) así que convendría más

**5. Desarrollo**

*I. Actividad 1*

*Definición de interfaces*

El alumno definirá una superclase con tres subclases, incluyendo dentro de la
superclase todos los métodos que las subclases contengan en común.
Posteriormente, deberán definirse al menos dos métodos que no puedan ser
compartidos por al menos una de las subclases. Deberá entonces definirse también
al menos una interfaz que incluya esos métodos.

             using System;
             using System.Collections.Generic;
             using System.Linq;
             using System.Text;
             using System.Threading.Tasks;

             namespace Interfaz
            {
              class Transacciones: ITransacciones
                {
        private string codigoT;
        private string fecha;
        private double monto;

        public Transacciones()
        {
            codigoT = "";
            fecha = "";
            monto = 0.0;
        }

        public Transacciones(string c, string f, double m)
        {
            codigoT = c;
            fecha = f;
            monto = m;
        }

        public void muestraTransacciones()
        {
            Console.WriteLine("Transacción: {0}", codigoT);
            Console.WriteLine("Data: {0}", fecha);
            Console.WriteLine("Monto: {0}", getmonto());
        }
        public double getmonto()
        {
            return monto;
                }
                 }
          }II. Actividad 2

*Implementación de Interfaces*
        
El alumno desarrollará un programa en donde se implementarán la o las
interfaces para cada una de las subclases donde son necesarias.
 
        namespace Interfaz
        {
           class Transacciones: ITransacciones
        {
         private string codigoT;
         private string fecha;
         private double monto;

          public Transacciones()
          {
              codigoT = "";
              fecha = "";
              monto = 0.0;
          }

          public Transacciones(string c, string f, double m)
          {
              codigoT = c;
              fecha = f;
              monto = m;
           }
 
          public void muestraTransacciones()
          {
              Console.WriteLine("Transacción: {0}", codigoT);
              Console.WriteLine("Data: {0}", fecha);
              Console.WriteLine("Monto: {0}", getmonto());
          }
          public double getmonto()
          {
              return monto;
              }
                 }
                 }
           namespace Interfaz
             {
              class Program
           {
                  static void Main(string[] args)
               {
            Transacciones t1 = new Transacciones("0001", "20/09/2018", 500000.00);
            Transacciones t2 = new Transacciones("0002", "21/09/2018", 250000.00);

            t1.muestraTransacciones();
            t2.muestraTransacciones();
            Console.ReadLine();

            }
            }
                }


**6. Bibliografía**
*  CEBALLOS SIERRA, Francisco Javier. Microsoft C#. Curso de
programación. México, Alfaomega, 2007
 DEITEL, Harvey y Deitel, PAUL. C# Cómo programar. España, Pearson,
2007
*  LÓPEZ ROMÁN, Leobardo. Metodología de la programación orientada a
objetos. México, Alfaomega, 2007

