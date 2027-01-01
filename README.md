# PS / UPA – Receitas por CID

Página para o médico do pronto-socorro achar uma receita pelo CID ou pelo nome da doença e copiar o texto pronto. Funciona no navegador, sem instalar nada.

- [Como usar](#como-usar)
- [O bloco de notas](#o-bloco-de-notas)
- [Como trocar as receitas](#como-trocar-as-receitas)
- [Privacidade](#privacidade)
- [Para quem mexe no código](#para-quem-mexe-no-código)
- [O que falta](#o-que-falta)

## Como usar

1. Abra o arquivo `index.html` no navegador.
2. Digite o CID (`M54.5` ou `M545`) ou o nome da doença. Não precisa de acento.
3. Clique no resultado para abrir a receita.
4. Marque ou desmarque as partes que quer levar.
5. Clique em **Copiar selecionados** e cole no sistema do hospital.
6. Clique em **Limpar** para começar o próximo caso.

> A página só mostra e copia o que está no bloco de notas. Ela não confere dose, alergia nem interação. Revisar a receita continua sendo do médico.

### A receita aberta

| Parte | O que é | Vem marcada? |
|---|---|---|
| Texto abaixo do nome | Critérios da doença, para conferência | Não entra na cópia |
| **Receita** | Medicamentos principais | Sim |
| **Orientação e sinais de alarme** | O que o paciente deve fazer e quando voltar | Sim |
| Alternativas | Outras opções de medicamento | Não, o médico escolhe |

Se uma alternativa tem orientação própria, o quadro de orientação muda quando ela é marcada.

### Frase fixa

Toda receita copiada começa com a frase abaixo. Ela não aparece na tela.

> LEVAR ESTA RECEITA À UBS/POSTO DE SAÚDE MAIS PRÓXIMO PARA DAR SEGUIMENTO AO TRATAMENTO E RETIRAR AS MEDICAÇÕES PRESCRITAS, SE DISPONÍVEIS NA UNIDADE.

### Botões do topo

| Botão | O que faz |
|---|---|
| **PSA ▾** | Mostra os setores. O PSI ainda está desativado ("em breve") |
| **A− / A+** | Muda o tamanho da letra: 90%, 100%, 110%, 125% ou 150% |
| **Sol / lua** | Troca entre o modo claro e o escuro |

O tamanho da letra e o modo ficam salvos no navegador. Antes da primeira escolha, o modo acompanha o computador.

### Atalhos do teclado

| Tecla | O que faz |
|---|---|
| `Tab` ou `→` | Completa a palavra que aparece em cinza |
| `↓` e `↑` | Anda pelos resultados |
| `Enter` | Abre o resultado escolhido, ou o primeiro |
| `Esc` | Fecha os resultados |

## O bloco de notas

As receitas vêm de um arquivo `.txt`. A página reconhece cada parte pelo jeito que ela está escrita:

```text
A00.0 ----- NOME DA DOENÇA / CRITÉRIOS DA DOENÇA, EM UM TEXTO QUE PRECISA TER MAIS DE SESSENTA LETRAS

USO ORAL
- NOME DO MEDICAMENTO
COMO TOMAR

## ORIENTAÇÕES AO PACIENTE: TEXTO DA ORIENTAÇÃO
## RETORNAR IMEDIATAMENTE AO PRONTO-SOCORRO: SINAIS DE ALARME

** NOME DA ALTERNATIVA:
- OUTRO MEDICAMENTO
COMO TOMAR
```

| Parte | Como escrever |
|---|---|
| Nova receita | CID, dois ou mais traços e o nome, na mesma linha |
| Mais de um CID | Separados por barra: `A00.0 / A01.0 ----- NOME` |
| Critérios | Na linha do título, depois de ` / `. O primeiro trecho com mais de 60 letras já conta como critério |
| Medicamento | Linha que começa com `- `. Aparece em negrito |
| Orientação | Linha que começa com `ORIENTAÇÕES AO PACIENTE` ou `ORIENTAÇÕES IMPORTANTES` |
| Sinais de alarme | Linha que começa com `RETORNAR IMEDIATAMENTE` ou `SINAIS DE ALARME` e tem dois-pontos |
| Alternativa | Linha que começa com `**` ou `→`, ou um título como `CASO GRAVE:` |
| Observação | Linha que começa com `**(`. Não abre alternativa |

**Cuidado:** se o título não tiver o CID e os traços, a página não percebe a receita nova e junta o texto na receita de cima. Depois de mudar o arquivo, confira o total de receitas no topo.

## Como trocar as receitas

**Só neste navegador:** arraste o `.txt` novo para cima da página. Ele fica salvo nesse navegador.

**Para todos que usam esta pasta:** atualize o `receitas-psa.js`, que é o arquivo lido quando a página abre. No PowerShell, dentro da pasta do projeto:

```powershell
$nome = '1. RECEITAS PSA.txt'
$dados = @{ name = $nome; at = [DateTimeOffset]::Now.ToUnixTimeMilliseconds(); text = [IO.File]::ReadAllText("$PWD\$nome") }
[IO.File]::WriteAllText("$PWD\receitas-psa.js", "window.RECEITAS = $($dados | ConvertTo-Json -Compress);`n")
```

O `.txt` precisa estar salvo em UTF-8, que é o padrão do Bloco de Notas atual. Se existirem os dois, a página usa o mais recente.

## Privacidade

- A página não envia nada pela internet. Tudo acontece no navegador.
- A página não pede dados de paciente. O bloco de notas também não deve ter.
- O repositório é público. Por isso, o bloco de notas e o `receitas-psa.js` ficam **fora do GitHub**.

A lista do que não vai está no arquivo `.gitignore`: todo `.txt` e todo `receitas-*.js` ficam de fora.

O GitHub também publica a página na internet, sem as receitas. Sem o `receitas-psa.js`, a página abre vazia e pede para arrastar o `.txt`.

## Para quem mexe no código

É um arquivo só, `index.html`, com HTML, CSS e JavaScript puros. Não usa biblioteca nem precisa de compilação.

| Arquivo | Para que serve | Vai para o GitHub? |
|---|---|---|
| `index.html` | A página inteira | Sim |
| `README.md` | Esta documentação | Sim |
| `.gitignore` | Lista do que não vai para o GitHub | Sim |
| `receitas-psa.js` | Receitas lidas quando a página abre | Não |
| `1. RECEITAS PSA.txt` | Bloco de notas original | Não |
| `CHECKLIST.md` | Andamento do trabalho | Não |

### Onde mudar cada coisa

| Para mudar | Procure no `index.html` |
|---|---|
| Cores, letras e cantos | `:root`, no começo do CSS. As cores do modo escuro vêm logo depois |
| Frase fixa da cópia | `FIXED` |
| Tamanhos de letra | `FONT_SIZES` |
| Como o bloco de notas é lido | `parse` e `finish` |
| Pesquisa | `results` e `renderList` |
| Tela da receita | `open` e `guidanceText` |
| O que é copiado | `copyText` |

### O que fica salvo no navegador

| Nome no `localStorage` | Conteúdo |
|---|---|
| `receitas-cid` | Último `.txt` arrastado para a página |
| `receitas-tema` | `light` ou `dark` |
| `receitas-letra` | Tamanho da letra, em % |

### Recursos prontos, mas ocultos

- **Botão "Copiar" em cada resultado da pesquisa:** mude `COPY_IN_RESULTS` para `true`.
- **Tela inicial para anexar o bloco de notas:** é o bloco `<main id="start" hidden>`. A função `show` também esconde essa tela, então é preciso ajustar os dois.

### Antes de publicar uma mudança

1. Confira se o total de receitas no topo continua certo.
2. Pesquise por CID e por nome.
3. Abra uma receita com alternativa, copie e cole para conferir o texto.
4. Veja no modo claro, no escuro e em tela pequena.
5. Confira se nenhum arquivo de receitas vai junto para o GitHub.

## O que falta

- Tela em duas colunas: Receita à esquerda; HDA, EF e Conduta no PS à direita.
- Testes com a tela dividida e em tamanhos diferentes.
- Ligar o PSI, que depende do bloco de notas dele.
