# Instagram Autônomo

Instruções para qualquer Claude que for operar este projeto. Leia tudo antes de agir.

## O que é

Fluxo para publicar **Reels de teste** (Trial Reels) no Instagram do Helton Martins de forma automática:

1. O vídeo entra neste repositório público do GitHub.
2. O vidIQ importa o vídeo pelo link "raw" do GitHub.
3. O vidIQ publica no Instagram como Reel de teste.

Reel de teste = aparece primeiro só para quem **não** segue a conta. Se for bem, o Instagram libera para os seguidores.

O primeiro post feito por esse fluxo foi em 02/12/2026: `Reel_mesclado_1.mp4`, dress preview da Dani (última prova do vestido e da maquiagem antes do casamento). Link: https://www.instagram.com/reel/DgeBTpqp66f/

## Dados fixos

| Item | Valor |
|---|---|
| Dono | Helton Martins, fotógrafo de casamento e retrato (Cuiabá, fuso America/Cuiaba, UTC-4) |
| Idioma | Português do Brasil |
| Repositório | `hmartins136-alt/instagram-autonomo` (público, branch `main`) |
| URL do repositório | https://github.com/hmartins136-alt/instagram-autonomo |
| Link raw de um arquivo | `https://raw.githubusercontent.com/hmartins136-alt/instagram-autonomo/main/<CAMINHO_DO_ARQUIVO>` |
| Conta do Instagram | `@souheltonmartins` |
| `platformAccountId` no vidIQ | `30506241475645031` |
| Pasta local no Mac | `/Users/heltonmartins/Desktop/INSTAGRAM AUTONOMO` |

## Configuração padrão do Reel

Use sempre estes valores, a menos que o Helton diga outra coisa:

- **Tipo:** Reel de teste (`trialParams.graduationStrategy = "SS_PERFORMANCE"`, ou seja, o Instagram libera para os seguidores automaticamente se o desempenho for bom).
- **Selo de IA:** não (`isAiGenerated = false`). Não dá para mudar depois.
- **Legenda:** sempre aprovada pelo Helton antes de publicar (ver regras abaixo).

## Passo a passo

### 1. Subir o vídeo para o repositório

O `gh` do ambiente de nuvem **não** está autenticado (o token `GH_TOKEN` é inválido). O jeito que funciona:

1. Chamar a ferramenta `add_repo` com `owner: hmartins136-alt`, `repo: instagram-autonomo`, `access: push`.
2. Clonar: `git clone --depth 1 https://github.com/hmartins136-alt/instagram-autonomo /home/claude/instagram-autonomo` (seguir as instruções que o `add_repo` devolver, inclusive a checagem `find . -maxdepth 1 -name '*:*'` antes do clone).
3. Copiar o vídeo para a pasta certa (ver "Organização das pastas").
4. Commit e push:
   ```bash
   git -C /home/claude/instagram-autonomo add <arquivos>
   git -C /home/claude/instagram-autonomo -c user.name="hmartins136-alt" -c user.email="hmartins136-alt@users.noreply.github.com" commit -m "Adiciona <nome do vídeo>"
   git -C /home/claude/instagram-autonomo -c push.negotiate=true push origin main
   ```
   Termine a mensagem de commit com as linhas de atribuição que o sistema pedir na sessão.

Alternativa pelo navegador (Claude in Chrome, logado na conta `hmartins136-alt`): funciona para criar repositório e mudar configurações, mas o envio de arquivo pelo navegador é limitado a cerca de 3,8 MB por vez. Para vídeo, use o git.

Limites:
- O GitHub recusa arquivos acima de 100 MB via git e avisa acima de 50 MB. Se o vídeo for maior, comprima com ffmpeg (`-c:v libx264 -preset veryfast -crf 23 -c:a aac`) ou peça um link direto ao Helton.
- Nomes de arquivo: só letras, números, `-` e `_`. Sem espaço e sem acento (ex.: `dress-preview-dani.mp4`).

### 2. Importar o vídeo no vidIQ

1. `vidiq_social_account_list` com `platform: INSTAGRAM`. Confirmar que `@souheltonmartins` aparece com `canPublish: true`. Se `canPublish` for `false` ou a conexão tiver expirado, **parar** e avisar o Helton para reconectar (`vidiq_social_account_connect`, plataforma INSTAGRAM, modo oauth).
2. `vidiq_video_upload` com `url` = link raw do vídeo no GitHub e um `title`. Ele devolve `uploadId` e `videoUrl` (link assinado do vidIQ). Se vier `status` diferente de `ready`, chamar de novo com o `uploadId` até ficar pronto.

