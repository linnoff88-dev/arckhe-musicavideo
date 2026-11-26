ï»¿# ê°Å¸Å½Â¬ musicavideo

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

VocêÂª manda **uma frase**. Sai **mêÂºsica + capa + clipe** ê¢â¬â em fases, aprovando
cada parte, e sem gastar nada atêÂ© vocêÂª mandar gastar.

```bash
bash musicavideo.sh plano "mêÂºsica de virada, rock feminino, sobre quem constrêÂ³i em silêÂªncio e agora cobra"
```

Melhorias pedidas e ainda nêÂ£o feitas: [`docs/MELHORIAS.md`](docs/MELHORIAS.md).

## ê°Å¸ââ DocumentaêÂ§êÂ£o

| | |
|---|---|
| **Guia de uso** (landing + passo a passo) | https://linnoff88-dev.github.io/arckhe-/guia/ |
| **As fases, passo a passo** | [docs/FASES.md](docs/FASES.md) |
| **Refazer: mudar o que jêÂ¡ foi feito** (todos os comandos e flags) | [docs/REFAZER.md](docs/REFAZER.md) |
| **Como funciona por dentro** | [docs/COMO-FUNCIONA.md](docs/COMO-FUNCIONA.md) |
| **Lip Sync com Kling (testes, como continuar)** | [docs/LIPSYNC-KLING.md](docs/LIPSYNC-KLING.md) |
| **Interface pro bot / skill** | [SKILL.md](SKILL.md) |

---

## Por que existe

Pedir "faz uma mêÂºsica sobre X" para um agente genêÂ©rico entrega uma faixa
qualquer, uma capa que nêÂ£o conversa com ela e nenhum clipe. Os trêÂªs saem
desconexos porque nunca houve um plano comum.

Aqui **o plano êÂ© o produto**: um `plano.json` de esquema fechado onde a estrutura
da mêÂºsica, o conceito da capa e a decupagem do clipe sêÂ£o decididos **juntos**,
olhando dois bancos medidos de material real ê¢â¬â estilos musicais (BPM, tom,
instrumentaêÂ§êÂ£o, voz) e referêÂªncias visuais vindas do
[analisevideo](https://github.com/linnoff88-dev/analisevideo) (paleta em hex, cêÂ¢mera,
cortes por minuto). A execuêÂ§êÂ£o êÂ© sêÂ³ a consequêÂªncia ê¢â¬â e êÂ© plugêÂ¡vel.

**Planejar êÂ© barato, executar êÂ© caro.** Toda a qualidade se decide antes do
primeiro centavo.

---

## O que ele faz

**Escreve a mêÂºsica inteira** ê¢â¬â estilo, BPM, tom, instrumentaêÂ§êÂ£o, tipo de voz,
estrutura por seêÂ§êÂ£o e a letra. Ou usa a **sua** letra: como rascunho, ele termina
e mostra o diff; com `--letra-final`, ela êÂ© lei e nem o ajuste altera.

**Desenha a capa** ê¢â¬â conceito, paleta e um prompt de imagem pronto, a partir de
4 composiêÂ§êÂµes (tipografia dominante, retrato centralizado, paisagem simbêÂ³lica,
minimal abstrato).

**Decupa o clipe** ê¢â¬â shot a shot, cobrindo a mêÂºsica **inteira**, com seêÂ§êÂ£o,
cêÂ¢mera, descriêÂ§êÂ£o e prompt prêÂ³prio para cada um. Mais shots nos refrêÂµes. E um
**plano B** por shot, para quando o filtro de conteêÂºdo barrar o principal.

**Gera de verdade** ê¢â¬â faixa no Suno, capa e vêÂ­deo no Agnes, shots concatenados e
**casados com a mêÂºsica** por ffmpeg. Sai um clipe, nêÂ£o trêÂªs arquivos soltos.

**Faz o clipe com as duas mêÂºsicas** ê¢â¬â o Suno entrega duas faixas pelo mesmo
preêÂ§o, entêÂ£o o mesmo vêÂ­deo êÂ© casado com cada uma: `clipe-1.mp4` e `clipe-2.mp4`.
`clipe.mp4` êÂ© a versêÂ£o da faixa aprovada ê¢â¬â trocar de faixa depois (`aprova
<slug> musica --faixa 2`) sêÂ³ reaponta, sem re-render e sem custo.

