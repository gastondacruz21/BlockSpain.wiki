## Definiciones

_Rotación de claves_: El reemplazo de una clave vieja con una nueva para realizar la misma función.

_Cuenta_: Una cuenta, también llamada “dirección”, apunta a la clave de un usuario. La parte privada de una clave puede firmar datos. Una cuenta puede tener un balance en Ether, en cuyo caso, la clave privada puede crear transacciones. Los Smart Contracts también tienen una cuenta definida por su dirección, pero en realidad no tienen una clave privada.

_Sellador_: nodo que puede sellar bloques, agregándolos a la cadena.

_Trie_: Un árbol de datos (data tree). En Ethereum, un árbol de Merkle-Patricia (Merkle-Patricia tree).

_Archivador_: un tipo de nodo que archiva todos los bloques históricos que forman parte de la blockchain y los tries relacionados. Cualquiera puede ejecutar un archiver.

_Gateway (pasarela)_: Un tipo de nodo que actúa como buffer entre los sealers y el resto de la red.

_Bootnode (nodo de arranque)_: Un tipo de nodo que brinda las direcciones de otros nodos en la red para facilitar la interconexión de nodos. Cualquiera puede ejecutar un bootnode.

_Nodo transaccional_: Un tipo de nodo que puede enviar transacciones. Los nodos transaccionales usualmente son ejecutados por proveedores de servicios que usan la blockchain.

_Génesis_: El primer bloque de la blockchain. Este bloque configura algunos parámetros iniciales.

_Bifurcación_: Un punto en la cadena donde se realiza una divergencia de la cadena original. Una bifurcación puede ocurrir por razones de seguridad o para cambiar algunos parámetros de performance en la cadena.

_Prueba de trabajo_: El método de consenso original de blockchain en el cual el primero en resolver un algoritmo complejo podrá crear y agregar el bloque siguiente.

_Ether_: La moneda para transacciones utilizada en la blockchain. No tiene otro valor monetario que el pago por el procesamiento de las transacciones.

_Prueba de autoridad_: Un método de consenso de blockchain en el cual los bloques de la cadena sólo pueden ser agregados por nodos autorizados.

_Nodo de sólo lectura_: Un tipo de nodo que puede leer todo lo que ocurre en la cadena pero que no puede enviar cambios a la blockchain. Estos nodos pueden leer muchos estados de smart contracts en forma gratuita e instantánea.

### _Metodología de la blockchain_

Se agregan nuevos bloques a intervalos regulares a través de sealers confiables centralizadamente ejecutados por el Consorcio. La blockchain se basa en el método de consenso Proof of Authority para agregar bloques al final de la cadena.

### Componentes de la red

La red consiste de nodos centrales de tipo sealers. Los sealers están interconectados al menos a otros tres sealers y también están conectados a al menos tres nodos de tipo gateway. Se tiene cuidado de que durante la operación normal cualquier sealer pueda alcanzar a cualquier otro sealer retransmitiendo el tráfico sólo a través de otros sealers, creando así una red eficiente y confiable. Los sealers rechazarán conexiones de otros nodos en la red y no se contactarán a nodos que no sean sealers o que no sean gateways. El Consorcio decide qué nuevos sealers se pueden agregar o qué sealers deben ser removidos. Un sealer puede ser reemplazado por otro sealer de la misma organización, lo cual no requiere aprobación del consorcio. Los nodos gateway son puestos por el Consorcio entre la red confiable y el resto de la red blockchain. El Consorcio provee los bootnodes que pueden ser utilizados por los transaction nodes y los read-only nodes. Los bootnodes operados por el Consorcio no tienen cuentas asociadas a ellos. 
Los archiver deben tener conectividad internet IPv4 e IPv6. Estos nodos no tiene cuentas asociadas a ellos. Gente y organizaciones no relacionadas con el Consorcio pueden elegir proveer el servicio de bootnodes y archivers independientemente del Consorcio. Los transaction nodes se conectan entre sí, a read-only nodes, y a nodos gateway a voluntad. Los transaction nodes pueden crear transacciones y, por lo tanto, tienen cuentas asociadas a ellos. Los transaction nodes necesitan un acuerdo con el Consorcio para recibir Ether con el fin de crear transacciones en la blockchain. Los transaction nodes no puede enviar Ether a otras cuentas (incluyendo contratos). Los read-only nodes pueden ser operados por cualquiera. Estos se conectan a los nodos gateway. Se utilizan para leer el contenido de la blockchain y además pueden llamar a funciones read-only de los smart contracts.

### Política de claves

Técnicamente los nodos sealers se agregan o quitan de la lista de sealers de la red cuando piso(n/2)+1 nodos están de acuerdo en ello (donde n es el número total de nodos sealers). El proceso técnico se llama proponer. Los sealers no van a proponer sin autorización del Consorcio. Las cuentas se rotan según sea necesario, pero ninguna cuenta será un sealer válido por más de 200 días. Después de 200 días, el Consorcio DEBE invalidar las cuentas caducadas del sealer. Si los sealers desean continuar sellando, deberán proveer una nueva cuenta. Cuando un sealer informa de una nueva cuenta al Consorcio , si se aprueba, el Consorcio enviará un aviso a todos los sealers informando de la cuenta a invalidar y la nueva cuenta para validar como sealer. A la recepción de un mensaje del Consorcio  verificado apropiadamente, los operadores de sealers primero proponer la remoción de la vieja cuenta a invalidar e inmediatamente proponer validar la nueva cuenta. Si una clava se detecta robado o comprometido de algún modo, el operador del sellador DEBE contactar inmediatamente al Consorcio e informarle de dicho hecho y el Consorcio DEBE informar inmediatamente a los otros selladores para que invaliden la cuenta. Los operadores de selladores DEBEN invalidar la cuenta tan pronto como se confirme la autenticidad del mensaje del Consorcio. Si una clave se vuelve inaccesible, se puede realizar una rotación de claves normal.


### Hora correcta

Una parte importante de la blockchain es la hora, y los bloques en la blockchain tienen un timestamp embebido en ellos. Los sealers DEBEN sincronizar sus relojes con una fuente externa (GPS, NTP o similar). Los transaction nodes DEBERÍAN asegurarse de que sus relojes estén sincronizados. Dependiendo de los casos de uso, los read-only nodes también podrían querer asegurarse de que sus relojes estén sincronizados.

### Destilería de Ether

El Consorcio opera una Destilería que periódicamente envía Ether a los transactional nodes, de modo que puedan continuar con las operaciones normales. La Destilería de Ether puede implementar métodos para detectar el abuso, lo que detendrá o minimizará transferencias subsecuentes de Ether a los transactional nodes. El Consorcio puede ajustar administrativamente la configuración por transactional node y organización.

### Disponibilidad de los bloques

El Consorcio almacena todas las transacciones históricas de la blockchain, de modo que estas puedan ser solicitadas en cualquier momento a través de la red. De ser requerido por una Ley o una orden judicial, en cuyo caso la intentará no proveer los bloques listados. Los bloques en la lista negra pueden aún existir en la red, en nodos que no estén bajo el control del Consorcio.