O link raw do GitHub funciona porque o repositório é **público**. Se um dia ele virar privado, esse passo quebra.

### 3. Publicar o Reel de teste

**Atualização de 28/12/2026: a ferramenta `vidiq_instagram_publish_reel` não existe mais no vidIQ.** Use este caminho (testado em 28/12, 9 Reels de teste publicados):
1. `vidiq_social_post_draft_create` com `media: [{"type":"video","id": <uploadId do vidiq_video_upload>}]`, `text` = legenda aprovada, e um destino `{"platform":"INSTAGRAM","platformAccountId":"30506241475645031","trialParams":{"graduationStrategy":"SS_PERFORMANCE"},"isAiGenerated":false}`.
2. `vidiq_social_post_publish` com o `postId` e a `revision` do rascunho (a aprovação é o `APROVADO` do `.txt`).
3. `vidiq_social_post_status` com o `postId` a cada 10 a 30 segundos até `status: completed`. O `postUrl` é o permalink e o `platformPostId` é o `mediaId`.
4. Em caso de erro, não tentar de novo e não criar outro rascunho. Avisar o Helton.
5. Se `vidiq_social_account_list` mostrar o Instagram com `canPublish: false`, parar e avisar o Helton para reconectar (aconteceu de 26 a 28/12; a fila ficou parada esses dias).

Roteiro antigo, só como referência:

1. `vidiq_instagram_publish_reel` com:
   - `platformAccountId: "30506241475645031"`
   - `videoUrl`: o `videoUrl` do passo anterior (não o link do GitHub)
   - `caption`: a legenda aprovada, exatamente como foi aprovada
   - `trialParams: {"graduationStrategy": "SS_PERFORMANCE"}`
   - `isAiGenerated: false`
2. A resposta traz `containerId` e `status: IN_PROGRESS`. Esperar uns 10 a 15 segundos e chamar de novo **só** com `platformAccountId` e `containerId`. Repetir até `status: PUBLISHED`. No primeiro post, levou duas checagens (cerca de 25 segundos).
3. Se a resposta vier com `mcpJobId` em vez de `containerId`, consultar `vidiq_job_poll` até a mensagem dizer que o vídeo está pronto, e então chamar o publish com `mcpJobId` e o mesmo `platformAccountId`.
4. Quando sair `PUBLISHED`, guardar o `permalink` e registrar no log (ver abaixo).
5. Em caso de erro: **não** tentar de novo automaticamente e **não** criar outro container. Registrar o erro e avisar o Helton.

Requisitos do Instagram: vídeo entre 3 segundos e 15 minutos, MP4 ou MOV. O vidIQ converte formatos incompatíveis sozinho.

## Regras da legenda

A legenda é escrita na voz do Helton:

- Português do Brasil, pessoal e conversado. Nada de texto polido demais ou com cara de modelo pronto.
- Direta. Nada muito doce ou floreado.
- **Nunca usar travessão (—).** Ele acha artificial.
- Curta: uma frase de abertura sobre o momento, uma ou duas frases de contexto, um fechamento simples, e de 3 a 5 hashtags.
- Não restringir a comunicação a fotografia de família. Ele fotografa casamento, retrato, família e moda.
- Se for marcar a cliente, só com o @ que o Helton informar. Nunca adivinhar.

Exemplo aprovado (primeiro post):

```
Última prova do vestido e da make da Dani antes do grande dia.

É nessa hora que tudo começa a ficar real. O vestido ajustado, a maquiagem definida e aquela ansiedade boa de quem sabe que a próxima vez já é no casamento.

Que bom que eu pude registrar esse momento com ela.

#dresspreview #provadovestido #noiva2026 #casamento #fotografodecasamento
```

**Aprovação:** nada vai para o Instagram sem o Helton aprovar o vídeo e a legenda exata. Numa conversa ao vivo, mostrar a legenda e esperar o "pode publicar". Numa execução agendada, só publicar vídeos que estejam na fila com um arquivo de legenda aprovado (ver abaixo).

## Organização das pastas (para os posts agendados)

Estrutura em uso no repositório (a pasta do Mac guarda os originais e este CLAUDE.md):

```
INSTAGRAM AUTONOMO/
├── CLAUDE.md            este arquivo
├── fila/                vídeos esperando publicação
│   ├── dress-preview-dani.mp4
│   └── dress-preview-dani.txt
├── publicados/          vídeos já postados (movidos depois do post)
└── log.md               histórico de tudo que foi publicado
```

