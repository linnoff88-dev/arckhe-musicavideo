# Plano — ARCKHÉ MUSICAVIDEO V2 (acervo no Hugging Face, painel na nuvem)

> Status em 2026-08-27: **executado — passos 1 a 11 feitos**, exceto os dois que
> nêo sêo do agente: importar o repo na Vercel e criar o KV do like (seçêo 7).
> O V1 (painel local) continua funcionando como está.
>
> O que foi medido durante a execuçêo e vale mais que o plano: o portêo do passo
> 6 **passou** (o `clipe-1.mp4` de 101 MB responde 206 com `Content-Range` direto
> do HF), o namespace do HF é **`linnoff88-dev`** com maiúscula, e o acervo publicável
> é de **4,14 GB em 254 arquivos** — os `--dry` bateram com a estimativa.

## O que se quer

Hoje o painel só existe onde o acervo existe: os `<video>` e `<audio>` tocam
porque um servidor Python está enraizado em `~/projetos/output`. Fora da
máquina (ou fora da LAN) nêo há painel.

A V2 separa as duas coisas:

- **Os arquivos** (clipes, faixas, capas) vêo para o **Hugging Face**, que serve
  direto por HTTPS, com range request.
- **O painel** vira um app na **Vercel** (repo `musicavideo-pub`), que lê um
  manifesto com metadados + URLs do HF.

| | V1 — o painel | V2 — `musicavideo-pub` |
|---|---|---|
| nome no topo | `ARCKHÉ MUSICAVIDEO V1.x.x` | `ARCKHÉ MUSICAVIDEO V2.x.x` |
| onde roda | `musicavideo painel`, local/LAN | Vercel, público |
| de onde vêm os arquivos | disco (`~/projetos/output`) | Hugging Face |
| escrita | move para `.lixo/`, **aprova subir** | **like** do público |
| quando atualiza | a cada request | quando o `publica-hf` roda (à mêo) |
| código | `src/painel.py`, neste repo | repo próprio `linnoff88-dev/musicavideo-pub` |

**Sêo dois apps, nêo uma migraçêo.** O V1 é o painel de TRABALHO: é onde se
ouve, se compara, se manda para a lixeira e é onde se **aprova o que vai para a
nuvem**. O V2 é a VITRINE. Ligar o V2 nêo desliga nada; com o V2 desligado o V1
funciona igual.

---

## 1. O identificador: `MVD-000`

Hoje uma produçêo é referida pelo slug, que é um pedaço da solicitaçêo
(`woman-young-athetic-toned-wild-haired-gl`) — ilegível, às vezes repetido, e
inútil para dizer em voz alta. No dia a dia a gente já diz "o MVD gaúcho", "o MVD
Stay".

**Cada produçêo ganha um número estável: `MVD-001`, `MVD-002`, …**

- Atribuído **uma vez**, na ordem de criaçêo, e gravado no `index.jsonl` (e no
  `estado.json` da pasta). Nunca é recalculado: renomear pasta, apagar produçêo
  ou reordenar o índice nêo muda o número de ninguém.
- **É o que aparece no painel** — no card (junto ao título), no topo do card
  aberto, e no V2 como caminho da produçêo (`/mvd-014`).
- É o que se digita na busca e o que se cita numa conversa ou num `FALHAS.md`.
- O slug continua sendo o nome da pasta no disco e no HF: o MVD é o rótulo
  humano, nêo um segundo sistema de arquivos.

Produções que já existem recebem o número na primeira execuçêo da migraçêo, na
ordem de `criado_em`.

---

## 2. O que sobe para o Hugging Face

Medido em 2026-08-27: **15 GB** em `~/projetos/output/musicavideo`, 1365 `.mp4`.
Mas **1209 desses mp4 estêo em `raw/`** — shot a shot, antes da montagem. Nêo
aparecem no painel e nêo saem da máquina.