**Deixa vocêÂª aprovar duas vezes** ê¢â¬â o plano, e depois o artefato gerado. Escolhe
entre as duas faixas que o Suno produz, reprova shots pelo nêÂºmero numa folha de
contato, regenera sêÂ³ o que nêÂ£o prestou.

**NêÂ£o te surpreende na conta** ê¢â¬â custo estimado na tela antes de cada geraêÂ§êÂ£o,
teto opcional, e o que jêÂ¡ foi pago nunca êÂ© apagado sem vocêÂª mandar.

---

## InstalaêÂ§êÂ£o

```bash
git clone https://github.com/linnoff88-dev/musicavideo.git && cd musicavideo
sudo apt install ffmpeg          # concat, montagem e folha de contato
# python3 stdlib apenas ê¢â¬â nenhum pip install
```

Chaves lidas em runtime de `~/projetos/openpcbotv2/.env` ou `~/projetos/wifi/.env`
(veja [.env.example](.env.example)). Nada êÂ© copiado para o repositêÂ³rio.

---

## Uso

### O caminho normal, com portêÂµes

```bash
S=./musicavideo.sh

bash $S plano "balada pop sobre recomeêÂ§o" recomeco    # nêÂ£o gasta
bash $S ver     recomeco musica                       # lêÂª o plano
bash $S ajusta  recomeco musica "mais lento, voz masculina"   # mostra o diff
bash $S ok      recomeco musica                       # portêÂ£o do plano

bash $S faz     recomeco                              # gera Sêâ a mêÂºsica (~US$ 0,08)
bash $S revisa  recomeco                              # ouve as 2 faixas
bash $S aprova  recomeco musica --faixa 2             # portêÂ£o do artefato

bash $S faz     recomeco                              # agora capa e clipe (US$ 0)
bash $S revisa  recomeco clipe                        # folha de contato numerada
bash $S reprova recomeco clipe 9,11,12                # regenera sêÂ³ esses shots
bash $S faz     recomeco clipe
bash $S aprova  recomeco clipe                        # ê¢â â PACOTE.md
```

### Sem portêÂ£o, com trava de gasto

```bash
bash $S tudo "rock feminino de virada" --teto 2 --sim
```

### Sua letra

```bash
bash $S plano "sertanejo" --letra rascunho.txt              # ele termina, mostra o diff
bash $S plano "sertanejo" --letra final.txt --letra-final   # lei: ninguêÂ©m mexe
```

### Acervo

```bash
bash $S lista 10
bash $S busca "rock"
bash $S custo recomeco
bash $S painel                  # abre o acervo no navegador (:5400)
bash $S nuvem MVD-014           # aprova essa produêÂ§êÂ£o para a vitrine pêÂºblica
bash $S publica-hf              # sobe o aprovado para o Hugging Face
```

**Cada produêÂ§êÂ£o tem um nêÂºmero: `MVD-001`, `MVD-002`, ê¢â¬Â¦** AtribuêÂ­do uma vez, na
ordem de criaêÂ§êÂ£o, gravado no `estado.json` e nunca renumerado ê¢â¬â nem quando a
pasta êÂ© apagada. êâ° o que aparece no card, o que a busca aceita e o que os
comandos entendem no lugar do slug (`arte MVD-014 --versao 2`). O slug continua
sendo o nome da pasta; o MVD êÂ© o nome que se diz em voz alta.

**O painel** (`painel [--porta N] [--lan]`) sobe um servidor local em :5400 ê¢â¬â sêÂ³ leitura,
sem chave nenhuma ê¢â¬â com duas abas: os pacotes do musicavideo e as anêÂ¡lises do
[analisevideo](https://github.com/linnoff88-dev/analisevideo) (paleta, look, ritmo,
tags, analise.md). Busca em tudo, na hora ê¢â¬â a pêÂ¡gina êÂ© montada a cada request,
entêÂ£o nunca fica velha. Por padrêÂ£o sêÂ³ em `127.0.0.1`; `--lan` publica na rede local (sem senha ê¢â¬â quem
alcanêÂ§ar a porta vêÂª o acervo inteiro).

**Ele fica no ar sozinho.** O painel êÂ© a bancada de trabalho: ficar fora do ar
por esquecer de rodar o comando êÂ© o defeito, nêÂ£o a economia. Um serviêÂ§o do
systemd do usuêÂ¡rio mantêÂ©m ele de pêÂ© desde o boot.

```bash
systemctl --user status  musicavideo-painel     # em que pêÂ© estêÂ¡
systemctl --user restart musicavideo-painel     # depois de mexer no painel.py
journalctl --user -u musicavideo-painel -f      # o que ele estêÂ¡ dizendo
```

