---
title: Manual do usuário
lang: pt
---

[日本語](../../manual/) · [English](../../en/manual/) · [Deutsch](../../de/manual/) · [Français](../../fr/manual/) · [Español](../../es/manual/) · [Italiano](../../it/manual/) · **Português**

# ReusePhotoFrame Manual do usuário
{: id="reusephotoframe-manual-do-usuário"}

- Aplica-se a: app 0.3.1 (em desenvolvimento)
- Last Update: 2026-12-10
- Capturas de tela: feitas num tablet com Android 9 (uma num tablet com Android 4.3), com o idioma do dispositivo em português. O menu da apresentação foi capturado num smartphone com Android 16 na horizontal. As cores e as formas variam um pouco conforme a versão do Android e o modelo. As fotos e pastas mostradas (“Samples”, “Mountains”, “Sea”, “Flowers”, `nas/photos`, `frame`) foram inventadas para este manual. Nas linhas com o nome da pasta em branco, os nomes das pastas do proprietário do dispositivo foram apagados
- Esta é uma tradução do manual em japonês. Em caso de diferença, prevalece a versão em japonês

Como usar o app que **reaproveita como porta-retratos digital um tablet Android que você não usa mais**.
É escrito para o proprietário do dispositivo (a pessoa que decide onde ficam as fotos e onde o dispositivo é colocado).

> **O app ainda está em desenvolvimento e faz apenas parte do que está planejado.** Por enquanto, você escolhe os locais das fotos (as pastas exibidas na apresentação; quantas quiser), a ordem, o tempo de exibição e a transição das fotos, e o app exibe essas fotos e vídeos como apresentação.
> Fotos e vídeos de pastas compartilhadas de um NAS também podem ser exibidos na apresentação (§4, §5).
> O temporizador para a apresentação em horários fixos e, na hora de início, liga a tela e a exibe novamente. Se o dispositivo for ligado dentro de um intervalo de início, a apresentação também aparece (§5).
> Os eventos de hoje (eventos e datas comemorativas do Google Agenda) podem ser exibidos no canto superior direito das fotos (“Eventos de hoje” no §5).

## Índice
{: id="índice"}

