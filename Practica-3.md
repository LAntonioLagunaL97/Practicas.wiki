Universidad Nacional Autónoma de México
Facultad de Ingeniería 
Técnicas de Programación 
Ingeniería Mecatrónica 
Polimorfismo 
No de práctica: 3

Objetivos de aprendizaje
I. Objetivos generales: Entender qué es y para qué sirve el polimorfismo.
II. Objetivos específicos:
*  Aprender qué es el polimorfismo.
*  Identificar cuándo puede utilizarse el polimorfismo.
*  Aprender a redefinir los métodos de una clase base en sus clases derivadas.

Introducción
El polimorfismo suele considerarse el tercer pilar de la programación orientada a
objetos, además del encapsulamiento y la herencia. Polimorfismo es una palabra
que proviene del griego, significa "con muchas formas" y tiene dos aspectos
diferentes:

1. En tiempo de ejecución, los objetos de una clase derivada pueden ser
tratados como objetos de una clase base al utilizarse en lugares tales como
parámetros de métodos, colecciones o arreglos (matrices). Cuando esto
ocurre, el tipo declarado del objeto ya no es idéntico a su tipo en tiempo de
ejecución. Por ejemplo: A partir de una clase base denominada
“Transporte” podrían crearse las clases derivadas: “Automóvil”, “Barco” y
“Avión”. Por lo tanto, un método definido para trabajar con objetos de tipo
“Transporte” será también capaz de manejar objetos de cualquiera de sus
clases derivadas.

2. Las clases base pueden definir e implementar métodos virtuales, y las clases
derivadas pueden invalidarlos, lo que significa que pueden proporcionar su
propia definición e implementación. En tiempo de ejecución, cuando el
código del cliente llama al método, busca el tipo en tiempo de ejecución del
objeto e invoca esa invalidación del método virtual. Por lo tanto, en el
código fuente puede llamarse a un método en una clase base y hacer que se
ejecute una versión del método de la clase derivada. Retomando el ejemplo
anterior, la clase “Transporte” podría incorporar un método virtual llamado
“Mover”, de esta manera cada una de sus clases derivadas (“Automóvil”,
“Barco” y “Avión”) sería capaz de implementar a su propia manera dicho
método, dependiendo del medio en el cual se desplace (tierra, agua o aire,
respectivamente).
Los métodos virtuales permiten trabajar de manera uniforme con distintos grupos de
objetos relacionados.

Desarrollo

I. Actividad 1

Definir una clase base

Programe una clase que incluya al menos un método que sea susceptible de
tener un comportamiento distinto al ser heredado a una clase derivada. Declare
este tipo de métodos como métodos virtuales.
Elabore las pruebas de escritorio necesarias para verificar el funcionamiento
correcto de toda la funcionalidad de la clase base.

 using System;
 using System.Collections.Generic;
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;

 namespace PolimorfismoPract3
 {
     abstract class Sensores
     {
         protected int Distancia;
 
         public abstract string Avanzar();
 
         public abstract string Detenerse();
 
         public virtual string Alarma()
         {
             return "Alarma Activada";
         }
     } 
 }


II. Actividad 2

Implementación del polimorfismo

A partir de la clase base previamente definida, mediante la herencia, genere al
menos una clase derivada que redefina apropiadamente el comportamiento
todos sus métodos virtuales.
Elabore las pruebas de escritorio necesarias para verificar el funcionamiento
correcto de toda la funcionalidad de la clase derivada.

 using System;
 using System.Collections.Generic;
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks;
 
 namespace PolimorfismoPract3
 {
       class SonicoD:Sensores
     {
         public SonicoD()
         {
             this.Distancia = 0;
         }
         public SonicoD(int d)
         {
             this.Distancia = d;
         } 
 
         public override string Avanzar()
         {
             if (100 < this.Distancia)
             {
                 return "Estoy avanzando hacia adelante\n";
             }
             else
             {
                 return Detenerse();
             }
            
         }
         public override string Detenerse()
         {
             return "Me detuve \n";
         }
     }
 }




 using System;
 using System.Collections.Generic;
 using System.Linq;
 using System.Text;
 using System.Threading.Tasks; 

 namespace PolimorfismoPract3
 {
      class SonicoR:Sensores
     {
         public SonicoR()
         {
             this.Distancia = 0;
         }
         public SonicoR(int d)
         {
             this.Distancia = d;
         }
 
         public override string Avanzar()
         {
             if (this.Distancia > 50)
             {
 
                 return "Estoy avanzando de reversa\n";
             }
             else
             {
                 return Detenerse();
 
             }
 
 
         }
         public override string Detenerse()
         {
             return "Me detuve \n"+ this.Alarma()+"\n";
         }
    } 
 } 



Bibliografía
*  CEBALLOS SIERRA, Francisco Javier. Microsoft C#. Curso de
* programación. México, Alfaomega, 2007
*  DEITEL, Harvey y Deitel, PAUL. C# Cómo programar. España, Pearson,
* 2007
*  LÓPEZ ROMÁN, Leobardo. Metodología de la programación orientada a
* objetos. México, Alfaomega, 2007