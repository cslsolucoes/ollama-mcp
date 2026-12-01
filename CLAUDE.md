# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## O projeto

**mcpollama**: servidor **MCP em Go** (stdio, JSON-RPC 2.0) que expõe o Ollama self-hosted
da CSL (`qwen3.8:27b`; antes de 2026-11-05, o alias `qwen3-ia`) como tools para Claude Code (CLI/VS Code) e Cursor. O Claude **orquestra**;
o trabalho mecânico em volume (resumir, extrair, traduzir, rascunhos, embeddings, dados sensíveis)
vai para o modelo local, para **economizar tokens Anthropic**. Objetivo, configs de cliente e
links de referência estão no [README.md](README.md).

Princípio de design que guia as tools: a economia vem de o **servidor ler os arquivos do lado
dele** e devolver só o resultado compacto. Uma tool que exige o Claude já ter o conteúdo no
contexto economiza pouco.

Estado em 2026-11-06 (detalhe das Fases 9 a 13 em "Servidor Ollama"): **Fases 1 a 9 concluídas** e **Fase 10 congelada** (10.1 a 10.8 concluídas; 10.S, o secundário, pendente sem data) (8: modelo `qwen3-ia` = `qwen3.5:9b` e `think` por
chamada; 9: fila + `/monitor` em produção; ver "Servidor Ollama"). Base, em 2026-10-28: **Fases 1 a 4 e 7 concluídas** (tools base `list_models`, `generate`,
`chat` e `embed`; tools de arquivo `summarize_file`, `extract` e `translate`, que só existem
com `--allow-root` e passam pelo guard de `src/files/`; catálogo em `TOOLS.md`, gerado por
`src/cmd/dumptools`). Qualquer mudança em `src/files/` exige rodar de novo os testes de
ataque da revisão adversarial
(`.workspace/reports/MCPOllam2026-10-23-2130-revisao-adversarial-fase4-arquivos.*`).
**Fase 7 (documentos):** as tools de arquivo leem também `.docx`, `.pptx` e `.pdf` com camada de
texto (`src/doctext/`; PDF por go-pdfium em WASM/wazero, sem cgo). Qualquer mudança em
`src/doctext/` exige rodar de novo os testes de ataque da revisão adversarial da Fase 7
(`.workspace/reports/MCPOllam2026-10-28-161147-revisao-adversarial-fase7.testes/`), do mesmo jeito
que `src/files/` com a da Fase 4. O **OCR (7.9, `src/ocr/`) está concluído no código** (opt-in por
`--ocr-lib` + `--ocr-lib-sha256`; Tesseract 5.3.3 em processos filhos isolados; PDF digitalizado e
`.png`/`.jpg`; sem as flags o PDF digitalizado segue recusado). Mudanças em `src/ocr/` exigem rodar
os testes de tag `ocr` com a DLL real (`go test -tags ocr ./...` com `MCPOLLAMA_TEST_OCR_LIB` e
`MCPOLLAMA_TEST_OCR_TESSDATA`). O protocolo
está em `src/` (`mcp/types.go`, `mcpollama-mcp/`); o cliente Ollama em `src/ollama/` (stream
interno, TLS `SystemCertPool`+CA, mapa de erros, redação do token via `src/redact/`). Testes ao
vivo ficam atrás da build tag `live` (`go test -tags live -run TestLiveN ./ollama` ou `./tools`,
uma chamada de cada vez).
**Fase 5:** o foco é o **Claude Code** (decisão do owner, 2026-10-24). O servidor se chama
**`mcpOllama`** no `.mcp.json` da raiz (escopo de projeto, fora do git; executável `D:\MCP\mcpollama-mcp.exe`; token como argumento
`--api-key`) e já
foi validado nele; Cursor (`.cursor/mcp.json`) e VS Code (`.vscode/mcp.json`) estão
configurados, mas a validação neles é opcional.
**Fase 6 (medição):** resumir um arquivo de ~72 mil caracteres com `summarize_file` custou
**−66% de custo Anthropic** e deixou **~22 mil tokens fora do contexto** do Claude, com ~15 s a
mais de espera (`.workspace/reports/MCPOllam2026-10-24-173500-economia-tokens.report.md`).
O Claude Code aceitou uma tool de ~87 s sem corte; o limite efetivo é o `--timeout` do servidor.
O layout abaixo é o alvo; requisitos por fase em
`referencias/Brief_Referencias/61-Matriz_Cobertura.md` §3.

---

## Início de sessão

### FASE 1 — Validação dos espelhos

```powershell
powershell -ExecutionPolicy Bypass -File ".cursor/scripts/bootstrap-mirror-symlinks.ps1" -ValidateOnly
```

Se falhar por falta de privilégios de Administrador: informar e **parar**.

### FASE 2 — Detecção do projeto Go