1. [Dispositivos compatíveis](#1-dispositivos-compatíveis)
2. [Instalar o app](#2-instalar-o-app)
3. [Ao abrir o app e a tela de configurações](#3-ao-abrir-o-app-e-a-tela-de-configurações)
4. [Escolher as pastas de fotos e vídeos](#4-escolher-as-pastas-de-fotos-e-vídeos)
5. [Apresentação](#5-apresentação)
6. [Solução de problemas](#6-solução-de-problemas)
7. [Fotos e informações pessoais](#7-fotos-e-informações-pessoais)

## 1. Dispositivos compatíveis
{: id="1-dispositivos-compatíveis"}

- Tablets e smartphones com **Android 4.3 ou posterior**. Dispositivos mais novos também funcionam
- A versão do dispositivo fica em “Configurações” → “Sobre o telefone” (o nome varia conforme o modelo, como “Sobre o tablet” ou “Sobre o dispositivo”) → “Versão do Android”
- **A forma de escolher pastas varia um pouco conforme a versão do Android** (§4). Até o Android 10, todas as pastas do dispositivo aparecem desde o início. A partir do Android 11, adicione primeiro uma pasta principal com “Adicionar pasta”
- **As telas seguem o idioma do dispositivo** (japonês, inglês, alemão, francês, espanhol, italiano, português; com qualquer outro idioma, inglês). O idioma é alterado nas “Configurações” do dispositivo

### Fotos e vídeos que a apresentação pode exibir
{: id="fotos-e-vídeos-que-a-apresentação-pode-exibir"}

| Tipo | Formatos de arquivo |
|---|---|
| Fotos | jpg, jpeg, png, webp, bmp, gif (apenas o primeiro quadro de um gif) |
| Vídeos | mp4, m4v, 3gp, webm |

- HEIC (o formato de fotos do iPhone) ainda não pode ser exibido. Converta antes para jpg
- Mesmo em mp4, vídeos gravados com smartphones recentes (H.265, etc.) podem não ser reproduzidos em dispositivos antigos. Eles são pulados e o próximo item é exibido
- Fotos danificadas ou ilegíveis são puladas e o próximo item é exibido

## 2. Instalar o app
{: id="2-instalar-o-app"}

Instale o app pela Google Play Store.

1. No dispositivo, abra a [página do ReusePhotoFrame no Google Play](https://play.google.com/store/apps/details?id=dev.suu400mh.photoframe)
2. Toque em “Instalar”
3. “**ReusePhotoFrame**” aparece na tela inicial ou na lista de apps

**Quando sair uma versão nova**, toque em “Atualizar” na Google Play Store (em dispositivos com a atualização automática de apps ativada, o app se atualiza sozinho). Suas configurações (pastas escolhidas, NAS, temporizador, etc.) são mantidas.

## 3. Ao abrir o app e a tela de configurações
{: id="3-ao-abrir-o-app-e-a-tela-de-configurações"}

- **Na primeira vez que você abre o app** (quando ainda não foi escolhido nenhum local de fotos), abre-se a **tela de configurações**. Escolha as pastas de fotos e vídeos e toque em “Iniciar apresentação”
- **A partir da segunda vez, a apresentação começa assim que você abre o app** (§5). Para ir à tela de configurações, toque na tela da apresentação e escolha “**Configurações**” no menu que aparece

A tela de configurações é assim (depois de escolher os locais das fotos).

<img src="images/settings.png" width="300" alt="A tela de configurações. O número e os nomes das pastas da apresentação, o número de fotos e vídeos e 8 botões">

- A forma como os nomes das pastas são exibidos depende da versão do Android. **Até o Android 10, são exibidos desde o início do armazenamento, como `/storage/emulated/0/Pictures/Samples`.** A partir do Android 11, são exibidos a partir da pasta adicionada, como `Pictures/Samples`. Um NAS é exibido como `\\nas\photos`
- Em dispositivos com Android 4.3, os botões e a cor de fundo são um pouco diferentes (imagem abaixo, na primeira abertura)

<img src="images/settings-android43.png" width="400" alt="A tela de configurações num dispositivo com Android 4.3, na primeira abertura do app">

| O que aparece | Significado |
|---|---|
| Ainda não foi escolhida nenhuma pasta de fotos ou vídeos | O app está sendo aberto pela primeira vez. Toque em “Escolher pastas de fotos e vídeos” (§4) |
| Pastas na apresentação: N | O número de pastas marcadas no §4. Abaixo aparecem os nomes das 3 primeiras (as outras como “Mais N”). As pastas abaixo de uma pasta marcada não são contadas aqui |
| Contando fotos e vídeos… | O app está lendo as pastas. Em dispositivos antigos com muitas fotos, demora um pouco |
| Fotos: N · Vídeos: N | O número de fotos e vídeos da apresentação (incluindo os das pastas abaixo das pastas marcadas) |
| Nenhuma foto ou vídeo encontrado. Escolha as pastas novamente | As pastas marcadas não contêm fotos nem vídeos que possam ser exibidos. Veja o §6 |
| “Ordem: Aleatória” | A ordem em que as fotos e os vídeos são exibidos. Toque para abrir a lista “Ordem” e escolha uma (tabela abaixo) |
| “Tempo de exibição: 10 s” | Por quanto tempo cada foto é exibida. Toque para abrir a lista “Tempo de exibição” e escolha 5 s, 10 s, 30 s, 1 min, 5 min ou 10 min. Padrão: 10 s. Os vídeos são sempre reproduzidos até o fim, seja qual for o tempo de exibição (§5) |
| “Transição: Esmaecer” | Como uma foto muda para a seguinte. Toque para abrir a lista “Transição das fotos” e escolha uma (tabela abaixo). Padrão: Esmaecer |
| “Temporizador: Desligado” | Toque para abrir a **tela do temporizador**. Para cada dia da semana, escolha os intervalos de horário em que a apresentação é exibida (uma hora de início e uma de fim; até 4 por dia) (“Temporizador” no §5). Enquanto o temporizador está em uso, mostra “Temporizador: Ligado” |
| “Eventos: Desligados” | Toque para ver “Exibir os eventos de hoje sobre as fotos?” e escolha “Não exibir” ou “Exibir os eventos de hoje”. Para exibi-los, escolha também de qual conta do Google eles vêm (“Eventos de hoje” no §5). Enquanto são exibidos, mostra “Eventos: Ligados (nome da conta)” |
| “Iniciar apresentação” | Toque para iniciar a apresentação (§5). Só pode ser tocado quando a contagem termina e há pelo menos uma foto ou um vídeo |
| “Sobre este app” | Toque para ver o nome e a versão do app (como “ReusePhotoFrame 0.3.0”) e uma lista com “Manual do usuário” e “Política de privacidade”. Ao escolher um, a página desse documento (na Internet) abre no navegador do dispositivo, no mesmo idioma das telas do app. Em dispositivos sem um app que consiga abrir a página, mostra “Não há nenhum app que possa abrir a página. Abra o seguinte no navegador de outro dispositivo” com o endereço da página. **Em dispositivos anteriores ao Android 7.1, antes de abrir mostra “O navegador deste dispositivo pode não conseguir abrir a página (pode aparecer “A sua ligação não é privada” ou “Sua conexão não é particular”). As versões antigas do Android não conseguem verificar o certificado da página; não é um problema deste app. Se não abrir, abra o seguinte no navegador de um smartphone ou computador” com o endereço. “Abrir” abre o navegador** (§6) |

<img src="images/about.png" width="300" alt="Depois de tocar em Sobre este app. O título mostra ReusePhotoFrame 0.3.0 e a lista mostra Manual do usuário e Política de privacidade">

Escolha a ordem entre estas 3. Padrão: Aleatória.

| Ordem | Como é organizada |
|---|---|
| Aleatória | Uma ordem ao acaso. Nada se repete até cada item ter sido exibido uma vez (uma volta). Depois de cada volta, a ordem é embaralhada de novo |
| Por data de captura | Da mais antiga para a mais recente pela data de captura. Se a foto não tiver data de captura, é usada a data do arquivo. Os vídeos usam a data do arquivo |
| Por nome | Agrupado por pasta, em ordem de nome da pasta. Dentro de uma pasta, em ordem de nome do arquivo. Os números são ordenados como números (IMG_2 antes de IMG_10). As pastas dentro de uma pasta vêm depois das fotos dessa pasta. As fotos do NAS vêm depois das do dispositivo. A ordem entre armazenamentos (interno e cartão SD), e entre pastas adicionadas com “Adicionar pasta” no Android 11 e posteriores, pode não seguir os nomes (cada um continua agrupado por pasta) |

Escolha a transição das fotos entre estas 6. Padrão: Esmaecer.

| Transição | Como a foto muda |
|---|---|
| Nenhuma | A próxima foto aparece na hora |
| Esmaecer | A próxima foto aparece suavemente sobre a anterior |
| Deslizar | A próxima foto entra pela direita e empurra a anterior para a esquerda |
| Zoom | Muda esmaecendo e depois aumenta devagar enquanto é exibida (as bordas da foto são um pouco cortadas) |
| Girar | A foto anterior gira e desaparece, e a próxima entra girando pelo verso |
| Aleatória | A cada mudança escolhe uma entre Esmaecer, Deslizar, Zoom e Girar |

- O movimento dura menos de um segundo. **Não há movimento ao passar para um vídeo ou ao sair dele** (a foto depois de um vídeo entra a partir de uma tela preta). Também não há movimento quando só uma foto é exibida
- Ao escolher Por data de captura, aparece “Para ordenar por data de captura, as datas são lidas primeiro das fotos, por isso a apresentação pode demorar a começar”. Como cada foto é aberta para ler a data de captura, em dispositivos antigos com muitas fotos “Lendo fotos…” pode ficar muito tempo
- A ordem, o tempo de exibição e a transição escolhidos valem na hora (não há botão “OK”). Valem para a apresentação assim que você volta para ela
- A tela não desliga enquanto esta tela está aberta (para o dispositivo poder ficar como porta-retratos)
- Os locais, a ordem, o tempo de exibição, a transição, o temporizador e os eventos escolhidos são mantidos ao fechar o app

## 4. Escolher as pastas de fotos e vídeos
{: id="4-escolher-as-pastas-de-fotos-e-vídeos"}

Toque em “**Escolher pastas de fotos e vídeos**” na tela de configurações para abrir a **tela da árvore de pastas**.
Como na tela em que se escolhem os recursos a instalar ao instalar um programa num computador, **marque as pastas a exibir na apresentação. Você pode escolher quantas quiser.**

No topo da tela está escrito “Marque as pastas a exibir na apresentação. As pastas abaixo de uma pasta marcada também são exibidas (incluindo as criadas depois). Toque num nome para abri-lo”.

```
  Escolher pastas de fotos e vídeos
  ──────────────────────────
  − [▪] Armazenamento do dispositivo
      ＋ [ ] Alarms
      − [▪] DCIM
          ＋ [✓] Camera
          ＋ [ ] Screenshots
      ＋ [✓] Pictures
      ＋ [✓] \\nas\photos
  [ Adicionar pasta ] [ Adicionar NAS ] [ Usar estas ]
```

(“Adicionar pasta” só aparece no Android 11 e posteriores. “Adicionar NAS” aparece em todas as versões)

Num dispositivo com Android 9, “Samples” dentro de “Pictures” foi marcada. “Mountains”, “Sea” e “Flowers” dentro de “Samples” também ficam marcadas, e “Pictures”, acima, fica marcada em parte (um quadradinho dentro).

<img src="images/tree.png" width="300" alt="A tela da árvore de pastas com Samples marcada">

### Como marcar as pastas
{: id="como-marcar-as-pastas"}

| Ação | O que acontece |
|---|---|
| Tocar no quadrado (caixa de seleção) | Essa pasta e todas as pastas abaixo dela são marcadas. Tocar de novo desmarca todas |
| Tocar no nome de uma pasta | Abre ou fecha as pastas abaixo dela (“＋”: pode ser aberta; “−”: está aberta) |
| Tocar em “**Usar estas**” | Guarda as pastas escolhidas e volta para a tela de configurações |
| Botão Voltar | Volta para a tela de configurações sem mudar nada |

Há 3 tipos de marcação.

| Aparência | Significado |
|---|---|
| [✓] Marca de seleção | Esta pasta e todas as pastas abaixo dela são exibidas na apresentação |
| [ ] Vazia | Nem esta pasta nem as pastas abaixo dela são exibidas |
| [▪] Quadradinho dentro | Só algumas das pastas abaixo são exibidas |

- **As pastas que você criar depois abaixo de uma pasta marcada também são exibidas.** Por exemplo, se “Viagens” estiver marcada e depois você criar “2027” dentro dela com fotos, elas também são exibidas. Desmarque as pastas abaixo que não quiser exibir (as pastas criadas depois são exibidas até você desmarcá-las)
- As pastas cujo nome começa com “.” (como `.thumbnails`, onde ficam as miniaturas) não aparecem na árvore nem na apresentação
- As pastas podem ser abertas até 8 níveis abaixo do topo

### No Android 4.3 a 10
{: id="no-android-43-a-10"}

1. No Android 6.0 a 10, antes de a árvore abrir, aparece a pergunta “**Permitir o acesso a fotos e mídia?**” (o texto varia conforme o modelo). **Toque em “Permitir”**

   <img src="images/permission.png" width="400" alt="A tela que pergunta se o acesso às fotos é permitido (Android 9)">

   - Se não permitir, aparece “Sem permissão para ler fotos, as pastas deste dispositivo não podem ser lidas. Ainda assim, é possível adicionar pastas compartilhadas de um NAS” e a árvore abre sem as pastas do dispositivo. Se você usa apenas um NAS, não é preciso permitir. Para usar as pastas do dispositivo, veja o §6
   - No Android 4.3 a 5.1 não há pergunta (foi decidido ao instalar o app)
2. No topo da árvore aparece “**Armazenamento do dispositivo**”. Se houver cartão SD, aparece também “**Cartão SD, etc. (/storage/…)**”
3. Marque as pastas a exibir na apresentação e toque em “**Usar estas**”

### No Android 11 e posteriores
{: id="no-android-11-e-posteriores"}

A partir do Android 11, os apps não podem olhar livremente dentro do dispositivo. Por isso, **primeiro adiciona-se uma pasta principal e depois escolhem-se na árvore as pastas abaixo dela.**

1. No início aparece “Adicione uma pasta com fotos com “Adicionar pasta” ou “Adicionar NAS””. Toque em “**Adicionar pasta**” (para um NAS, veja “Adicionar uma pasta compartilhada de um NAS” abaixo)
2. Abre-se a tela de arquivos do Android (a aparência varia conforme o modelo e a versão). No menu do canto superior esquerdo (≡), escolha o armazenamento interno ou o cartão SD
3. Abra a pasta que será a pasta principal (como `DCIM` ou `Pictures`) e toque em “**Usar esta pasta**” embaixo
4. Quando aparecer a pergunta “Permitir que ReusePhotoFrame acesse os arquivos em ○○?”, toque em “**Permitir**”
5. De volta à árvore, a pasta adicionada aparece **já marcada**. Abra as pastas abaixo e desmarque as que não quiser exibir
6. Você pode adicionar outras pastas principais com “Adicionar pasta” da mesma forma (por exemplo, `DCIM` e `Pictures`)
7. Toque em “**Usar estas**”

- **Não é possível adicionar uma pasta acima ou abaixo de uma pasta já adicionada** (para evitar que as mesmas fotos sejam exibidas duas vezes, ou continuem sendo exibidas depois de desmarcadas). Se tentar, aparece uma destas mensagens
  - A mesma pasta: ““Pictures” já foi adicionada”
  - Uma pasta dentro de uma pasta adicionada: ““Pictures/Trip” está dentro da pasta “Pictures”, que já foi adicionada. Marque-a em “Pictures”” → abra “Pictures” na árvore e marque “Trip”
  - Uma pasta que contém uma pasta adicionada: ““Pictures” contém a pasta “Pictures/Trip”, que já foi adicionada. Remova primeiro “Pictures/Trip” tocando nela sem soltar e depois adicione esta”
- **Para remover uma pasta principal**, toque no nome dela sem soltar. Quando aparecer “Remover “○○” da lista?”, toque em “**Remover**”
- No Android 11 e posteriores, **a raiz do armazenamento interno e a pasta “Download” não podem ser pastas principais** (uma regra do Android). Adicione em vez disso uma pasta abaixo delas
- Este app só consegue ler **as pastas principais adicionadas (e as pastas abaixo delas)**. Não lê fotos de outras pastas

### Adicionar uma pasta compartilhada de um NAS
{: id="adicionar-uma-pasta-compartilhada-de-um-nas"}

As fotos de uma **pasta compartilhada** num NAS (ou computador) de casa também podem ser adicionadas como local de fotos. Funciona da mesma forma em todas as versões do Android. O dispositivo e o NAS precisam estar conectados ao **mesmo Wi-Fi (rede local de casa)**.

1. Toque em “**Adicionar NAS**” na tela da árvore
2. Na tela “**Pasta compartilhada do NAS**”, digite 3 coisas (se não souber o nome do NAS, veja “Procurar NAS na rede local” abaixo)

   <img src="images/nas.png" width="300" alt="A tela Pasta compartilhada do NAS, com a pasta compartilhada digitada depois de smb:// e um nome de usuário digitado. Abaixo, Procurar NAS na rede local">

   - O campo depois de “smb://” (que mostra “ex.: nas/photos”): o nome (ou o endereço IP) do NAS e o nome da pasta compartilhada. **`smb://` já aparece antes do campo, por isso não é preciso digitar `smb://`** (é lido mesmo que você digite. A forma do Windows, `\\nas\photos`, também funciona). Para começar numa pasta dentro da pasta compartilhada, continue, por exemplo `nas/photos/2024`
   - “Nome de usuário (vazio para convidado)”: o nome de usuário do NAS. Para convidado (uma pasta compartilhada que qualquer pessoa pode ler), deixe vazio. Se houver um domínio do Windows, `domínio\usuário`
   - “Senha”: a senha desse usuário
   - Teclados japoneses: se um “／”, “＼”, “￥” ou “・” de largura total entrar como separador, aparece abaixo do campo “Contém um “／”, “＼”, “￥” ou “・” de largura total. Se queria um separador, use uma “/” normal (se fizer parte do nome de uma pasta, deixe assim)”. O app não o altera (esses caracteres podem aparecer em nomes de pastas). Se queria um separador, troque pela “/” normal

   **Se não souber o nome do NAS**, digite primeiro o nome de usuário e a senha e toque em “**Procurar NAS na rede local**”.

   1. Aparece “Procurando NAS na rede local…” e são procurados NAS no mesmo Wi-Fi (cerca de 5 segundos)
   2. Escolha o NAS na lista “**NAS encontrados**” (um NAS que anuncia o próprio nome aparece pelo nome; os outros, pelo endereço IP, como `192.168.1.20`)
   3. Aparece “Lendo pastas compartilhadas…” e depois a lista “**Pastas compartilhadas de “nas”**”. Escolha a pasta compartilhada com as fotos e ela será preenchida no campo de cima como `nas/photos`
   4. Continue com “**Conectar**”

   - Se aparecer “Nenhum NAS encontrado. Verifique se o NAS está ligado e se este dispositivo está no mesmo Wi-Fi. Ainda assim, é possível conectar a um NAS não encontrado digitando o nome ou o endereço dele”, verifique a alimentação do NAS e o Wi-Fi e toque de novo. Se o NAS continuar sem aparecer, digite à mão o nome ou o endereço IP dele
   - Se aparecer “Não foi possível ler a lista de pastas compartilhadas de “nas”. Digite o nome de usuário e a senha e procure novamente, ou digite o nome da pasta compartilhada no campo depois do nome”, o campo já contém `nas/`. Muitos NAS pedem nome de usuário e senha para mostrar as pastas compartilhadas; digite-os e procure novamente, ou digite o nome da pasta compartilhada depois de `nas/` no campo
   - Se aparecer ““nas” não tem pastas compartilhadas para escolher. Se souber o nome da pasta compartilhada, digite-o no campo depois do nome”, esse dispositivo não tem pastas compartilhadas para mostrar (pode não ser um NAS, mas uma impressora ou um computador). Escolha outro NAS ou digite o nome da pasta compartilhada depois de `nas/` no campo
3. Toque em “**Conectar**”. Aparece “Conectando ao NAS…” e o NAS é lido uma vez para verificação (pode levar cerca de 15 segundos)
4. Se puder ser lido, aparece na árvore como `\\nas\photos`, **já marcado**. Abra as pastas abaixo e desmarque as que não quiser exibir (como nas pastas do dispositivo)
5. Toque em “**Usar estas**”

- Abrir pastas do NAS demora um momento porque são lidas do NAS (durante a leitura aparece “…” no lugar de “＋”)
- Se não for possível acessar o NAS, aparece “(inacessível)” depois do nome. Ligue o NAS e toque no nome para lê-lo de novo
- **Se mudar o nome de usuário ou a senha**, toque no nome do NAS sem soltar e escolha “**Alterar nome de usuário e senha**”. O local da pasta compartilhada não pode ser alterado; para mudá-lo, toque em “**Remover**” e adicione de novo
- Não é possível adicionar uma pasta compartilhada acima ou abaixo de um NAS adicionado (como `nas/photos/2024` depois de `nas/photos`). O aviso usa as mesmas mensagens das pastas do dispositivo (como ““`\\nas\photos`” já foi adicionada”)
- É possível ler um NAS que use SMB1, SMB 2.0.2 ou 2.1 (NAS domésticos comuns, pastas compartilhadas do Windows, Samba). Um NAS configurado para aceitar apenas SMB3 não pode ser lido

Mensagens que aparecem quando algo dá errado.

| O que aparece | O que fazer |
|---|---|
| Não é possível ler como a pasta compartilhada foi escrita. Digite no formato nome do dispositivo/pasta compartilhada (ex.: nas/photos) | Foi digitado apenas o nome do NAS, sem o nome da pasta compartilhada (como `nas`). Digite também o nome da pasta compartilhada. “**Editar**” volta com o que você digitou |
| Não foi possível conectar a “`\\nas\photos`”. Verifique o nome da pasta compartilhada, o nome de usuário e a senha, além da alimentação do NAS e do Wi-Fi | Um erro de digitação no nome, uma senha errada, o NAS está desligado ou o dispositivo está em outro Wi-Fi. Verifique se um computador consegue abrir o mesmo nome e toque em “Editar” |

**Sobre a senha**: a senha digitada é guardada dentro deste app (num lugar que outros apps não conseguem ler). No entanto, não é criptografada (as versões antigas do Android não têm um lugar seguro para chaves). **Recomendamos criar no NAS um usuário que só possa ler a pasta compartilhada das fotos e fazer login com esse usuário** (§7).

## 5. Apresentação
{: id="5-apresentação"}

Ao abrir o app (na primeira vez, ao tocar em “**Iniciar apresentação**” na tela de configurações), as fotos ocupam a tela e passam para a seguinte a cada tempo de exibição (10 s por padrão; para o movimento na troca, veja “Transição” no §3. Padrão: Esmaecer). Quando chega a vez de um vídeo, ele é reproduzido ali mesmo.

- Em volta da foto fica tudo preto. As proporções da foto são mantidas (exibida tão grande quanto cabe na tela). As fotos tiradas com o dispositivo na vertical são exibidas na vertical
- A ordem é a escolhida na tela de configurações (Aleatória por padrão; §3). Depois de uma volta (cada foto exibida uma vez), recomeça do início (na Aleatória, com uma nova ordem)
- **As fotos adicionadas depois aos locais são exibidas a partir da volta seguinte** (os locais são lidos de novo após cada volta)
- A tela não desliga durante a apresentação. As barras no topo e na base da tela (o relógio e o botão “Voltar”) ficam ocultas. Deslize da borda para dentro para mostrá-las por um momento
  - No Android 4.3, tocar na tela mostra as barras. Elas se ocultam de novo após cerca de 3 segundos
- **Toque na tela para mostrar o menu embaixo** (desaparece após cerca de 5 segundos ou ao tocar de novo). No Android 4.3, o primeiro toque só mostra as barras; toque de novo

<img src="images/slideshow-menu.png" width="480" alt="O menu que aparece depois de tocar na tela durante a apresentação (dispositivo na horizontal)">

| Menu | O que acontece |
|---|---|
| “**Configurações**” | Abre a tela de configurações. Depois de mudar os locais, a ordem, o tempo de exibição ou a transição, toque em “Iniciar apresentação” (ou “Voltar”) para voltar à apresentação |
| “**Encerrar apresentação**” | Encerra a apresentação e fecha o app |

- Pressionar “Voltar” também fecha o app (se as barras estiverem ocultas, deslize primeiro da borda para mostrá-las)
- Se desligar e ligar a tela com o botão liga/desliga, **a apresentação continua de onde estava**. Se fechar e abrir o app de novo, recomeça do início (na Aleatória, com uma nova ordem). Também recomeça do início se mudar os locais ou a ordem na tela de configurações. Se mudar apenas o tempo de exibição, continua de onde estava

### Vídeos
{: id="vídeos"}

- Os vídeos **são reproduzidos até o fim** antes de passar ao próximo (o tempo de exibição não os interrompe). Quando um vídeo termina, o último quadro fica parado até a próxima foto
- **Não há som**
  - No Android 8.0 e posteriores, a música que toca em outro app continua. Até o Android 7.1, a música para quando um vídeo começa
- **Os vídeos que não podem ser reproduzidos são pulados** (como vídeos H.265 de smartphones novos em dispositivos antigos; §1). Vídeos que não começam, ou ficam parados por 20 segundos, também são pulados
- As proporções são mantidas (tão grande quanto cabe na tela, com preto em volta)
- Se houver apenas um vídeo nos locais, ele é repetido

### Fotos e vídeos do NAS
{: id="fotos-e-vídeos-do-nas"}

- As fotos de um NAS adicionado no §4 são exibidas como as fotos das pastas do dispositivo (mesma ordem e mesmo tempo de exibição). Como são lidas do NAS, a leitura demora mais do que a das fotos do dispositivo. A próxima foto é lida com antecedência, por isso normalmente não há espera
- **Os vídeos do NAS são reproduzidos como os do dispositivo** (sem som; ao terminar, o próximo item). São reproduzidos enquanto são lidos do NAS, sem serem copiados para o dispositivo (não é usado armazenamento do dispositivo). Com um Wi-Fi lento, pode demorar um momento para começar. Se a reprodução não avançar por 20 segundos, o vídeo é pulado
- **Se o NAS deixar de estar acessível** (o NAS foi desligado ou está em repouso, ou o Wi-Fi caiu), **as fotos e os vídeos desse NAS são pulados e a apresentação continua só com as fotos das pastas do dispositivo**. Após cada volta, o app reconecta ao NAS e, assim que ele estiver acessível, as fotos e os vídeos dele voltam a ser exibidos
- Se as fotos estiverem apenas num NAS e não for possível acessá-lo, aparece “Não é possível acessar o NAS. Verifique a alimentação do NAS e o Wi-Fi. As fotos aparecerão assim que ele estiver acessível”. O app reconecta a cada minuto, por isso, assim que você ligar o NAS, a apresentação começa sozinha

Mensagens que aparecem.

| O que aparece | Significado |
|---|---|
| Lendo fotos… | A apresentação acabou de começar e os locais estão sendo lidos. Em dispositivos antigos com muitas fotos, demora um pouco |
| Não há fotos nem vídeos para exibir. Toque na tela e escolha as pastas novamente em “Configurações” | Não há fotos nem vídeos nos locais, ou nenhum pode ser lido (reproduzido). O app lê de novo a cada minuto, por isso, se as fotos voltarem (por exemplo, ao inserir de novo o cartão SD), a apresentação começa sozinha. Veja o §6 |
| Não é possível acessar o NAS. Verifique a alimentação do NAS e o Wi-Fi. As fotos aparecerão assim que ele estiver acessível | Não há fotos nem vídeos para exibir nas pastas do dispositivo, e os locais do NAS também não podem ser lidos (NAS inacessível, pasta no NAS renomeada ou excluída, ou senha do NAS alterada). O app reconecta a cada minuto. Veja o §6 |
| Não é possível abrir as pastas porque falta a permissão para ler fotos | No Android 6.0 a 10, a permissão foi retirada nas “Configurações” do dispositivo. Veja o §6 |
| Parado pelo temporizador. As fotos voltarão na hora de início | É o intervalo de parada do temporizador e a tela está preta. Aparece junto com o menu apenas quando você toca na tela (“Temporizador” abaixo) |

### Temporizador (parar e iniciar em horários fixos)
{: id="temporizador-parar-e-iniciar-em-horários-fixos"}

Você pode parar a apresentação à noite ou enquanto está fora. Toque em “**Temporizador: Desligado**” na tela de configurações para abrir a **tela do temporizador**.

<img src="images/timer.png" width="300" alt="A tela do temporizador com Usar o temporizador marcado e os dias úteis com dois intervalos, 6:30–8:00 e 18:00–22:00. Como é um dispositivo HUAWEI, aparece o botão para abrir as configurações de inicialização automática">

No topo da tela está escrito “Para cada dia da semana, escolha os intervalos de horário em que a apresentação é exibida. Toque num intervalo para escolher a hora de início e a de fim (até 4 por dia). Na hora de fim, a tela fica preta e desliga após o tempo limite da tela do dispositivo. Na hora de início, a tela liga e as fotos voltam. Se a hora de fim for anterior à de início, a apresentação continua até essa hora do dia seguinte”.

| Ação | O que acontece |
|---|---|
| Marcar “**Usar o temporizador**” | O temporizador é aplicado. Desmarcado, a apresentação é exibida a qualquer hora (desmarcado por padrão) |
| Marcar um dia da semana (Domingo, Segunda-feira, Terça-feira, Quarta-feira, Quinta-feira, Sexta-feira, Sábado) | Só nos dias marcados a apresentação começa na hora de início. Nos dias desmarcados, fica parada o dia todo |
| Os intervalos à direita do dia (“**7:00–22:00**”, ou com dois intervalos “**6:30–8:00, 18:00–22:00**”) | Toque para abrir a **tela de intervalos de horário** desse dia (como “Intervalos de horário: Segunda-feira”) (abaixo). Por padrão, todos os dias começam às 7:00 e param às 22:00 |

Na **tela de intervalos de horário**, escolha os intervalos em que a apresentação é exibida nesse dia e aplique os mesmos intervalos a outros dias.

<img src="images/timer-day.png" width="300" alt="A tela de intervalos de horário. Dois intervalos, 6:30–8:00 e 18:00–22:00, escolhidos para a segunda-feira, e Dias úteis tocado para marcar de terça a sexta-feira">

No topo da tela está escrito “Toque na hora de início e na de fim para escolhê-las. Com “Adicionar intervalo” é possível ter até 4 por dia”.

| Ação | O que acontece |
|---|---|
| “**Início 6:30**”, “**Fim 8:00**” | Toque para abrir o seletor de hora. Ajuste a hora (formato 24 horas) e toque em “Concluído” (“OK” nas versões mais recentes) para mudar a hora nesta tela. Se fechar com “Voltar” ou tocando fora, a hora não muda |
| “**Excluir**” | Exclui esse intervalo. Não pode ser tocado quando há só um intervalo (para não exibir a apresentação nesse dia, desmarque o dia na tela do temporizador) |
| “**Adicionar intervalo**” | Adiciona um intervalo (uma hora a partir da hora de fim do intervalo que termina mais tarde). Depois, escolha os horários dele. **Até 4 por dia**; com 4 não pode mais ser tocado |
| Marcar dias em “**Mesmos intervalos para**” | Os mesmos intervalos valem também para os dias marcados (os intervalos anteriores deles são substituídos. Os dias que estavam desmarcados passam a ser usados) |
| “**Dias úteis**”, “**Fim de semana**” | Marca de uma vez os dias úteis (segunda a sexta-feira) ou o fim de semana (sábado e domingo). Tocar quando já estão todos marcados desmarca todos de uma vez |
| “**Salvar**” | Aplica os intervalos a este dia e aos dias marcados e volta para a tela do temporizador |
| “**Cancelar**”, “Voltar” | Volta para a tela do temporizador sem mudar nada |

Os intervalos são ordenados pela hora de início. Se escolher duas vezes o mesmo intervalo, eles se juntam num só. Os intervalos podem se sobrepor (a apresentação é exibida enquanto estiver dentro de qualquer um deles).

Enquanto a tela de intervalos de horário está aberta, o app não passa para a apresentação nem mesmo na hora de início (para não perder os intervalos que você está escolhendo). Ao voltar com “Salvar” ou “Cancelar”, a apresentação é exibida se estiver dentro de um intervalo de início. Se deixar a tela aberta, a apresentação não começa nesse meio-tempo, por isso volte quando terminar.

O seletor de hora (Android 9. No Android 4.3, os números são rolados para cima e para baixo).

<img src="images/timer-picker.png" width="300" alt="O seletor de hora">

- **Por exemplo, para exibir só de manhã e à noite** (imagem acima): na tela de intervalos de horário de segunda-feira, defina “Início 6:30” e “Fim 8:00”, toque em “Adicionar intervalo” e defina o intervalo adicionado como “Início 18:00” e “Fim 22:00”. Toque em “Dias úteis” e depois em “Salvar” para aplicar o mesmo de segunda a sexta-feira. Fica parada das 8:00 às 18:00 e das 22:00 às 6:30 da manhã seguinte
- **Se a hora de fim for anterior à de início, o intervalo passa da meia-noite.** Por exemplo, definir a sexta-feira como “Início 18:00” e “Fim 1:00” exibe até a 1:00 de sábado. Se a hora de início e a de fim forem iguais, é exibida por 24 horas a partir dessa hora
- Os intervalos escolhidos valem assim que você volta para a apresentação
- **Na hora de fim, a apresentação para e a tela fica preta.** Depois, a tela desliga quando passa o **tempo limite da tela (suspensão)** definido em “Configurações” → “Tela” do dispositivo (o nome varia conforme o modelo). Se o tempo limite estiver em “Nunca”, a tela preta continua ligada. Defina entre 1 e 30 minutos
- Se tocar na tela enquanto está parada, aparecem o menu e “Parado pelo temporizador. As fotos voltarão na hora de início”
- **Na hora de início (com dois ou mais intervalos, em cada hora de início), a tela liga mesmo que estivesse desligada, e a apresentação é exibida.** Mesmo que você tenha fechado o app com “Encerrar apresentação” ou esteja usando outro app, a tela da apresentação aparece na hora de início. Se a tela estiver ligada, continua de onde estava
- **É exibida sobre a tela de bloqueio.** As fotos são vistas sem desbloquear (mesmo com PIN). Se tocar na tela e escolher “Configurações” no menu, será pedido o desbloqueio
- **Ao ligar o dispositivo (também depois de uma falta de energia), a apresentação é exibida se estiver dentro de um intervalo de início** (sobre a tela de bloqueio). Se estiver dentro de um intervalo de parada, não é exibida; a tela liga e a exibe na próxima hora de início. Se o temporizador não estiver em uso, não é exibida ao ligar o dispositivo (abra-a pela lista de apps)
  - No Android 7.0 e posteriores, em dispositivos com PIN na tela de bloqueio, não é exibida após ligar até o dispositivo ser desbloqueado uma vez
  - No Android 10 e posteriores, não é exibida se “Sobrepor a outros apps” (abaixo) não estiver permitido (se estiver permitido, a tela liga na próxima hora de início)
  - **Em alguns modelos, como HUAWEI, a função de economia de bateria do dispositivo impede que os apps abram ao ligar.** Nesse caso, a apresentação não aparece ao ligar o dispositivo, e **a tela também não liga na próxima hora de início** (até o app ser aberto uma vez). Na HUAWEI (Android 9), em “Configurações” → “Bateria” → “Inicialização de apps” do dispositivo, desligue a chave de “ReusePhotoFrame” (passa para “Gerenciar manualmente”), deixe “Inicialização automática” ligada na janela que aparece e toque em “OK”. Em outros modelos, se houver uma configuração chamada “Inicialização automática”, “Início em segundo plano” ou parecida, permita este app
  - Conforme o modelo, pode levar cerca de 2 minutos após ligar para a apresentação aparecer (cerca de 1 minuto e 40 segundos numa HUAWEI com Android 9)
- **Para ligar a tela na hora de início, é preciso permitir algumas coisas nas configurações do dispositivo** (Android 10 e posteriores). Se faltar algo, a tela do temporizador mostra “Para ligar a tela na hora de início, permita o seguinte nas configurações do dispositivo (toque para abrir as configurações)” com os botões abaixo. Toque num botão, permita este app na tela que se abre e volte para a tela do temporizador com “Voltar”; a mensagem desaparece

  | Botão | O que permite |
  |---|---|
  | “Sobrepor a outros apps” | Android 10 e posteriores. Sem isso, a tela não abre na hora de início (mesmo que o app tenha ficado aberto e a tela tenha desligado). Também não abre ao ligar o dispositivo. No Android 11 e posteriores, o botão abre uma lista de apps: procure “ReusePhotoFrame”, toque nele e permita |
  | “Alarmes e lembretes” | Android 12 e posteriores. Sem isso a apresentação começa mesmo assim, mas pode atrasar alguns minutos |

- **Em dispositivos HUAWEI, HONOR, Xiaomi, OPPO, realme, OnePlus e vivo, enquanto o temporizador está em uso, a tela do temporizador mostra “Neste modelo, as configurações de economia de bateria podem impedir que a apresentação apareça após reiniciar e que a tela ligue na hora de início. Na tela que se abre, permita a inicialização automática deste app (na HUAWEI, em “Inicialização de apps”, desligue a chave deste app, deixe “Inicialização automática” ligada e toque em “OK”). Se já permitiu, pode deixar assim” com o botão “Abrir configurações de inicialização automática”** (veja “Inicialização de apps” da HUAWEI acima). O botão abre a tela de configurações de inicialização automática do dispositivo (“Inicialização de apps” na HUAWEI). Permita este app e volte para a tela do temporizador com “Voltar”. Se no seu modelo essa tela não puder abrir, abre-se em vez disso a tela “Informações do app” deste app; procure ali um item como “Bateria”
  - O app não consegue saber se você permitiu, por isso **a mensagem continua aparecendo mesmo depois de permitir**. Se já permitiu, pode deixar assim
  - Na HUAWEI (Android 9), na lista “Inicialização de apps” que se abre, desligue a chave de “ReusePhotoFrame” (passa para “Gerenciar manualmente”), deixe “Inicialização automática” ligada na janela que aparece e toque em “OK”
  - Na OPPO (Android 16), o botão abre a tela “Informações do app”. No único dispositivo testado, com os dois itens da tabela acima permitidos, a tela ligou na hora de início e a apresentação apareceu cerca de 2 minutos depois de ligar o dispositivo, sem precisar mudar nada aqui

- No Android 5.0 e posteriores, enquanto o temporizador está em uso, aparece um ícone de despertador na barra de status (a próxima hora de início)
- O temporizador funciona pelo relógio do dispositivo. Verifique se a data, a hora e o fuso horário do dispositivo estão corretos
- **O app não desliga nem liga o próprio dispositivo** (os apps não podem). O dispositivo pode ficar ligado à tomada enquanto a apresentação está parada

### Eventos de hoje (Google Agenda)
{: id="eventos-de-hoje-google-agenda"}

**Os eventos, datas comemorativas e aniversários de hoje do Google Agenda podem ser exibidos num quadro semitransparente no canto superior direito das fotos.** Por padrão não são exibidos.

1. Toque em “**Eventos: Desligados**” na tela de configurações e escolha “**Exibir os eventos de hoje**”
2. No Android 6.0 e posteriores, é pedida a permissão para ler a agenda. Toque em “Permitir”
3. Aparece “**Exibir os eventos de qual conta do Google?**” com a lista das contas do Google deste dispositivo. **Basta tocar na conta com os eventos que quer exibir**
4. Para exibir os eventos de uma conta que não está na lista, toque em “**Adicionar uma conta do Google (fazer login)**” no fim da lista. Abre-se a tela “Adicionar conta” do Android; faça login no Google ali. Ao voltar para esta tela com “Voltar”, a lista aparece de novo

- Se não houver nenhuma conta do Google no dispositivo, aparece “Não há nenhuma conta do Google sincronizando uma agenda neste dispositivo. Faça login com uma conta do Google. Logo após o login, aguarde um pouco até a agenda sincronizar e escolha novamente”. Toque em “Adicionar uma conta do Google (fazer login)” e faça login
- **Logo após o login, pode levar alguns minutos até os eventos chegarem ao dispositivo (sincronização).** Se a conta não aparecer na lista, aguarde um pouco, depois toque em “Eventos: Desligados” e escolha novamente
- **Em dispositivos com Android 4.3, talvez não seja possível adicionar uma nova conta do Google** (no único dispositivo testado, o login falhou na tela de login do Android; 2026-12-10). É possível exibir os eventos de uma conta que já esteja no dispositivo
- São lidos os eventos que chegaram ao dispositivo pela **sincronização da conta do Google do dispositivo**. Este app não vai buscá-los na Internet. Em “Configurações” → “Contas” do dispositivo, verifique se a sincronização de “Agenda” está ativada para essa conta
- **Os eventos adicionados no Google Agenda podem não chegar sozinhos ao dispositivo.** Em tablets antigos, a sincronização automática pode estar desativada ou parada há muito tempo (nos dispositivos com Android 4.3 e 9 que testamos, os eventos só chegaram depois de sincronizar à mão). Abra “Configurações” → “Contas” → “Google” → essa conta e toque em “Sincronizar agora” para recebê-los. Se for colocar o dispositivo como porta-retratos, **ative a sincronização automática** em “Configurações” → “Contas”
- Só são exibidas as agendas da conta escolhida que estão configuradas para “aparecer” no app Google Agenda. Para ocultar uma agenda, desative a exibição dela no app de agenda

O quadro no canto superior direito mostra itens como estes.

| O que aparece | Significado |
|---|---|
| Dia inteiro Aniversário | Um evento de dia inteiro (datas comemorativas, aniversários, etc.; as repetições anuais também são exibidas). No topo da lista |
| 10:00 Dentista | Um evento que começa hoje às 10:00. Ordenados pela hora de início. **Os eventos que já terminaram desaparecem** |
| Até 6:00 Plantão noturno | Um evento que vem de ontem e termina hoje às 6:00 |
| (Sem título) | Um evento sem título |
| Mais 2 | Se houver muitos eventos, são exibidos até 5 e o resto só como número |
| Não é possível exibir os eventos porque falta a permissão para ler a agenda | No Android 6.0 e posteriores, a permissão foi negada ou retirada nas “Configurações” do dispositivo. Veja o §6 |

- São exibidos apenas **os eventos de hoje**. Quando o dia muda (depois da meia-noite), são substituídos pelos do dia seguinte. O app lê de novo a cada minuto, por isso os eventos adicionados à agenda são exibidos assim que chegam ao dispositivo pela sincronização
- Se não houver eventos hoje, o quadro não é exibido
- Não são exibidos enquanto o temporizador mantém a apresentação parada (tela preta)
- **Quando a apresentação é exibida sobre a tela de bloqueio na hora de início do temporizador (“Temporizador” no §5), os eventos de hoje também são exibidos sobre a tela de bloqueio.** Mesmo com PIN na tela de bloqueio, qualquer pessoa diante do dispositivo pode ver os eventos de hoje. Se houver eventos que não quer mostrar, oculte essa agenda no app Google Agenda ou escolha não exibir os eventos
- Em modelos sem o sistema de agenda (apps do Google) que não conseguem abrir a tela “Adicionar conta”, aparece “Este dispositivo não consegue abrir a tela para adicionar uma conta do Google”

## 6. Solução de problemas
{: id="6-solução-de-problemas"}

| O que aconteceu | O que fazer |
|---|---|
| Aparece “Nenhuma foto ou vídeo encontrado. Escolha as pastas novamente” | Verifique se as pastas marcadas contêm fotos e vídeos num formato que possa ser exibido (§1). Marque as pastas que os contêm |
| Aparece “Nenhuma foto ou vídeo encontrado” depois de atualizar o dispositivo para o Android 11 | A forma de escolher pastas até o Android 10 deixa de funcionar a partir do 11. Toque em “Escolher pastas de fotos e vídeos”, adicione de novo as pastas com “Adicionar pasta” e toque em “Usar estas”. As pastas escolhidas até o Android 10 desaparecem então da lista |
| Na tela de configurações ou na apresentação aparece “Não é possível abrir as pastas porque falta a permissão para ler fotos” (Android 6.0 a 10) | A permissão “Armazenamento” deste app foi retirada nas “Configurações” do dispositivo. Permita de novo como na linha seguinte |
| Aparece “Não é possível abrir as pastas porque falta a permissão para ler fotos” ou “Sem permissão para ler fotos, as pastas deste dispositivo não podem ser lidas. Ainda assim, é possível adicionar pastas compartilhadas de um NAS” (Android 6.0 a 10) | Toque de novo em “Escolher pastas de fotos e vídeos” e depois em “Permitir”. Se tiver escolhido “Não perguntar novamente”, permita “Armazenamento” em “Configurações” → “Apps” → “ReusePhotoFrame” → “Permissões” |
| A árvore mostra “O armazenamento do dispositivo não foi encontrado” (Android 4.3 a 10) | O armazenamento do dispositivo não pode ser lido. Se o dispositivo estiver conectado a um computador como “armazenamento USB”, desconecte. Reinicie o dispositivo |
| O cartão SD não aparece (Android 4.3 a 10) | Em alguns modelos, o local do cartão SD não é encontrado. Por enquanto não pode ser escolhido; informe o nome do modelo ao desenvolvedor |
| Ao tocar no nome de uma pasta, só desaparece o “＋” e nada aparece | Essa pasta não tem mais pastas dentro (ou as regras do dispositivo não permitem olhar dentro). Se tiver fotos, basta marcar essa pasta |
| Depois de escolher Por data de captura, “Lendo fotos…” fica muito tempo | Cada foto é aberta para ler a data de captura. Com muitas fotos, demora em dispositivos antigos. Aguarde, ou escolha a ordem Aleatória ou Por nome na tela de configurações |
| A contagem demora muito | Com muitas fotos, demora em dispositivos antigos. Desmarcar as pastas que não são exibidas acelera (as pastas desmarcadas não são lidas) |
| Não é possível tocar em “Iniciar apresentação” | Aguarde o fim da contagem das fotos. Se mesmo depois continuar sem poder tocar, não há fotos nem vídeos nos locais |
| A apresentação mostra “Não há fotos nem vídeos para exibir. Toque na tela e escolha as pastas novamente em “Configurações”” | As fotos e os vídeos foram excluídos, o cartão SD foi retirado, ou nenhum pode ser lido ou reproduzido. Toque na tela, escolha “Configurações” no menu e verifique o número de fotos |
| A tela de configurações mostra “Não é possível contar porque o NAS não está acessível. Verifique a alimentação do NAS e o Wi-Fi” | As fotos e os vídeos estão apenas num NAS e não é possível acessá-lo. Verifique a alimentação do NAS e o Wi-Fi e abra de novo a tela de configurações para contar (não é preciso escolher os locais novamente) |
| Aparece “(inacessível)” depois do nome do NAS | O NAS está desligado, o dispositivo não está no Wi-Fi de casa ou a senha do NAS foi alterada. Verifique a alimentação e o Wi-Fi e toque no nome (para lê-lo de novo). Se tiver alterado a senha, toque no nome sem soltar e escolha “Alterar nome de usuário e senha” |
| A apresentação mostra “Não é possível acessar o NAS. Verifique a alimentação do NAS e o Wi-Fi. As fotos aparecerão assim que ele estiver acessível” | O NAS está desligado ou em repouso, ou o dispositivo não está no Wi-Fi de casa. Quando a alimentação e o Wi-Fi estiverem bem, começa em menos de um minuto. **Se aparecer mesmo com a alimentação e o Wi-Fi bem**, uma pasta dos locais no NAS foi renomeada ou excluída, ou a senha do NAS foi alterada. Toque na tela, escolha “Configurações” e escolha novamente as pastas de fotos e vídeos na tela da árvore (para a senha, toque no nome do NAS sem soltar e escolha “Alterar nome de usuário e senha”; para uma pasta, toque em “Remover” no NAS e adicione-o de novo) |
| As fotos do NAS deixam de aparecer na apresentação (só aparecem as do dispositivo) | Não é possível acessar o NAS (como na linha anterior). Assim que estiver acessível, as fotos dele são exibidas a partir da volta seguinte |
| A tela fica preta por cerca de 20 segundos num vídeo do NAS e depois passa ao próximo | A leitura do NAS está lenta demais e a reprodução não começa. Em dispositivos antigos por Wi-Fi, vídeos grandes (4K, etc.) podem não ser lidos a tempo. Reduza-os (mp4 H.264 em Full HD ou menos) ou retire-os dos locais. Se os vídeos do dispositivo são reproduzidos mas os do NAS não, verifique também se o NAS está acessível (linhas anteriores) |
| Algumas fotos não são exibidas | As fotos danificadas e as de outros formatos (§1) são puladas. Verifique se abrem num computador |
| A tela fica preta por cerca de 20 segundos num vídeo e depois passa ao próximo | Há um vídeo que não começa (ou trava). O app espera 20 segundos e o pula. Tenta de novo a cada volta, por isso a tela fica preta todas as vezes. Converta-o para mp4 H.264 ou retire-o dos locais (§1) |
| A tela não desliga à noite (depois da hora de fim do temporizador) | Verifique se a tela está preta. Se estiver, o tempo limite da tela do dispositivo está em “Nunca”. Defina entre 1 e 30 minutos em “Configurações” → “Tela” (“Temporizador” no §5). Se não estiver preta, verifique na tela do temporizador se “Usar o temporizador” e esse dia estão marcados e se a hora do dispositivo está correta |
| A apresentação não aparece ao ligar o dispositivo, mesmo dentro de um intervalo de início | Aguarde cerca de 2 minutos. Se continuar sem aparecer, a função de economia de bateria do dispositivo está impedindo (HUAWEI, etc.). Toque em “Abrir configurações de inicialização automática” na tela do temporizador, ou permita a “Inicialização automática” deste app em “Configurações” → “Bateria” → “Inicialização de apps” ou parecido (“Temporizador” no §5). Até permitir, abra o app uma vez depois de ligar o dispositivo, e a tela ligará a partir da próxima hora de início |
| A apresentação não aparece de manhã (na hora de início) | No Android 10 e posteriores, verifique se a tela do temporizador mostra “Para ligar a tela na hora de início…” e, se sim, toque no botão para permitir. Verifique também na tela do temporizador se “Usar o temporizador” e esse dia estão marcados e se a hora do dispositivo está correta |
| Depois de escolher “Exibir os eventos de hoje”, a lista de contas ou os eventos não aparecem | Em “Configurações” → “Contas” → “Google”, verifique se a sincronização de “Agenda” está ativada para essa conta. Logo após o login, aguarde alguns minutos e escolha novamente. Se os eventos de hoje também não aparecem no app de agenda, a sincronização do dispositivo está parada; abra essa conta e toque em “Sincronizar agora” (“Eventos de hoje” no §5). Se os eventos aparecem no app de agenda mas não aqui, verifique se a agenda está configurada para “aparecer” no app de agenda |
| Aparece “Não é possível exibir os eventos porque falta a permissão para ler a agenda” (Android 6.0 e posteriores) | Toque de novo em “Eventos: Desligados”, escolha “Exibir os eventos de hoje” e toque em “Permitir”. Se tiver escolhido “Não perguntar novamente”, permita “Agenda” em “Configurações” → “Apps” → “ReusePhotoFrame” → “Permissões” |
| Os eventos não aparecem num dispositivo antigo (Android 4.x) | A sincronização da agenda da conta do Google funcionou mesmo num dispositivo com Android 4.3 (2026-12-08). Mas, se a sincronização automática estiver desativada, os eventos não chegam. Ative-a em “Configurações” → “Contas”, ou toque em “Atualizar” no menu do app de agenda. Verifique se os eventos de hoje aparecem no app de agenda. Se não conseguir adicionar uma nova conta, escolha uma que já esteja no dispositivo (“Eventos de hoje” no §5) |
| O manual do usuário ou a política de privacidade de “Sobre este app” não abre e aparece “Sua conexão não é particular” ou parecido (dispositivos anteriores ao Android 7.1) | Os dispositivos antigos não conseguem verificar o certificado do site que hospeda as páginas (GitHub Pages) (verificado com o Chrome num dispositivo com Android 4.3 em 2026-12-09. Não é um problema do app; veja o aviso exibido antes de abrir). Abra as mesmas páginas ([Manual do usuário](https://publicappssuu.github.io/ReusePhotoFrame-Docs/pt/manual/), [Política de privacidade](https://publicappssuu.github.io/ReusePhotoFrame-Docs/pt/privacy-policy/)) no navegador de um smartphone ou computador |
| Alguns vídeos não são exibidos | Os vídeos que o dispositivo não consegue reproduzir são pulados (§1, §5). Dispositivos antigos podem não reproduzir vídeos de smartphones recentes (H.265, etc.). Converta-os para mp4 H.264 num computador, por exemplo |

## 7. Fotos e informações pessoais
{: id="7-fotos-e-informações-pessoais"}

Para mais detalhes, veja a [Política de privacidade](https://publicappssuu.github.io/ReusePhotoFrame-Docs/pt/privacy-policy/) (também pode ser aberta em “Sobre este app” na tela de configurações).

- Este app **apenas lê** as fotos e os vídeos. Nunca os altera nem os exclui
- As fotos e os vídeos não são enviados para fora do dispositivo (para a Internet)
- As configurações, como os locais escolhidos, não são incluídas nos backups do Android (na nuvem ou na transferência para um dispositivo novo). Escolha-as novamente num dispositivo novo
- O nome de usuário e a senha do NAS são guardados dentro deste app (sem criptografia; §4). Se fizer login com **um usuário do NAS que só pode ler as fotos**, as fotos no NAS não podem ser excluídas nem alteradas, mesmo que os dados de acesso vazem do dispositivo
- O app só se comunica com o NAS dentro da rede local de casa. Nada é enviado para a Internet
- Os eventos de hoje são **apenas lidos** da agenda do dispositivo (os eventos nunca são adicionados nem excluídos). Os eventos e os nomes das contas não são enviados para fora do dispositivo. O login no Google é feito nas telas do Android, e este app nunca vê a senha
- Os vídeos do NAS são reproduzidos por meio de um retransmissor dentro do app. O retransmissor **só pode ser acessado de dentro deste dispositivo**, por isso outros apps não conseguem ler o conteúdo do NAS
