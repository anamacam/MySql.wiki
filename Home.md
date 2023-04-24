# Bases de Datos Relacionales
##  Concepto general de bases de  datos 
Según la  RAE BDD  es el “conjunto de datos organizado de tal modo que permita obtener con rapidez diversos tipos de información”.Aunque no existe una definición absoluta para el término bases de datos, pudiera resumirse como una colección de datos organizados en un formacto estructurado o metadatos.


##  Modelo  Relacional

Este concepto fue introducido en 1970 para definir una estructura de datos relacional que permite manipular los datos bajo los principios matemáticos de la teoría de conjuntos y lógica de predicados, cuyo núcleo es la relación existente en una matrix compuesta de filas llamadas tuplas y columnas que representan un atributo.

## Entidad 

La entidad es un *objeto* del mundo real y que se diferencia de los demás de manera unívoca por el conjunto de propiedades y valores. Las entidades pueden ser *concretas o abstractas*. Es decir, pueden referirse a una persona con un identificador único de manera concreta, o pueden referirse a un concepto como una transación bancaria.

## Atributos

Las entidades estan representadas por sus atributos o propiedades que poseen un valor para cada atributo llamaddos **Dominios**. En un modelo Entidad-Relación, en adelate E-R, los atributos se caracterizan por los siguientes tipos:
  - **Atributos compuestos**: son aquellos que se pueden dividar en datos de forma jerárquica. Un ejemplo de un atributo compuesto sería el atributo "Direción" de de una Entidad "Cliente". La "dirección" del cliente puede subdividirse en atributos simples o atómicos como : Ciudad, municipio y código postal.
  - **Monovalor y multivalor** : En general la mayoría de los atributos poseen un solo valor para cada una de sus entidades. Sin embargo, existen atributos multivalor. Por ejemplo, el número de identificación de una persona es un atributo único. Sin embargo, el atributo "cuenta" puede ser un atributo multivalor ya que una persona, con identificador único puede poseer una o varias cuentas.
  - **Almacenados y derivados** : En algunos casos, dos o más valores pueden estar realacionados entre si. Un ejemplo de esto sería la edad de una persona que se relaciona con su fecha de nacimento. La edad entonces sería un atributo *derivado* del atributo *almacenado* fecha de nacimiento.

## Relación
La relación, es la asociación existente enre las entidades. La entidad "Cliente" puede estar asociada de forma específica a la entidad "Cuenta" con el valor NumCuenta.

## Razón de cardinalidad y participación

La razon de **cardinalidad** de una relación específica con el número máximo de participación. Un número de documento puede pertenecer si, y solo si, a una persona, esta es una relacion de cardinalidad de 1 a 1. Mientras que la entidad "Propiedades" puede tener una relacion de cardinalidad de uno a muchos cuando la entidad "Persona" puede poseer una o muchas propiedades. En la relación de **participación** hay dos tipos de de restricciones, total y parcial, es decir que su existencia depende de relación con otra entidad. 

## Sistemas de gestión de bases de datos (DBMS)

El DBMS en software de propósito general que facilita los procesos de la BD entre los usuarios y las aplicaciones para:

   - La *costruccción* de la BD en un medio controlado.
   - La *manipulación* de los datos en forma de consultas, recuperación , actualizacion y generación de informes a partir del la BD.
   - *Compartir* la BD y permitir que varios usuarios accedan a ella de forma simultánea.
   - Realizar *Consultas* que provoca la recuperacion de algun dato.
   - Realizar *Transaciones* que se relacionan con la lectura o escritura de datos.
   - La *protección* de la BD contra funcionamiento defectuoso y el acceso  no autorizado.
   - El *Mantenimiento* a lo largo del tiempo permitiendo la evulución del sistema de acuedo al cambio de requisitos en su ciclo de vida.

## SQL

SQL (Structured Query Language) es un lenguaje de consulta estructurado para relizar sentencias SQL en un lenguaje de programación de proposito general.

