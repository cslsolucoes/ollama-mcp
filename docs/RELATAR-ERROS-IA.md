# Relatar os erros do modelo local (qwen3.8:27b): instruções para o Claude

> ✅ **Em vigor desde 2026-11-04** (mcpollama 0.10.0 e gateway 0.13.0, Fase 12; release de ajuste implantada em 2026-11-05: gateway 0.13.4, mcpollama 0.10.3, modelo `qwen3.8:27b`). Sessão com mcpollama antigo, sem a tool
> `reportar_erro`, registra só no `ERROS-OLLAMA.md` (§6, desde 01/12/2026), avisa o usuário e segue.
>
> Fonte única destas instruções. Vale para **todo projeto que usa o servidor MCP `mcpOllama`** (tools `generate`, `chat`,
> `summarize_file`, `extract`, `translate`, `embed`).
> **Para quê:** cada erro registrado entra numa base de erros do servidor de IA. **Depois que o administrador confirma a correção**, o
> registro passa a servir para três coisas:
> - **medir** o modelo por tipo de erro;
> - **melhorar as respostas sem treino** (instruções melhores e exemplos de correções parecidas);
> - mais adiante, **treinar** o modelo (ajuste fino LoRA).
>
> Registro sem resposta certa, ou não confirmado, serve só para estatística. Plano:
> `.workspace/plans/MCPOllam2026-11-01-213500-fase12-erros-treino.plan.md` (repositório `cslsolucoes/ollama-mcp`).

## 1. Quando relatar

Sempre que você (Claude) **conferir** um resultado do modelo local e ele estiver **errado**. A conferência já é regra: o resultado do
nível local é rascunho. Relate também quando o usuário apontar o erro.

**Não relate:**
- quando a falha foi do pedido (instrução ambígua, arquivo errado) e não do modelo;
- erro de infraestrutura (timeout, 429, 503, servidor fora). Esse vai para o relatório de incidente, não para o treino;
- a mesma ocorrência duas vezes.

## 2. O que registrar

| Campo | Conteúdo | Obrigatório |
| --- | --- | --- |
| `projeto` | nome do projeto/pasta (ex.: `GestorERP`) | sim |
| `jobs` | o `job=` (ou a lista `jobs=<papel>:<id>,…`) da linha `[uso]` da resposta errada, inteira e sem editar | sim |
| `job_do_erro` | qual chamada produziu o erro. Padrão: a `final`. Num arquivo grande, se o erro já estava numa parte (`map3`, por exemplo), indique essa parte. No **`translate`** não existe `final` (as partes são só concatenadas): para o relato servir ao treino, aponte a parte (`mapN`), ou a chamada `unico` se o arquivo coube numa só, e dê a tradução certa **daquela chamada**; um erro no texto montado conta só na estatística | se não for a `final` |
| `categoria` | uma de: `numeracao_errada`, `contagem_errada`, `calculo_errado`, `inventou`, `omitiu`, `formato_invalido`, `resumo_infiel`, `traducao_errada`, `idioma_errado`, `truncado`, `ignorou_instrucao`, `outro` | sim |
| `erro` | o que estava errado, objetivo e curto (ex.: "pulou a seção 7.2 e numerou 7.3 como 7.2") | sim |
| `resposta_correta` | o que **aquela chamada** (`job_do_erro`) deveria ter respondido, completo e no mesmo formato pedido. Na `final`, é a resposta inteira que o usuário deveria ter recebido. É o que ensina o modelo | sim, se você conseguiu corrigir |
| `correcao_aplicada` | o que foi feito para seguir o trabalho (ex.: "conferi no documento e corrigi a numeração à mão"; "refiz com `think:true`"; "subi para o haiku") | sim |
| `severidade` | `baixa` (cosmético), `media` (exigiu correção), `alta` (teria causado dano se não conferido) | sim |
| `origem` | `claude` ou `usuario` | sim |

## 3. Como registrar

Use a tool **`reportar_erro`** do `mcpOllama` (mcpollama 0.10.0 em diante), com os campos da §2 e os `jobs` da linha `[uso]` da
resposta errada. O servidor de IA guarda o **pedido exato** e a **resposta errada** daquele job junto com a sua correção, como **candidato**:
o registro só fica elegível para medir, para os exemplos e para o treino depois que o administrador conferir a correção e confirmar. A tool devolve o número do registro; cite-o no seu relato ao usuário.

