<html>
<body>
<!--StartFragment--><p data-sourcepos="1:1-1:319" dir="auto">El blockchain esta hecho por una cadena de bloques. Ese cadena empieza con bloque 0 (cero), llamado Genesis, y sigue desde ahí aumentando +1 por bloque. Cada bloque en realidad es un <em>block header</em> con un raíz (<code>Root</code>), el <code>TxHash</code> y el <code>ReceiptHash</code> que son 3 "tries" (arboles) colgando abajo de cada <em>block header</em>.</p>
<p data-sourcepos="3:1-3:389" dir="auto">El trie <code>Root</code> contiene el estado actual del blockchain. Si hay cambios en el <em>world state</em> (cualquier cambio en todo el blockchain), el <code>Root</code> va a apuntar a otro raíz que en el bloque anterior. Eso técnicamente significa que, si querés ver el estado del blockchain en, p.ej, bloque 5153 se hace eso leyendo el trie <code>Root</code> del bloque que esta situado 5153 bloques después del Genesis.</p>
<p data-sourcepos="5:1-5:103" dir="auto">Como esta definido en <code>core/block.go</code>, un <em>block header</em> (cabeza de bloque) tiene el siguiente formato:</p>


Bytes | Nombre en Yellow Paper | Tipo | Nombre en geth
-- | -- | -- | --
32 | ParentHash | [32]byte | parentHash
32 | UncleHash | [32]byte | sha3Uncles
20 | Coinbase | [20]byte | miner
32 | Root | [32]byte | stateRoot
32 | TxHash | [32]byte | transactionsRoot
32 | ReceiptHash | [32]byte | receiptsRoot
256 | Bloom | [256]byte | logsBloom
8 | Difficulty | int64 | difficulty
8 | Number | int64 | number
8 | GasLimit | uint64 | gasLimit
8 | GasUsed | uint64 | gasUsed
8 | Time | int64 | timestamp
971 | Extra | []byte | extraData
32 | MixDigest | [32]byte | mixHash
8 | Nonce | [8]byte | nonce


<p data-sourcepos="25:1-25:88" dir="auto">Estos <strong>613 bytes</strong> se comprime un poco, pero un header siempre parece tener 600+ bytes.</p>
 
<section class="footnotes"><ol>
<li id="fn1-3258">
<p data-sourcepos="27:7-27:231">El único campo con un tamaño flexible es el <code>Extra</code>. Esta compuesto por 32 bytes de Vanity + 65 bytes con la firma del bloque. Cada 30.000 bloques (un epoch), también tiene una lista (n * 64 bytes) de todos los selladores. <a href="#fnref1-3258" class="footnote-backref"><gl-emoji title="leftwards arrow with hook" data-name="leftwards_arrow_with_hook" data-unicode-version="1.1">↩</gl-emoji></a></p></li></ol></section><!--EndFragment-->
</body>
</html>El blockchain esta hecho por una cadena de bloques. Ese cadena empieza con bloque 0 (cero), llamado Genesis, y sigue desde ahí aumentando +1 por bloque. Cada bloque en realidad es un block header con un raíz (Root), el TxHash y el ReceiptHash que son 3 "tries" (arboles) colgando abajo de cada block header.
El trie Root contiene el estado actual del blockchain. Si hay cambios en el world state (cualquier cambio en todo el blockchain), el Root va a apuntar a otro raíz que en el bloque anterior. Eso técnicamente significa que, si querés ver el estado del blockchain en, p.ej, bloque 5153 se hace eso leyendo el trie Root del bloque que esta situado 5153 bloques después del Genesis.
Como esta definido en core/block.go, un block header (cabeza de bloque) tiene el siguiente formato:



Bytes
Nombre en [Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf)
Tipo
Nombre en geth




32
ParentHash
[32]byte
parentHash


32
UncleHash
[32]byte
sha3Uncles


20
Coinbase
[20]byte
miner


32
Root
[32]byte
stateRoot


32
TxHash
[32]byte
transactionsRoot


32
ReceiptHash
[32]byte
receiptsRoot


256
Bloom
[256]byte
logsBloom


8
Difficulty
int64
difficulty


8
Number
int64
number


8
GasLimit
uint64
gasLimit


8
GasUsed
uint64
gasUsed


8
Time
int64
timestamp


97[1](https://github.com/gastondacruz21/BlockSpain/wiki/_new#fn1-3258)

[Extra](https://github.com/blockchain/nucleo/wikis/extra)
[]byte
extraData


32
MixDigest
[32]byte
mixHash


8
[Nonce](https://github.com/blockchain/nucleo/wikis/nonce)
[8]byte
nonce



Estos 613 bytes se comprime un poco, pero un header siempre parece tener 600+ bytes.
 


El único campo con un tamaño flexible es el Extra. Esta compuesto por 32 bytes de Vanity + 65 bytes con la firma del bloque. Cada 30.000 bloques (un epoch), también tiene una lista (n * 64 bytes) de todos los selladores. [↩](https://github.com/gastondacruz21/BlockSpain/wiki/_new#fnref1-3258)