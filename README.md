# ðŸŽ¬ musicavideo

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

VocÃª manda **uma frase**. Sai **mÃºsica + capa + clipe** â€” em fases, aprovando
cada parte, e sem gastar nada atÃ© vocÃª mandar gastar.

```bash
bash musicavideo.sh plano "mÃºsica de virada, rock feminino, sobre quem constrÃ³i em silÃªncio e agora cobra"
```

Melhorias pedidas e ainda nÃ£o feitas: [`docs/MELHORIAS.md`](docs/MELHORIAS.md).

## ðŸ“– DocumentaÃ§Ã£o

| | |
|---|---|
| **Guia de uso** (landing + passo a passo) | https://inematds.github.io/musicavideo/guia/ |
| **As fases, passo a passo** | [docs/FASES.md](docs/FASES.md) |
| **Refazer: mudar o que jÃ¡ foi feito** (todos os comandos e flags) | [docs/REFAZER.md](docs/REFAZER.md) |
| **Como funciona por dentro** | [docs/COMO-FUNCIONA.md](docs/COMO-FUNCIONA.md) |
| **Lip Sync com Kling (testes, como continuar)** | [docs/LIPSYNC-KLING.md](docs/LIPSYNC-KLING.md) |
| **Interface pro bot / skill** | [SKILL.md](SKILL.md) |

---

## Por que existe

Pedir "faz uma mÃºsica sobre X" para um agente genÃ©rico entrega uma faixa
qualquer, uma capa que nÃ£o conversa com ela e nenhum clipe. Os trÃªs saem
desconexos porque nunca houve um plano comum.

Aqui **o plano Ã© o produto**: um `plano.json` de esquema fechado onde a estrutura
da mÃºsica, o conceito da capa e a decupagem do clipe sÃ£o decididos **juntos**,
olhando dois bancos medidos de material real â€” estilos musicais (BPM, tom,
instrumentaÃ§Ã£o, voz) e referÃªncias visuais vindas do
[analisevideo](https://github.com/inematds/analisevideo) (paleta em hex, cÃ¢mera,
cortes por minuto). A execuÃ§Ã£o Ã© sÃ³ a consequÃªncia â€” e Ã© plugÃ¡vel.

**Planejar Ã© barato, executar Ã© caro.** Toda a qualidade se decide antes do
primeiro centavo.

---

## O que ele faz

**Escreve a mÃºsica inteira** â€” estilo, BPM, tom, instrumentaÃ§Ã£o, tipo de voz,
estrutura por seÃ§Ã£o e a letra. Ou usa a **sua** letra: como rascunho, ele termina
e mostra o diff; com `--letra-final`, ela Ã© lei e nem o ajuste altera.

**Desenha a capa** â€” conceito, paleta e um prompt de imagem pronto, a partir de
4 composiÃ§Ãµes (tipografia dominante, retrato centralizado, paisagem simbÃ³lica,
minimal abstrato).

**Decupa o clipe** â€” shot a shot, cobrindo a mÃºsica **inteira**, com seÃ§Ã£o,
cÃ¢mera, descriÃ§Ã£o e prompt prÃ³prio para cada um. Mais shots nos refrÃµes. E um
**plano B** por shot, para quando o filtro de conteÃºdo barrar o principal.

**Gera de verdade** â€” faixa no Suno, capa e vÃ­deo no Agnes, shots concatenados e
**casados com a mÃºsica** por ffmpeg. Sai um clipe, nÃ£o trÃªs arquivos soltos.

**Faz o clipe com as duas mÃºsicas** â€” o Suno entrega duas faixas pelo mesmo
preÃ§o, entÃ£o o mesmo vÃ­deo Ã© casado com cada uma: `clipe-1.mp4` e `clipe-2.mp4`.
`clipe.mp4` Ã© a versÃ£o da faixa aprovada â€” trocar de faixa depois (`aprova
<slug> musica --faixa 2`) sÃ³ reaponta, sem re-render e sem custo.

**Deixa vocÃª aprovar duas vezes** â€” o plano, e depois o artefato gerado. Escolhe
entre as duas faixas que o Suno produz, reprova shots pelo nÃºmero numa folha de
contato, regenera sÃ³ o que nÃ£o prestou.

