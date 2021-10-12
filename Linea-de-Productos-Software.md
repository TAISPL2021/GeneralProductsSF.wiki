![Version](https://img.shields.io/badge/Version-1.0.0-green)

Línea de Productos de Software

 1. Descripción

 2.  Activos
	 
	 - Autenticación
		 - Registro
		 - Cuenta
		 - Administración de Usuarios
	 - Catalogo
		 - Listado Productos
		 - Pedidos
	 - Administración
		 - Facturación
		 - Inventarios
	 - Pago Electrónico
	 - Reportes
	
 3. Restricciones
	 - Pedidos **Incluye** Facturación
	 - Pago Electrónico **Incluye** (Facturación && Pedidos)
 4. Variabilidad
	- #Total de Configuraciones= 336 
	- #Total de Configuraciones (Todo Opcional) = 1024
	- Factor de Variabilidad = 0.33
 5. Familia de Productos
	- 1era Version
		|      Subsistema| Caso de uso| P1 - Básico | P2 - Intermedio |P3 - Completo|
		| :---: | :---: | :---: |:---: |:---: |
		| 	  Autenticación| Registro | **x**|**x**|**x**|
		| 	  Autenticación| Gestionar Cuenta| **x**|**x**|**x**|
		| 	  Autenticación| Administración de Usuario| |**x**|**x**|
		| 	  Catálogo| Visualizar Productos |**x** |**x**|**x**|
		| 	  Catálogo| Gestionar Pedidos | |**x**|**x**|
		| 	  Administración| Facturación | |**x**|**x**|
		| 	  Administración| Gestión de Inventarios| ||**x**|
		| 	  Administración| Promoción| ||**x**|
		| 	  Pago Electrónico| Gestión de Pagos| ||**x**|
		| 	  Reportes General| Gestión de Reportes| |**x**|**x**|