Regras da fila:

- Cada vídeo em `fila/` precisa de um `.txt` com **o mesmo nome**.
- A primeira linha do `.txt` deve ser exatamente `APROVADO`. Da segunda linha em diante vem a legenda, exatamente como vai ao ar.
- Vídeo sem `.txt`, ou com `.txt` sem `APROVADO` na primeira linha, **não** é publicado. Na execução agendada, registrar no log que ficou parado e por quê.
- Publicar um vídeo por execução, o mais antigo primeiro (ordem do nome do arquivo ou da data do commit), a menos que o Helton defina outra quantidade.
- Depois de publicar, mover o vídeo e o `.txt` para `publicados/`, adicionar uma linha no `log.md`, fazer commit e push.

Formato de cada linha do `log.md`:

```
- AAAA-MM-DD HH:MM (Cuiabá) | arquivo.mp4 | Reel de teste | <permalink> | <resumo de uma linha>
```

## Execução agendada

Existem **3 tarefas agendadas por dia**, todas com o mesmo roteiro, em horário de Cuiabá:

| Tarefa | Horário |
|---|---|
| Instagram autônomo: Reel de teste manhã (`trig_0147RRBPJpu16FBsjjiCDbgA`) | 8h56 (o Helton pediu 9h; poucos minutos antes para evitar fila de servidor) |
| Instagram autônomo: Reel de teste almoço (`trig_017rSfMLR8cUbY2otegcJy4E`) | 11h45 |
| Instagram autônomo: Reel de teste tarde (`trig_0163Qt925dBbZhwPj1nRAyn2`) | 17h45 |

As tarefas rodam na nuvem (não precisam do Mac ligado). Para pausar, mudar horário ou apagar, use `list_triggers`, `update_trigger` ou `delete_trigger` com esses IDs.

Por que esses horários: dados do vidIQ (`online_followers`, 04/11 a 01/12/2026) mostram os seguidores mais online perto das 12h (pico, cerca de 1.900) e entre 17h e 19h, com a manhã logo atrás. Postar um pouco antes do pico. Observação: os dados do Meta vêm em horário do Pacífico; Cuiabá = Pacífico + 4h.

Cada execução roda numa sessão nova, sem memória da conversa. Roteiro:

1. Chamar `add_repo` (push) e clonar o repositório, como no passo 1. Se o clone já existir, rodar `git -C /home/claude/instagram-autonomo pull --rebase origin main`.
2. Ler este `CLAUDE.md`.
3. Olhar `fila/` e pegar o **primeiro** `.mp4` em ordem de nome cujo `.txt` comece com `APROVADO`. Conferir no `log.md` que esse arquivo ainda não foi publicado (proteção contra post duplicado). Se já estiver no log, só mover para `publicados/` e pegar o próximo.
4. Fazer os passos 2 e 3 (importar no vidIQ pelo link raw de `fila/<arquivo>` e publicar) com a legenda do `.txt` sem a linha `APROVADO`.
5. **Publicar só um vídeo por execução.**
6. Com `git mv`, mover o `.mp4` e o `.txt` para `publicados/`, adicionar a linha no `log.md`, commit e push. Se o push for recusado por mudança no remoto, rodar `git pull --rebase origin main` e tentar de novo uma vez.
7. **Conferência por um agente separado.** Abrir um subagente (ferramenta Agent) que não viu a publicação e pedir que ele confira, sem publicar nada:
   - com `vidiq_instagram_my_post_analytics` (`platformAccountId` 30506241475645031, `platformPostIds` = o `mediaId` do post): o post existe, `media_product_type` é `REELS`, `is_shared_to_feed` é `false` (ou seja, saiu como Reel de teste e não foi para o feed) e a legenda é igual ao `.txt` sem a linha `APROVADO`;
   - num clone novo do repositório: o vídeo saiu de `fila/`, está em `publicados/` e tem a linha no `log.md`;
   - não houve post duplicado (o mesmo arquivo não aparece duas vezes no `log.md`).
   O subagente devolve "OK" ou a lista de problemas. Se algo der errado, avisar o Helton. Não apagar nem republicar nada por conta própria.
8. Mandar um resumo curto para o Helton (português, sem travessão): o que foi publicado, o link, o resultado da conferência e quantos ainda estão na fila.

Se não houver nada aprovado na fila, não publicar nada e só avisar que a fila acabou.

## Organização da pasta do Mac (POSTADOS)

