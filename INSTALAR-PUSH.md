# Como ligar a leitura dos e-mails de push (Projudi/TJPR)

O sistema lê os e-mails automáticos do Projudi (`projudisistema@tjpr.jus.br`) no Gmail da **conta dona do Apps Script**, que é a mesma conta da planilha. Cada aviso vira uma linha no quadro de novidades do Painel, marcada com 📧, praticamente no mesmo dia.

Como os e-mails chegam no Gmail de cada advogado, primeiro cada um encaminha esses e-mails para a conta do escritório. Se algum advogado usa a própria conta dona do script, pode pular a parte A.

## Parte A: encaminhamento (cada advogado, no próprio Gmail)

### A1. Autorizar o encaminhamento para a conta do escritório
1. No Gmail do advogado, clique na **engrenagem** › **Ver todas as configurações** › aba **Encaminhamento e POP/IMAP**.
2. Clique em **Adicionar um endereço de encaminhamento** e digite o e-mail da conta do escritório, a dona da planilha.
3. O Google manda um **código de confirmação para a conta do escritório**. Abra o Gmail do escritório, copie o código, volte e cole em **Verificar**. Ou clique no link do e-mail de confirmação.
4. **Não** precisa ligar "Encaminhar uma cópia de todos os e-mails". Deixe em **Desativar encaminhamento**, porque só os e-mails do Projudi serão encaminhados, pelo filtro abaixo.

### A2. Criar o filtro só para o Projudi
1. Na barra de pesquisa do Gmail, clique no ícone de **opções** (à direita da barra).
2. No campo **De**, escreva `projudisistema@tjpr.jus.br` e clique em **Criar filtro**.
3. Marque **Encaminhar para** e escolha o e-mail do escritório. Se quiser, marque também **Aplicar o marcador** "Projudi" para organizar.
4. Clique em **Criar filtro**.

A partir daí, cada e-mail novo do Projudi chega também na conta do escritório, com o remetente original. E-mails antigos não são reenviados.

## Parte B: no Apps Script (uma vez só)

1. Crie um arquivo de script chamado `PushEmail` (**+** › **Script**) e cole o conteúdo de [`PushEmail.gs.txt`](PushEmail.gs.txt).
2. Troque o conteúdo de **MovimentacoesCNJ.gs** por [`MovimentacoesCNJ.gs.txt`](MovimentacoesCNJ.gs.txt) e o de **PainelCNJ.html** por [`PainelCNJ.html.txt`](PainelCNJ.html.txt). Salve.
3. Quando já houver pelo menos um e-mail do Projudi encaminhado, escolha a função **testarLeituraPush** e clique em **Executar**. O Google vai pedir permissão para ler o Gmail: autorize. O registro mostra o que o sistema entendeu de cada e-mail, **sem gravar nada**. Mande um print para conferência.
4. Escolha **lerEmailsPush** e clique em **Executar**, para lançar os e-mails dos últimos 30 dias.
5. Escolha **instalarRotinaPush** e clique em **Executar**. A partir daí, a leitura acontece sozinha a cada 30 minutos.
6. Publique: **Implantar › Gerenciar implantações** › lápis › **Nova versão** › **Implantar**.

## Como aparece na tela
- No Painel, a linha mostra a data do e-mail, o processo e o resumo. Por exemplo: "Intimação lida automaticamente (decurso de 10 dias): DEFERIDO O PEDIDO (de 01/12/2026)".
- Se o número não estiver cadastrado na aba PROCESSOS, a linha aparece com o aviso **"processo não cadastrado"**.
- Na tela do processo, essas linhas aparecem no mesmo quadro, com a fonte "E-mail Projudi TJPR".

## Próximos tribunais
Para cada tribunal novo, mandem 2 ou 3 e-mails de exemplo e eu acrescento na lista `PUSH_FONTES` do arquivo `PushEmail.gs`. Depois, cada advogado só cria mais um filtro (passo A2) com o remetente desse tribunal.
