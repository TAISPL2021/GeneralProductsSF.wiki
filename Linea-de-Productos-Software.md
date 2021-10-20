![Version](https://img.shields.io/badge/Version-2.0.0-green)

Línea de Productos de Software

## 1.  Activos
	 
- Autenticación
  - RegistroDeUsuario
  - GestionDePerfil
  - InicioSesion
- Catalogo
  - VisualizacionProductos
  - BuscarProductos
  - ComprarProductos
- Inventario
- Administración
  - Facturación
  - Promocion
  - GestionDeUsuarios
  - Pedidos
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

  - Producto #1 -> Básico

       ![P1Basico](https://github.com/TAISPL2021/GeneralProductsSF/blob/main/Diagrams/SPL-TipoBasico.png)

  - Producto #2 -> Intermedio

       ![P1Basico](https://github.com/TAISPL2021/GeneralProductsSF/blob/main/Diagrams/SPL-TipoIntermedio.png)

  - Producto #3 -> Completo

       ![P1Basico](https://github.com/TAISPL2021/GeneralProductsSF/blob/main/Diagrams/SPL-TipoCompleto.png)