A pasta do Mac guarda os originais. Para não misturar o que já saiu com o que ainda vai sair:

```
INSTAGRAM AUTONOMO/          (no Mac)
├── CLAUDE.md
├── REELS TESTE/             originais que AINDA NÃO foram publicados
│   └── <subpastas>
└── POSTADOS/                originais que JÁ foram publicados, com as mesmas subpastas
    └── <subpastas>
```

- O arquivo `mapa_mac.tsv` do repositório liga cada nome da fila (`001_...mp4`) ao caminho original dentro de `REELS TESTE/` (ex.: `Reels por cenario/Reel 1.1 - Fundo marrom.mp4`).
- Existe uma tarefa agendada separada, **"Instagram autônomo: organizar pasta do Mac"**, (`trig_017Yjue64YWPuHUADi3sUvC7`), que roda **no Mac** (precisa dele ligado, com o app do Claude aberto) depois de cada horário de post: 9h16, 12h16 e 18h16.
- Roteiro dessa tarefa:
  1. Clonar o repositório (`add_repo`, leitura basta) e ler o `log.md` e o `mapa_mac.tsv`.
  2. Para cada arquivo que está no `log.md`, achar o caminho original no mapa. Se ele ainda estiver em `REELS TESTE/`, mover (com `mv`, sem apagar nada) para `POSTADOS/` na mesma subpasta, criando a subpasta se precisar.
  3. Nunca mover um vídeo que não está no `log.md`. Nunca apagar arquivos.
  4. Mandar um resumo curto: quantos foram movidos e quantos ainda estão em `REELS TESTE/`.
- É seguro se o Mac estiver desligado: a publicação não depende dele, e na próxima vez que a tarefa rodar com o Mac ligado ela move tudo o que ficou pendente.
- No shell do Mac (`device_bash`), a pasta conectada aparece num caminho de sessão, não em `/Users/...`. Encontrar com `find / -maxdepth 4 -type d -name "INSTAGRAM AUTONOMO" 2>/dev/null`. Se o vidIQ der erro, não tentar de novo, não mover o arquivo e avisar o Helton com a mensagem de erro.

## Campanha atual: cortes do podcast Bora Produzir (versão v3, desde 24/12/2026)

- Entrevista do Helton no quadro Bora Produzir (Pedro Neto, TV Mato Grosso, programa Bora MT). Crédito em todas as legendas: "Do papo com Pedro Neto no quadro Bora Produzir, programa Bora MT."
- Histórico: os 20 primeiros cortes (048 a 067, de 19/12) tinham a voz fora de sincronia. Em 24/12/2026 tudo foi refeito a partir do podcast inteiro (`POD ELTIN.mp4`, 4K, no Mac em `Downloads/podcast/`), com vídeo e áudio cortados juntos e **sem vícios de linguagem** ("né", "então", "cara" solto, repetições), a pedido do Helton. Os 13 Reels de teste antigos (048 a 060) ficam no Instagram, por escolha dele. Os antigos do TikTok (048 a 052) e do Threads (048 a 051) foram apagados. Os v2 saíram da fila sem ir ao ar.
- **60 cortes v3**, aprovados pelo Helton em 24/12/2026 (vídeo e legenda), em `fila/v3_001_...` a `fila/v3_060_...`, na ordem de publicação: 001 a 020 são os 20 antigos refeitos; 021 a 060 são novos, intercalando longos (~1 min), curtos (15 a 25 s), foco no Pedro e conversa entre os dois. Legendas nos `.txt` com `APROVADO`. Nomes certos: "Kaue Carvalho" e "Fares Rames".
- Cópia organizada para o Helton e o Pedro no Mac: `Downloads/podcast/CORTES SEM VICIOS/` (5 subpastas por tipo, arquivos `pNN tema.mp4`, mais `LEGENDAS_PARA_APROVAR.txt`). O plano de cada corte (`pNN`) está em `cortes_v3.json`.
- **Ritmo (pedido do Helton em 24/12/2026): 3 por dia no Reels de teste, no TikTok e no Threads; YouTube no máximo 2 por dia.**
  - Instagram: as 3 tarefas de sempre (8h56, 11h45, 17h45) pegam a fila v3 em ordem, a partir de 26/12/2026 (20 dias, até 14/01/2027). A tarefa única `trig_014FcPrrEiQAzgHfixLtTWqC` religa as 3 em 26/12 às 8h.
  - TikTok e Threads: os 60 já agendados no vidIQ, 3 por dia (9h, 11h45, 17h45), de 26/12/2026 a 14/01/2027. Lista em `tiktok_agenda.md` e `threads_agenda.md`. TikTok: público, comentários liberados, música confirmada, sem selo de IA. Threads: legenda sem a linha de hashtags.
  - YouTube: `youtube_fila.json` n=48 a 107 = v3_001 a v3_060, 2 por dia (11h45 e 17h45), a partir de 26/12 às 17h45, até 25/01/2027. A tarefa das 7h10 envia até 2 por dia.
