# Como o musicavideo funciona por dentro

> Nos exemplos, `musicavideo <sub>` é abreviaçêo de `bash <repo>/musicavideo.sh <sub>`:
> nêo existe binário com esse nome no PATH.

Este documento responde cinco perguntas: **quais sêo as fases**, **onde dá pra
atuar e refazer**, **como a busca funciona**, **como o planejamento decide**, e
**como música e clipe sêo montados** — e em cima de quê.

---

## 1. As fases, e onde você entra

| # | fase | comando | gasta? | dá pra refazer? |
|---|------|---------|--------|-----------------|
| 0 | pesquisa | `plano ... --pesquisa` | nêo | sim, replanejando |
| 1 | plano | `plano "<frase>"` | **nêo** | sim, quantas vezes quiser |
| — | revisêo | `ver` / `ajusta` | nêo | é o lugar de mexer |
| — | portêo | `ok <slug> <parte>` | nêo | destrava a execuçêo |
| 2 | execuçêo | `faz <slug> [parte]` | **sim** (só a música) | sim, com `--refaz` |
| 2.2 | **revisêo do artefato** | `revisa` / `aprova` / `reprova` | nêo | sim, sempre |
| 2.4 | arte da capa | automática, ou `arte <slug>` | nêo | sim, sempre |
| 2.5 | montagem | automática, ou `monta <slug>` | nêo | sim, sempre |
| 3 | entrega | automática | nêo | — |
| 3.5 | pacote de publicaçêo | automática | nêo | sim, sempre |

**A fase onde você deve atuar é a 1.** Enquanto nada foi gerado, mexer é grátis
e ilimitado. Depois da fase 2, refazer custa (na música) ou custa tempo (no
clipe: ~3 min por shot).

Cada parte — música, capa, clipe — anda na sua própria máquina de estados:

```
planejado ──ok──▶ aprovado ──faz──▶ gerando ──▶ revisao ──aprova──▶ pronto
    ▲                │                  │           │
    │              ajusta               ▼        reprova
    └──── ajusta ────┘                erro          │
                                        └───────────┴──▶ aprovado (regera)

pronto ──ajusta --refaz──▶ planejado   (o artefato antigo vai pra raw/ com -vN)
```

**Dois portões, nêo um.** O primeiro aprova o *plano* (`ok`); o segundo aprova o
*artefato gerado* (`aprova`). Nada vira `pronto` sem você olhar — `--sem-revisao`
desliga o segundo, e o `tudo` já roda sem ele.

### O portêo de artefato

```bash
musicavideo revisa  <slug> [parte]          # o que está esperando você
musicavideo aprova  <slug> musica --faixa 2 # o Suno gera 2 faixas: escolha
musicavideo reprova <slug> clipe 4,17,23    # descarta só esses shots
musicavideo aprova  <slug> capa
```

- **Música** — as **duas** faixas da geraçêo sêo baixadas (`faixa-1.mp3`,
  `faixa-2.mp3`) e você escolhe. Reprovar as duas custa nova geraçêo.
- **Clipe** — sai uma **folha de contato** (`revisao/contato-clipe.jpg`): grade
  com um frame de cada shot, numerada. Você reprova pelos números; só esses sêo
  apagados e regerados no próximo `faz` — o resto é reaproveitado do disco.
- **Capa** — reprovar regenera (custo zero no Agnes).

### A música é o portêo-mestre

`faz <slug>` sem dizer a parte gera **só a música** e para. Capa e clipe só
entram depois que a faixa for aprovada — a duraçêo real dela é que ancora o
clipe, e ninguém quer 2 h de vídeo gerado para uma faixa que vai ser rejeitada.
Pedir uma parte explicitamente (`faz <slug> capa`) ignora a ordem: você mandou.

Tudo isso vive no `estado.json` do slug, que é a fonte de verdade. Pode parar
depois do `ok capa` e voltar três dias depois: `faz <slug>` retoma de onde parou.

---

## 2. Como refazer uma música

Depende do estado em que ela está.

**Ainda nêo gerou** (`planejado` ou `aprovado`) — é só ajustar:

```bash
musicavideo ajusta <slug> musica "mais lenta, voz masculina, refrêo mais curto"
musicavideo ok  <slug> musica
musicavideo faz <slug> musica
```

**Já gerou** (`pronto`) — precisa do `--refaz`, que é a trava contra apagar o
que você já pagou:

```bash
musicavideo ajusta <slug> musica "troca o refrêo" --refaz
musicavideo ok  <slug> musica
musicavideo faz <slug> musica      # nova geraçêo, ~US$ 0,08
```

