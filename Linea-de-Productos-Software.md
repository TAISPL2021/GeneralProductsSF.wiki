![Version](https://img.shields.io/badge/Version-1.0.0-green)

Línea de Productos de Software

## 1.  Activos
	 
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
	
## 2. Restricciones
- Pedidos **Incluye** Facturación
- Pago Electrónico **Incluye** (Facturación && Pedidos)
## 3. Variabilidad
![ArbolVariabilidad](https://github.com/TAISPL2021/GeneralProductsSF/blob/main/Diagrams/ArbolVariabilidad.png)

- #Total de Configuraciones= 1568 
- #Total de Configuraciones (Todo Opcional) = 4096
- Factor de Variabilidad = 0.38
## 4. Familia de Productos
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
	| 	  Reportes| Gestión de Reportes| |**x**|**x**|
