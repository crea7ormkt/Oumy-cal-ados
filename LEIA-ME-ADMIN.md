# Oumy Calçados: como atualizar o catálogo

O site funciona de **dois jeitos**. Escolha um (o site detecta sozinho):

| | **A) Catálogo embutido (padrão, sem Firebase)** | **B) Firebase (opcional)** |
|---|---|---|
| Quando vale | `js/firebase-config.js` vazio | `js/firebase-config.js` preenchido |
| Onde ficam os produtos | no arquivo `js/catalogo.js` e na pasta `img/` | no Firestore |
| Como edita | no computador, abrindo o `index.html` e entrando em `#admin`; depois **Exportar** | painel online com login real |
| Pedidos no painel e baixa de estoque | **não tem** (o pedido vai direto ao WhatsApp) | tem |
| Custo/conta | nenhuma conta | projeto Firebase |

## A) Catálogo embutido: passo a passo
1. Descompacte o zip do site e **abra o `index.html` no seu computador** (duplo clique, no Chrome). No fim do endereço acrescente `#admin` (ou digite `index.html#admin`).
2. Não existe login: o editor só abre no seu computador e **fica desativado no site publicado** (se alguém abrir `/#admin` no site de verdade, aparece só um aviso).
3. Cadastre ou edite produtos (nome, preço, cores, **quantidade por tamanho**, até 3 fotos com ajuste de enquadramento), e na aba **Site** os textos, o pop-up, os banners e a foto da loja. Tudo vai para um **rascunho guardado neste navegador**.
4. Toque em **Exportar para publicar (.zip)**. O zip traz `js/catalogo.js`, as fotos em `img/` e um `LEIA-ME-PUBLICAR.txt`.
5. Copie a pasta `js` e a pasta `img` do zip para dentro da pasta do site, aceitando substituir, e **arraste a pasta do site no Netlify** de novo.
6. Antes de exportar uma segunda vez, use sempre a pasta do site que já tem o último `catalogo.js`. Se trocar de computador, copie a pasta atualizada.

### Limites do modo embutido
- **Não há banco de dados nem login.** Quem não está no seu computador não consegue editar nada, e o site publicado só muda quando você envia uma pasta nova.
- **O estoque não baixa sozinho** quando o cliente pede. O site limita a quantidade ao que você informou, mas depois de vender você precisa ajustar os pares e exportar de novo.
- **Pedidos não ficam registrados** no painel (a conversa do WhatsApp é o registro).
- O rascunho fica no navegador e pode ser apagado se você limpar os dados do Chrome. **Exporte logo depois de editar.** "Descartar rascunho" volta ao último `catalogo.js`.
- As fotos são reduzidas (~200 KB cada) e exportadas como arquivos em `img/`. Não troque o nome desses arquivos.
- Testado aqui no Chrome (Playwright) com o zip exportado carregado num endereço de "site hospedado". Não foi testado em Safari/Firefox nem no Netlify real.

## B) Firebase: ligando o login real
O painel online (`/#admin`) usa **Firebase Authentication (e-mail e senha)** + **Cloud Firestore**.
Enquanto `js/firebase-config.js` não estiver preenchido, vale o modo A e o login real não existe (não há senha embutida no código).

## Passo a passo
1. Em https://console.firebase.google.com crie um projeto (plano gratuito Spark serve para começar).
2. **Authentication > Sign-in method**: ative **E-mail/senha**. Não ofereça cadastro público (o site não tem tela de cadastro).
3. **Authentication > Users > Add user**: crie o usuário administrador com senha forte (12+ caracteres, única). Copie o **UID** dele.
4. **Firestore Database > Criar banco** (modo produção). Crie a coleção `admins` e um documento cujo **ID seja o UID** copiado (pode ter qualquer campo, ex.: `role: "admin"`).
5. **Firestore > Regras**: cole o conteúdo de `firestore.rules` e publique.
6. **Configurações do projeto > Seus apps > Web**: copie o objeto de configuração para `js/firebase-config.js` (apiKey web é pública por design; quem protege os dados são as regras acima).
7. **Authentication > Settings > Domínios autorizados**: adicione só o domínio do site.
8. (Recomendado) Ative **App Check** e restrinja a API key ao domínio do site no Google Cloud Console.
9. Publique o site com `_headers` (Netlify/Cloudflare Pages). Entre em `/#admin`, faça login e use "Carregar modelos de exemplo" ou cadastre os produtos reais.
10. Backup: agende exportações do Firestore (Console > Firestore > Importar/Exportar) e guarde cópia do `firestore.rules`.