- Se existe `src/go.mod`: projeto ativo; seguir a seção **Comandos**.
- Se **não** existe: o scaffold ainda não foi feito. Montar conforme **Arquitetura alvo**
  (README §3), confirmando o âmbito com o owner.
- **Não** usar o wizard Delphi/FPC (`bootstrap-build-config.ps1`, `.dpr`/`.lpr`): o pack
  `.cursor/` veio de projetos Delphi, mas este projeto é Go.

---

## Comandos

Os fontes ficam em `src/`; o **executável fica em `D:\MCP\mcpollama-mcp.exe`** (junto dos outros
servidores MCP da CSL, decisão do owner de 2026-10-26), que é o caminho registrado nos clientes
MCP. Binários não são versionados. Se o servidor estiver aberto num cliente, o `go build` renomeia
o `.exe` em uso para `.exe~`; apague-o depois de reiniciar o cliente.

```powershell
# dentro de src/
go build ./...                                          # compila tudo
go build -ldflags "-X main.Version=<versao>" -o D:\MCP\mcpollama-mcp.exe ./mcpollama-mcp   # binário Windows → D:\MCP
$env:GOOS='linux'; go build -o D:\MCP\mcpollama-mcp ./mcpollama-mcp; Remove-Item Env:GOOS   # binário Linux → D:\MCP
go vet ./...
go test ./...                                           # suíte completa
go test ./tools -run TestNomeDoTeste -v                 # um teste
go test -count=1 ./...                                  # sem cache de teste (validação "limpa")
# detector de corrida: precisa de cgo; usa o gcc já presente em deps\ (só na sessão)
$env:PATH="E:\MCPOllam\deps\gcc-mingw-w64\bin;$env:PATH"; $env:CC="gcc"; $env:CGO_ENABLED='1'; go test -race -count=1 ./...; Remove-Item Env:CC,Env:CGO_ENABLED
```

Smoke test do protocolo (stdio), sem cliente MCP:

```powershell
D:\MCP\mcpollama-mcp.exe --version
'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"smoke","version":"0"}}}',
'{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | D:\MCP\mcpollama-mcp.exe --ollama-url https://ia.cslsolucoes.com.br:8443 --tls-ca <pem>
```

Plano de implementação (fases, estado e changelog): `.workspace/plans/MCPOllam*-mcpollama-implementacao.plan.md`.
Atualizar o plano **a cada fase**.

Toolchain local: go1.27.0 instalado (`C:\Program Files\Go\bin\go`); o `go.mod` declara `go 1.26.0`.

---

## Arquitetura alvo (molde dos projetos Go/MCP da CSL)

Seguir o mesmo layout e as mesmas convenções de `referencias/MCPVMWare/src` e
`referencias/MCPNas/truenas-mcp`. Antes de criar um mecanismo novo, ver como eles já resolvem.

```
src/go.mod                  module github.com/cslsoftwares/mcpollama
src/mcpollama-mcp/main.go   entrypoint stdio: parse de flags → fallback env → cliente → registro de tools
src/mcp/types.go            tipos JSON-RPC 2.0 + MCP escritos à mão (sem SDK MCP externo)
src/ollama/                 cliente HTTP do Ollama (API nativa /api/*)
src/tools/                  uma tool (ou família) por arquivo, com *_test.go ao lado
src/doctext/                extração de .docx, .pptx e .pdf (Fase 7)
src/ocr/                    OCR de PDF digitalizado e imagens (7.9, concluído no código)
src/gateway/                gateway de fila + /monitor + pool de backends (Fases 9 e 10); entrypoint em src/cmd/mcpollama-gateway/
docs/                       INSTALACAO.md (do zero) e MANUAL-GATEWAY.md (operação do gateway); índice em docs/README.md
deploy/                     gateway/ (instalador, unit, nginx) e servidor-ia/ (cópias das configs do servidor); índice em deploy/README.md
CHANGELOG.md · NOTICE.md    histórico de versões (mcpollama e gateway) e aviso de uso proprietário
TOOLS.md                    catálogo das tools, gerado por src/cmd/dumptools (não mover: TestCatalogInSync lê ../../TOOLS.md)
```

