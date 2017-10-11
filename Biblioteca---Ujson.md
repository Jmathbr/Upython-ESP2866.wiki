# Biblioteca Ujson
É um formato de intercambio de dados inspirado na sintaxe de objeto JavaScript
## Funçoes:

`ujson.dumps( obj )`:
Retorna um objeto como uma string

`ujson.loads( str )`:
Analisa a string e retorna um objeto
## Exemplo:
 **Escrevendo em um arquivo** <br>
`import ujson`<br>
`arq = file` <br>
`arq = open("arquivo.json","w")`<br>
`data = [1,2,3,4,5]`<br>
`arq.write(ujson.dumps(data))`<br>
`arq.close()`<br>

**Lendo arquivo** <br>
`import ujson`<br>
`arq =  file`<br>
`arq = open("arquivo.json").read()`<br>
`arqle = ujson.loads(arq)`<br>
`print (arqle)`<br>

**Removendo informação do arquivo** <br>
`import ujson`<br>
`arq =  file`<br>
`arq = open("arquivo.json").read()`<br>
`removedata = 3`<br>
`arq.remove(removedata)`<br>
_Apos remover, faz-se necessário sobrescrever este vetor atualizado no arquivo_ <br>
`arq = open("arquivo.json","w")`<br>
`arq.write(ujson.dumps(removedata))`<br>


## Referencias:
[Json-Python](https://docs.python.org/3/library/json.html#module-json) <br>
[EstruturaDeDados](https://docs.python.org/2/tutorial/datastructures.html) <br>
[MicropythonJson](http://docs.micropython.org/en/latest/pyboard/library/ujson.html) <br>