**NÃ£o te surpreende na conta** â€” custo estimado na tela antes de cada geraÃ§Ã£o,
teto opcional, e o que jÃ¡ foi pago nunca Ã© apagado sem vocÃª mandar.

---

## InstalaÃ§Ã£o

```bash
git clone https://github.com/inematds/musicavideo.git && cd musicavideo
sudo apt install ffmpeg          # concat, montagem e folha de contato
# python3 stdlib apenas â€” nenhum pip install
```

Chaves lidas em runtime de `~/projetos/openpcbotv2/.env` ou `~/projetos/wifi/.env`
(veja [.env.example](.env.example)). Nada Ã© copiado para o repositÃ³rio.

---

## Uso

### O caminho normal, com portÃµes

```bash
S=./musicavideo.sh

bash $S plano "balada pop sobre recomeÃ§o" recomeco    # nÃ£o gasta
bash $S ver     recomeco musica                       # lÃª o plano
bash $S ajusta  recomeco musica "mais lento, voz masculina"   # mostra o diff
bash $S ok      recomeco musica                       # portÃ£o do plano

bash $S faz     recomeco                              # gera SÃ“ a mÃºsica (~US$ 0,08)
bash $S revisa  recomeco                              # ouve as 2 faixas
bash $S aprova  recomeco musica --faixa 2             # portÃ£o do artefato

bash $S faz     recomeco                              # agora capa e clipe (US$ 0)
bash $S revisa  recomeco clipe                        # folha de contato numerada
bash $S reprova recomeco clipe 9,11,12                # regenera sÃ³ esses shots
bash $S faz     recomeco clipe
bash $S aprova  recomeco clipe                        # â†’ PACOTE.md
```

### Sem portÃ£o, com trava de gasto

```bash
bash $S tudo "rock feminino de virada" --teto 2 --sim
```

### Sua letra

```bash
bash $S plano "sertanejo" --letra rascunho.txt              # ele termina, mostra o diff
bash $S plano "sertanejo" --letra final.txt --letra-final   # lei: ninguÃ©m mexe
```

### Acervo

```bash
bash $S lista 10
bash $S busca "rock"
bash $S custo recomeco
bash $S painel                  # abre o acervo no navegador (:5400)
bash $S nuvem MVD-014           # aprova essa produÃ§Ã£o para a vitrine pÃºblica
bash $S publica-hf              # sobe o aprovado para o Hugging Face
```

**Cada produÃ§Ã£o tem um nÃºmero: `MVD-001`, `MVD-002`, â€¦** AtribuÃ­do uma vez, na
ordem de criaÃ§Ã£o, gravado no `estado.json` e nunca renumerado â€” nem quando a
pasta Ã© apagada. Ã‰ o que aparece no card, o que a busca aceita e o que os
comandos entendem no lugar do slug (`arte MVD-014 --versao 2`). O slug continua
sendo o nome da pasta; o MVD Ã© o nome que se diz em voz alta.

**O painel** (`painel [--porta N] [--lan]`) sobe um servidor local em :5400 â€” sÃ³ leitura,
sem chave nenhuma â€” com duas abas: os pacotes do musicavideo e as anÃ¡lises do
[analisevideo](https://github.com/inematds/analisevideo) (paleta, look, ritmo,
tags, analise.md). Busca em tudo, na hora â€” a pÃ¡gina Ã© montada a cada request,
entÃ£o nunca fica velha. Por padrÃ£o sÃ³ em `127.0.0.1`; `--lan` publica na rede local (sem senha â€” quem
alcanÃ§ar a porta vÃª o acervo inteiro).

**Ele fica no ar sozinho.** O painel Ã© a bancada de trabalho: ficar fora do ar
por esquecer de rodar o comando Ã© o defeito, nÃ£o a economia. Um serviÃ§o do
systemd do usuÃ¡rio mantÃ©m ele de pÃ© desde o boot.

