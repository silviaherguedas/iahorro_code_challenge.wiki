La prueba la he realizado teniendo en cuenta los siguientes principios de Clean Code:

* **Principio YAGNI**: _«You Aren’t Gonna Need It»_, se refiere a no codificar aquello que no vamos a necesitar.
* **Principio DRY**: _«Don’t Repeat Yourself»_, se refiere a evitar repetir código en la aplicación.
* **The Boy Scout Rule**: _«deja las cosas mejor de como te las encontraste»_, en este caso esta regla creo que es muy apropiada, pues ha sido una refactorización completa de un controlador. 
Y como hemos desagregado cada funcionalidad a una capa diferente, creo que se entiendo mucho mejor su funcionamiento y futuro mantenimiento.
* **Single Responsibility Principle (SRP)**: _«Una clase debe tener una sola razón para existir»_, he aplicado este principio a la hora de adaptar la estructura a una arquitectura basada en el patrón “Service-Repository”. Pues dentro de cada capa las cases tiene una única responsabilidad.
* **Open/Closed Principle (OCP)**: _«Deberías ser capaz de extender el comportamiento de una clase, sin modificarla»_, este principio lo he usado creando una clase abstracta para manejar las Request personalizadas: `BaseFormRequest.php`
He incorporado un “desinfectante de código” para que todos los datos sean guardados en base de datos de manera estándar, por lo que necesitaba que las Request personalizadas tuvieran la función: `abstract public function filters();` y extendiesen de ella.
* **Interface Segregation Principle (ISP)**: _«Haz interfaces que sean específicas para una funcionalidad concreta»_, he creado una interfaz para estandarizar los repositorios: `RepositoryInterface.php` la cual será implementada tanto por `EloquentClientRepository` como por `EloquentLeadRepository`.
* **Dependency Inversion Principle (DIP)**: _«Se debe reducir la dependencia que existe entre los módulos de nuestra aplicación»_, para ello se ha hecho uso sel servicio “Service Container” que proporciona Laravel y ayuda a la inyección de dependencias, para que las instancias le sean dadas desde fuera a cualquier constructor.
* **Principio F.I.R.S.T.**: _«Fast, Independent, Repeatable, Self-validating and Timely»_