A faixa antiga **nêo se perde**: vai pra `raw/faixa.mp3-v1`.

**Quer a mesma letra com outra interpretaçêo?** Nêo use `ajusta` — apague só a
faixa e refaça. O Suno nunca gera igual duas vezes.

**Refazer o projeto inteiro:** `plano "<frase>" <slug> --forca`. É **recusado**
se alguma parte estiver `pronto` (protege o custo já gasto) — nesse caso, use
outro slug ou vá de `--refaz` parte por parte.

Duas regras que valem sempre:

- **`ajusta` derruba a aprovaçêo.** Mexeu, tem que dar `ok` de novo.
- **As partes sêo independentes.** Refazer a música nêo toca capa nem clipe.

---

## 3. A busca e o acervo

Tudo vive em `~/projetos/output/arckhe-musicavideo/index.jsonl` — **uma linha por
música**, reescrita a cada mudança de estado (nunca fica defasada).

```bash
musicavideo lista 10        # as 10 últimas
musicavideo busca "rock"    # case-insensitive
```

A busca casa em **slug, título, solicitaçêo original, gênero e tags** (as tags
hoje vêm do `mood` do plano). **Nêo** procura dentro da letra — limitaçêo
conhecida.

Cada linha guarda: slug, título, data, a frase que você pediu, estilo de
referência, gênero/BPM/tom, os motores usados, o estado das três partes e o
custo gasto.

O detalhe que importa: **esse índice também alimenta o planejador.** Ao
planejar, ele recebe as últimas 5 músicas mais as que casam com palavras da sua
solicitaçêo. O sistema fica mais informado sobre o seu gosto a cada uso.

Se o índice quebrar, `musicavideo reindex` reconstrói a partir das pastas.

---

## 4. Como o planejamento funciona

O Fable recebe um pacote e devolve **um JSON só**, com as três partes decididas
juntas — é isso que faz música, capa e clipe conversarem.

O que entra no pacote:

1. **Sua solicitaçêo**, verbatim
2. **`data/estilos.json`** — estilos medidos das análises do Gemini: BPM, tom,
   instrumentaçêo, caracterizaçêo de voz e prompts de Suno prontos (curto e longo)
3. **`data/templates-capa.json`** — 4 composições: tipografia dominante, retrato
   centralizado, paisagem simbólica, minimal abstrato
4. **`data/templates-clipe.json`** — 4 decupagens: performance, narrativo,
   lyric-video, abstrato/loop
5. **Seu acervo** (do `index.jsonl`)
6. **Referências visuais medidas** — as análises do `analisevideo` que casam com a
   música: paleta em hex, look, movimentos de câmera, cortes por minuto, BPM e os
   movimentos notáveis com timecode. Vêm de vídeos reais que você mandou analisar
   (`~/projetos/output/analisevideo/`), e o planejador é instruído a copiar a
   **linguagem** visual, nêo o conteúdo. Sem banco, o bloco simplesmente nêo entra.
7. **`pesquisa.md`**, se você usou `--pesquisa`
8. **As regras:** prompts de provedor em inglês, o clipe cobre a música inteira,
   schema fechado

Antes de responder, o planejador faz um passe de autocrítica (coerência
letra ↔ estrutura ↔ decupagem, prompts completos, params válidos).

### O que o código NêO confia ao modelo

Impõe por cima, sempre: slug, data, solicitaçêo, motores (e o `--motor`), e o
status da letra. Se você mandou `--letra-final`, a letra é copiada byte a byte
e nem o `ajusta` consegue alterá-la.

### Validaçêo, com 1 retry automático

- schema fechado — campo a mais é erro
- prompts de provedor sem acento (a Agnes bloqueia português)
- `params` existentes no `models.json` do motor
- motor existente no registry
- **cobertura do clipe ≥ 90% da duraçêo da música**

Deu erro, o plano volta pro Fable com a lista de erros. Falhou de novo, para e
mostra o motivo — nêo grava plano inválido.

---

## 5. Como a música é montada

O plano decide **três coisas separadas**, que viram três campos do Suno:

| campo do plano | vai pra | exemplo |
|---|---|---|
| `musica.estilo.prompt_estilo` (EN, ≤1000 chars) | campo **Style** | *"Female anthem rock, 120 BPM, E minor. Powerful female lead, restrained almost spoken in the verses, exploding into belting with grit on the choruses..."* |
| `musica.letra.texto` (PT, com `[Intro]`, `[Refrêo]`) | campo **Prompt** | a letra inteira, marcada por seçêo |
| `musica.params` | flags | duraçêo, instrumental ou nêo |