```bash
systemctl --user status  musicavideo-painel     # em que pÃ© estÃ¡
systemctl --user restart musicavideo-painel     # depois de mexer no painel.py
journalctl --user -u musicavideo-painel -f      # o que ele estÃ¡ dizendo
```

O arquivo Ã© `~/.config/systemd/user/musicavideo-painel.service` (roda
`painel --lan`, `Restart=always`, e exige `loginctl enable-linger $USER` para
subir sem sessÃ£o aberta). Rodar `musicavideo painel` Ã  mÃ£o continua valendo â€”
sÃ³ escolha outra porta, senÃ£o bate no serviÃ§o.

**Um card por PRODUÃ‡ÃƒO, as duas versÃµes dentro dele.** O Suno entrega duas
faixas por mÃºsica e cada uma vira um clipe â€” mas Ã© uma produÃ§Ã£o sÃ³: uma pasta,
um plano, uma letra, um custo, um botÃ£o de lixeira. Dois cards separados
duplicariam esses nÃºmeros e quebrariam a comparaÃ§Ã£o, que Ã© justamente a decisÃ£o
que se toma ali (qual das duas aprovar).

Na **grade**, o topo do card traz as duas capas lado a lado, cada uma com o seu
play â€” `v1 âœ“` marca a aprovada. DÃ¡ para ouvir as duas sem abrir nada. ProduÃ§Ã£o
antiga que sÃ³ tem uma capa mostra a mesma imagem nas duas colunas: o que nÃ£o
pode faltar Ã© o play da segunda faixa.

**Abrindo o card**, as versÃµes vÃªm empilhadas â€” capa da versÃ£o, player da faixa,
link para assistir o clipe daquela versÃ£o â€” e embaixo, fechado, o expansÃ­vel
**"ver os prompts que foram para os provedores"**: conceito e tagline da capa, o
prompt de estilo que o Suno leu, o prompt da capa e o negativo, e a decupagem
plano a plano (seÃ§Ã£o, cÃ¢mera, prompt e o `prompt_alt` de cada shot). Ã‰ o que se
quer ver quando o resultado sai diferente do plano, e antes sÃ³ existia dentro do
`plano.json`. Depois dele seguem o PACOTE.md e o PLANO.md.

**Cada versÃ£o tem a SUA capa**, nÃ£o a mesma imagem com um selo trocado: a versÃ£o
1 usa o fundo da capa aprovada e, da 2 em diante, o `inemaimg` (flux2-klein,
local, custo zero) gera uma imagem prÃ³pria com o mesmo prompt â€” mesma direÃ§Ã£o de
arte, cena nova. O tÃ­tulo NÃƒO muda: Ã© a mesma mÃºsica, e nome diferente faria o
acervo e a busca mentirem; quem separa as duas Ã© o selo `VERSÃƒO`. Servidor local
fora do ar nÃ£o quebra nada â€” a versÃ£o cai de volta no fundo compartilhado e o
comando avisa. Para refazer numa produÃ§Ã£o que jÃ¡ existe:

```bash
bash $S arte <slug> --versao 2 --nova     # gera imagem nova para a versÃ£o 2
bash $S arte <slug> --versao 2            # sÃ³ recompÃµe a arte sobre a crua (de graÃ§a)
```

### A nuvem (V2): Hugging Face + `musicavideo-pub`

