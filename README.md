# Ejercicio001
- Creación de base de datos - Tabla Seminario - Tabla RegistroAsistencia - Procedimientos almacenados - Inserción de datos de prueba

Base de datos: EXAMENFINAL

Tabla seminario

CREATE TABLE [dbo].[Seminario] (
    [CodigoSeminario] INT           IDENTITY (1, 1) NOT NULL,
    [NombreCurso]     VARCHAR (100) NOT NULL,
    [HorarioClase]    VARCHAR (50)  NULL,
    [Capacidad]       INT           NOT NULL,
    PRIMARY KEY CLUSTERED ([CodigoSeminario] ASC)
);
Tabla RegistroAsistencia

CREATE TABLE [dbo].[RegistroAsistencia] (
    [NumeroRegistro]   INT  IDENTITY (1, 1) NOT NULL,
    [CodigoSeminario]  INT  NOT NULL,
    [CodigoEstudiante] INT  NOT NULL,
    [FechaRegistro]    DATE DEFAULT (getdate()) NULL,
    PRIMARY KEY CLUSTERED ([CodigoSeminario] ASC, [CodigoEstudiante] ASC),
    FOREIGN KEY ([CodigoSeminario]) REFERENCES [dbo].[Seminario] ([CodigoSeminario])
);

Procedimiento almacenado listarSeminario

CREATE PROCEDURE [dbo].[listarSeminario]

AS
	SELECT CodigoSeminario,NombreCurso,HorarioClase,Capacidad
	From Seminario where Capacidad>0;
RETURN 0

Procedimiento almacenado Registrar asistencia

CREATE PROCEDURE [dbo].[RegistrarAsistencia]
	@CodigoSeminario int,
	@CodigoEstudiante int,
	@NumeroRegistro int output
AS
	insert into RegistroAsistencia(CodigoSeminario,CodigoEstudiante)
	values(@CodigoSeminario,@CodigoEstudiante);

	set @NumeroRegistro=SCOPE_IDENTITY();
	
	update  Seminario
	set Capacidad=Capacidad-1
	where CodigoSeminario=@CodigoSeminario
RETURN 0

Procedimiento almacenado ObtenerSeminarioPorCodigo

CREATE PROCEDURE [dbo].[ObtenerSeminarioPorCodigo]
	@CodigoSeminario int
	
AS
	SELECT CodigoSeminario,NombreCurso,HorarioClase,Capacidad
	from Seminario
	where CodigoSeminario=@CodigoSeminario;
RETURN 0

INSERT INTO Seminario (NombreCurso, HorarioClase, Capacidad)
VALUES
('Programación en C#', 'Lunes 08:00 - 10:00', 30),
('SQL Server Avanzado', 'Martes 10:00 - 12:00', 25),
('ASP.NET Core MVC', 'Miércoles 14:00 - 16:00', 20),
('Arquitectura de Software', 'Jueves 16:00 - 18:00', 15),
('Seguridad Informática', 'Viernes 18:00 - 20:00', 40),
('Metodologías Ágiles', 'Sábado 09:00 - 11:00', 35);


