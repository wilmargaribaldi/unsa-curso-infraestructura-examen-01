# Examen 1 Compucenter

Código: 45081124
Entorno: Ubuntu WSL2 / VM
Ruta del repositorio:
Rama de trabajo:
Estado: ejecutado

## 1. Preparar el espacio

### Antes y predicción
Crear carpetas.

### Comandos y salida real
```text
wilmar@LEGION:/mnt/c/Windows/System32$ cd ~
wilmar@LEGION:~$ pwd
/home/wilmar
wilmar@LEGION:~$ mkdir examen1-45081124
wilmar@LEGION:~$ ls
examen1-45081124  ucps-infra-ti  ucps-material-semana1  ucps-s01-clase02  ucps-s02  ucps-s04
wilmar@LEGION:~$ cd examen1-45081124
wilmar@LEGION:~/examen1-45081124$ mkdir entrada
wilmar@LEGION:~/examen1-45081124$ mkdir salida
wilmar@LEGION:~/examen1-45081124$ mkdir backup
wilmar@LEGION:~/examen1-45081124$ pwd
/home/wilmar/examen1-45081124
wilmar@LEGION:~/examen1-45081124$ ls
backup  entrada  salida
wilmar@LEGION:~/examen1-45081124$
```

### Después y explicación
Carpetas creadas en directorio especificado.

## 2. Crear el registro

### Antes y predicción
Crear un archivo de texto.

### Comandos y salida real
```text
wilmar@LEGION:~/examen1-45081124$ cd entrada
wilmar@LEGION:~/examen1-45081124/entrada$ nano ordenes.txt
wilmar@LEGION:~/examen1-45081124/entrada$ cat ordenes.txt
OT201|PC|RAM|PENDIENTE
OT202|LAPTOP|SSD|ENTREGADO
OT203|PC|FUENTE|PENDIENTE
OT204|LAPTOP|TECLADO|EN_REVISION
OT205|PC|SSD|ENTREGADO
```

### Después y explicación
Archivo creado con el contenido solicitado.

## 3. Obtener pendientes

### Antes y predicción
Leer el contenido del archivo entrada/ordenes.txt, buscar "PENDIENTE" y guardar el resultado en salida/pendientes.txt.

### Comandos y salida real
```text
wilmar@LEGION:~/examen1-45081124$ grep "PENDIENTE" entrada/ordenes.txt > salida/pendientes.txt
wilmar@LEGION:~/examen1-45081124$ cat salida/pendientes.txt
OT201|PC|RAM|PENDIENTE
OT203|PC|FUENTE|PENDIENTE
```

### Después y explicación
Archivo creado con el contenido buscado.

## 4. Conservar respaldo

### Antes y predicción
Copiar y renombrar archivo, conservar el archivo inicial.

### Comandos y salida real
```text
wilmar@LEGION:~/examen1-45081124$ cp entrada/ordenes.txt backup/ordenes-copia.txt
wilmar@LEGION:~/examen1-45081124$ mv backup/ordenes-copia.txt backup/ordenes-respaldo.txt
wilmar@LEGION:~/examen1-45081124$ ls backup
ordenes-respaldo.txt
wilmar@LEGION:~/examen1-45081124$ cat backup/ordenes-respaldo.txt
OT201|PC|RAM|PENDIENTE
OT202|LAPTOP|SSD|ENTREGADO
OT203|PC|FUENTE|PENDIENTE
OT204|LAPTOP|TECLADO|EN_REVISION
OT205|PC|SSD|ENTREGADO
wilmar@LEGION:~/examen1-45081124$ ls entrada
ordenes.txt
```

### Después y explicación
Archivo copiado y luego renombrado. Se verificó que existe el archivo inicial.

## 5. Cambiar permisos

### Antes y predicción
Cambio de permisos.

### Comandos y salida real
```text
wilmar@LEGION:~/examen1-45081124$ chmod 600 salida/pendientes.txt
wilmar@LEGION:~/examen1-45081124$ ls -l salida/pendientes.txt
-rw------- 1 wilmar wilmar 49 Dec 29 15:09 salida/pendientes.txt
wilmar@LEGION:~/examen1-45081124$ chmod 640 salida/pendientes.txt
wilmar@LEGION:~/examen1-45081124$ ls -l salida/pendientes.txt
-rw-r----- 1 wilmar wilmar 49 Dec 29 15:09 salida/pendientes.txt
```

### Después y explicación
Al cambiar los permisos de salida/pendientes.txt de 600 (-rw-------) a 640 (-rw-r-----), el propietario (wilmar) mantuvo sin cambios sus permisos de lectura y escritura (rw-), el grupo (wilmar) pasó de no tener acceso (---) a obtener permiso de solo lectura (r--), y otros usuarios continuaron sin ningún tipo de permiso (---).

## 6. Resolver preguntas de roles


### Explicación
```text

a. ¿Quién puede leer y escribir?

Con los permisos -rw-rw---- (660), tanto tecnico (propietario, rw-) como tecnico02 (miembro del grupo cc_taller, rw-) pueden leer y escribir en el archivo orden.txt. El usuario ventas01 cae en la categoría de otros (---), por lo que no puede leer, escribir ni ejecutar el archivo.

b. Si el modo pasa de 660 a 640, ¿qué cambia para tecnico02?

Al pasar de 660 (-rw-rw----) a 640 (-rw-r-----), el grupo cc_taller pierde el permiso de escritura (w). Para tecnico02, esto significa que pierde la capacidad de modificar o escribir en orden.txt y pasa a tener acceso únicamente de solo lectura (r--).


c. ¿Qué modificaría sudo chown supervisor:cc_taller orden.txt y qué diferencia tiene con chmod?

-Cambia el propietario del archivo orden.txt (que pasa de tecnico a supervisor) y reafirma o asigna como grupo propietario a cc_taller.
-Mientras que chown modifica quiénes son los dueños del archivo, chmod modifica qué acciones están permitidas (lectura, escritura y ejecución) para el propietario, el grupo y otros.

```


## 7. Registrar y entregar

### Antes y predicción
Completar.

### Comandos y salida real
```text
Completar
```

### Después y explicación
Completar.

## Cierre
Qué conservé y qué cambió: Las carpetas y archivos de texto
Qué quedó pendiente: Nada
Incidencia técnica (sin credenciales): Ninguna
Enlace de entrega: https://github.com/wilmargaribaldi/unsa-curso-infraestructura-examen-01.git

El hash puede comunicarse en el mensaje de entrega después de crear el commit.