## Tipos de Instrucciones SQL 
SQL es considerado un sublenguaje por su naturaleza de no procesamiento. Aun así, SQL posee métodos para categorizar las instruccciones de acuerdoa la función que realicen:
 - **DDL** o Data Definition Lenguaje se usa para crear, modificar o eliminar objetos en una BD . Las sentencias comunmente asiciadas a las instrucciones DDL son: ** CREATE, ALTER Y DROP.
 - **DCL**, Data Control Lenguage permite controlar el usuario en una BD y los controles de acceso específicos para ese usuario que puede ser un programa, persona o aplicación. A través del comando DCL se pueden otorgar o revocar el acceso con las instrucciones  GRANT o REVOKE.
 - ** DML**, Data Manipulation Lenguage, es utilizado para manipular los datos almacenados como: eliminar, agregar, modificar o recuperar datos. Las sentencias comunmente utilizadas como instrucccion son: SELECT, INSERT, UPDATE Y DELETE.

## Cláusulas SQL

La ejecución de cláusulas en SQL  tiene varias fases para que se puedan ejecutar correctamente.
 1. La fase de **análisia y verificación** : En esta fase se verifica si la cláusula se ha formulado correctamente y es analizada por el optimizador.
 2. La **optimización** : las estadísticas de almacenamiento obtenidos determinas los posibles caminos de acceso y costo para generar el mejor plan de ejecución de la cláusula.

Una sentencia SQL sigue una sintaxis para que funcione de manera correcta de acuerdo al motor. Su sintaxis se estructura iniciando con un **Verbo** o palabra reservada que indica la acción a realizar y segidamente algunas obligaciones u opciones que completan la cláusula.

## Creación de una BD con el stándar SQL

En sql no existe un tipo de instrucción específica para la creación de una BD puesto que pueden ser pequeñas para un negocio familar o profundamentes complejas como las corporativas.

Antes de diseñar una BD es importante conocer algunos principios fundamentales tales como:
* Dividir la información en tablas por temas, tratando de evitar redundancia
* Organizar la información suficiente de acuerdo a cada caso
* Convierta cada elemeto en un campo que se mostrará como columna en la tabla
* Espicífique las claves primarias
* Busque en cada una de las tablas la relación existente entre sí
* Realice algunos ajustos y después de compruebe su diseño
* Aplique reglas de normalización para verificar si esán estructuradas de forma correcta.

```sql

// Muestra las BD existentes
SHOW DATABASES;
// Crea una nueva BD
CREATE DATABASE IF NOT EXISTS AdaDB;
// Verifica la creación de la nueva BD
SHOW DATABASES;
// Dispones la BD para crear las tables dentro de la misma
USE AdaDB;

```

SHOW DATABASES;
| Databases|
|-----:|
| mysql |               
| test  |               
| AdaDB |                

## Tipos de datos
Los tipos de datos estan determinados por los atributos que pueden ser de tipo numérico, booleanos, cadena de bits, cadena de caracteres y de tipo fecha y hora.

## Valores predeterminados
En SQL se permite especificar restrincciones como NOT NULL para un atributo en particular. Los valores predeterminados en una tupla sin especificación usará el valor NULL como predeterminado siempre y cuando no tenga restrincción de NOT NULL o con el atributo de dominio y la clúsa CHECK.
## Cración de tablas 


```sql
 CREATE TABLE `Cliente` 
(
    `id`	INT,
    `name`	VARCHAR(512),
    `age`	INT,
    `gender`	VARCHAR(512)
);

INSERT INTO `Cliente` (`id`, `name`, `age`, `gender`) VALUES ('1', 'Roberta', '39', 'M');
INSERT INTO `Cliente` (`id`, `name`, `age`, `gender`) VALUES ('2', 'Oliver', '25', 'M');
INSERT INTO `Cliente` (`id`, `name`, `age`, `gender`) VALUES ('3', 'Shayna', '18', 'F');
INSERT INTO `Cliente` (`id`, `name`, `age`, `gender`) VALUES ('4', 'Fechin', '18', 'M');

```
| **id** | **name** | **age** | **gender** |
|--------|----------|---------|------------|
| 1      | Roberta  | 39      | M          |
| 2      | Oliver   | 25      | M          |
| 3      | Shayna   | 18      | F          |
| 4      | Fechin   | 18      | M          |

         


     