O arquivo êÂ© `~/.config/systemd/user/musicavideo-painel.service` (roda
`painel --lan`, `Restart=always`, e exige `loginctl enable-linger $USER` para
subir sem sessêÂ£o aberta). Rodar `musicavideo painel` êÂ  mêÂ£o continua valendo ê¢â¬â
sêÂ³ escolha outra porta, senêÂ£o bate no serviêÂ§o.

**Um card por PRODUêâ¡êÆO, as duas versêÂµes dentro dele.** O Suno entrega duas
faixas por mêÂºsica e cada uma vira um clipe ê¢â¬â mas êÂ© uma produêÂ§êÂ£o sêÂ³: uma pasta,
um plano, uma letra, um custo, um botêÂ£o de lixeira. Dois cards separados
duplicariam esses nêÂºmeros e quebrariam a comparaêÂ§êÂ£o, que êÂ© justamente a decisêÂ£o
que se toma ali (qual das duas aprovar).

Na **grade**, o topo do card traz as duas capas lado a lado, cada uma com o seu
play ê¢â¬â `v1 ê¢Åâ` marca a aprovada. DêÂ¡ para ouvir as duas sem abrir nada. ProduêÂ§êÂ£o
antiga que sêÂ³ tem uma capa mostra a mesma imagem nas duas colunas: o que nêÂ£o
pode faltar êÂ© o play da segunda faixa.

**Abrindo o card**, as versêÂµes vêÂªm empilhadas ê¢â¬â capa da versêÂ£o, player da faixa,
link para assistir o clipe daquela versêÂ£o ê¢â¬â e embaixo, fechado, o expansêÂ­vel
**"ver os prompts que foram para os provedores"**: conceito e tagline da capa, o
prompt de estilo que o Suno leu, o prompt da capa e o negativo, e a decupagem
plano a plano (seêÂ§êÂ£o, cêÂ¢mera, prompt e o `prompt_alt` de cada shot). êâ° o que se
quer ver quando o resultado sai diferente do plano, e antes sêÂ³ existia dentro do
`plano.json`. Depois dele seguem o PACOTE.md e o PLANO.md.

**Cada versêÂ£o tem a SUA capa**, nêÂ£o a mesma imagem com um selo trocado: a versêÂ£o
1 usa o fundo da capa aprovada e, da 2 em diante, o `ARCKHÉimg` (flux2-klein,
local, custo zero) gera uma imagem prêÂ³pria com o mesmo prompt ê¢â¬â mesma direêÂ§êÂ£o de
arte, cena nova. O têÂ­tulo NêÆO muda: êÂ© a mesma mêÂºsica, e nome diferente faria o
acervo e a busca mentirem; quem separa as duas êÂ© o selo `VERSêÆO`. Servidor local
fora do ar nêÂ£o quebra nada ê¢â¬â a versêÂ£o cai de volta no fundo compartilhado e o
comando avisa. Para refazer numa produêÂ§êÂ£o que jêÂ¡ existe:

```bash
bash $S arte <slug> --versao 2 --nova     # gera imagem nova para a versêÂ£o 2
bash $S arte <slug> --versao 2            # sêÂ³ recompêÂµe a arte sobre a crua (de graêÂ§a)
```

### A nuvem (V2): Hugging Face + `musicavideo-pub`