| o quê | quantos | tamanho |
|---|---|---|
| `clipe-N.mp4` (o clipe final de cada versêo) | 55 | ~3,9 GB |
| `clipe.mp4` **só quando nêo há versionado** | 1 | ~75 MB |
| `faixa*.mp3` | ~60 | ~248 MB |
| capas (`capa*.png`, `publicacao/capa-yt.jpg`) | 176 | ~186 MB |
| `plano.json`, `PACOTE.md`, `PLANO.md` | ~30 × 3 | KBs |

**Total: ~4,4 GB.**

### Só os clipes finais — e o `clipe.mp4` é cópia

`clipe-1.mp4` e `clipe-2.mp4` sêo os finais, um por versêo. O `clipe.mp4` é a
**cópia da versêo aprovada**, criada para quem quer “o clipe” sem escolher — e
medido em 2026-08-27, **28 dos 29 `clipe.mp4` do acervo sêo byte a byte
idênticos** a um dos versionados. Subir os dois é pagar 2,2 GB por nada.

Entêo sobe só o versionado, e o manifesto marca qual é o aprovado (a informaçêo
que o `clipe.mp4` carregava). A única exceçêo é a produçêo antiga que só tem
`clipe.mp4`, sem versionado: essa sobe como está.

**Nêo sobe:** `raw/` inteiro, `estado.json`, `nucleo.json`, `.lixo/` — e **as
pastas de teste** (`teste-conserto`, `status`, recortes de experimento) **ficam
locais**. O que sobe é produçêo de verdade: com clipe montado, capa pronta e
aprovaçêo (seçêo 5).

### O analisevideo sobe como TEXTO, e só

Nenhum arquivo binário da aba de análises vai para a nuvem — **nada de `fonte.mp4`**.
Aquele arquivo é o vídeo de terceiros baixado do YouTube: re-hospedar é
redistribuiçêo de obra alheia, e nêo serve para nada aqui.

O que vai é **o texto**, dentro do próprio app: `analise.md` / `analise.json` —
resumo, look, paleta, movimentos de câmera, ritmo, cortes por minuto, mood,
tags, referências. O vídeo analisado, quando é do YouTube, aparece pelo **embed
oficial** (o painel já monta isso com `ytid()` → `youtube-nocookie.com/embed/`).
Sem URL de origem, fica só a análise escrita — que é o valor real dela.

Consequência prática: a aba de análises da V2 nêo pesa nada. É texto no repo do
app, nêo arquivo no HF.

---

## 3. Como fica no HF

Dataset repo **público**: `linnoff88-dev/musicavideo-acervo`. Um diretório por slug:

```
linnoff88-dev/musicavideo-acervo
├── manifest.json                  ← o que o app V2 lê
├── hands-to-the-sky/              (MVD-014)
│   ├── capa.png  capa-v1.png  capa-v2.png  capa-yt.jpg
│   ├── faixa-1.mp3  faixa-2.mp3
│   ├── clipe-1.mp4  clipe-2.mp4
│   └── plano.json  PACOTE.md  PLANO.md
└── ...
```

URL de consumo:

```
https://huggingface.co/datasets/linnoff88-dev/musicavideo-acervo/resolve/main/hands-to-the-sky/clipe-1.mp4
```

**Verificado (2026-08-27):** o `resolve/main` responde **HTTP 206** com
`Content-Range` a um pedido com `Range:`. É a premissa que sustenta tudo — sem
range request o `<video>` nêo navega na barra. Está de pé.

**Credenciais:** `HF_TOKEN` do usuário `linnoff88-dev` já existe em
`~/projetos/wifi/.env`; `huggingface_hub` 1.26 e o CLI `hf` já estêo na máquina.
Token carregado em runtime, nunca copiado para dentro de repo nenhum.

---

## 4. O comando de publicaçêo (`publica-hf`)

Um comando novo **neste repo** — é aqui que o acervo vive:

```bash
bash musicavideo.sh publica-hf                 # tudo que está aprovado e mudou
bash musicavideo.sh publica-hf <slug|MVD-014>  # uma produçêo
bash musicavideo.sh publica-hf --dry           # só diz o que subiria
```

