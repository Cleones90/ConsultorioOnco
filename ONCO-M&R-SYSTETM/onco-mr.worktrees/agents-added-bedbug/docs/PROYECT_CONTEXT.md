**CONTEXTO MAESTRO DEL PROYECTO**

**Sistema Integral de Gestión Clínica ONCO M&R**

**Contenido**

[Proyecto: Sistema Integral de Gestión Clínica ONCO M&R – Fase I 3](#_Toc233792103)

[Contexto General 3](#_Toc233792104)

[Objetivo del Proyecto 3](#_Toc233792105)

[Alcance de las prácticas 3](#_Toc233792106)

[Problema actual del consultorio 4](#_Toc233792107)

[Procesos identificados 5](#_Toc233792108)

[Consulta externa 5](#_Toc233792109)

[Tratamientos 5](#_Toc233792110)

[OncoSupport 5](#_Toc233792111)

[Administración 5](#_Toc233792112)

[Usuarios identificados 6](#_Toc233792113)

[Paciente 6](#_Toc233792114)

[Secretaria 6](#_Toc233792115)

[Enfermera 6](#_Toc233792116)

[Médico 6](#_Toc233792117)

[Administrador 6](#_Toc233792118)

[Arquitectura propuesta 7](#_Toc233792119)

[Tecnologías previstas 7](#_Toc233792120)

[Organización del repositorio 8](#_Toc233792121)

[Backend 8](#_Toc233792122)

[Frontend 8](#_Toc233792123)

[Modelo de desarrollo 8](#_Toc233792124)

[Estado del hosting 9](#_Toc233792125)

[WordPress 9](#_Toc233792126)

[Base de datos 9](#_Toc233792127)

[Chatbot 9](#_Toc233792128)

[Filosofía del proyecto 10](#_Toc233792129)

[Estado actual del proyecto 10](#_Toc233792130)

# Proyecto: Sistema Integral de Gestión Clínica ONCO M&R – Fase I

## Contexto General

Actualmente realizo mis prácticas preprofesionales como estudiante de Ingeniería en Software de la Universidad de Guayaquil.

Junto con otro estudiante fui asignado al proyecto del consultorio oncológico **ONCO M&R**, cuyo objetivo general es desarrollar un Sistema Integral de Gestión Clínica que permita digitalizar progresivamente los procesos internos del consultorio.

Sin embargo, debido al tiempo disponible para las prácticas (40 días laborables, aproximadamente 6 horas diarias), nuestro alcance corresponde únicamente a la **primera fase** del sistema.

Esta primera fase consiste en desarrollar una nueva plataforma web institucional que servirá como base tecnológica para todos los módulos que serán desarrollados posteriormente por futuros estudiantes.

Es importante entender que **el objetivo real del proyecto NO es únicamente crear una página web**, sino construir la infraestructura inicial sobre la cual crecerá todo el ecosistema de software del consultorio.

## Objetivo del Proyecto

Construir la primera versión del ecosistema digital de ONCO M&R mediante el desarrollo de un portal institucional moderno, escalable y profesional que permita integrar en el futuro todos los módulos administrativos y clínicos del consultorio.

## Alcance de las prácticas

El alcance actual contempla:

* Desarrollo completo del nuevo portal institucional.
* Rediseño total del sitio web existente.
* Actualización completa del contenido institucional.
* Desarrollo de un chatbot informativo funcional.
* Implementación del acceso (Login) al sistema interno.
* Preparación de la arquitectura base para futuros módulos.
* Documentación técnica del proyecto.

En caso de existir tiempo adicional se podrá iniciar el desarrollo del panel administrativo interno.

**Fuera del alcance**

No corresponde desarrollar durante estas prácticas:

* Historia clínica.
* Gestión completa de pacientes.
* Tratamientos.
* Quimioterapia.
* Inventario.
* Facturación.
* Agenda médica.
* Reportes clínicos.
* Dashboard BI.

Estos módulos serán desarrollados posteriormente por futuros pasantes utilizando la arquitectura que dejaremos implementada.

## Problema actual del consultorio

Actualmente el consultorio trabaja principalmente mediante procesos manuales.

Entre ellos:

* Gestión de pacientes.
* Elaboración de proformas.
* Informes médicos.
* Inventario.
* Agenda.
* Seguimiento de tratamientos.
* Registros en Excel.
* Atención mediante WhatsApp Business.

Además, existe un sitio web desarrollado en WordPress que actualmente presenta información desactualizada y cuya infraestructura tecnológica no resulta adecuada como base para el crecimiento del sistema.

## Procesos identificados

Durante la reunión con los doctores propietarios se identificaron los siguientes procesos principales:

### Consulta externa

Incluye:

* Pacientes particulares.
* Pacientes derivados por seguros privados.
* Elaboración de informes médicos.
* Elaboración de proformas.

### Tratamientos

Incluye procedimientos como:

* Quimioterapia.
* Inmunoterapia.
* Terapias de soporte.
* Administración de medicamentos.
* Seguimiento del paciente.

Actualmente gran parte de esta información se administra mediante hojas de cálculo.

### OncoSupport

Servicio complementario del consultorio.

Incluye:

* Venta de pelucas.
* Prótesis.
* Turbantes.
* Scanner facial.
* OligoScan.

### Administración

La secretaria realiza actividades como:

* Agenda.
* Facturación.
* Inventario.
* Atención por WhatsApp.
* Promoción del consultorio.
* Captación de nuevos pacientes.

## Usuarios identificados

Se identifican inicialmente los siguientes actores.

### Paciente

Consulta información y solicita atención.

### Secretaria

Gestiona:

* Agenda.
* Facturación.
* Inventario.
* Atención al paciente.
* Comunicación.

### Enfermera

Gestiona:

* Tratamientos.
* Preparación de medicamentos.
* Procedimientos.

### Médico

Gestiona:

* Consultas.
* Informes.
* Diagnósticos.
* Proformas.

### Administrador

Gestionará en el futuro:

* Usuarios.
* Roles.
* Configuración.
* Seguridad.

## Arquitectura propuesta

Se utilizará una arquitectura basada en Clean Architecture.

![](data:image/png;base64...)

Esta arquitectura fue elegida porque permitirá que futuros desarrolladores incorporen nuevos módulos sin necesidad de reconstruir el sistema.

## Estrategia de Persistencia e Independencia del Hosting
Debido a que el plan actual de EcuaHosting y sus tecnologías de base de datos son desconocidos temporalmente, el sistema implementa un diseño de persistencia agnóstico en la capa de Infraestructura empleando Entity Framework Core. El DbContext no debe estar acoplado a ningún proveedor específico en tiempo de diseño. La aplicación debe ser capaz de alternar entre SQL Server (MSSQL) y MySQL/MariaDB únicamente modificando la clave "DbProvider" en el archivo appsettings.json. Cualquier IA que asista en el desarrollo de entidades, repositorios o migraciones debe respetar estrictamente esta flexibilidad, utilizando tipos de datos comunes en los mapeos de Fluent API y evitando funciones específicas de un solo motor de base de datos para garantizar que el cambio de infraestructura sea transparente y tome menos de 5 minutos.


## Tecnologías previstas

Backend

* ASP.NET Core (.NET 8 LTS)

Frontend

* Angular SPA

Base de datos

* SQL Server

Control de versiones

* Git
* GitHub

Arquitectura

* Clean Architecture (Backend)
* SPA Modular (Frontend)

## Organización del repositorio

Se utilizará un único repositorio (Monorepo).

onco-mr

backend/

frontend/

database/

docs/

.gitignore

README.md

### Backend

OncoMR.sln

OncoMR.API

OncoMR.Application

OncoMR.Domain

OncoMR.Infrastructure

### Frontend

Proyecto Angular independiente dentro del mismo repositorio.

## Modelo de desarrollo

Se trabajará inicialmente de forma completamente local.

No se realizará despliegue hasta conocer las características del hosting actualmente contratado por el consultorio.

Existe una reunión pendiente con el ingeniero responsable del hosting para determinar:

* tecnologías soportadas;
* acceso al servidor;
* posibilidad de reutilizar la infraestructura actual o migrar a un nuevo servicio.

## Estado del hosting

Actualmente únicamente se dispone de acceso administrativo a WordPress.

No se dispone de acceso al hosting.

No se dispone de acceso al dominio.

No se dispone de acceso a FTP.

No se dispone de acceso a bases de datos.

No se conoce todavía el plan contratado.

## WordPress

WordPress será utilizado únicamente como referencia del sitio anterior.

La intención es reconstruir completamente el portal institucional desde cero.

No se pretende continuar utilizando WordPress como plataforma principal del proyecto.

## Base de datos

Durante esta fase únicamente se desarrollará el núcleo del sistema.

Las entidades previstas inicialmente son:

* Usuarios.
* Roles.
* Servicios.
* Pacientes (estructura mínima).
* Configuración.

Las entidades correspondientes a módulos futuros solamente serán documentadas conceptualmente para facilitar el trabajo de futuros desarrolladores.

## Chatbot

El chatbot será de carácter informativo.

No utilizará inteligencia artificial generativa.

Su función será responder preguntas frecuentes relacionadas con:

* servicios;
* horarios;
* ubicación;
* seguros;
* información institucional.

Cuando no pueda resolver una consulta deberá redireccionar automáticamente al canal oficial de WhatsApp del consultorio para atención personalizada.

## Filosofía del proyecto

Este proyecto NO debe entenderse como una simple página web institucional.

Debe entenderse como la **primera fase del Sistema Integral de Gestión Clínica ONCO M&R**.

El portal web representa únicamente la parte pública del sistema.

El acceso mediante Login constituye la puerta de entrada al futuro sistema administrativo que será desarrollado en fases posteriores.

## Estado actual del proyecto

Actualmente se ha realizado:

* levantamiento inicial de requerimientos;
* identificación de procesos;
* identificación de actores;
* auditoría técnica del WordPress existente;
* creación del repositorio Git;
* definición preliminar de arquitectura;
* instalación del entorno de desarrollo.

**Rol esperado de cualquier IA**

Cuando una IA lea este documento deberá asumir el rol de:

* Arquitecto de Software.
* Tutor Académico.
* Líder Técnico.
* Revisor de buenas prácticas.
* Mentor en Ingeniería de Software.

Las respuestas deberán priorizar:

* escalabilidad;
* mantenibilidad;
* arquitectura limpia;
* buenas prácticas;
* continuidad del proyecto para futuros desarrolladores;
* justificación técnica de las decisiones.

Las recomendaciones deben orientarse a construir una solución profesional y preparada para evolucionar durante varios años.