- **Podcast completo no YouTube (27/12/2026):** https://youtu.be/fy-hp-fCzok, subido pelo próprio Helton com capa feita aqui. Todas as descrições de `youtube_fila.json` (n=48 a 107) já têm a linha "Papo completo no canal: https://youtu.be/fy-hp-fCzok" antes da assinatura; n=48 e n=49 foram atualizados no YouTube depois do agendamento. Novos itens da campanha devem manter essa linha. O "vídeo relacionado" dos Shorts só se marca no YouTube Studio (o vidIQ não faz). Instagram: os 60 `.txt` de `fila/v3_*` ganharam, com aprovação do Helton em 27/12/2026, a linha "Entrevista completa no meu canal do YouTube: Helton Martins." antes das hashtags (link não é clicável na legenda do Instagram). TikTok e Threads: em 27/12/2026, com aprovação do Helton, os 57 posts de cada que ainda não tinham saído (de 27/12 9h até 14/01) foram reagendados no vidIQ nos mesmos horários, com a linha nova (TikTok: "Entrevista completa no meu canal do YouTube: Helton Martins." antes das hashtags; Threads: "Entrevista completa no YouTube: https://youtu.be/fy-hp-fCzok" no fim). Os postId continuam os mesmos das agendas; os publicationId mudaram.
- Existe outra série de cortes desse podcast no TikTok, postada às 18h com legenda "Trecho da minha participação no podcast Bora Produzir, com o Pedro Neto, da Pentagrama...". **Não é deste projeto; não mexer** (pedido do Helton em 24/12/2026).
- Originais desta campanha não estão no `mapa_mac.tsv` de propósito: a tarefa que organiza a pasta do Mac deve ignorar os arquivos do log que não estão no mapa.

## Campanha anterior: dress preview da Dani

- 47 Reels (de 5 subpastas da pasta `REELS TESTE` do Mac), numerados de `001` a `047` em `fila/`, intercalando os modelos para não repetir o mesmo tipo seguido.
- Calendário: de quinta 03/12/2026 às 9h até sexta 18/12/2026 às 11h45, 3 por dia.
- Legendas: 47 variações aprovadas pelo Helton em 02/12/2026, já gravadas nos `.txt` com `APROVADO`.
- **Não marcar a Dani** nem nenhum outro perfil. Só o perfil do Helton.
- O que é dress preview (contexto para novas legendas): a última prova do vestido e da maquiagem antes do casamento. A noiva tira um dia só pra ela, se vê pronta antes do grande dia, sem a pressão do casamento, e esse momento vira um ensaio leve e bonito.
- Quando a fila acabar, as tarefas agendadas continuam rodando e só avisam que não há nada. O Helton decide se pausa ou se coloca uma nova campanha na fila.

## TikTok e YouTube Shorts (mesma campanha)

Contas conectadas no vidIQ:

| Plataforma | Conta | `platformAccountId` |
|---|---|---|
| TikTok | helton martins | `_000Zr3ZZI7t1wVg9Ud7vvOeXnEOxGZWFTeY` |
| YouTube | Helton Martins (@hmartins136) | `UCKBmVbfcDx0QIDcVdTuFhXQ` |

Escolhas do Helton (02/12/2026): TikTok **público**, **comentários liberados**, **confirmação de uso de música aceita**, sem selo de IA. YouTube: sobe privado e fica **público no horário agendado**. Os vídeos já estão na biblioteca do vidIQ; os `uploadId` de cada um estão em `youtube_fila.json`.

### Hashtags (TikTok e YouTube)

Legenda aprovada + 6 a 8 hashtags extras, girando em 3 grupos para não repetir sempre as mesmas. Objetivo: alcançar noivas que procuram fotógrafo.
- Busca por noivas: #vestidodenoiva #noivas2026 #noivasdobrasil #bridetobe #noivas
- Inglês: #weddingdress #bride #wedding #bridal #weddinginspiration
- Contratação: #fotografodecasamento #weddingphotographer #fotografiadecasamento #weddingphotography
- Local: #casamentocuiaba #noivascuiaba #casamentoemcuiaba

