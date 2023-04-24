# MySql
##  Concepto general de bases de  datos 
Según la  RAE BDD  es el “conjunto de datos organizado de tal modo que permita obtener con rapidez diversos tipos de información”.Aunque no existe una definición absoluta para el término bases de datos, pudiera resumirse como una colección de datos organizados en un formacto estructurado o metadatos.


##  Modelo  Reelacional

Este concepto fue introducido en 1970 para definir una estructura de datos relacional que permite manipular los datos bajo los principios matemáticos de la teoría de conjuntos y lógica de predicados, cuyo núcleo es la relación existente en una matrix compuesta de filas llamada tuplas y columnas que representan un atributo.

## Entidad 

La entidad es un **objeto** del mundo real y que se diferencia de los demás de manera unívoca por el comnjunto de propiedades y valores. Las entidades pueden seer *concretas o abstractas*. Es decir, pueden refereirse a una persona con un identificador único de manera concreta, o pueden referirse a un concepto como una transación bancaria.

## Atributos

Las entidades estan representadas por sus atributos o propiedades que poseen un valor para cada atributo llamaddos **Dominios**. En un modelo Entidad-Relación, en adelate E-R, los atributos se caracterizan por los siguientes tipos:
  - Atributos compuestos: son aquellos que se pueden dividar en datos de forma jerárquica. Un ejemplo de un atributo compuesto seria el atributo "Direción" de de una Entidad "Cliente". La "dirección" del cliente puede subdividirse en atributos simples o atómicos como : Ciudad, municipio y código postal.
  - Monovalor y multivalor : En general la mayoría de los atributos poseen un solo valor para cada una de sus entidades. Sin embargo, existen atributos multivalor. Por ejemplo, el número de identificación de una persona es un atributo único. Sin embargo, el atributo "cuenta" puede ser un atributo multivalor ya que una persona, con identificador único puede poseer una o varias cuentas.