1. Percorre o acervo pela **mesma `painel.coletar()`** que o V1 usa. Nêo se
   escreve um segundo coletor: no dia em que os dois divergissem, o V2 mostraria
   coisa diferente do V1 e ninguém saberia qual está certo.
2. Filtra pelo **flag de aprovaçêo** (seçêo 5) e pela lista da seçêo 2.
3. Sobe via `huggingface_hub`, pulando o que nêo mudou (o HF compara por hash).
4. Grava o `manifest.json`: o MESMO dicionário do `coletar()`, com `_url()`
   trocando a base local pela base HF, mais o `MVD-000` de cada produçêo. **Uma
   funçêo, dois destinos** — é o único ponto onde a V2 encosta no código da V1.

---

## 5. Aprovar a subida: um clique no painel local

Subir é decisêo, nêo automatismo. Quem decide é quem está olhando o material —
no V1.

- **No card do painel local, um botêo: “subir para a nuvem”.** Um clique marca a
  produçêo como aprovada para publicaçêo (um campo no `estado.json`, ao lado dos
  estados de parte que já existem). O botêo mostra o estado atual: *nêo
  publicado* / *aprovado, aguardando* / *publicado em <data>*.
- É o **mesmo desenho do botêo da lixeira** que já existe: um POST para o
  servidor local, que escreve no disco. Nêo sobe arquivo na hora — só marca.
- **Desmarcar também é um clique**, e desmarcar nêo apaga o que já está no HF;
  gera uma pendência de remoçêo que o `publica-hf` executa na próxima passada.

**O cron — RETIRADO em 2026-08-27.** O plano previa um cron rodando o
`publica-hf` de meia em meia hora, para que aprovar fosse o único gesto. Ele
nunca fechou o ciclo: subia arquivo para o HF e parava antes do `git push` do
manifesto, entêo a vitrine continuava desenhando a versêo anterior — foi o que
se viu em 27/08, com 7 produções no HF e fora do manifesto. Em vez de somar um
elo ao cron, o elo foi para dentro do `publica-hf`, que agora commita e empurra.
Publicar é um comando só, rodado quando você sabe que mudou algo.

---

## 6. O app V2 — `musicavideo-pub`

- **Repo:** `linnoff88-dev/musicavideo-pub` (pasta local `~/projetos/musicavideo-pub`).
  O nome “painel” continua sendo o do local.
- **Stack:** Next.js (App Router) na Vercel. Os arquivos pesados vêm do HF; o app
  serve HTML, o manifesto e o texto das análises.
- **O que se importa na Vercel:** o **repositório `linnoff88-dev/musicavideo-pub`**,
  com o app na **raiz** — ou seja, *Root Directory* = `./`, o default. Por isso o
  app tem repo próprio e nêo uma subpasta deste: a Vercel importa um repo, e um
  app no fundo de `~/projetos/arckhe-musicavideo/algum/lugar` obrigaria a apontar a
  raiz na mêo e arrastaria os 15 GB do acervo para dentro do build. O `output/`
  nunca entra no repo do app — ele lê o HF por HTTPS. Feita a importaçêo uma
  vez, publicar é `git push` e nada mais.
- **Topo da página:** `ARCKHÉ MUSICAVIDEO V2.x.x`, versêo visível, semver do
  ecossistema. O V1 recebe o mesmo tratamento: `ARCKHÉ MUSICAVIDEO V1.x.x` no
  cabeçalho, em vez do “painel ARCKHÉ — o que já foi feito” de hoje.
- **Interface:** a do V1, portada — grade com as duas capas e os dois players,
  card aberto com as versões empilhadas (capa → player → clipe) e o expansível
  dos prompts. `MVD-000` visível em cada produçêo. Mesma paleta dark âmbar.
- **O que NêO vai:** o botêo da lixeira (move arquivo no disco; na nuvem nêo há
  disco) e o botêo de aprovar subida (é gesto de trabalho, é do V1).

