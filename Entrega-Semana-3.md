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



