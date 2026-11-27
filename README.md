# json-delegua

Leitura e escrita de JSON, escrito em Delégua e distribuído como pacote da [Pacoteca](https://github.com/DesignLiquido/pacoteca-api) (`json`).

Por ser escrito só em Delégua, o mesmo código serve ao `deldel` (o interpretador de Delégua escrito em Delégua, do [delegua-delegua](https://github.com/DesignLiquido/delegua-delegua)) e às demais realizações. A interface segue a do pacote npm [`@designliquido/delegua-json`](https://github.com/DesignLiquido/delegua-json), que o delegua-node usa para `importar ... de "json"`: o mesmo programa funciona nos dois.

## Uso

```delegua
importar tudo como json de "json"

var dados = json.textoParaJson("{\"nome\": \"Ana\", \"idades\": [30, 31]}")
escreva(dados["nome"])                     // Ana
escreva(json.objetoParaTextoJson(dados))   // {"nome":"Ana","idades":[30,31]}
```

## Funções

| Função | Descrição |
|---|---|
| `textoParaJson(texto)` | Converte texto JSON em valor de Delégua. Lança um erro (`JSON inválido na posição N: ...`) se o texto não for JSON válido. |
| `objetoParaTextoJson(valor)` | Converte um valor em texto JSON compacto, como `JSON.stringify`. |
| `importarArquivoJson(caminho)` | Lê e converte um arquivo JSON (caminhos relativos partem do diretório atual). |
| `exportarObjetoParaArquivoJson(valor, caminho)` | Grava um valor como JSON compacto. |
| `analisarTextoJson(texto)` | Como `textoParaJson`, sem lançar erro: devolve `{ "resultado": valor, "erro": texto }` (`erro` vazio indica sucesso). |
| `objetoParaTextoJsonFormatado(valor, espacos)` | JSON indentado, como `JSON.stringify(valor, null, espacos)`. |

As duas últimas não existem no delegua-json.

Conversões: objeto ↔ dicionário, vetor ↔ vetor (tuplas também viram vetor), texto ↔ texto, número ↔ número, `true`/`false` ↔ `verdadeiro`/`falso`, `null` ↔ `nulo`. Na escrita, `NaN` e infinitos viram `null`, e outros valores (objetos de classe, funções) viram o texto deles.

A leitura segue a gramática do JSON: recusa vírgula final, aspas simples, zeros à esquerda e chaves sem aspas; entende todos os escapes, inclusive `\uXXXX` e pares substitutos (emojis). A escrita usa `\"`, `\\`, `\n`, `\r`, `\t`, `\b`, `\f` e `\u00XX` para os demais caracteres de controle, e mantém os demais caracteres como estão (como `JSON.stringify`).

## Testes

```sh
deldel testar testes        # ou: delegua testar
```

Os testes usam o pacote [`testes`](https://github.com/DesignLiquido/testes-delegua); para o `deldel`, instale-o (ou ligue-o) em `pacotes/llvm/testes`.

## Limitações

- No delegua-node, um dicionário com a chave `"valor"` devolvido por uma função é desembrulhado pelo interpretador (defeito do delegua-node). Por isso o analisador guarda os resultados intermediários num estado em vez de devolvê-los; `textoParaJson` de um objeto cuja raiz tem a chave `"valor"` ainda é afetado por esse defeito.
- Números fracionários são escritos com a precisão do `texto(número)` da realização (no `deldel`, 6 algarismos significativos).