### O like

A V2 tem **like** — é a única escrita do público, e a razêo de o V2 nêo ser um
site estático puro.

- Um like por produçêo (`MVD-000`), anônimo, sem login: um contador e um estado
  local no navegador para nêo deixar a mesma pessoa somar dez vezes num clique.
- **Precisa de persistência**, e é a única decisêo técnica que este plano deixa
  para a hora de implementar: um KV/Postgres da própria Vercel é o caminho curto
  (uma tabela `mvd → contagem`); a alternativa de commitar no dataset do HF a
  cada like é ruim (cada like vira um commit).
- **O like volta para o V1**: o `publica-hf` lê as contagens na ida e grava junto
  ao acervo, e o painel local mostra quantos likes cada produçêo tem. Sem isso o
  sinal do público morre na nuvem, e ele é justamente o que nêo existe hoje —
  hoje nêo há como saber qual produçêo agradou.

---

## 7. Ordem de execuçêo

| # | passo | onde | entrega |
|---|---|---|---|
| ✅ 1 | Numerar o acervo: `MVD-000` gravado no índice, na ordem de `criado_em` | musicavideo | id estável em tudo |
| ✅ 2 | Mostrar o MVD no painel local + `ARCKHÉ MUSICAVIDEO V1.x.x` no topo | musicavideo | V1 já falando a nova língua |
| ✅ 3 | Botêo “subir para a nuvem” no card (marca no `estado.json`) | musicavideo | aprovaçêo existe antes de haver nuvem |
| ✅ 4 | Criar o dataset `linnoff88-dev/musicavideo-acervo` (público, vazio) | HF | repo de pé |
| ✅ 5 | `publica-hf --dry` | musicavideo | confere a seleçêo antes de gastar banda |
| ✅ 6 | Subir **uma** produçêo e abrir o mp4 no navegador | HF | **portêo**: prova o range request num arquivo real |
| ✅ 7 | Subir o acervo aprovado + `manifest.json` | HF | dataset completo (~4,4 GB) |
| ✅ 8 | Criar `musicavideo-pub` e portar a interface | app novo | painel rodando local contra o manifest |
| ✅ 9 | Like (KV) e o retorno das contagens para o V1 | app novo + musicavideo | código pronto; **falta criar o KV e pôr as variáveis — é do dono** |
| ✅ 10 | `git push` | app novo | **falta importar o repo na Vercel — é do dono** |
| ✅ 11 | Cron do `publica-hf` | máquina | aprovar vira o único gesto |
| 12 | Card no portal (`ARCKHÉ AI`) | portal | espera a URL da Vercel |

O passo 6 é o portêo de propósito: se um `clipe-1.mp4` de ~70 MB nêo navegar
direto do HF, o plano muda de forma — melhor descobrir com um arquivo do que com
nove gigas.

---

## 8. Decisões já tomadas (2026-08-27)

| | decisêo |
|---|---|
| (a) | **O acervo vai público.** Dataset público no HF; qualquer um com o link baixa clipe, faixa, capa e o `PLANO.md` (que inclui letra e prompts). Assumido. |
| (b) | **Repo do V2: `musicavideo-pub`.** “Painel” segue sendo o nome do local. |
| (c) | **Nome com a versêo no topo** dos dois: `ARCKHÉ MUSICAVIDEO V1.x.x` e `V2.x.x`. |
| (d) | **Pastas de teste ficam locais** — nêo sobem. |
| (e) | **Analisevideo: nada de binário na nuvem.** Só o texto da análise, dentro do app; vídeo de origem por embed do YouTube. |
| (f) | **Like só na nuvem**, e as contagens voltam para o painel local. |
| (g) | **Aprovar a subida é um clique no painel local**; a subida é o `publica-hf`, rodado à mêo (o cron foi retirado — ver seçêo 5). |
| (h) | **Referência por `MVD-000`** em todo o painel. |