- **Configuração:** flags com fallback para variável de ambiente, como em `TruenasMcp`/`mcpvmware-mcp`:
  `--ollama-url`/`OLLAMA_HOST`, `--api-key`/`OLLAMA_API_KEY` (nas configs dos clientes o token vai como argumento `--api-key`,
  decisão do owner de 2026-10-26; sem `--api-key-file`),
  `--tls-ca`/`OLLAMA_TLS_CA`, `--insecure`/`OLLAMA_INSECURE`, `--model`/`OLLAMA_MODEL`
  (default `qwen3.8:27b`), `--embed-model`/`OLLAMA_EMBED_MODEL` (default `nomic-embed-text`),
  `--allowed-models`/`MCPOLLAMA_ALLOWED_MODELS` (default fixo `qwen3.8:27b;nomic-embed-text`: **só
  modelos otimizados para o hardware**, decisão do owner de 2026-10-26; modelo fora da lista é
  recusado na partida e por chamada, sem chegar ao Ollama),
  `--timeout`/`OLLAMA_TIMEOUT` (default **30 min** desde o mcpollama 0.10.1, igual ao `--max-wait 30m` do gateway; antes 120 s, decisão P-7; o Claude Code aceita tools longas e, no interativo, passa a chamada para segundo plano após 2 min),
  `--max-prompt-chars`/`MCPOLLAMA_MAX_PROMPT_CHARS` (default **270000** desde o mcpollama 0.10.2, ~90k tokens; até 2026-11-05: 128000),
  `--max-file-bytes`/`MCPOLLAMA_MAX_FILE_BYTES`,
  `--max-doc-bytes`/`MCPOLLAMA_MAX_DOC_BYTES` (default 32 MiB, só `.docx/.pptx/.pdf`),
  `--pdf-cache-dir`/`MCPOLLAMA_PDF_CACHE_DIR` (absoluto; cache de compilação do motor de PDF, sem ele nada é gravado em disco),
  `--max-line-bytes`/`MCPOLLAMA_MAX_LINE_BYTES`,
  `--ollama-url-fallback`/`OLLAMA_HOST_FALLBACK` (segundo servidor, tentado **uma vez** em erro de conexão ou 503 de
  fila cheia; **desligado por padrão**), `--fallback-api-key`/`OLLAMA_FALLBACK_API_KEY` (Bearer do fallback, nunca o do
  primário), `--fallback-tls-ca`/`OLLAMA_FALLBACK_TLS_CA` (CA PEM do fallback),
  `--ocr-lib`/`MCPOLLAMA_OCR_LIB` (absoluto; liga o OCR, só Windows),
  `--ocr-lib-sha256`/`MCPOLLAMA_OCR_LIB_SHA256` (obrigatório com `--ocr-lib`),
  `--ocr-tessdata`/`MCPOLLAMA_OCR_TESSDATA` (default `<pasta da DLL>\tessdata\best`),
  `--ocr-workers`/`MCPOLLAMA_OCR_WORKERS` (default `min(CPUs/2, 4)`),
  `--ocr-page-timeout`/`MCPOLLAMA_OCR_PAGE_TIMEOUT` (default 1m0s),
  `--ocr-max-pages`/`MCPOLLAMA_OCR_MAX_PAGES` (default 30),
  `--ocr-max-mem`/`MCPOLLAMA_OCR_MAX_MEM` (default 1073741824),
  `--ocr-max-megapixels`/`MCPOLLAMA_OCR_MAX_MEGAPIXELS` (default 40),
  `--ocr-dpi`/`MCPOLLAMA_OCR_DPI` (default 300),
  `--station-info`/`MCPOLLAMA_STATION_INFO` (booleana, padrão `true`; envia o cabeçalho `X-Mcpollama-Station` com máquina,
  usuário, domínio e MAC da estação, declarados e não autenticados; MAC por WMI → `PLACA` → interface),
  `--tools-verbosity`/`MCPOLLAMA_TOOLS_VERBOSITY` (`full|compact`; o tamanho do `tools/list`
  também custa tokens), `--debug`/`MCPOLLAMA_DEBUG`, `--version`. A fonte da verdade é
  `src/mcpollama-mcp/config.go`.
- **stdout é exclusivo do JSON-RPC.** Log e debug vão para stderr. O servidor não grava em
  disco a não ser que uma flag peça.
- **Sem tools administrativas.** O nginx devolve 403 em `/api/pull|push|create|delete|copy|blobs`.
- Respostas das tools devolvem os contadores do Ollama (`prompt_eval_count`, `eval_count`),
  para medir a economia.
- Testes de tool usam `httptest` para simular o Ollama (ver `referencias/ollama-mcp-go/main_test.go`).

---

## Servidor Ollama (alvo)

