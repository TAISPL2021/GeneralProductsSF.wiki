![Version](https://img.shields.io/badge/Version-1.0.0-green)

Para la correcta interpretación del diagrama es necesario entender la nomenclatura que en el se encuentra :

### Tipos de usuario
- **Usuario Visitante:** Actor que no se encuentra registrado en el sistema, tiene acceso a ciertas funcionalidades del usuario cliente
- **Cliente:** Actor registrado en el sistema, tiene acceso  a todas las funcionalidades del sistema exceptuando las de administración del sitio
- **Administrador:** Actor registrado en el sistema, tiene acceso  a todas las funcionalidades del sistema incluidas las de administración del sitio

### Nomenclatura módulos
 - **Kernel :**  Caso de uso fundamental del sistema y que es común en todos los productos
 - **Opcional:** Caso de uso variable del sistema y que puede no ser común en todos los productos

 ### Módulos
- **Autenticación *(Kernel)*:** En este modulo se encuentran las funcionalidades de *Registrar usuario* *(Kernel)* , *Iniciar sesión* *(Kernel)* y Gestionar cuenta *(Kernel)* que incluye *Actualizar Datos* *(Kernel)* y *Eliminar cuenta* *(Kernel)*.

- **Catálogo *(Kernel)*:** En este modulo se encuentran las funcionalidades de *Visualizar Productos* *(Kernel)*, *Buscar productos* *(Kernel)* y *Comprar productos* *(Opcional)*. 
- **Administración *(Opcional)*:** En este modulo se encuentran las funcionalidades de *Gestionar inventario* *(Kernel)* que incluye *Añadir producto* *(Kernel)*, *Eliminar producto* *(Kernel)* y *Actualizar producto* *(Kernel)* , *Generar factura* *(Kernel)*, *Crear Promoción* *(Opcional)*, *Administrar usuarios registrados* *(Opcional)* que incluye Listar usuarios registrados *(Kernel)* y *Eliminar Usuario* *(Kernel)* y *Adminitrar pedidos* *(opcional)* que incluye *Listar Pedidos* *(Kernel)* y *Cambiar estado pedidos* *(Kernel)* .
- **Pagos electrónicos *(Opcional)*:** Este módulo permitirá al usuario administrador gestionar los pagos con las opciones de listar pagos y cambio de estado de los mismos.
- **Reportes *(opcional)*:** Este módulo permitirá al usuario administrador la gestión de los reportes, se podrán listar, generar reportes mensuales/anuales , Eliminar reporte o Buscar reporte.


![Use Case Diagram](https://github.com/TAISPL2021/GeneralProductsSF/blob/main/Diagrams/UseCase-diagram%20v2.png)

Para mayor información : [Historias de usuario](https://github.com/TAISPL2021/GeneralProductsSF/wiki/Historias-de-usuario)