O painel local (`INEMA MUSICAVIDEO V1.x.x`) sÃ³ existe onde o acervo existe. A
vitrine Ã© a outra metade: os finais vÃ£o para um dataset pÃºblico do Hugging Face
e o painel pÃºblico roda na Vercel, em repo prÃ³prio
([musicavideo-pub](https://github.com/inematds/musicavideo-pub),
`INEMA MUSICAVIDEO V2.x.x`). SÃ£o dois apps â€” ligar um nÃ£o desliga o outro.

```bash
bash $S nuvem MVD-014            # aprova a subida (o mesmo que o botÃ£o no card)
bash $S nuvem MVD-014 --cancela  # tira do ar (marca pendÃªncia de remoÃ§Ã£o)
bash $S nuvem --todos            # aprova tudo que tem clipe e capa
bash $S publica-hf --dry         # o que subiria, sem subir
bash $S publica-hf               # sobe o aprovado e reescreve o manifest.json
bash $S publica-hf --manifesto   # sÃ³ o manifesto, sem reenviar arquivo nenhum
```

**Aprovar Ã© o Ãºnico gesto.** Subir nÃ£o Ã© consequÃªncia de ficar pronto: produÃ§Ã£o
pronta Ã© material de trabalho, vitrine Ã© escolha. O clique marca no
`estado.json`; quem sobe Ã© o `publica-hf`, rodado Ã  mÃ£o â€” e ele termina o
serviÃ§o: sobe para o HF, escreve o `manifest.json` no repo da vitrine e
**commita e empurra**. Publicar Ã© um comando sÃ³.

**E ele sobe o que falta, nÃ£o o acervo.** Fica de fora quem jÃ¡ subiu e nÃ£o mudou
desde entÃ£o (mtime dos arquivos finais contra o `publicado_em`). Para forÃ§ar o
reenvio de uma produÃ§Ã£o, nomeie ela: `publica-hf <slug>` ignora o filtro.

**Sobe sÃ³ o final.** O `raw/` inteiro fica na mÃ¡quina â€” 1209 dos 1365 mp4 do
acervo sÃ£o shots intermediÃ¡rios. E o `clipe.mp4` nÃ£o sobe quando existe
versionado: 28 dos 29 sÃ£o cÃ³pia byte a byte de um `clipe-N.mp4`, e o manifesto
guarda qual Ã© a aprovada. Acervo de 15 GB, ~4,4 GB publicÃ¡veis.

**A aba de anÃ¡lises sobe como TEXTO.** Nada de `fonte.mp4`: Ã© vÃ­deo de terceiros
baixado do YouTube, e re-hospedar seria redistribuiÃ§Ã£o. Vai a anÃ¡lise escrita, e
o vÃ­deo original aparece pelo embed oficial.

**Um coletor sÃ³.** O `manifest.json` sai do mesmo `painel.coletar()` que a tela
local usa, com as URLs reescritas para o HF â€” dois coletores divergiriam e
ninguÃ©m saberia qual painel estÃ¡ certo.

---

## Motores

| parte | default | custo | alternativas |
|---|---|---|---|
| mÃºsica | `kie:suno-v4.5` | ~US$ 0,08 (traz 2 faixas) | â€” |
| capa | `agnes:agnes-image-2.1-flash` | **US$ 0** | `inemaimg:flux2-klein` (servidor local) |
| clipe | `agnes:agnes-video-2.5-flash` | **US$ 0** | `kling:kling-v2_5`, `fal:kling-v3-turbo` |

Os defaults de capa e clipe sÃ£o de custo zero de propÃ³sito: **roda em qualquer
VPS**, sem conta em lugar nenhum. Trocar Ã© uma flag â€”
`--motor clipe=kling:kling-v2_5` â€” porque o motor mora no plano, nunca no cÃ³digo.

Provedor sem chave nÃ£o estoura erro na hora de gerar: aparece **indisponÃ­vel com
o motivo** jÃ¡ no plano, e o `faz` daquela parte vira `erro` enquanto as outras
seguem (exit 2).

**Trocar para provedor que gasta exige autorizaÃ§Ã£o explÃ­cita.** `kie`, `kling` e
`fal` consomem crÃ©dito de conta ou dinheiro, entÃ£o um `--motor` que aponte para
eles Ã© recusado sem `--autorizo-pago` no mesmo comando. Ã‰ portÃ£o e nÃ£o aviso
porque o caso real foi este: em 2026-08-21, com a Agnes parecendo fora do ar no
meio de um clipe, a troca "Ã³bvia" de motor queimou 105 crÃ©ditos antes de alguÃ©m
perceber â€” e a Agnes nem estava fora, era um 404 transitÃ³rio no poll que o
adaptador tratava como fatal.

**Adicionar um provedor sÃ£o dois arquivos:** `providers/<nome>.py` (implementando
`disponivel` / `estimar_custo` / `gerar`) e `providers/<nome>.models.json`
(declarando modelos, custo e params aceitos). Nada mais no projeto muda.

---

## O que ele faz sozinho, e vocÃª nem vÃª

- **Retomada limpa** â€” parou no meio, caiu a luz, ctrl-c: o `estado.json` sabe
  exatamente onde estava. `faz <slug>` continua de onde parou.
- **NÃ£o paga duas vezes** â€” falha depois da geraÃ§Ã£o (download, rede) reaproveita a
  task jÃ¡ paga em vez de gerar de novo.
- **NÃ£o regera o que jÃ¡ existe** â€” shots baixados numa corrida anterior sÃ£o
  reaproveitados; sÃ³ o que falta Ã© gerado.
- **Shot barrado nÃ£o encurta o clipe** â€” cascata: plano B â†’ reescrita pelo Fable â†’
  variaÃ§Ã£o de um vizinho da mesma seÃ§Ã£o. A duraÃ§Ã£o total Ã© sagrada, porque Ã© ela
  que mantÃ©m imagem e mÃºsica alinhadas.
- **Decupagem reajustada pela faixa real** â€” o plano chuta a duraÃ§Ã£o; quando a
  mÃºsica fica pronta com 30 s a mais, a decupagem Ã© refeita **antes** de gerar
  vÃ­deo.
- **Uma parte que falha nÃ£o derruba as outras** â€” e o exit code diz isso.
- **Chave de API nunca aparece** em arquivo, log ou tela.

---

## No bot do Telegram (inemaccbot)

Este repo Ã© plugado no bot como FLUXO: `/musicavideo <sua descriÃ§Ã£o>`. Desde
2026-08-21 as quatro fases rodam **sem agente** â€” o `flow.json` declara o comando
de cada uma (`plano`, `faz musica`, `faz` capa+clipe, `pacote`) e quem executa Ã©
o bot. Detalhe da mecÃ¢nica em [SKILL.md](SKILL.md); a ajuda dentro do chat Ã©
`/musicavideo help`, que sai do [HELP.md](HELP.md) deste repo.

O que chega no chat, em cada portÃ£o: o `PLANO.md` para vocÃª ler e aprovar, a
faixa e a capa como arquivo, e o clipe como **link** â€” mp4 de mÃºsica passa dos
50 MB que o Telegram aceita como documento.

## SaÃ­da

```
~/projetos/output/musicavideo/
â”œâ”€â”€ index.jsonl              # 1 linha por mÃºsica â€” lista/busca leem daqui
â””â”€â”€ <slug>/
    â”œâ”€â”€ plano.json           # o contrato
    â”œâ”€â”€ PLANO.md             # o mesmo plano, para vocÃª ler e aprovar
    â”œâ”€â”€ estado.json          # fonte de verdade: fases, custo, erros, histÃ³rico
    â”œâ”€â”€ faixa-1.mp3  faixa-2.mp3   # as duas da mesma geraÃ§Ã£o
    â”œâ”€â”€ capa.png  clipe.mp4
    â”œâ”€â”€ revisao/contato-clipe.jpg  # folha de contato numerada dos shots
    â”œâ”€â”€ PACOTE.md            # entrega (completa ou parcial, com o que falta)
    â””â”€â”€ raw/                 # respostas cruas, shots, versÃµes anteriores
```

---

## Detalhes que importam

- **Prompts de provedor saem em inglÃªs** â€” a Agnes bloqueia portuguÃªs legÃ­timo. O
  material criativo (conceito, letra, mood) continua em PT; o validador recusa o
  plano se um prompt de provedor vier acentuado.
- **Exit codes:** `0` ok Â· `1` uso/validaÃ§Ã£o Â· `2` parte em erro Â· `3` teto.
- **133 testes**, rodando em ~3 s: `python3 -m pytest tests/ -q`. Nenhum toca API
  real; os de montagem e folha de contato usam ffmpeg de verdade com mÃ­dia
  sintÃ©tica.
- `kling` e `fal` estÃ£o implementados e cobertos por teste de contrato, mas ainda
  nÃ£o foram exercitados contra a API real.

## LicenÃ§a

MIT.

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe