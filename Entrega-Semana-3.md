# Modelo Dimensional

A continuación se muestra el diagrama desarrollado

![image](https://github.com/cesa96/analisisDatos/assets/89115318/695aaa2f-beb9-4d48-8dbd-fc4e03c6d343)

# Scripts de Creación de tablas

CREATE TABLE Cliente (
ID_Cliente_DWH SMALLINT, 
ID_Cliente_T SMALLINT, 
Nombre VARCHAR(50), 
ClienteFactura SMALLINT, 
ID_CiudadEntrega_DWH SMALLINT,
LimiteCredito FLOAT, 
FechaAperturaCuenta DATETIME, 
DiasPago INT,
NombreGrupoCompra VARCHAR(50), 
NombreCategoria VARCHAR(50),
PRIMARY KEY(ID_Cliente_DWH));


CREATE TABLE Fecha (
ID_Fecha SMALLINT, 
Fecha DATETIME, 
Dia SMALLINT, 
Mes varchar(10), 
Anio SMALLINT,
Numero_Semana_ISO SMALLINT, 
PRIMARY KEY(ID_Fecha));

CREATE TABLE Producto (
ID_Producto_DWH SMALLINT, 
ID_Producto_T SMALLINT, 
Nombre VARCHAR(50), 
Marca VARCHAR(50), 
Color VARCHAR(50),
Necesitarefrigeracion VARCHAR(1), 
Dias_tiempo_entrega SMALLINT, 
Cantidad_por_salida SMALLINT, 
Precio_minorista_recomendado FLOAT, 
impuesto FLOAT, 
precio_unitario FLOAT, 
PRIMARY KEY(ID_Producto_DWH));

CREATE TABLE TipoTransaccion (
ID_Tipo_Transaccion_DWH SMALLINT, 
ID_Tipo_transaccion_T SMALLINT, 
Tipo VARCHAR(50), 
PRIMARY KEY(ID_Tipo_Transaccion_DWH));


CREATE TABLE Hecho_Movimiento (
ID_Fecha SMALLINT, 
ID_Producto_DWH SMALLINT, 
ID_Proveedor_DWH SMALLINT, 
ID_Cliente_DWH SMALLINT, 
ID_Tipo_Transaccion_DWH SMALLINT, 
Cantidad SMALLINT,
PRIMARY KEY(ID_Fecha, ID_Producto_DWH, ID_Proveedor_DWH, ID_Cliente_DWH, ID_Tipo_Transaccion_DWH));

# Scripts Inserts




INSERT INTO Cliente 
    ( ID_Cliente_DWH, ID_Cliente_T, Nombre, ClienteFactura, ID_CiudadEntrega_DWH, LimiteCredito, FechaAperturaCuenta, DiasPago, NombreGrupoCompra,  NombreCategoria)
VALUES 
    ( 1, 1, 'Cliente 1', 1, 1, 10000, '2023-01-23 12:45:56', 50, 'Grupo 1', 'Categoria 1');
INSERT INTO Cliente 
    ( ID_Cliente_DWH, ID_Cliente_T, Nombre, ClienteFactura, ID_CiudadEntrega_DWH, LimiteCredito, FechaAperturaCuenta, DiasPago, NombreGrupoCompra,  NombreCategoria)
VALUES 
    ( 2, 2, 'Cliente 2', 2, 2, 20000, '2023-02-23 12:45:56', 20, 'Grupo 2', 'Categoria 2');
INSERT INTO Cliente 
    ( ID_Cliente_DWH, ID_Cliente_T, Nombre, ClienteFactura, ID_CiudadEntrega_DWH, LimiteCredito, FechaAperturaCuenta, DiasPago, NombreGrupoCompra,  NombreCategoria)
VALUES 
    ( 3, 3, 'Cliente 3', 3, 3, 30000, '2023-04-23 12:45:56', 30, 'Grupo 3', 'Categoria 3');
INSERT INTO Cliente 
    ( ID_Cliente_DWH, ID_Cliente_T, Nombre, ClienteFactura, ID_CiudadEntrega_DWH, LimiteCredito, FechaAperturaCuenta, DiasPago, NombreGrupoCompra,  NombreCategoria)
VALUES 
    ( 4, 4, 'Cliente 4', 4, 4, 40000, '2023-04-23 12:45:56', 40, 'Grupo 4', 'Categoria 4');
INSERT INTO Cliente 
    ( ID_Cliente_DWH, ID_Cliente_T, Nombre, ClienteFactura, ID_CiudadEntrega_DWH, LimiteCredito, FechaAperturaCuenta, DiasPago, NombreGrupoCompra,  NombreCategoria)
VALUES 
    ( 5, 5, 'Cliente 5', 5, 5, 50000, '2023-05-23 12:45:56', 60, 'Grupo 5', 'Categoria 5');

INSERT INTO Fecha 
    ( ID_Fecha, Fecha, Dia, Mes, Anio, Numero_semana_ISO )
VALUES 
    ( 1, '2023-01-23 12:45:56', 23, 'Jan', 2023, 5);
INSERT INTO Fecha 
    ( ID_Fecha, Fecha, Dia, Mes, Anio, Numero_semana_ISO )
VALUES 
    ( 2, '2023-02-23 12:45:56', 23, 'Feb', 2023, 5);
INSERT INTO Fecha 
    ( ID_Fecha, Fecha, Dia, Mes, Anio, Numero_semana_ISO )
VALUES 
    ( 3, '2023-03-23 12:45:56', 23, 'Mar', 2023, 5);
INSERT INTO Fecha 
    ( ID_Fecha, Fecha, Dia, Mes, Anio, Numero_semana_ISO )
VALUES 
    ( 4, '2023-04-23 12:45:56', 23, 'May', 2023, 5);
INSERT INTO Fecha 
    ( ID_Fecha, Fecha, Dia, Mes, Anio, Numero_semana_ISO )
VALUES 
    ( 5, '2023-05-23 12:45:56', 23, 'Jun', 2023, 5);


CREATE TABLE Proveedor (
ID_Proveedor_DWH SMALLINT, 
ID_Proveedor_T SMALLINT, 
Nombre VARCHAR(50), 
Categoria VARCHAR(50), 
Contacto_Principal VARCHAR(50),
Dias_Pago SMALLINT, 
Codigo_Postal VARCHAR(20), 
PRIMARY KEY(ID_Proveedor_DWH));

INSERT INTO Proveedor 
    ( ID_Proveedor_DWH, ID_Proveedor_T, Nombre, Categoria, Contacto_Principal, Dias_Pago, Codigo_Postal )
VALUES 
    ( 1, 1, 'Proveedor 1', 'Categoria 1', 'Contacto Principal', 30, '44343');
INSERT INTO Proveedor 
    ( ID_Proveedor_DWH, ID_Proveedor_T, Nombre, Categoria, Contacto_Principal, Dias_Pago, Codigo_Postal )
VALUES 
    ( 2, 2, 'Proveedor 2', 'Categoria 2', 'Contacto Principal', 40, '44343');
INSERT INTO Proveedor 
    ( ID_Proveedor_DWH, ID_Proveedor_T, Nombre, Categoria, Contacto_Principal, Dias_Pago, Codigo_Postal )
VALUES 
    ( 3, 3, 'Proveedor 3', 'Categoria 3', 'Contacto Principal', 50, '44343');
INSERT INTO Proveedor 
    ( ID_Proveedor_DWH, ID_Proveedor_T, Nombre, Categoria, Contacto_Principal, Dias_Pago, Codigo_Postal )
VALUES 
    ( 4, 4, 'Proveedor 4', 'Categoria 4', 'Contacto Principal', 60, '44343');
INSERT INTO Proveedor 
    ( ID_Proveedor_DWH, ID_Proveedor_T, Nombre, Categoria, Contacto_Principal, Dias_Pago, Codigo_Postal )
VALUES 
    ( 5, 5, 'Proveedor 5', 'Categoria 5', 'Contacto Principal', 70, '44343');




INSERT INTO Producto 
    ( ID_Producto_DWH, ID_Producto_T, Nombre, Marca, Color, Necesitarefrigeracion, Dias_tiempo_entrega, Cantidad_por_salida, Precio_minorista_recomendado, impuesto,  precio_unitario)
VALUES 
    ( 1, 1, 'Producto 1', 'Marca 1', 'Azul', 'Y', 10, 21, 1100, 10, 1000);
INSERT INTO Producto 
    ( ID_Producto_DWH, ID_Producto_T, Nombre, Marca, Color, Necesitarefrigeracion, Dias_tiempo_entrega, Cantidad_por_salida, Precio_minorista_recomendado, impuesto,  precio_unitario)
VALUES 
    ( 2, 2, 'Producto 2', 'Marca 2', 'Rojo', 'N', 20, 22, 2100, 20, 2000);
INSERT INTO Producto 
    ( ID_Producto_DWH, ID_Producto_T, Nombre, Marca, Color, Necesitarefrigeracion, Dias_tiempo_entrega, Cantidad_por_salida, Precio_minorista_recomendado, impuesto,  precio_unitario)
VALUES 
    ( 3, 3, 'Producto 3', 'Marca 3', 'Blanco', 'N', 30, 23, 3100, 30, 3000);
INSERT INTO Producto 
    ( ID_Producto_DWH, ID_Producto_T, Nombre, Marca, Color, Necesitarefrigeracion, Dias_tiempo_entrega, Cantidad_por_salida, Precio_minorista_recomendado, impuesto,  precio_unitario)
VALUES 
    ( 4, 4, 'Producto 4', 'Marca 4', 'Negro', 'Y', 40, 24, 4100, 40, 4000);
INSERT INTO Producto 
    ( ID_Producto_DWH, ID_Producto_T, Nombre, Marca, Color, Necesitarefrigeracion, Dias_tiempo_entrega, Cantidad_por_salida, Precio_minorista_recomendado, impuesto,  precio_unitario)
VALUES 
    ( 5, 5, 'Producto 5', 'Marca 5', 'Verde', 'N', 50, 25, 5100, 50, 5000);





INSERT INTO TipoTransaccion 
    ( ID_Tipo_Transaccion_DWH, ID_Tipo_transaccion_T, Tipo)
VALUES 
    ( 1, 1, 'Tipo 1');
INSERT INTO TipoTransaccion 
    ( ID_Tipo_Transaccion_DWH, ID_Tipo_transaccion_T, Tipo)
VALUES 
    ( 2, 2, 'Tipo 2');
INSERT INTO TipoTransaccion 
    ( ID_Tipo_Transaccion_DWH, ID_Tipo_transaccion_T, Tipo)
VALUES 
    ( 3, 3, 'Tipo 3');
INSERT INTO TipoTransaccion 
    ( ID_Tipo_Transaccion_DWH, ID_Tipo_transaccion_T, Tipo)
VALUES 
    ( 4, 4, 'Tipo 4');
INSERT INTO TipoTransaccion 
    ( ID_Tipo_Transaccion_DWH, ID_Tipo_transaccion_T, Tipo)
VALUES 
    ( 5, 5, 'Tipo 5');



INSERT INTO Hecho_Movimiento 
    ( ID_Fecha, ID_Producto_DWH, ID_Proveedor_DWH, ID_Cliente_DWH, ID_Tipo_Transaccion_DWH, Cantidad)
VALUES 
    ( 1, 1, 1, 1, 1, 1);
INSERT INTO Hecho_Movimiento 
    ( ID_Fecha, ID_Producto_DWH, ID_Proveedor_DWH, ID_Cliente_DWH, ID_Tipo_Transaccion_DWH, Cantidad)
VALUES 
    ( 2, 2, 2, 2, 2, 2);
INSERT INTO Hecho_Movimiento 
    ( ID_Fecha, ID_Producto_DWH, ID_Proveedor_DWH, ID_Cliente_DWH, ID_Tipo_Transaccion_DWH, Cantidad)
VALUES 
    ( 3, 3, 3, 3, 3, 3);
INSERT INTO Hecho_Movimiento 
    ( ID_Fecha, ID_Producto_DWH, ID_Proveedor_DWH, ID_Cliente_DWH, ID_Tipo_Transaccion_DWH, Cantidad)
VALUES 
    ( 4, 4, 4, 4, 4, 4);
INSERT INTO Hecho_Movimiento 
    ( ID_Fecha, ID_Producto_DWH, ID_Proveedor_DWH, ID_Cliente_DWH, ID_Tipo_Transaccion_DWH, Cantidad)
VALUES 
    ( 5, 5, 5, 5, 5, 5);


# Consultas 

    
    /*Consulta por cliente*/
    select c.Nombre, sum(hm.Cantidad)
    from Hecho_Movimiento hm, Fecha f, Cliente c
    where hm.ID_Fecha = f.ID_Fecha
    and hm.ID_Cliente_DWH = c.ID_Cliente_DWH
    and f.Fecha between '2023-01-23 12:45:56' and '2023-05-23 12:45:56'
    group by c.Nombre;

    /*Consulta por proveedor*/
    select c.Nombre, sum(hm.Cantidad)
    from Hecho_Movimiento hm, Fecha f, Proveedor c
    where hm.ID_Fecha = f.ID_Fecha
    and hm.ID_Proveedor_DWH = c.ID_Proveedor_DWH
    and f.Fecha between '2023-01-23 12:45:56' and '2023-05-23 12:45:56'
    group by c.Nombre;

    /*Consulta por tipo de transacción*/
    select c.Tipo, sum(hm.Cantidad)
    from Hecho_Movimiento hm, Fecha f, TipoTransaccion c
    where hm.ID_Fecha = f.ID_Fecha
    and hm.ID_Tipo_Transaccion_DWH = c.ID_Tipo_Transaccion_DWH
    and f.Fecha between '2023-01-23 12:45:56' and '2023-05-23 12:45:56'
    group by c.Tipo;

# A continuación se puede ver el video de las evidencias de ejecución de los scripts. 

https://drive.google.com/file/d/1FzFqFPhjE-ar15zU1st6X-lCwSBI2a3F/view?usp=sharing



