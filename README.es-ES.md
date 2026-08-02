

phpmodbus
=========
Este proyecto se centra en la implementación de la funcionalidad básica del protocolo Modbus basado en TCP y UDP utilizando PHP.
Es una copia de las versiones de la página del proyecto en [Google Code](https://code.google.com/p/phpmodbus/) con soporte para Composer añadido.

Características
--------

* Maestro Modbus
    * FC1 - Leer bobinas
    * FC2 - Leer entradas discretas
    * FC3 - Leer registros retenidos
    * FC4 - Leer registros de entrada
    * FC5 - Escribir una sola bobina
    * FC6 - Escribir un solo registro
    * FC15 - Escribir múltiples bobinas
    * FC16 - Escribir múltiples registros
    * FC22 - Escribir registro con máscara
    * FC23 - Leer/Escribir múltiples registros

Ejemplo
-------

```php
 // Modbus master UDP
 $modbus = new ModbusMaster("192.168.1.1", "UDP");
 // Read multiple registers
 try {
     $recData = $modbus->readMultipleRegisters(0, 12288, 5);
 }
 catch (Exception $e) {
     // Print error information if any
     echo $modbus;
     echo $e;
     exit;
 }
 // Print data in string format
 echo PhpType::bytes2string($recData);
```

Para más información, consulte la [documentación][] o las [FAQ][].

[documentation]: https://code.google.com/p/phpmodbus/downloads/list
[FAQ]: https://code.google.com/p/phpmodbus/wiki/FAQ
