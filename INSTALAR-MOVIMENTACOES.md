# Como instalar a busca automática de movimentações

Leva uns 20 minutos. Você só vai copiar e colar arquivos no Apps Script. A planilha não precisa ser mexida à mão: as abas novas (`ANDAMENTOS_CNJ` e `CNJ_CONTROLE`) são criadas sozinhas.

**Segurança:** o site que vocês usam no dia a dia (Google Sites) só muda no passo 9. Até lá, tudo é testado num endereço de teste. Se algo der errado, é só não fazer o passo 9.

## O que muda

- **Painel de controle:** novo quadro "Novidades dos processos (CNJ)", com as movimentações novas. As importantes (sentença, decisão, citação, intimação, audiência designada, trânsito em julgado) aparecem em vermelho.
- **Tela do processo:** novo quadro "Movimentações do CNJ", com o botão **Atualizar agora**.
- **Botão "+ Prazo":** abre o processo com o formulário de prazo já preenchido com a movimentação. Vocês só escolhem a data do prazo.
- **Cadastro de processo:** o sistema confere se o número CNJ está certo (dígito verificador) e avisa se não estiver.
- **E-mail às 7h:** resumo com prazos dos próximos 7 dias e movimentações novas. Só chega se houver algo.
- **Correção:** os contratos gerados voltam a preencher `{{SERVIÇOS}}`, `{{VALOR}}`, `{{PARCELAS}}` e `{{DATA_PAGAMENTO}}`.

## Passo a passo

### 1. Abra o editor do Apps Script
Abra a planilha do escritório e vá em **Extensões › Apps Script**.

> Antes de tudo: se vocês alteraram o código no Apps Script **depois** de enviar os arquivos para o GitHub, me avisem antes de continuar. Os arquivos novos foram feitos a partir da versão do GitHub.

### 2. Atualize o `Código.gs`
Clique em `Código.gs` na lista à esquerda, apague todo o conteúdo (`Ctrl + A` e `Delete`) e cole o conteúdo do arquivo [`Codigo.gs.txt`](Codigo.gs.txt) deste repositório. Salve com `Ctrl + S`.

### 3. Atualize o `index.html`
Faça o mesmo com o `index.html`, colando o conteúdo de [`index.html.txt`](index.html.txt).

### 4. Crie o arquivo `MovimentacoesCNJ`
Clique no **+** ao lado de "Arquivos" › **Script**. Dê o nome `MovimentacoesCNJ` (sem `.gs`, o Google coloca sozinho). Apague o que vier escrito e cole o conteúdo de [`MovimentacoesCNJ.gs.txt`](MovimentacoesCNJ.gs.txt). Salve.

### 5. Crie o arquivo `PainelCNJ`
Clique no **+** › **HTML**. Dê o nome exatamente `PainelCNJ`. Apague o que vier escrito e cole o conteúdo de [`PainelCNJ.html.txt`](PainelCNJ.html.txt). Salve.

### 6. Confira o fuso horário
Clique na **engrenagem** (Configurações do projeto) e veja se o fuso horário é **(GMT-03:00) Horário de Brasília / São Paulo**. Se não for, troque.

### 7. Teste a conexão
Volte ao editor (ícone `< >`), abra o arquivo `MovimentacoesCNJ`, escolha a função **testarConexoes** na lista ao lado do botão **Executar** e clique em **Executar**.

O Google vai pedir autorização, porque agora o sistema acessa a internet (CNJ), cria rotinas automáticas e envia e-mail. Clique em **Revisar permissões**, escolha a conta do escritório, depois em **Avançado › Acessar (não seguro)** e **Permitir**. Esse aviso aparece em todo script feito pelo próprio usuário.

No **Registro de execução**, embaixo, devem aparecer três linhas. **Me mande um print ou copie essas linhas**:
- `DataJud: OK...` é o essencial.
- `DJEN: ...` diz se dá para fazer a etapa 3 (intimações do Diário Eletrônico).
- `Conferência do número CNJ: OK...`

### 8. Experimente no endereço de teste
Vá em **Implantar › Testar implantações** e abra o link do **App da Web**. Esse endereço usa o código novo, sem afetar o site do escritório.
1. Abra um processo ativo e clique em **Atualizar agora** no quadro "Movimentações do CNJ".
2. Na primeira consulta, só as movimentações dos últimos 7 dias aparecem como novas. O histórico antigo entra como "já visto".
3. Volte ao Painel de controle e veja o quadro de novidades.

### 9. Ligue as rotinas e publique
1. No editor, escolha a função **instalarRotinas** e clique em **Executar**. Isso liga a consulta automática (a cada 2 horas) e o e-mail das 7h. Na primeira vez, o sistema leva algumas rodadas para passar por todos os processos.
2. Vá em **Implantar › Gerenciar implantações**, clique no **lápis**, em **Versão** escolha **Nova versão** e clique em **Implantar**. O endereço continua o mesmo, então o Google Sites já passa a mostrar a versão nova.

### 10. (Opcional) Quem recebe o e-mail
Por padrão, o resumo vai para a conta dona do script. Para mandar para os dois advogados: engrenagem › **Propriedades do script** › **Adicionar propriedade**, nome `EMAILS_RESUMO`, valor com os e-mails separados por vírgula.

## Se o CNJ trocar a chave de acesso
O `testarConexoes` vai dizer "a chave foi recusada". Copie a chave nova da [wiki do DataJud](https://datajud-wiki.cnj.jus.br/api-publica/acesso) e crie a propriedade do script `DATAJUD_API_KEY` com ela (mesmo caminho do passo 10). Não precisa mexer no código.

## Como desfazer
- **Antes do passo 9:** nada mudou no site. Para voltar o código, use **Implantar › Gerenciar implantações** (a versão publicada continua a antiga) ou cole de volta os arquivos antigos.
- **Depois do passo 9:** em **Implantar › Gerenciar implantações** › lápis, escolha a versão anterior e clique em **Implantar**. Para desligar as rotinas, vá no ícone do **relógio** (Acionadores) e apague `rotinaMovimentacoesCNJ` e `enviarResumoDiario`.

## Limites que vale saber
- O DataJud **não é em tempo real**. Os tribunais enviam os dados de tempos em tempos, então pode haver dias de atraso. **Não substitui** a conferência das intimações oficiais.
- Processos em segredo de justiça não aparecem, e STF não está na API pública.
- Os termos do CNJ permitem uso para fins legais e não comerciais, que é o caso do uso interno do escritório.