- `ia.cslsolucoes.com.br` = 10.100.2.2 · Ollama v0.40.13 (desde 2026-10-31 09:50; antes 0.40.8) · modelo **`qwen3.8:27b`** (nome
  real, **sem alias**; decisão do owner de 2026-11-05, release mcpollama 0.10.1 / gateway 0.13.2 da Fase 12;
  **implantado em 2026-11-05 (gateway 0.13.2, mcpollama 0.10.1)**; arquitetura `qwen35`, 27,3B denso, Q4_K_M, 17 GB em disco,
  **128k de contexto (`num_ctx 131072`) e `num_gpu 66` embutidos no próprio modelo desde 2026-11-08 ~17:05** (modelo recriado com `ollama create`, Modelfile em `deploy/servidor-ia/Modelfile.qwen3.8-27b-128k`; digest `aaee06c39dcf` → `40e90b71222a`; o original ficou como tag local `qwen3.8:27b-orig`): 66/66 camadas na GPU e ~52 tok/s com prompt curto (sem `num_gpu` o Ollama punha 61/66 camadas e 23 tok/s; 112k automático: 63/66 a 28,8 tok/s); VRAM por GPU ~7183/5519/5787/7717 MiB de 8192 (folga ~470 MiB na GPU 3); com contexto cheio a geração cai (~22 tok/s com 65k de prompt, é atenção, independe das camadas). Histórico: 96k de 2026-11-05 12:25 a 2026-11-08 (66/66 camadas, ~21,3 GB junto do nomic; a 96k a geração ficava ~26 tok/s) e 64k antes (~19,6 GB + nomic ≈ 24 GB); medido em 2026-11-05 sem `num_gpu` fixo: 104k deixava 1 camada na CPU, 128k caía para 15 tok/s, 256k não cabe (41/66 camadas e 4,8 tok/s). Nome virtual de raciocínio:
  `qwen3.8:27b-think`. O nome `qwen3-ia` deixa de existir. Antes: `qwen3-ia` = alias do `qwen3.5:9b`
  desde 2026-10-29 14:00 (decisão do owner na Fase 8, D8-3: multiagente; 9B, Q4_K_M, 100% GPU, 13 GB a 64k)
  e, antes dele, o MoE `qwen3-coder:30b-a3b`, removido do servidor.
  - **Raciocina por padrão** (`thinking default true`; não dá para desligar no Modelfile). O
    mcpollama manda `think:false` (8.8); o `/v1` só desliga com `reasoning_effort: "none"`.
    Regra de uso do `qwen3.8:27b`: contas e contagens, pedir passo a passo ou ligar `think` (bake-off
    2026-11-04/05: conta direta 0/15 sem `think` e 15/15 com `think`, ~2 s).
  - **O Ollama roda essa arquitetura com 1 slot** ("does not support parallel requests"):
    agentes simultâneos entram na fila. Medido na 8.9 (4 GPUs a 100 W): 10 agentes × 32k com 0
    erros, ~700–790 tok/s somados (~2.000 com documentos grandes), S2 80–85% e S3 100%.
  - Report: `.workspace/reports/MCPOllam2026-10-28-235002-fase8-9-carga-multiagente.report.md`.
  - Embeddings: `nomic-embed-text` (768 dimensões), residente junto.
- **Config atual (desde 2026-11-08): 4 GPUs a 240 W, clock liberado, memória +1500 MHz e núcleo +150 MHz, em 2 fontes** (o dono
  instalou uma 2ª fonte de 500 W: placa-mãe + 1 GPU nela, 3 GPUs na de 850 W; reinícios às 14:59 e 16:02:26). `nvidia-powercap.service`:
  `-pl 240` (máximo das placas; o `nvidia-smi` recusa 250), `-rgc` e os offsets aplicados por `/usr/local/bin/oc` (C com NVML, fonte em
  `deploy/servidor-ia/ferramentas-gpu/oc.c`); ventoinhas em automático. Até 2026-11-08 eram 100 W e clock travado em 210–1400 MHz
  (a causa dos reboots era a **fonte de 850 W, que não aguentava as 4 placas**; owner, 2026-10-28; não eram os risers).
  Contexto: `num_ctx 131072` e `num_gpu 66` **vêm do próprio modelo** (o gateway tira `num_ctx`/`num_gpu` do pedido do cliente);
  `OLLAMA_CONTEXT_LENGTH=98304` segue no `10-performance.conf` e só vale para modelo sem o parâmetro; `ollama-warm` não manda `num_ctx`
  (antes 98304 desde 2026-11-05 12:25; 65536/64k até então). `NUM_PARALLEL=1` e gateway `--gen-slots 1` com `--run-timeout 10m` (owner, 2026-11-04; o `qwen3.8:27b` também roda com 1 slot, a arquitetura `qwen35` não aceita pedidos paralelos), `MAX_QUEUE=32`
  (2026-10-29). Medido (RTX 3070 ×4, driver 610.57.04): clock liberado + 220/240 W deram +30% na leitura de prompt (451→587 tok/s) e
  +14 a 24% na geração (20,9→23,8..25,9 tok/s); estresse de 12 min a 240 W sem erro; burn nas 4 GPUs 130..240 W, pico somado 946 W,
  temperatura máx. 87 °C (GPU 0 chega a 90–91 °C). Memória limpa de +0 a +2100 MHz; +2400 derrubou o GSP de uma placa (GSP-CrashCat,
  precisou reiniciar), fixado +1500 (ganho real só ~+5% na geração). Núcleo limpo até +150 (~+4% na leitura); +200 falhou 2× (Xid 13/31),
  fixado +150. **Rollback:** ver "Reverter" em `deploy/servidor-ia/README.md`. **Não fixar o contexto no código:** usar o teto configurável.
- **Comparativo controlado (2026-11-08; detalhe no `CHANGELOG.md`):** antes (100 W e clock travado) contra final (240 W, clock liberado, memória +1500, núcleo +150):
  leitura de prompt **476,9 → 674,6 tok/s (+41,5%)**, geração com prompt curto **43,9 → 51,9 (+18,2%)** e com 83,5 mil tokens de contexto **19,2 → 22,4 (+16,7%)**;
  só liberar o clock e subir a 240 W já dá +34,3%, +13,4% e +9,9%; os dois overclocks somam +5% a +6%.
- **Prompt maior que o contexto é cortado pelo Ollama SEM erro (medido em 2026-11-08; corrige uma leitura errada feita no mesmo dia):** só quando o prompt
  **não cabe** no contexto (`num_ctx`) o Ollama o reduz para ~metade do contexto + 2 (log `truncating input prompt limit=49154 ... keep=4` a 96k,
  `limit=65538` a 128k, `limit=32770` a 64k), ficando só com os 4 primeiros tokens e o final. Prompt que cabe **não é cortado**: a 128k, prompts de
  83,5 mil tokens passaram inteiros (0 truncamentos, `n_ctx_slot = 131072`). O limite de 270.000 caracteres do mcpollama (`src/mcpollama-mcp/config.go:30`,
  ~82–90 mil tokens de português) cabe em 128k; a 96k ficava justo, pois o prompt mais a resposta precisam caber no contexto. Medições de 2026-11-08
  com "49 mil tokens" usavam prompts de >100 mil tokens (o gerador de teste dava ~4 tokens por palavra) truncados a 49.154; a comparação relativa valia.
- Carga a frio do `qwen3.8:27b`: ~33 s (era ~16–22 s com o `qwen3.5:9b`). Detalhes medidos antes da troca para o `qwen3.5:9b`:
  `referencias/Brief_Referencias/Servidor-Ollama-CSL/dados/validacao-empirica.md`.
- Na LAN: `https://ia.cslsolucoes.com.br:8443` (porta explícita). Pela internet: o mesmo host
  sem porta (Cloudflare Tunnel); de dentro da LAN esse caminho dá timeout (DNS split-horizon).
  O certificado é Cloudflare Origin CA e o SO não confia nele: usar `--tls-ca` com
  `%USERPROFILE%\.openclaude\certs\cloudflare-origin-ca.pem`, somado ao `x509.SystemCertPool()`
  (sem substituir o pool do SO).
- Auth: `Authorization: Bearer`. Respostas: `200` com token válido, `401` sem token, `403` em endpoint bloqueado.
- Guia completo de operação (SSH, GPUs, nginx, checklist):
  `D:\Users\claiton.linhares\.ssh\.workspace\Backup\ia\CONEXAO-IA.md`.
- O nível `local` atual (`%USERPROFILE%\.claude\scripts\ia-local.ps1`, OpenClaude headless,
  config em `%USERPROFILE%\.openclaude\csl-ollama.env`) é o que este servidor substitui por uma
  tool MCP. Desde 2026-10-26 ele usa o mesmo modelo do servidor (decisão do owner: **só modelos
  otimizados para o hardware**: `qwen3.8:27b` para geração, antes `qwen3-ia`, e `nomic-embed-text` para embeddings).
  Desde a fila (2026-10-30), o `ia-local` (`/v1`) chega **sem raciocínio** por padrão; com
  `OPENAI_MODEL=qwen3.8:27b-think`, raciocina. Em teste ao vivo, **uma chamada de cada vez**, salvo nos testes de carga autorizados.
- **Fase 9 (fila + `/monitor`), CONCLUÍDA em 2026-10-30:** código em `src/gateway/` (`queue`, `proxy`,
  `store`, `monitor`, `gpu`, `cpu`, `models`, `pool`) e `src/cmd/mcpollama-gateway/`. **Versão em produção desde 2026-11-05: gateway `0.13.4-0973774` (desde 2026-11-08 18:53: GPUs e CPU/RAM no topo, "Em execução" 2 linhas, "Fila de espera" 5, "Concluídos nos últimos N min" 5, coluna Rótulo; a `0.13.3-7db4ffa` ficou de 05/11 21:00 a 08/11 18:53, com 5 e 10 linhas; a `0.13.2-bb51ed6` de 05/11 12:02 a 21:00; `--max-wait 30m`) e mcpollama `0.10.1-bb51ed6`; o mcpollama passou a `0.10.2-09e2936` em 2026-11-05 (`--max-prompt-chars` 270000; sessões reiniciam para carregar).** **Em 2026-11-07 16:04 o mcpollama passou a `0.10.3-b1faec3` (Windows, em `D:\MCP`; argumento `seed` em `generate` e `chat`; tag `mcpollama-v0.10.3` em `b1faec3`, `master` enviado ao remoto em 2026-11-07; o ramo `feat/seed-generate-chat` está integrado ao `master`; binário Linux em `D:\MCP\mcpollama-mcp` atualizado para 0.10.3 às 20:07).** Antes (2026-11-01 a 2026-11-04):
  gateway `0.12.6-a155513` (com o pool de backends; desde 2026-11-01; fila 64 por cliente/IP e 128 no total,
  nginx 80 conexões por IP e burst 100). **Incidente 2026-11-01 (0.12.5):** o `/monitor/api/state` travou por um impasse no
  `database/sql`, porque o `store.Stats` usava o ctx da aba sob o mutex do monitor; os pedidos se acumularam até o `limit_conn 80` e a
  estação passou a receber 429. A 0.12.6 lê o banco com ctx próprio, em cache de segundo plano, e tem o teste de regressão
  `TestStateSurvivesHungDatabaseRead`. Caminho: nginx :8443 → `mcpollama-gateway`
  127.0.0.1:11500 → Ollama **só em 127.0.0.1:11434**.
  Monitor em `https://ia.cslsolucoes.com.br:8443/monitor`, **só na LAN**. Pelo túnel do Cloudflare (`::1` +
  `CF-Connecting-IP`), a resposta é 403. Leitura livre; as ações exigem o usuário `admin`. Mostra:
  - fila e execução;
  - GPUs (W / limite);
  - CPU/RAM por thread e núcleo;
  - modelos carregados e disponíveis;
  - quadro Backends (pool), histórico, eventos e auditoria.

  A atualização é a cada 1 s, e o SQLite grava a cada 5 s. Aceite 9.7: ordem por prioridade e ações do admin
  (promover, despromover, remover, cancelar) provadas, com auditoria e SQLite.
  **Fase 10 (2026-10-30, 10.1 a 10.8 concluídas; plano congelado):**
  - faixa CPU **descartada** (medida: saldo ~0);
  - **log de jobs em produção (10.L)**: grava **prompt e resposta completos** em
    `content.db` (0600, 7 dias; texto só para o admin) e um extrato das GPUs a 1 s por job;
  - **pool de backends (10.4), revisão adversarial (10.5), implantação (10.6), aceite em instância de teste
    (10.7, todos PASS) e correções pós-aceite concluídos**: o gateway `0.12.1-c4031f7` (tag `gateway-v0.12.1`) entrou
    em produção com o pool (hoje `0.12.6`), que tem um único backend, o `gpu-local` (sem `--backends`). O ramo `wip/fase10-4-pool`
    foi removido (merge `736c205`; o commit `d38fb61` está só na tag local `archive/wip-fase10-4-pool`). O
    secundário planejado é um PC com 4× RTX 2060, sem data (10.S);
  - **fallback do mcpollama** (`--ollama-url-fallback`, `--fallback-api-key`, `--fallback-tls-ca`): vai no binário
    **`0.9.0-c4031f7`** (tag `mcpollama-v0.9.0`), **desligado por padrão**; binário em `D:\MCP` até 2026-11-05 (hoje `0.10.2-09e2936`; antes `0.10.1-bb51ed6`):
    **`0.9.2-f367b35`** (tag `mcpollama-v0.9.2`, sessões reiniciadas 2026-11-01 00:11; rótulo padrão `<máquina>/<usuário>`
    + `X-Mcpollama-Station`);
  - **Fase 11 (jobs assíncronos, lotes e registro integral): descongelada em 2026-11-05 20:22** por ordem do owner (estava congelada desde
    2026-10-30 23:50); plano refeito, com 51 questões para o owner e a aprovação 11.0 pendente; só o spike 11.1 foi feito, nenhum
    código (`.workspace/plans/MCPOllam2026-10-30-224500-fase11-websocket-jobs-assincronos.plan.md`);
  - **Fase 12 (registro dos erros do modelo → base de treino), em planejamento** desde 2026-11-01, aguardando os ajustes do
    owner: `.workspace/plans/MCPOllam2026-11-01-213500-fase12-erros-treino.plan.md`; instruções para o Claude relatar erros em
    `docs/RELATAR-ERROS-IA.md`. Elas valem quando a tool `reportar_erro` existir;
  - clock das GPUs travado em 210–1400 MHz desde 2026-10-30, por causa da fonte.
  - Plano (congelado, com as pendências ao descongelar): `.workspace/plans/congelados/MCPOllam2026-10-30-144800-fase10-faixa-cpu-pool.plan.md`; relatório final: `.workspace/reports/MCPOllam2026-10-30-205000-fase10-final.report.md`. Políticas: raciocínio desligado por padrão (nome `qwen3.8:27b-think` ou `think` liga),
  e `keep_alive`/`num_ctx`/`num_gpu` do cliente são ignorados. Instalador, scripts e configs do nginx/unit:
  `deploy/gateway/` (`Instalar-Gateway.ps1`); manual de operação: `docs/MANUAL-GATEWAY.md`; guia de instalação do
  zero: `docs/INSTALACAO.md`. Plano da Fase 9:
  `.workspace/plans/concluidos/MCPOllam2026-10-28-223938-fase9-fila-monitor.plan.md`. Mudanças em
  `src/gateway/` exigem rodar de novo os testes de ataque de
  `.workspace/reports/MCPOllam2026-10-28-235633-revisao-adversarial-fase9.testes/` e, para o pool, os de
  `.workspace/reports/MCPOllam2026-10-30-190200-revisao-adversarial-10-5-pool.testes/`.

---

## Segredos e `referencias/`

- O token do Ollama é usado **pelo caminho do arquivo**, nunca pelo conteúdo. Não colocar em
  código, testes, logs, chat ou commits. `.mcp.json` com segredo fica fora do git.
- `referencias/` é material de terceiros e de outros projetos. Contém credenciais reais
  (ex.: `referencias/MCPVMWare/.mcp.json`). **Somente leitura**, nunca commitar, e não copiar
  configs dali. O `.gitignore` usa `referencias/*` + `!referencias/Brief_Referencias/`:
  **só o brief** (síntese própria) é versionado e editável. Antes de gravar no brief, rodar a
  varredura de segredos do plano do brief (meta: 0 ocorrências).
- Muitas conexões SSH seguidas ao 10.100.2.2 podem acionar o fail2ban e banir a estação admin.

---

## Referências (consultar antes de decidir)

Ordem de consulta: **brief → referências locais → web**. O brief é a síntese rastreável
(`caminho:linha`) e evita reler código de terceiros.

### Brief e planos (deste projeto)

| Artefato | Conteúdo |
| --- | --- |
| `referencias/Brief_Referencias/` | brief detalhado de todas as referências: uma pasta por referência (10 Arquitetura · 20 Tools · 30 Config/Segurança · 40 Código · 50 Testes/Build · 80 Lições), `60-Requisitos` (`MCPO-REQ-<AREA>-nnn`), `61-Matriz_Cobertura`, `Comparativo`, `70-Revisao` e a validação empírica do servidor |
| `.workspace/plans/concluidos/MCPOllam*-brief-referencias.plan.md` | plano do brief (ondas B0–B7, estado, changelog) |
| `.workspace/plans/MCPOllam*-mcpollama-implementacao.plan.md` | plano de implementação (Fases 0–6, pendências P-n) |
| `E:\GestorERP\.workspace\referencias\` | **molde** de método do brief (ex.: `Financeiro-ESoft/00-CONVENCOES.md`, `70-Revisao.md`) |

### Referências locais (`referencias/`, somente leitura)

| Pasta | Tamanho | O que aproveitar |
| --- | --- | --- |
| `ollama-mcp-go/` | 4 arquivos Go, 1,4 mil linhas | implementação mínima de MCP para Ollama: `generate`/`chat`/`embed`/`list_models`, streaming interno com trace em arquivo, negociação de `protocolVersion`, testes `httptest` |
| `MCPVMWare/src/` | 23 arquivos de núcleo + 134 `generated_*` | **molde CSL**: layout `src/`, `mcp/types.go` escrito à mão, flags→env, `--tools-verbosity compact`, `--profile`, gate `--allow-destructive` + `confirm`, audit log, gerador `src/gen` → `TOOLS.md`, `tools/Build-Release.ps1` |
| `MCPNas/truenas-mcp/` | 116 arquivos Go, 109 mil linhas | **molde CSL**: `--tls-ca`/`--insecure`, `proxy/` stdio↔HTTP, `tasks/` (jobs assíncronos + poller) |
| `MCPVMWare/.wolf/`, `MCPNas/truenas-mcp/.wolf/` | `cerebrum.md`, `buglog.json` | **lições aprendidas e bugs já resolvidos** nos dois projetos (+ `.workspace/plans|reports`) |
| `04-what-is-mcp/` | 1 arquivo Go, 47 linhas | exemplo didático de servidor MCP em Go (série ollama-tlms-golang) |

### Web (detalhe e data da coleta no README §5)

1. dxeo Ollama MCP (Go; modelo de raciocínio e de embeddings separados): <https://lobehub.com/mcp/dxeo-ollama-mcp>
2. Diretório MCP.so: <https://mcp.so/servers>
3. NightTrek/Ollama-mcp (deu 403 em 2026-10-23): <https://mcpservers.org/pt-BR/servers/NightTrek/Ollama-mcp>
4. Ollama vs LocalAI (API compatível com OpenAI, TLS + proxy de token): <https://contabo.com/blog/ollama-vs-localai-best-self-hosted-openai-compatible-llm-server/>
5. MCP com Ollama via Dolphin MCP (o Dolphin é o cliente MCP; o Ollama é só o provedor do modelo, conforme o brief `Web/W5`): <https://apidog.com/pt/blog/mcp-ollama/>
6. KTCrisis: `ollama-mcp-go` e `flux7-*` (mesh, supervisor, memória): <https://github.com/KTCrisis>
7. ollama-tlms-golang (Ollama + modelos pequenos + Go; "make your MCP server"): <https://github.com/ollama-tlms-golang>

### Infraestrutura

- Servidor Ollama: `D:\Users\claiton.linhares\.ssh\.workspace\Backup\ia\CONEXAO-IA.md`.
- Nível `local` atual: `%USERPROFILE%\.claude\scripts\ia-local.ps1`, com config em
  `%USERPROFILE%\.openclaude\csl-ollama.env` e a CA em `certs\cloudflare-origin-ca.pem`.
  Ler os segredos só pelo caminho, nunca imprimir.

---

## Pack `.cursor/` (SSOT dos espelhos)

**`.cursor/` é a única fonte canônica.** Nunca editar diretamente `.claude/`, `.vscode/`,
`.continue/` ou `.opencode/`: são espelhos via symlinks de `bootstrap-mirror-symlinks.ps1`.
Exceção: arquivos próprios de cada espelho, como `.claude/settings.json`, `.vscode/tasks.json`
e um futuro `.vscode/mcp.json`. Planos e reports do projeto vão em `.workspace/`
(rule `workspace-plans-persist`). A maioria das skills e agents do pack é Delphi/FPC; para Go/MCP
valem as genéricas de quality/governance e `mcp-server-dev:build-mcp-server`.

### Áreas protegidas (plan mode obrigatório)

Antes de criar, mover, renomear, fundir ou eliminar arquivos em `Documentation/`,
`.cursor/skills/`, `.cursor/Templates/`, `.cursor/agents/` ou `.cursor/rules/` (todas
recursivas), **apresentar um plano completo e aguardar aprovação explícita**, mesmo que o
usuário diga "execute". O plano deve ter: resumo, inventário, antes/depois, dependências e
backup. Template em `.cursor/plans/documentation-migration-plan_V1.0.plan.md`.

Exceções:
- typo isolado quando o usuário fornece o texto exato;
- conteúdo exato fornecido pelo usuário;
- scaffold via skill com fluxo próprio de confirmação.

## Pack de skills (`.cursor/skills`, espelhado em `.claude/skills`)

- As skills do pack **podem não aparecer** na lista de skills da sessão do Claude Code (visto em 26/11/2026).
  Antes de criar ou alterar documentação, scripts, planos ou reports, **procurar no pack** a skill que cobre a
  tarefa (`Grep` pelo assunto em `.cursor/skills/*/SKILL.md`) e seguir o método dela; só improvisar se nenhuma cobrir.
- `.claude/` tem só `settings.json` e `settings.local.json` como arquivos reais; o resto são links para `../.cursor/*`,
  recriados pela tarefa "Mirror Bootstrap: Auto Start" do `.vscode/tasks.json` quando o Cursor abre a pasta
  (ou à mão: `python .cursor/scripts/bootstrap_autostart_mirrors.py`). Se `.claude/skills` estiver vazio, é isso que falta.
- Se uma skill ou rule citada abaixo não existir neste `.cursor/`, consultar a fonte do pack:
  `E:\Dropbox\Claiton Linhares\CSL\SkillsORM\.cursor\`.
- Mapa das que confundem:

| Tarefa | Onde está o método |
|---|---|
| Changelog **dentro de cada arquivo** alterado | skill `documentation-general_rules`, seção "Changelog em ficheiros .md (portátil)": no fim do arquivo, `---` + `**Changelog (este arquivo):**` + `- X.Y.Z (DD/MM/AAAA): descrição.`, mais nova primeiro |
| Changelog **central** da documentação | skill `documentation-versioning-changelog` → `Documentation/Versionamento/CHANGELOG.md` |
| Versão dentro do arquivo em `Documentation/**` | rule `documentation-file-versioning` (`FileVersion` ou `**Versão**`, SemVer) |
| Planos e reports | rule `workspace-plans-persist` → `.workspace/plans/*.plan.md` e `.workspace/reports/*.report.md` |

---

**Changelog (este arquivo):**
- 1.1.0 (26/11/2026): Seção "Pack de skills" acrescentada (versões anteriores sem registro neste arquivo).