O adapter manda `POST /generate` no Kie com `customMode: true`, grava o
`taskId` **antes de qualquer outra coisa** (o dinheiro sai nesse instante) e
entra em polling. Uma geraçêo traz 2 faixas; ele baixa a primeira que tenha
áudio de verdade.

**Em cima de quê:** o `estilo` e a `estrutura` saem do `estilos.json` — nêo sêo
invençêo livre. A letra é escrita **para** aquela estrutura, e a estrutura guia
a decupagem do clipe.

---

## 6. Como o clipe é montado

Quatro etapas.

**1. Decupagem (no plano).** O Fable pega a `estrutura` da música, a **letra** e
um dos 4 templates, e escreve N shots de 5 s cobrindo a faixa inteira. Cada shot
tem seçêo, câmera, descriçêo em português e **prompt próprio em inglês**. Num
clipe de 3 minutos isso dá ~37 shots — com mais peso nos refrões.

**2. Geraçêo (Agnes).** Um POST por shot, throttle de 12 s (limite real de 5
req/min). `num_frames` segue a regra 8n+1, teto 441 (5 s = 121 frames). Shot já
baixado é **reaproveitado** numa retomada.

Quando o filtro de conteúdo barra um shot, a **cascata** entra — porque suprimir
encurta o clipe e desloca tudo o que vem depois:

| # | tentativa | de onde vem |
|---|-----------|-------------|
| 1 | `prompt` | o que você aprovou |
| 2 | `prompt_alt` | o plano B, também aprovado por você na fase 1 |
| 3 | reescrita na hora | o Fable reescreve aquele shot pelo lado seguro |
| 4 | vizinho da mesma seçêo | espelhado por ffmpeg — perde variedade, **mantém a duraçêo** |
| 5 | buraco registrado | só se tudo falhar; aparece no estado, no PACOTE.md e na tela |

O `prompt_alt` conta **a mesma cena pelo lado seguro**: sem rostos em close, sem
violência, sem marcas, sem texto legível — objeto, ambiente, silhueta, luz. Ele
cumpre o mesmo papel narrativo, no mesmo instante da música. Você lê e ajusta
esse plano B na fase 1, junto com o resto.

**A duraçêo total é sagrada:** é ela que ancora imagem e música. Variedade é
negociável; sincronia nêo.

**2.5 Reajuste pela faixa real.** O plano é escrito antes de a música existir, e
chuta a duraçêo. Quando a faixa aprovada difere em mais de um shot (5 s), o
planejador **refaz a decupagem para a duraçêo real** — antes de gerar vídeo, que
é o passo caro. Sem isso, uma faixa 30 s mais longa faria o refrêo final da
decupagem cair fora do refrêo final da música.

**3. Concatenaçêo.** `ffmpeg concat -c copy`, sem reencode — todos os shots saem
1280×704.

**4. Montagem.** Troca o áudio ambiente dos shots pela `faixa.mp3`, com
fade-out. Se o vídeo ficar mais curto que a música, `--completo` repete o vídeo
em loop; o certo é a decupagem cobrir tudo — e a validaçêo agora obriga isso.

**Em cima de quê:** a base é **a letra e a estrutura da música**, nêo imagem
bonita solta — mais as referências visuais medidas do `analisevideo`, que dêo
paleta, movimento de câmera e ritmo de corte que funcionaram em vídeos reais. O shot da virada cai onde entra o primeiro refrêo; o último fecha
no outro. A sincronia é declarada no plano — por exemplo: *"1 shot por seçêo;
virada no primeiro refrêo; cortes no beat a 120 BPM"*.

---

## 7. Resumo de uma linha

**Planejar é barato, executar é caro.** Por isso o plano é o produto: ele decide
música, capa e clipe juntos, olhando um banco de estilos medido de material
real — e você aprova parte por parte antes de qualquer centavo sair.

---

## 8. Ideias anotadas (nêo implementadas)

- **Banco de referências público.** Hoje `data/estilos.json` mora no repo e as
  análises visuais moram só no disco local (`~/projetos/output/analisevideo/`).
  A ideia é publicá-las como repositório versionado ou base de dados consultável,
  para que outras máquinas e outros projetos usem sem reanalisar tudo do zero.
  `src/referencias.py` já isola a leitura num único ponto (`_banco()` /
  `_ler_index()`), entêo trocar a fonte nêo toca o planejador. Ao publicar,
  revisar o que vai junto: só a análise derivada, nunca mídia de terceiros.
- **Busca dentro da letra** — hoje `busca` cobre slug, título, solicitaçêo,
  gênero e tags, mas nêo o texto da letra.
- **Tags próprias no índice** — hoje as tags sêo o `mood` do plano.
