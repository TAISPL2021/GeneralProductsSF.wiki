![Version](https://img.shields.io/badge/Version-1.0.0-green)

Para la correcta interpretación del diagrama es necesario entender la nomenclatura que en el se encuentra :

### Tipos de usuario
- **Usuario Visitante:** Actor que no se encuentra registrado en el sistema, tiene acceso a ciertas funcionalidades del usuario cliente
- **Cliente:** Actor registrado en el sistema, tiene acceso  a todas las funcionalidades del sistema exceptuando las de administración del sitio
- **Administrador:** Actor registrado en el sistema, tiene acceso  a todas las funcionalidades del sistema incluidas las de administración del sitio

### Nomenclatura módulos
 - **Kernel :**  Caso de uso fundamental del sistema y que es común en todos los productos
 - **Optional:** Caso de uso variable del sistema y que puede no ser común en todos los productos

 ### Módulos
- **Autenticación *(Kernel)*:** En este modulo se encuentran las funcionalidades de *Registro* *(Kernel)* , *Cuenta* *(Kernel)* y Administración de usuarios *(Kernel)*.

- **Catálogo *(Kernel)*:** En este modulo se encuentran las funcionalidades de *Lista Productos* *(Kernel)* y *Pedidos* *(Optional)*. 
- **Administración *(Optional)*:** En este modulo se encuentran las funcionalidades de *Facturación* *(Kernel)* , *Inventario* *(Kernel)* y Promoción *(Optional)*.
- **Pagos electrónicos *(Optional)*:** Este módulo permitirá al usuario cliente realizar el pago de la orden mediante pagos en línea .
- **Reportes *(optional)*:** Este módulo permitirá al usuario administrador la gestión del/los reportes generados.


![Use Case Diagram](https://github.com/TAISPL2021/GeneralProductsSF/blob/main/Diagrams/UseCase-diagram.png)