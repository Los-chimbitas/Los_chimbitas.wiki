![alt text](http://educacionestrella.com/wp-content/uploads/2022/01/Logo-Estrella-2022-1.png)


# Arquitectura y Diseño de Software 
## Los Chimbitas
***Integrantes***

Sergio Molano - 201814278

Felipe Castro - 201818130

Erich Soto - 201818220

Juan Diaz - 

***Reglas de funcionamiento***

El grupo de los chimbitas establece esta serie de reglas para el trabajo en grupo durante este semestre para la clase de arquitectura de Software, lo que incluye sprints y laboratorios. A continuación, se pueden observar todas las reglas definidas y aprobadas por cada miembro del grupo, además por medio de este documento se afirma el cumplimiento de estas y de lo contrario cada uno atenerse a las consecuencias.

1.	Todos los integrantes deberán reportarse en el grupo de Whatsapp sin excepción. 

2.	Si en algún punto del semestre no puede asistir a las clases o colaborar con los trabajos deberá avisarlo obligatoriamente.

3.	Si hay problemas dentro del grupo se hablara con la profesora.

4.	El trabajo se repartirá equitativamente.

5.	Hacer el máximo esfuerzo para no dejar los trabajos para última hora

6.	Preguntar si se tiene alguna duda, no dejarla para el final.

7.	Esforzarse siempre.

8.	No atrasar el trabajo de los compañeros (si estos necesitan partes de tu trabajo para continuar)

9.	Asistir a las reuniones de grupo.

10.	Si pasa alguna ausencia justificada hay que avisarlo al grupo.

***Indice Sprint 1***

* Stakeholders

* Motivadores de negocio del cliente

* Restricciones de Negocio

* Restricciones de tecnología

* DoD

* DoR

* ASRs

* Modelo de Contexto

* Modelo de Dominio

* Modelo de Componentes

* Modelo de Despliegue

* Actas de trabajo en equipo

## Stakeholders

* Estudiantes

* Inversionistas

* Universidades

* Profesores

* Codeudores

* Mentores

* Psicólogos

* Analistas

* Empresas

* Desarrolladores

## Motivadores de negocio del cliente

## Restricciones de negocio
El sistema debe ser completado en un tiempo de 6 meses por un equipo de 4 estudiantes (nosotros).


## Restricciones de tecnología

El sistema debe aprovechar la estructura actual desarrollada, apalancándose sobre las alternativas de escalabilidad que ofrece el mercado, albergándose en la nube en todo momento, idealmente en AWS para ser de fácil integración con la estructura actual.

El front de educación Estrella debe estar desarrollado en Wordpress.

## DoD

- Los modelos fueron realizados con éxito a partir del ASR
- La ASR definen de manera realista los intereses de educación estrella
- Se hizo revisión de la estructura de las ASR
- Las historias de usuario cumplen las restricciones de educación estrella 
- Las historias de usuario estimulan el mejoramiento de la calidad del programa de acompañamiento 

## DoR

- La ASR presenta de forma adecuada los intereses de los clientes (Educación Estrella)
- La ASR presentan relación con los atributos de calidad requeridos.
- El modelo representa de forma adecuada el sistema que se quiere hacer 
- La historia fue validada usando el modelo INVEST
- Los representantes de Educación estrella han validado la ASR (con base interés y posibilidad)
- Todos los miembros del grupo validaron la historia

## ASRs

1. Yo como estudiante estrella, dado que se está en un ambiente normal, cuando quiera acceder a la sección de los horarios para inscribir cursos básicos de manejo del tiempo o estrategias de estudio de la página web, quiero que se desplieguen los cursos en organización de menú vertical. Esto debe suceder en menos de 3 segundos. Atributos de calidad: Usabilidad, dado que estamos hablando de la facilidad que el Estudiante estrella va a tener a la hora de intentar acceder a los cursos básicos de estudiante. Desempeño, dado que hablamos de un tiempo específico de respuesta a la request.

2. Yo como Analista de datos, dado que se está en un ambiente normal, cuando acceda a un estudiante, quiero ser capaz de ver analíticas del estudiante como gráficas de notas vs tiempo y acceso a recursos ofrecidos por educación estrella (aliados como por ejemplo plataformas como platzi o coursera). Esto debe suceder en menos de 4 segundos.

3. Yo como Analista de datos , dado que se está en un ambiente normal, cuando quiera consultar información acerca del conjunto de estudiantes, quiero poder tener acceso a gráficas y recursos que me ayuden a segmentar a los estudiantes en diferentes categorías de interés, como podrían ser ranking de mejores estudiantes por promedio y ranking de mayor cantidad de recursos externos aprovechados (aliados como por ejemplo plataformas como platzi o coursera). Esto debe suceder en menos de 10 segundos.

4. Yo como Analista de datos de educación estrella, dado que se está en un ambiente degradado, cuando quiera realizar mantenimiento a la página web (mantenimiento en cuanto a bases de datos, como por ejemplo la Reorganización y generación de estadísticas de base de datos) quiero poder tener acceso a la página web sin tráfico que represente una carga importante de datos para la página. Esto debe suceder un mes del año. Atributos de calidad: Mantenibilidad, dado que se trata el tema de la accesibilidad del usuario y el tiempo de mantenimiento de la página, que sería 1 mes al año.

5. Yo como estudiante beneficiario de educación estrella, logueado en la plataforma, quisiera poder consultar y aplicar a ofertas laborales acordes a mi perfil, teniendo a mi disposición  información relevante de la oferta, así como un historial de calificación de la empresa de otros usuarios de educación que hayan trabajado en ella, esto debe suceder en menos de 20 segundos.
	
6. Yo como Empresa, estando registrada en el sistema, quiero poder publicar en la plataforma ofertas laborales, ingresando los datos básicos de la oferta, también quiero poder tener información de la publicación como la cantidad de visitas e información ingresada por de los aplicantes.

7. Yo como estudiante beneficiario de educación estrella, habiendo registrado mis datos y habiendo aplicado a una oferta, quiero que los datos de la aplicación a la oferta no sean comprometidos, y que los datos a los que acceden las empresas están limitados a los ingresados al aplicar a la oferta laboral en concreto. Esto debe suceder todo el tiempo desde que se aplica a la oferta.

8. Yo como estudiante de educación estrella, quiero poder hacer consultas de las ofertas laborales, a lo largo de todo el año, teniendo prioridad las fechas en la que terminan e inician las vacaciones.

9. Yo, como estudiante Estrella, dado que se está en un ambiente normal, cuando necesite una prueba de vocación, quiero tener esta disponible y con un tiempo de respuesta corta para obtener el resultado, esto para ayudarme a reafirmar  mi decisión de carrera, para no cometer un error en el futuro y tener que gastar más dinero cambiándome de carrera. Esto me gustaría que no se demore más de 4 segundos en abrir.  Atributos de calidad: Latencia, ya que necesita tener un tiempo de respuesta rápido para saber el resultado de su prueba. Usabilidad, por que el estudiante necesita diligenciar la prueba.

10. Yo, como estudiante Estrella, en un ambiente normal, dado que se está en un ambiente normal, cuando quiera  aplicar a ser mentor Estrella, quiero poder tener una opción que me permita enviar todos los documentos de forma que no se demoren mas de 10 segundos en subir. Atributos de calidad: Usabilidad, por que el estudiante necesita diligenciar la aplicación
Ser practicante dentro de Educación estrella

11. Yo, como estudiante estrella, en un ambiente normal, cuando quiera realizar mis practicas, quiero tener la opción dentro de la página para poder aplicar a una práctica dentro de la Fintech de educación estrella, teniendo así una remuneración o algún tipo de descuento en las cuotas de mi préstamo.
Atributos de calidad: Usabilidad, por que el estudiante necesita diligenciar la aplicación.

12. Yo, como estudiante Estrella, en un ambiente normal, cuando necesite asesoramiento financiero, quiero poder acceder a algún tipo de material que me ayude a tener una educación financiera para mi vida universitaria que me ayuden a mejorar mis finanzas. 
Atributos de calidad: Disponibilidad, en todo momento.

13. Yo como estudiante estrella, dado que el sistema esté funcionando correctamente, cuando escojo la opción de “técnicas de estudio” en la página web, quiero poder consultar los consejos para distribución óptima del tiempo que se encuentran allí publicados. Esto debe suceder en menos de un segundo. (Desempeño ya que se espera una respuesta en un intervalo muy corto de tiempo).

14. Yo como estudiante estrella, dado que el sistema esté funcionando correctamente, cuando escojo la opción “citas con mentor” en la página web, quiero poder reservar una cita correctamente. El servicio debe estar disponible en cualquier momento del día. 

15. Yo como usuario de Educación Estrella, dado que el sistema esté funcionando bajo un ambiente saturado, cuando escojo la opción de iniciar onboarding en la página web, quiero poder realizar el proceso de onboarding sin fallos ni intermitencias en el sistema. Teniendo en cuenta que el sistema en un día normal recibe entre 2 y 20 solicitudes/día, dado el ambiente saturado, debe poder llegar a recibir entre 50 y 250 solicitudes/día. (Escalabilidad dado que el sistema debe poder soportar un aumento en las solicitudes cuando Educación Estrella se expanda internacionalmente).

16. Yo como analista financiero, dado que el sistema esté funcionando bajo un ambiente normal, cuando escojo la opción de calcular cambios en las tasas indexadas, quiero poder realizar los cálculos de manera correcta sin errores. Este cálculo debe poder realizarse en menos de 2 segundos. (Desempeño ya que se espera una respuesta en un intervalo muy corto de tiempo)

## Modelo de Contexto

![](https://github.com/Los-chimbitas/Los_chimbitas/blob/main/Diagrama%20de%20contexto.png)

## Modelo de Dominio

## Modelo de Componentes

![](https://github.com/Los-chimbitas/Los_chimbitas/blob/main/WhatsApp%20Image%202022-02-18%20at%2010.49.59%20PM.jpeg)

![](https://github.com/Los-chimbitas/Los_chimbitas/blob/main/ComponentesSiu.jpg)

## Modelo de Despliegue
![](https://github.com/Los-chimbitas/Los_chimbitas/blob/main/Diagrama_despliegue.png)
## Actas de trabajo en equipo

\maketitle
Fecha de entrega 11:59 Miercoles 13 de Febrero \hfill \break
\begin{abstract}
Recuerden que no podemos repetir ASRs, por ende cuando cada uno termine uno o empieze uno, avise al grupo para que no se repitan ideas, intenten que sus historias de usuario extendidas cubran un requerimiento funcional que se quiera realizar. Por otro lado dado que no asistimos a la charla, defina que requerimiento funcional quiere cubrir (por ejemplo el agendador de citas con el psicologo). Para decidir esto guíese del padlet y pregunte a los otros grupos que quiere o que le parecio mejor al cliente.
\end{abstract}

\title{1. }
Juan David
\begin{enumerate}
	\item 4 ASRs prioritarios donde dos de estos tienen que ser uno de seguridad y otro de 	 Disponibilidad. El resto de los ASRs son de elección propia. 
	Cada uno de los ARSs tienen que subirse a la herramienta de planeación, y por otro lado, cada ARS tiene que tener su DoD y DoR (evitar copy paste de las  que se pusieron de ejemplo, esto se especifica en el documento de trabajo).
	\item 2 Motivadores de negocio del cliente
	\item Hacer modelo de dominio (recuede que conforme se añadan historias de usuario nuevas el diagrama tiene que llevar más elementos, entonces intente cubrir la mayoria de casos)
	\item  Para cada elemento de la entrega verificar en Bloque Neon el excel con la rubrica de cada uno de los elementos, con la intención de asegurar la mayor calidad posible (Excel llamado rubrica). Por otro lado, buscar el formato de entrega en la wiki, esta información se encuentra en Bloque Neon$>>$Sprint 1$>>$Entregables $($si encuentra más información de como entregar avisar al grupo$)$.
\end{enumerate}
\title{2. }
Erich Giusseppe
\begin{enumerate}
	\item 4 ASRs prioritarios donde dos de estos tienen que ser uno de mantenibilidad y otro  de Usabilidad. El resto de los ASRs son de elección propia.
	Cada uno de los ARSs tienen que subirse a la herramienta de planeación, y por otro lado, cada ARS tiene que tener su DoD y DoR (evitar copy paste de las  que se pusieron de ejemplo, esto se especifica en el documento de trabajo).
	\item 2 Restricciones de negocio 
	\item Hacer el modelo de despliegue (recuede que conforme se añadan historias de usuario nuevas el diagrama tiene que llevar más elementos, entonces intente cubrir la mayoria de casos)
	\item  Para cada elemento de la entrega verificar en Bloque Neon el excel con la rubrica de cada uno de los elementos, con la intención de asegurar la mayor calidad posible (Excel llamado rubrica). Por otro lado, buscar el formato de entrega en la wiki, esta información se encuentra en Bloque Neon$>>$Sprint 1$>>$Entregables $($si encuentra más información de como entregar avisar al grupo$)$.
\end{enumerate}
\title{3. }
Juan Felipe
\begin{enumerate}
	\item 4 ASRs prioritarios donde uno de estos tiene que ser de latencia. El resto de los ASRs son de elección propia.
	Cada uno de los ARSs tienen que subirse a la herramienta de planeación, y por otro lado, cada ARS tiene que tener su DoD y DoR(evitar copy paste de las  que se pusieron de ejemplo, esto se especifica en el documento de trabajo).
	\item Realizar el modelo de contexto (recuede que conforme se añadan historias de usuario nuevas el diagrama tiene que llevar más elementos, entonces intente cubrir la mayoria de casos)
	\item Realizar las actas de trabajo en equipo 
	\item  Para cada elemento de la entrega verificar en Bloque Neon el excel con la rubrica de cada uno de los elementos, con la intención de asegurar la mayor calidad posible (Excel llamado rubrica). Por otro lado, buscar el formato de entrega en la wiki, esta información se encuentra en Bloque Neon$>>$Sprint 1$>>$Entregables $($si encuentra más información de como entregar avisar al grupo$)$.
\end{enumerate}
\title{4. }
Juan Sergio
\begin{enumerate}
	\item 4 ASRs prioritarios donde dos de estos tienen que ser uno de desempeño y otro de Escabilidad. El resto de los ASRs son de elección propia.
	Cada uno de los ARSs tienen que subirse a la herramienta de planeación, y por otro lado, cada ARS tiene que tener su DoD y DoR(evitar copy paste de las  que se pusieron de ejemplo, esto se especifica en el documento de trabajo).
	\item 2 Restricciones de tecnologia
	\item Hacer el modelo de componentes (recuede que conforme se añadan historias de usuario nuevas el diagrama tiene que llevar más elementos, entonces intente cubrir la mayoria de casos)
	\item  Para cada elemento de la entrega verificar en Bloque Neon el excel con la rubrica de cada uno de los elementos, con la intención de asegurar la mayor calidad posible (Excel llamado rubrica). Por otro lado, buscar el formato de entrega en la wiki, esta información se encuentra en Bloque Neon$>>$Sprint 1$>>$Entregables $($si encuentra más información de como entregar avisar al grupo$)$.
\end{enumerate}