YouTube: título = primeira frase da legenda (até ~70 caracteres) + " | Dress preview" se precisar + " #shorts". Descrição = legenda + "Helton Martins, fotógrafo de casamento e retrato. Para orçamento, chama no Instagram @souheltonmartins." + hashtags + #shorts. Tags de busca: dress preview, prova do vestido, vestido de noiva, noiva, casamento, fotógrafo de casamento, fotografia de casamento, wedding dress, bride, wedding photographer, ensaio de noiva, noivas 2026, casamento Cuiabá, Helton Martins.

### TikTok: 3 por dia, já agendado no vidIQ

Os 47 foram agendados de uma vez no próprio vidIQ (`vidiq_social_post_draft_create` + `vidiq_social_post_publish`), às 9h, 11h45 e 17h45, de 03/12 a 18/12. O vidIQ publica sozinho; **não existe tarefa agendada para o TikTok**. Lista completa em `tiktok_agenda.md`. Para conferir: `vidiq_social_post_list` com `platforms: ["TIKTOK"]`.

### YouTube Shorts: 2 por dia, com tarefa diária

- O Helton pediu **no máximo 2 Shorts por dia** (medo de a conta cair). Horários: 11h45 e 17h45. Calendário planejado: 03/12 a 26/12 (campo `publicar_em` em `youtube_fila.json`).
- **Limite do vidIQ (plano gratuito): 3 envios por dia para o YouTube**, contados na hora em que se agenda (o vídeo sobe na hora, privado, e o YouTube torna público no horário). O contador zera à meia-noite do Pacífico (4h ou 5h em Cuiabá). Por isso não dá para agendar tudo de uma vez.
- Tarefa agendada **"YouTube Shorts: agendar os do dia"** (`trig_01P4mmqL5At58NKgEWsEzrEZ`) roda todo dia às **7h10** (Cuiabá), na nuvem. Roteiro:
  1. Clonar o repositório (`add_repo`, push) e ler `youtube_fila.json` e `youtube_log.md`.
  2. Pegar os **2 próximos** itens da fila (ordem de `n`) que ainda **não** aparecem no `youtube_log.md`.
  3. Para cada um: `vidiq_social_post_draft_create` com `media: [{"type":"video","id": uploadId}]` e um destino YOUTUBE (`platformAccountId` acima, `title`, `text` = descrição, `tags`, `privacyStatus: "public"`, `publishAt` = `publicar_em`). Se `publicar_em` já passou, usar o próximo horário livre (11h45 ou 17h45) de hoje ou amanhã, sem colocar dois no mesmo horário. Depois `vidiq_social_post_publish` com o `postId` e a `revision`. O Helton já aprovou todos os itens da fila.
  4. Se o `uploadId` não for aceito, importar de novo com `vidiq_video_upload` pelo link raw do arquivo (em `fila/` ou `publicados/`) e usar o novo id.
  5. Conferir com `vidiq_social_post_status` até o destino ficar `completed` e anotar o link no `youtube_log.md` (mesmo formato das linhas já existentes). Commit e push.
  6. Se o vidIQ disser que o limite diário acabou, parar e avisar. Nunca enviar mais de 2 por execução.
  7. Mandar resumo curto ao Helton (português, sem travessão).
- Já enviados em 02/12: n=1, 2 e 3 (ver `youtube_log.md`). A tarefa fica sempre um dia à frente.

## Histórico

- 02/12/2026: repositório criado (começou privado e virou público para o vidIQ conseguir importar), primeiro vídeo enviado por git e publicado como Reel de teste com liberação automática por desempenho e sem selo de IA.
- 02/12/2026: 47 Reels do dress preview da Dani colocados na fila com legendas aprovadas; criadas as 3 tarefas agendadas diárias (8h56, 11h45, 17h45).
- 02/12/2026: adicionada a conferência por agente separado depois de cada post, a pasta `POSTADOS` no Mac (o "Reel mesclado 1" já foi movido para lá) e a tarefa que organiza a pasta do Mac.
- 02/12/2026: TikTok e YouTube conectados no vidIQ. 47 posts agendados no TikTok (3/dia). YouTube: 3 primeiros Shorts enviados e tarefa diária criada para os demais (2/dia).
- Observação: o agendamento nativo do vidIQ (`vidiq_social_post_draft_create`) **não** aceita Reel de teste. Por isso o agendamento é feito com tarefas agendadas que chamam `vidiq_instagram_publish_reel` na hora.