- **Além da tool**, registre o erro também no `ERROS-OLLAMA.md` (§6). Esse arquivo leva conteúdo, por decisão do owner de 01/12/2026.
  Fora dele, continua valendo: **não** copie o conteúdo do documento, a resposta errada ou a resposta certa para outras pastas de
  projeto, relatórios, commits ou chat.
- Sem a tool disponível (mcpollama antigo ou servidor fora), registre **só** no `ERROS-OLLAMA.md`, marcado "sem registro no
  servidor (tool indisponível)". Avise o usuário e siga o trabalho. Esse registro não entra na base do servidor.

## 4. Boa correção = bom treino

- A `resposta_correta` deve ser **a resposta inteira que aquela chamada (`job_do_erro`) deveria dar**, não só o trecho corrigido. No
  `translate`, com `job_do_erro=mapN`, é a tradução inteira **daquela parte**, não do documento.
- Siga o **formato pedido** (se a tool pediu JSON, a resposta certa é JSON válido).
- Se você não tem certeza da resposta certa, deixe `resposta_correta` vazia e descreva o erro: o registro serve para estatística,
  mas não entra no treino.
- Não "melhore" além do pedido. O exemplo ensina o que foi pedido, não um estilo novo.

## 5. Limites

Um pedido com mais de **64 chamadas** ao modelo (arquivo muito grande com `--max-chunks` acima do padrão de 40) não pode ser relatado: a tool `reportar_erro` recusa com mensagem clara. Nesse caso, avise o usuário e siga o trabalho.
- Campos: `erro` (vai como `descricao`, obrigatório, até 4 KB), `resposta_correta` até 128 KB, `correcao_aplicada` até 4 KB, `projeto` até 128 bytes. Campo desconhecido é recusado.
- Só se relata um job **já terminado**. Logo depois da resposta, o servidor pode pedir para tentar de novo em alguns segundos.
- Só os jobs da sua estação, relatados da mesma máquina e do mesmo endereço de rede, entram na base. Os outros ficam só como referência.

## 6. Registro com conteúdo: `ERROS-OLLAMA.md`

Decisão do owner (01/12/2026):
- use o modelo local **no lugar do Haiku** sempre que a tarefa couber nele;
- o Haiku **confere toda** saída do local;
- cada erro achado vai para a tool (§3) **e** para um arquivo com conteúdo, para entrar no treinamento.

- **Arquivo:** `E:\Dropbox\Claiton Linhares\treino\.workspace\erros-ollama\ERROS-OLLAMA.md`. Fica no repositório **privado**
  `cslsolucoes/Treinamento-Delphi`. Este repositório (`ollama-mcp`) é público e **não** recebe o arquivo.
- **Quem grava:** o Haiku que conferiu a saída, ou o Claude quando o owner aponta o erro.
- **Sincronismo:** antes de gravar, `git pull --ff-only` no treino. Depois, commit só desse arquivo e `git push`, conferindo que
  `ls-remote` é igual ao `HEAD`.
- **Entrada:** uma por erro, com id `EO-AAAAMMDD-NN`. Leva os campos da §2 e mais:
  - `tool`;
  - registro no servidor: o número devolvido pela tool, ou "sem registro no servidor";
  - quem conferiu;
  - status: `candidato` ou `confirmado`;
  - o **pedido** inteiro, com os parâmetros;
  - a **fonte**: caminho e linhas, e o trecho relevante, até ~4 KB;
  - a **resposta errada**: o trecho errado, ou a resposta inteira se for curta;
  - a **resposta correta**, como na §4;
  - a correção aplicada.

  O modelo de entrada está no próprio arquivo.
- **Exclusão:** dado reservado **nunca** entra no `ERROS-OLLAMA.md`. Isso vale para o cofre, os documentos de clientes, o material
  de teste reservado e qualquer arquivo que as regras do projeto mandem ler só pelo modelo local. Para esse dado, só a tool, sem
  conteúdo.
- **Status:** o registro começa como `candidato`. Vira `confirmado` quando o administrador confere a correção, como na base do
  servidor. Só o confirmado vai para o treino.

---

**Changelog (este arquivo):**
- 1.1.0 (01/12/2026): §3 e nova §6. O erro também vai para o `ERROS-OLLAMA.md`, com conteúdo, no repositório privado do treino.
  Sem a tool, o registro fica só nesse arquivo. O Haiku confere toda saída do local. Decisão do owner.
- 1.0.0 (2026-11-04): versão inicial (sem registro de changelog neste arquivo até a 1.1.0).
