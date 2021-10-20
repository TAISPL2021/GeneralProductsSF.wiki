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
- ComprarProductos **Incluye** Facturación
- Pago Electrónico **Incluye** (Facturación && ComprarProductos)
## 3. Variabilidad
![ArbolVariabilidad](https://github.com/TAISPL2021/GeneralProductsSF/blob/main/Diagrams/ArbolVariabilidad.png)

- #Total de Configuraciones= 1568 
- #Total de Configuraciones (Todo Opcional) = 4096
- Factor de Variabilidad = 0.38
## 4. Familia de Productos
- 1era Version
	|      Subsistema| Caso de uso| P1 - Básico | P2 - Intermedio |P3 - Completo|
	| :---: | :---: | :---: |:---: |:---: |
	| 	  Autenticación| Registro de Usuario | **x**|**x**|**x**|
	| 	  Autenticación| Gestión de Perfil| **x**|**x**|**x**|
	| 	  Autenticación| Inicio Sesión|**x**|**x**|**x**|
	| 	  Catálogo| Visualizar Productos |**x** |**x**|**x**|
	| 	  Catálogo| Buscar Productos |**x**|**x**|**x**|
	| 	  Catálogo| Comprar Productos | |**x**|**x**|
	| 	  Inventario| Añadir producto|**x** |**x**|**x**|
	| 	  Inventario| Eliminar producto|**x** |**x**|**x**|
	| 	  Inventario| Actualizar producto|**x** |**x**|**x**|
	| 	  Administración| Generar factura| |**x**|**x**|
	| 	  Administración| Crear promoción|||**x**|
	| 	  Administración| Administrar usuarios registrados|||**x**|
	| 	  Administración| Administrar pedidos|||**x**|
	| 	  Pago Electrónico| Gestionar pagos|||**x**|
	| 	  Reporte| Gestionar reportes||**x**|**x**|

  - Producto #1 -> Básico

       ![P1Basico](https://github.com/TAISPL2021/GeneralProductsSF/blob/main/Diagrams/SPL-TipoBasico.png)

  - Producto #2 -> Intermedio

       ![P1Basico](https://github.com/TAISPL2021/GeneralProductsSF/blob/main/Diagrams/SPL-TipoIntermedio.png)

  - Producto #3 -> Completo

       ![P1Basico](https://github.com/TAISPL2021/GeneralProductsSF/blob/main/Diagrams/SPL-TipoCompleto.png)