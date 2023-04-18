# Dev Full Solutions

## Sobre Nosotros
Somos una empresa argentina, que nace en 2022 con la intención de llevar el desarrollo web y móvil al siguiente nivel.

Formamos un gran equipo de trabajo, con 8 profesionales expertos cada uno en su área para ofrecer las mejores soluciones con tecnología de punta.
Desarrollamos softwares a medida para empresas locales, regionales e internacionales.

Brindamos soporte IT acompañando el proceso de cada cliente, porque sabemos lo importante que es tomar una decisión, entendemos que cada minuto cuenta y que la tecnología avanza sin pedir permiso.

Nuestras oficinas están en Córdoba, pero con la internet… estamos en todo el mundo.

* Espacio de trabajo en Trello: [Link](https://trello.com/b/m9VYFzyg/analizar)
* Demo del producto: [link](https://drive.google.com/file/d/1-uhn6F2GMO3fmNsmDJfCjs5EI3EKXvnq/view?usp=sharing)

## SCRUM Team
- Product Owner: ISPC
- Scrum Master: 
> - Carlos Antonio Gavernet
- Dev Team:
> - Samuel Gatica
> - Carlos Antonio Gavernet
> - Francisco Giachero
> - María Julia Martins
> - Carlos Daniel Pozzo
> - Diego Alejandro Ponce de Leon
> - Milagros Wolowiez
> - Noemí Zalazar

## Nuestro Producto 
### AnalizAr
Sistema para analizar el consumo eléctrico domiciliario o de locales comerciales, permitiéndole conocer al usuario de forma fácil y gráfica los consumos que se generan durante el día.

### Proyecto AnalizAr
El presente proyecto se llevará adelante para la empresa Save Energy, la cual contrató nuestros servicios para desarrollar su producto AnalizAr, se trata de un analizador de consumo eléctrico.
Cabe destacar, que el producto será de utilidad tanto para uso domiciliario, como para comercios pequeños. Evaluando la posibilidad de proyectar su utilización a grandes comercios e industrias.

### Objetivo principal
Crear un Sistema para analizar el consumo eléctrico, tanto domiciliario como de pequeños locales comerciales.

### Fundamentos
Dada la reciente modificación en la segmentación energética en la República Argentina llevada a cabo por la Secretaría de Energía de la Nación mediante la resolución 649/2022. Entendiendo a la misma como una quita de subsidios para los hogares de ingresos medios que consuman más de 400 kWh (kilovatios horarios) por mes; la empresa Save Energy, considera necesario aprovechar la actual coyuntura, generando una herramienta digital para la organización.  Se buscará, así, resolver los principales requerimientos planteados por los consumidores finales de energía eléctrica que fueron entrevistados por dicha compañía mediante un estudio de mercado.
Asimismo, se han recogido, mediante diversas técnicas (encuestas, entrevistas, focus group,  Brainstorming, etc) las influencias de usuarios y stakeholders relacionados con áreas técnicas, de arquitectura de software, presupuestarias, entre otras. Como así también, se analizaron dependencias de otros proyectos y a la competencia directa de la empresa contratante. 
Se concluye que el sistema AnalizAr, permitirá  que el usuario tome conocimiento de un modo sencillo, mediante  gráficos,  de los consumos generados.
El procedimiento deberá tomar los datos de un medidor de energía instalado en el domicilio/local, por lo que los datos serán en tiempo real. 

Como resultado de las instancias previamente detalladas, se desprenden los siguientes requerimientos.

-	Generar Costo estimado según el consumo medido.
-	Generación de Gráficas y Perfiles de consumo por hora, de manera diaria, semanal y mensual. Siempre con base en los distintos datos recogidos por el sensor.
-	Generación alertas para los usuarios y recepción de  notificación si los datos sobrepasan ciertos valores habituales o de referencia. 

Cabe destacar que, se llevó adelante una exploración  de  la cultura organizacional de Save Energy, para adecuar el trabajo del equipo a su modo de implementar proyectos. Asimismo, se  concretó un análisis de  su visión y misión, por lo que el producto AnalizAr, deberá apuntar,  principalmente, al consumo responsable del recurso energético y a la transparencia en el control del mismo.

### Descripción del proyecto:
Se consideraron los requerimientos de los interesados. Los directivos de Save Energy, proponen iniciar su propio analizador de consumo eléctrico, pero, a un costo que se encuentre a su alcance y en un tiempo acorde, para lanzar el producto para fines de noviembre de 2022.
Tras evaluar los mencionados requerimientos, (los interesados buscan la implementación de una aplicación móvil, pero, no  cuentan con el tiempo, ni el presupuesto para crearla y mantenerla), por tanto, se propone obtener los beneficios y funcionalidades ofrecidos por una aplicación nativa, pero, a un menor costo de mantenimiento y un tiempo de creación más acotado, por lo cual, se apunta al desarrollo de una Web Responsive Design.

Tomando los objetivos y requisitos de alto nivel, se espera de la misma, que sea el espacio en el cual los usuarios compradores puedan acceder a toda la información que ofrece el analizador de consumo. Que éste, se pueda visualizar sin dificultad desde cualquier dispositivo mediante la adaptabilidad a todos los tamaños de pantalla; que sea capaz de generar notificaciones de eventos push, relacionados a las alertas de consumo.
En tanto, se busca a través del sitio Web, ampliar el público objetivo y presentar a los futuros clientes, los servicios que pueden adquirir.
El cliente accederá a la página principal de Analizar, para dar el alta como usuario, por lo que se dirigirá al menú a la opción SignUp, allí se lo derivará a un formulario donde le solicitarán sus datos de acceso y personales (Email, password, DNI, nombre completo, dirección, celular, teléfono fijo). Una vez que complete los datos para el registro y que éstos sean validados, el cliente ya se encontrará dado de alta como usuario y se lo derivará a la página de Login, donde el usuario ingresará sus datos para acceso (Email y password). Una vez validados lo datos, se le mostrará la pantalla principal del sistema, donde podrá ver los datos del consumo eléctrico de ese momento y el costo estimado del mismo. 
El usuario podrá acceder desde esa pantalla principal para ver el  histórico de consumos. Una pantalla que le mostrará un gráfico de las últimas 24 horas con el consumo eléctrico y datos de consumos de meses anteriores. Además,  podrá acceder a su cuenta donde tendrá la posibilidad actualizar o modificar datos propios (Email, password, DNI, Nombre completo, dirección, celular, teléfono fijo, número de medidor eléctrico), también se proyecta que pueda ir a la página de alertas, donde allí logre configurar alertas según el consumo medido, por ejemplo, si el consumo es mayor a 3Kw/h que se le envíe una notificación por email avisando de este caso.
En caso de que el usuario ya tenga usuario registrado, accederá directamente a la pantalla de login para ingresar al sistema.

## Actualizacion 2023
### Analizar e-commerce
En esta nueva actualización del sistema se agrega la funcionalidad de e-commerce dentro de la plataforma Analizar, dicho modulo permitirá a los usuarios adquirir nuestros productos y servicios directamente dentro de la plataforma.
[Anazliar e-commerce 2023](https://github.com/cgavernet/ISPCFullSatckProject/wiki/Analizar-e-commerce---2023)






