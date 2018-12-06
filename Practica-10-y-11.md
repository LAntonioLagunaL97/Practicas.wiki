**Manejadores de eventos**
*Objetivos de aprendizaje*
I. Objetivos generales:
Entender qué son los eventos, para qué sirven y cómo se manejan.

II. Objetivos específicos:
Definir la creación e invocación de eventos en una clase. Definir métodos en una clase para manejar eventos generados por otras clases.

*I. Actividad x - Crear y manejar un evento*
Haga una aplicación interactiva que permita ingresar valores desde un botón, un trackBar y un texbox de manera que cualquier cambio efectuado por alguno de estos tenga efecto en la herramienta que lo requiera. Solo muestre el código donde ingresa valores a su textbox tienen efecto en su trackbar.

          private void textBox1_TextChanged(object sender, EventArgs e)
               {
            if (Convert.ToInt16(textBox1.Text) >= trackBar1.Minimum && Convert.ToInt16(textBox1.Text) <= 
        trackBar1.Maximum)
            {
                trackBar1.Value = Convert.ToInt16(textBox1.Text);
                cont = trackBar1.Value;
                c.Add(cont);
                if (cont < 4)
                {
                    pictureBox1.Image = Properties.Resources.si;
                }
            }
            else
            {
                MessageBox.Show("Valor fuera del intervalo de [0,10]", "Error",
                    MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
         
        }

        private void textBox1_KeyPress(object sender, KeyPressEventArgs e)
        {
            if (Char.IsDigit(e.KeyChar))
            {
                e.Handled = false;

            }
            else if (Char.IsControl(e.KeyChar))
            {
                e.Handled = false;
            }
            else if (Char.IsSeparator(e.KeyChar))
            {
                e.Handled = false;
            }
            else
            {
                e.Handled = true;
            }
          }


**Practica 11**
*Objetivo del cliente:*
Desarrollar una herramienta que permita sumar y restar dos números. Desplegar el resultado en un campo de texto una vez que se presiona un boton.

*Requisitos:*

  ¿Qué tipo de múmeros?
  Todos los números reales, enteros, punto decimal

  ¿Rango de números? ¿Cuántos dígitos?
  3 dígitos

  ¿Las operaciones son al mismo tiempo?
  No

   ¿Se necesita guardar los resultados anteriores?
  No

  ¿Que pasa una vez que se realizó la operación?
  Muestra resultado y mantiene los datos con los que se realizó la operación

  ¿Cómo se van a desplegar los errores?
  Que marque dónde está el error, cuál es el error y que no mande resultado

  ¿Hay alguna preferencia con las etiquetas?
  Las etiquetas deben de estar ajustadas al máximo número de caracteres permitido

  ¿Tamaño de letra?
  16

   Notas:

  Agregar un botón de borrar
  Objetivo:
  Desarrollar una herramienta que permita sumar y restar el conjunto de números reales, enteros. El resultado se debe de 
  desplegar una vez que se presionó el boton de "Resultado" en la aplicación y no debe de ser mayor a 4 dígitos. Se debe 
  de realizar la operación de acuerdo a la opción seleccionada. Ambos campos deben de contener información para poder 
  realizar la operación, en caso contrario la aplicación debe de desplegar un mensaje de error pidiendo al usuario 
  introducir ambos valores. Los datos introducidos no deben de ser mayores a 3 dígitos. El tamaño de letra debe de ser de 
  16px para los campos de entrada y el resultado Los campos en la forma solo deben de aceptar números

  *Análisis de Requisitos*
  R1. Desarrollar una herramienta que permita sumar y restar el conjunto de números reales, enteros.

  [] Único

  [] No es contradictorio

  [] Se puede probar

  []No es ambiguo

R2. El resultado se debe de desplegar una vez que se presionó el boton de "Resultado" en la aplicación y no debe de ser mayor a 4 dígitos.

 [] Único

 [] No es contradictorio

 [] Se puede probar

 []No es ambiguo

R3. Se debe de realizar la operación de acuerdo a la opción seleccionada

 [] Único

 [] No es contradictorio

 [] Se puede probar

 [] No es ambiguo

R4. Ambos campos deben de contener información para poder realizar la operación

 [] Único

 [] No es contradictorio

 [] Se puede probar

 [] No es ambiguo

R5. La aplicación debe de desplegar un mensaje de error pidiendo al usuario introducir ambos valores cuando un campo no contenga información

 [] Único

 [] No es contradictorio

 [] Se puede probar

 [] No es ambiguo

R6. Los datos de entrada no deben de ser mayores a 3 dígitos.

 [] Único

 [] No es contradictorio

 [] Se puede probar

 [] No es ambiguo

R7. El tamaño de letra debe de ser de 16px para los campos de entrada y el resultado

 [] Único

 [] No es contradictorio

 [] Se puede probar

 []No es ambiguo

R8. Los campos en la forma solo deben de aceptar números

 [] Único

 [] No es contradictorio

 [] Se puede probar

 []No es ambiguo

*Caso de prueba*
Condiciones previas: El dispostivo de prueba debe de ser un dispositovo con sistema operativo Android IceScream Sandwich o mayor. La herramienta debe de estar previamente instalada

TestCase ID: TC1R1 TestScenario: Probar que la herramienta permita sumar y restar el conjunto de números reales, enteros TestSteps:

1.Ingresar 100 en el primer campo

2.Ingresar 25 en el segundo campo

3.Seleccionar la operación suma

4.Presionar el boton de Resultado Expected Results: La aplicación debe de desplegar el resultado igual a 125 Pass/Fail:
TestCase ID: TC2R1 TestScenario: Probar que la herramienta permita sumar y restar el conjunto de números reales, enteros TestSteps:

Ingresar 100 en el primer campo

Ingresar 25 en el segundo campo

Seleccionar la operación resta
Presionar el boton de Resultado Expected Results: La aplicación debe de desplegar el resultado igual a 75 Pass/Fail:

TestCase ID: TC3R1 TestScenario: Probar que la herramienta permita sumar y restar el conjunto de números reales, enteros 
TestSteps:

Ingresar -100 en el primer campo
Ingresar -25 en el segundo campo
Seleccionar la operación suma
Presionar el boton de Resultado Expected Results: La aplicación debe de desplegar el resultado igual a -125 Pass/Fail:
TestCase ID: TC4R1 TestScenario: Probar que la herramienta permita sumar y restar el conjunto de números reales, enteros 
 TestSteps:


1.Ingresar -100 en el primer campo

2.Ingresar -25 en el segundo campo

3.Seleccionar la operación resta

4.Presionar el boton de Resultado Expected Results: La aplicación debe de desplegar el resultado igual a -75 Pass/Fail:

TestCase ID: TC5R1 TestScenario: Probar que la herramienta permita sumar y restar el conjunto de números reales, enteros 
TestSteps:


1.Ingresar 100 en el primer campo

2.Ingresar -25 en el segundo campo

3.Seleccionar la operación suma

4.Presionar el boton de Resultado Expected Results: La aplicación debe de desplegar el resultado igual a -75 Pass/Fail:

5.El resultado se debe de desplegar una vez que se presionó el boton de "Resultado" en la aplicación y no debe de ser mayor a 4 dígitos.

6.Se debe de realizar la operación de acuerdo a la opción seleccionada

7.Ambos campos deben de contener información para poder realizar la operación

8.La aplicación debe de desplegar un mensaje de error pidiendo al usuario introducir ambos valores cuando un campo no contenga información

9.Los datos de entrada no deben de ser mayores a 3 dígitos.

10.El tamaño de letra debe de ser de 16px para los campos de entrada y el resultado

11.Los campos en la forma solo deben de aceptar números