## Segurança — o que é e o que não é
- Permissões são aplicadas **no servidor** (regras do Firestore): quem não está em `admins/` não escreve, mesmo que altere o front-end.
- Limite de tentativas: o painel bloqueia temporariamente após 5 erros e o Firebase aplica limite próprio no servidor.
- Sessão apenas da aba (encerra ao fechar) e logout automático após 30 min sem uso.
- Recuperação de senha por e-mail com mensagem genérica.
- Não há garantia de site "inviolável". Mantenha senhas fortes, ative verificação em duas etapas na conta Google do projeto e revise acessos periodicamente.

## O que o painel faz
- **Produtos:** cadastrar, editar, excluir, ocultar/mostrar; público (Kids/Adultos), categoria, cores, preço e preço antigo, descrição, selo "Lançamento", até 3 fotos (reduzidas automaticamente; a 1ª é a capa) e **estoque por tamanho** (disponível / últimos pares / esgotado / não tem).
- **Pedidos:** cada clique em "Finalizar/Pedir pelo WhatsApp" registra uma intenção de compra (itens, total, nome opcional). Você muda o status (Novo, Em atendimento, Vendido, Cancelado). Os números de "Vendido no mês" contam só o que você marcar como Vendido.
- Fotos ficam dentro do documento do produto (limite do Firestore: 1 MB por documento; cada foto é limitada a ~200 KB). Para um catálogo grande com muitas fotos, o ideal é migrar para Firebase Storage depois.
- O registro de pedidos aceita criação pública validada; para reduzir spam, ative o App Check.
- Contagem de estoque é por tamanho (disponível/últimos/esgotado), não por quantidade exata, e não baixa sozinha a cada pedido.

---

## Novidades (estoque por quantidade, aba Site, site limpo)

**Estoque por quantidade.** No cadastro do produto, digite quantos pares existem de cada tamanho. Vazio = não trabalha com esse tamanho; 0 = esgotado; 1 ou 2 = "últimos pares" (aparece assim para o cliente). Produtos antigos, sem quantidades, continuam funcionando sem controle; ao editar, a tela mostra uma estimativa para você conferir.

**Baixa automática.** Quando o cliente toca em "Enviar pedido no WhatsApp", o pedido é gravado e o estoque diminui na mesma operação. Reenviar o mesmo pedido não baixa de novo. Se outro cliente levou o último par, a sacola é ajustada e o cliente toca em enviar outra vez. No painel (aba Pedidos) aparece "✓ Baixa no estoque feita" ou "⚠️ Faltou estoque". Marcar o pedido como **Cancelado** devolve os pares; reativar tira de novo.

**Aba Site.** Edita a frase e o botão da tela de entrada (liga/desliga), os textos da capa e a mensagem padrão do WhatsApp. É só texto: as imagens e o título principal da capa continuam fixos. Guarda em `config/site`. "Restaurar textos originais" pede um segundo toque para confirmar.

**Site limpo.** Em qualquer domínio que não seja a prévia (Netlify ou domínio próprio), os produtos e avisos de exemplo não aparecem. Sem produtos cadastrados, a loja mostra "Novidades chegando" com botão do WhatsApp. Categorias sem produto não aparecem.

**Regras do Firestore.** Cole de novo o conteúdo de `firestore.rules` (Firestore › Regras › Publicar). Elas passaram a permitir: (1) a baixa de estoque feita pelo cliente, só nos campos `stock` e `lastOrder`, sem aumentar nenhum tamanho, sem ficar negativo e exigindo o pedido gravado junto; (2) leitura pública e escrita só do lojista em `config/site`.

### Limites que você precisa saber
- As regras novas **não foram executadas num emulador do Firebase** aqui; o fluxo foi testado com um Firebase simulado. Teste com um pedido real logo depois de publicar.
- A baixa é feita pelo navegador do cliente, com as regras acima como trava. Não substitui um backend (ex.: Cloud Functions). Quem tiver acesso técnico pode, no máximo, tirar pares do estoque de um produto que tenha quantidade, nunca aumentar.
- Pedidos antigos (sem baixa) não devolvem estoque ao cancelar.
- Fotos de produto seguem limitadas a ~200 KB cada.

### Pop-up e banners (aba Site)
- **Pop-up:** liga/desliga, etiqueta, título, mensagem, texto do botão e destino do botão (Kids, adulta, lançamentos, ofertas ou WhatsApp). Vem **ligado** com um aviso informativo (pedido pelo WhatsApp e endereço da loja), sem desconto nem promessa. Para uma promoção, só edite com informação verdadeira. Aparece uma vez por visita, depois da abertura; se você mudar o texto, ele volta a aparecer. "Ver pop-up agora" mostra como ficou antes de salvar.
- **Banners editáveis:** capa da loja (etiqueta, texto, botões), faixa animada (3 palavras, liga/desliga) e banner da linha adulta (etiqueta, título, mensagem, botão). Só textos: as imagens e o título grande da capa continuam fixos.
- **Regras:** cole de novo o `firestore.rules` (a coleção `config/site` agora aceita `pop`, `band` e `adb`). Se o destino do botão não tiver produtos, o botão leva para o catálogo completo.