O painel local (`ARCKHÉ MUSICAVIDEO V1.x.x`) sêÂ³ existe onde o acervo existe. A
vitrine êÂ© a outra metade: os finais vêÂ£o para um dataset pêÂºblico do Hugging Face
e o painel pêÂºblico roda na Vercel, em repo prêÂ³prio
([musicavideo-pub](https://github.com/linnoff88-dev/musicavideo-pub),
`ARCKHÉ MUSICAVIDEO V2.x.x`). SêÂ£o dois apps ê¢â¬â ligar um nêÂ£o desliga o outro.

```bash
bash $S nuvem MVD-014            # aprova a subida (o mesmo que o botêÂ£o no card)
bash $S nuvem MVD-014 --cancela  # tira do ar (marca pendêÂªncia de remoêÂ§êÂ£o)
bash $S nuvem --todos            # aprova tudo que tem clipe e capa
bash $S publica-hf --dry         # o que subiria, sem subir
bash $S publica-hf               # sobe o aprovado e reescreve o manifest.json
bash $S publica-hf --manifesto   # sêÂ³ o manifesto, sem reenviar arquivo nenhum
```

**Aprovar êÂ© o êÂºnico gesto.** Subir nêÂ£o êÂ© consequêÂªncia de ficar pronto: produêÂ§êÂ£o
pronta êÂ© material de trabalho, vitrine êÂ© escolha. O clique marca no
`estado.json`; quem sobe êÂ© o `publica-hf`, rodado êÂ  mêÂ£o ê¢â¬â e ele termina o
serviêÂ§o: sobe para o HF, escreve o `manifest.json` no repo da vitrine e
**commita e empurra**. Publicar êÂ© um comando sêÂ³.

**E ele sobe o que falta, nêÂ£o o acervo.** Fica de fora quem jêÂ¡ subiu e nêÂ£o mudou
desde entêÂ£o (mtime dos arquivos finais contra o `publicado_em`). Para forêÂ§ar o
reenvio de uma produêÂ§êÂ£o, nomeie ela: `publica-hf <slug>` ignora o filtro.

**Sobe sêÂ³ o final.** O `raw/` inteiro fica na mêÂ¡quina ê¢â¬â 1209 dos 1365 mp4 do
acervo sêÂ£o shots intermediêÂ¡rios. E o `clipe.mp4` nêÂ£o sobe quando existe
versionado: 28 dos 29 sêÂ£o cêÂ³pia byte a byte de um `clipe-N.mp4`, e o manifesto
guarda qual êÂ© a aprovada. Acervo de 15 GB, ~4,4 GB publicêÂ¡veis.

**A aba de anêÂ¡lises sobe como TEXTO.** Nada de `fonte.mp4`: êÂ© vêÂ­deo de terceiros
baixado do YouTube, e re-hospedar seria redistribuiêÂ§êÂ£o. Vai a anêÂ¡lise escrita, e
o vêÂ­deo original aparece pelo embed oficial.

**Um coletor sêÂ³.** O `manifest.json` sai do mesmo `painel.coletar()` que a tela
local usa, com as URLs reescritas para o HF ê¢â¬â dois coletores divergiriam e
ninguêÂ©m saberia qual painel estêÂ¡ certo.

---

## Motores

| parte | default | custo | alternativas |
|---|---|---|---|
| mêÂºsica | `kie:suno-v4.5` | ~US$ 0,08 (traz 2 faixas) | ê¢â¬â |
| capa | `agnes:agnes-image-2.1-flash` | **US$ 0** | `ARCKHÉimg:flux2-klein` (servidor local) |
| clipe | `agnes:agnes-video-2.5-flash` | **US$ 0** | `kling:kling-v2_5`, `fal:kling-v3-turbo` |

Os defaults de capa e clipe sêÂ£o de custo zero de propêÂ³sito: **roda em qualquer
VPS**, sem conta em lugar nenhum. Trocar êÂ© uma flag ê¢â¬â
`--motor clipe=kling:kling-v2_5` ê¢â¬â porque o motor mora no plano, nunca no cêÂ³digo.

Provedor sem chave nêÂ£o estoura erro na hora de gerar: aparece **indisponêÂ­vel com
o motivo** jêÂ¡ no plano, e o `faz` daquela parte vira `erro` enquanto as outras
seguem (exit 2).

**Trocar para provedor que gasta exige autorizaêÂ§êÂ£o explêÂ­cita.** `kie`, `kling` e
`fal` consomem crêÂ©dito de conta ou dinheiro, entêÂ£o um `--motor` que aponte para
eles êÂ© recusado sem `--autorizo-pago` no mesmo comando. êâ° portêÂ£o e nêÂ£o aviso
porque o caso real foi este: em 2026-08-21, com a Agnes parecendo fora do ar no
meio de um clipe, a troca "êÂ³bvia" de motor queimou 105 crêÂ©ditos antes de alguêÂ©m
perceber ê¢â¬â e a Agnes nem estava fora, era um 404 transitêÂ³rio no poll que o
adaptador tratava como fatal.

**Adicionar um provedor sêÂ£o dois arquivos:** `providers/<nome>.py` (implementando
`disponivel` / `estimar_custo` / `gerar`) e `providers/<nome>.models.json`
(declarando modelos, custo e params aceitos). Nada mais no projeto muda.

---

## O que ele faz sozinho, e vocêÂª nem vêÂª

- **Retomada limpa** ê¢â¬â parou no meio, caiu a luz, ctrl-c: o `estado.json` sabe
  exatamente onde estava. `faz <slug>` continua de onde parou.
- **NêÂ£o paga duas vezes** ê¢â¬â falha depois da geraêÂ§êÂ£o (download, rede) reaproveita a
  task jêÂ¡ paga em vez de gerar de novo.
- **NêÂ£o regera o que jêÂ¡ existe** ê¢â¬â shots baixados numa corrida anterior sêÂ£o
  reaproveitados; sêÂ³ o que falta êÂ© gerado.
- **Shot barrado nêÂ£o encurta o clipe** ê¢â¬â cascata: plano B ê¢â â reescrita pelo Fable ê¢â â
  variaêÂ§êÂ£o de um vizinho da mesma seêÂ§êÂ£o. A duraêÂ§êÂ£o total êÂ© sagrada, porque êÂ© ela
  que mantêÂ©m imagem e mêÂºsica alinhadas.
- **Decupagem reajustada pela faixa real** ê¢â¬â o plano chuta a duraêÂ§êÂ£o; quando a
  mêÂºsica fica pronta com 30 s a mais, a decupagem êÂ© refeita **antes** de gerar
  vêÂ­deo.
- **Uma parte que falha nêÂ£o derruba as outras** ê¢â¬â e o exit code diz isso.
- **Chave de API nunca aparece** em arquivo, log ou tela.

---

## No bot do Telegram (ARCKHÉccbot)

Este repo êÂ© plugado no bot como FLUXO: `/musicavideo <sua descriêÂ§êÂ£o>`. Desde
2026-08-21 as quatro fases rodam **sem agente** ê¢â¬â o `flow.json` declara o comando
de cada uma (`plano`, `faz musica`, `faz` capa+clipe, `pacote`) e quem executa êÂ©
o bot. Detalhe da mecêÂ¢nica em [SKILL.md](SKILL.md); a ajuda dentro do chat êÂ©
`/musicavideo help`, que sai do [HELP.md](HELP.md) deste repo.

O que chega no chat, em cada portêÂ£o: o `PLANO.md` para vocêÂª ler e aprovar, a
faixa e a capa como arquivo, e o clipe como **link** ê¢â¬â mp4 de mêÂºsica passa dos
50 MB que o Telegram aceita como documento.

## SaêÂ­da

```
~/projetos/output/musicavideo/
ê¢âÅê¢ââ¬ê¢ââ¬ index.jsonl              # 1 linha por mêÂºsica ê¢â¬â lista/busca leem daqui
ê¢ââê¢ââ¬ê¢ââ¬ <slug>/
    ê¢âÅê¢ââ¬ê¢ââ¬ plano.json           # o contrato
    ê¢âÅê¢ââ¬ê¢ââ¬ PLANO.md             # o mesmo plano, para vocêÂª ler e aprovar
    ê¢âÅê¢ââ¬ê¢ââ¬ estado.json          # fonte de verdade: fases, custo, erros, histêÂ³rico
    ê¢âÅê¢ââ¬ê¢ââ¬ faixa-1.mp3  faixa-2.mp3   # as duas da mesma geraêÂ§êÂ£o
    ê¢âÅê¢ââ¬ê¢ââ¬ capa.png  clipe.mp4
    ê¢âÅê¢ââ¬ê¢ââ¬ revisao/contato-clipe.jpg  # folha de contato numerada dos shots
    ê¢âÅê¢ââ¬ê¢ââ¬ PACOTE.md            # entrega (completa ou parcial, com o que falta)
    ê¢ââê¢ââ¬ê¢ââ¬ raw/                 # respostas cruas, shots, versêÂµes anteriores
```

---

## Detalhes que importam

- **Prompts de provedor saem em inglêÂªs** ê¢â¬â a Agnes bloqueia portuguêÂªs legêÂ­timo. O
  material criativo (conceito, letra, mood) continua em PT; o validador recusa o
  plano se um prompt de provedor vier acentuado.
- **Exit codes:** `0` ok êÂ· `1` uso/validaêÂ§êÂ£o êÂ· `2` parte em erro êÂ· `3` teto.
- **133 testes**, rodando em ~3 s: `python3 -m pytest tests/ -q`. Nenhum toca API
  real; os de montagem e folha de contato usam ffmpeg de verdade com mêÂ­dia
  sintêÂ©tica.
- `kling` e `fal` estêÂ£o implementados e cobertos por teste de contrato, mas ainda
  nêÂ£o foram exercitados contra a API real.

## LicenêÂ§a

MIT.

---

Projeto  - ARCKHÉe