### Foto da loja e 3 fotos por produto
- **Foto da loja:** painel › aba **Site** › "Visite a loja: foto". Escolha a foto (reduzida automaticamente para ~200 KB), escreva uma legenda se quiser e toque em **Salvar alterações**. Ela aparece no lugar do cartão roxo da seção "Visite a loja". "Remover foto" volta ao cartão original. Cole de novo o `firestore.rules` (a coleção `config/site` agora aceita `loja`).
- **Produto:** o cadastro tem 3 espaços de foto (Capa, Foto 2, Foto 3). A primeira é a capa. No site, o cliente vê as miniaturas, setas ‹ › e pode deslizar o dedo para trocar de foto.

- **Ajustar a foto:** ao escolher uma foto (produto ou loja) abre um editor: arraste a foto, use as setas ↑ ↓ ← → ou o zoom (todo à esquerda mostra a foto inteira). Toque em **Usar foto** para confirmar; **Cancelar** descarta.

### SEO, compartilhamento e acessibilidade (Growth / Development / Design)
- **Busca (Google):** título e descrição curtos, dados estruturados `ShoeStore` (nome, endereço, WhatsApp, Instagram) e `robots.txt`. Só usei dados reais que você passou. Sem avaliações nem números inventados.
- **Falta para completar o SEO** (depende do seu domínio): link canônico, `sitemap.xml` (com o endereço do site) e imagem de compartilhamento `og:image` com endereço completo. Cadastre também a loja no **Google Meu Negócio** (é o que mais ajuda a aparecer em "calçados infantis no Brás").
- **Link de produto:** no produto aberto, o botão **Compartilhar** usa o compartilhamento do celular (ou copia o link). O link `…/#p=ID` abre direto no produto.
- **Carregamento:** enquanto o catálogo carrega aparece um esqueleto animado; se falhar, aparece "Não conseguimos carregar o catálogo" com "Tentar de novo" e WhatsApp.
- **Cores e toque:** todos os textos passam no contraste AA e os botões têm 44 px. Detalhes em `DESIGN-SYSTEM.md`.

---

## Varejo e atacado

**Na loja.** Acima do catálogo há a chave **Varejo | Atacado**. No atacado, os modelos com preço de atacado mostram esse preço (com o de varejo menor embaixo); os que não têm continuam com o preço de varejo. A sacola mostra o total no atacado e só deixa enviar o pedido com o **mínimo de 6 pares** (pode misturar modelos, cores e tamanhos). A mensagem do WhatsApp sai com "pedido no *atacado*" e a linha "*Compra:* Atacado". O cliente pode trocar de modo a qualquer momento, inclusive dentro da sacola.

**No painel.** O cadastro do produto tem **Preço varejo** e **Preço atacado (opcional)**. Deixe o atacado vazio se o modelo não vende no atacado. Ele precisa ser menor que o de varejo. Na lista aparece "atacado R$ …", e na aba Pedidos cada pedido mostra **Atacado** ou **Varejo**.

**Mínimo do atacado.** Fica em `atacadoMin` no começo do código (`index.html`, bloco CONFIG). Hoje: 6 pares.

**Regras do Firestore.** Esta atualização exige colar de novo o `firestore.rules` (Firestore › Regras › Publicar): ele passou a aceitar o campo `w` (preço de atacado) nos produtos e o campo `m` (atacado) nos pedidos. Sem isso, salvar um produto com preço de atacado dá erro e o pedido de atacado não fica registrado no painel.

---

## Categorias, tamanhos de bebê e "Repetir para todos"

**Categorias novas.** No cadastro do produto, em **Categoria**, escolha **＋ Nova categoria…**, digite o nome (ex.: Bota, Sandália) e toque em **Criar categoria**. Ela aparece na loja (nos atalhos e nos filtros) assim que houver pelo menos um produto salvo nela. Para tirar uma categoria da loja, mude os produtos dela para outra categoria.

**Tamanhos.** Kids agora vai do **18 ao 33** (bebê a partir do 18). Adultos continua do 34 ao 44.

**Repetir para todos.** No estoque, digite a quantidade em um tamanho e toque em **Repetir para todos**: o mesmo número vai para todos os tamanhos. Para não vender um tamanho, apague o número dele.

**Regras do Firestore.** Esta atualização exige colar de novo o `firestore.rules` (Firestore › Regras › Publicar).
