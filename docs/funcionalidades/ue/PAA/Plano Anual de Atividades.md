## **Plano Anual de Atividades (PAA)**

O Plano Anual de Atividades (PAA) é o planejamento anual da Associação. Nele a Unidade Educacional registra as receitas previstas para o período, define as prioridades de aplicação desses recursos e as atividades previstas, gera o documento **Plano Anual** e registra a **Ata de Apresentação** da reunião em que o plano foi apresentado.

Este tutorial apresenta as funcionalidades do PAA na visão da Unidade Educacional, seguindo a ordem do processo: acesso, elaboração, geração dos documentos, ata e retificação.

O processo completo segue as etapas abaixo:

```mermaid
flowchart LR
    A[Elaborar novo PAA] --> B[Preencher receitas,<br>prioridades e relatórios]
    B --> C[Gerar prévia<br>opcional]
    C --> D[Gerar Plano Anual<br>versão final]
    B --> D
    D --> E[Preencher e<br>gerar a Ata]
    E --> F[PAA concluído]
    F -. ajustes .-> G[Retificar o PAA]
    G --> D
```

## **Permissões de acesso**

O que cada usuário pode fazer no PAA depende das permissões do seu perfil:

| Permissão | O que permite |
|---|---|
| Acesso ao PAA | Visualizar o menu **Plano Anual de Atividades**, consultar os PAAs, os relatórios, os documentos gerados e as atas. |
| Edição do PAA | Além da consulta: iniciar um novo PAA, cadastrar e alterar receitas, prioridades, textos e atividades, gerar a prévia e o documento final, editar e gerar a ata, iniciar e cancelar retificações. |

> Usuários **sem permissão de edição** não veem os botões de inclusão, alteração, exclusão e geração, ou os encontram desabilitados. Na tela inicial, o botão de elaboração fica bloqueado com a mensagem *"Você não tem permissão para iniciar a elaboração do PAA."*. Os PAAs já gerados podem ser consultados em **PAA vigente e anteriores**.

As permissões são atribuídas pela **Gestão de Usuários**.

!!! note "Funcionalidades habilitadas gradualmente"
    Algumas funcionalidades descritas aqui, como a próxima vigência, a retificação e a nova tela de receitas previstas, têm dependência da flag "paa-proxima-vigencia" habilitada. Se alguma opção não aparecer para a sua unidade, ela pode não ter sido habilitada.

## **Conceitos importantes**

### Período do PAA

Cada PAA pertence a um **Período do PAA**, cadastrado pela SME (por exemplo, *PAA 2026/2027*). Além das datas inicial e final, o período define o **mês/ano de elaboração**, que indica a partir de quando a elaboração do PAA daquele período pode ser iniciada.

Em relação à data atual, o período pode ser classificado como:

| Classificação | Descrição |
|---|---|
| **Vigente** | Período que contém a data atual. |
| **Próxima vigência** | Primeiro período após o vigente. Permite iniciar o PAA do ano seguinte antes do fim do período atual. |
| **Encerrado** | Período cuja data final já passou. |

### Carência do período encerrado

Depois que um período se encerra, ainda existe um prazo de **carência** para concluir o PAA daquele período. A carência vai até o **último dia do mês seguinte ao encerramento**(Ou consultar o arquivo sme_ptrf_apps/paa/constantes.py quanto às variávels `UNIDADE_CARENCIA_PERIODO_ENCERRADO` e `QUANTIDADE_CARENCIA_PERIODO_ENCERRADO` para validar a regra de negócio atual). Por exemplo, para um período encerrado em 30/04, a carência vai até 31/05.

- **Dentro da carência:** o período continua aparecendo para elaboração. É possível iniciar ou continuar o PAA, desde que o mês/ano de elaboração já tenha sido atingido (campo de data de abertura para elaboração do PAA no cadastro de Períodos do PAA, em Parametrizações ou via Admin(Quando já eistir PAA gerado, o Período fica bloqueado para alteração no frontend)).
- **Após a carência:** a elaboração do PAA do período encerrado deixa de ser oferecida. Se houver pendências, procure a SME para regularizar.


## Status do PAA
O PAA possui referência de 2 tipos de estados.
1. Status do PAA (Registro) - Estado que representa o PAA enquanto um registro de banco de dados
2. Status de Andamento do PAA - Estado que representa o fluxo de andamento atual de um PAA. Significa dizer qual o estado calculado do Plano Anual.

##### Status do PAA
| Status | Significado |
|---|---|
| **Não iniciado** | Ainda não existe nenhum Plano Anual criado no Período. |
| **Em elaboração** | O PAA foi criado (inclusive, quando PAA tem Plano gerado, e com ata pendente de geração, que, no Status de Andamento, representa o Gerado Parcialmente). |
| **Em Retificação** | O PAA foi aberto a uma retificação |
| **Gerado** | PAA foi Gerado finalmente (sem retificação) |
| **Retificado** | PAA foi Gerado finalmente (com retificação) |

##### Status de Andamento do PAA

| Status | Significado | O que é possível fazer |
|---|---|---|
| **Não iniciado** | Ainda não existe nenhum Plano Anual criado no Período. | - |
| **Em elaboração** | O PAA foi iniciado e o Plano Anual ainda não foi gerado. | Alterar receitas, prioridades, textos e atividades e gerar a prévia e o documento final. |
| **Gerado parcialmente** | O documento final do Plano Anual foi gerado, mas a ata ainda não. | Preencher e gerar a ata. O plano não pode mais ser alterado. |
| **Em Retificação** | Uma retificação do PAA está em andamento. | Alterar o PAA, gerar os documentos da retificação ou cancelar a retificação. |
| **Gerado** | O Plano Anual e a Ata de Apresentação foram gerados(Com ou sem Retificação). O PAA está concluído. | Consultar os documentos e, se necessário, retificar o PAA. |


> **Depois que o documento final do Plano Anual é gerado, o PAA não aceita mais alterações.** Para corrigir um PAA concluído, utilize a **retificação**.

## **Tela inicial: Elaborar novo PAA**

Ao acessar **Plano Anual de Atividades** no menu, são exibidos os períodos disponíveis para elaboração: o vigente, a próxima vigência e os encerrados dentro da carência. Cada período tem um botão que muda conforme a situação:

| Situação do período | Botão | Observação |
|---|---|---|
| Sem PAA e com o mês/ano de elaboração atingido | **Elaborar novo PAA** (habilitado) | Cria o PAA do período e abre a elaboração. |
| Sem PAA e antes do mês/ano de elaboração | **Elaborar novo PAA** (bloqueado) | Mensagem: *"A elaboração do PAA só pode ser iniciada a partir de MM/AAAA."* |
| PAA em elaboração | **Continuar elaboração** | Abre o PAA para continuar o preenchimento. |
| Plano Anual gerado e ata pendente | Bloqueado | O PAA passa a ser acessado em **PAA vigente e anteriores**, onde a ata é gerada. |
| PAA já elaborado (gerado ou em retificação) | Bloqueado | Acesse o PAA em **PAA vigente e anteriores**. |
| Usuário sem permissão de edição | Bloqueado | Não é possível iniciar nem continuar a elaboração. |

**Regras adicionais:**

- **Próxima vigência:** o PAA do próximo período só pode ser iniciado quando o mês/ano de elaboração desse período for atingido. A SME também pode exigir que o PAA vigente esteja em uma situação específica (por exemplo, já gerado). Nesse caso aparece a mensagem *"O PAA vigente ainda não está na situação exigida para iniciar a próxima vigência."*.
- **Períodos sobrepostos:** se houver erro no cadastro dos períodos, a elaboração fica bloqueada com a mensagem *"Há períodos de PAA sobrepostos. Procure a SME para regularizar o cadastro de períodos."*.
- **Sem período cadastrado:** é exibida a mensagem *"Não há período de PAA cadastrado para a data atual."*.

## **Elaboração do PAA**

A elaboração é organizada em abas:

1. Levantamento de Prioridades
2. Receitas previstas
3. Prioridades
4. Relatórios

### 1. Levantamento de Prioridades

A aba apresenta as orientações da SME para o levantamento das necessidades da Unidade. Pelo botão **Faça download do PDF** é possível baixar o formulário de levantamento.

> Esta aba não é exibida durante a retificação.

### 2. Receitas previstas

Aqui são registrados os valores que a Associação espera receber no período, separados por **Custeio**, **Capital** e **Livre Aplicação**. As receitas são organizadas em:

| Sub-aba | Conteúdo |
|---|---|
| **Ações PTRF** | Recursos das ações do PTRF. O valor considera o saldo reprogramado da prestação de contas somado à receita prevista informada. |
| **Ações PDDE** | Recursos dos programas e ações do PDDE. |
| **Recursos Próprios** | Recursos próprios da Associação, com descrição da atividade prevista, data prevista e valor estimado. |
| **Outros Recursos** | Outras fontes de recurso habilitadas pela SME para a unidade. |

Para cada recurso, utilize a ação de edição na tabela e informe os valores.

**Orientações:**

- Os valores devem ser maiores ou iguais a zero.
- Saldo reprogramado negativo não entra no cálculo e é considerado como R$ 0,00.

**Bloquear atualização de saldo (PTRF):** por padrão, o saldo reprogramado do PTRF é atualizado automaticamente conforme a prestação de contas. Com a opção **Bloquear atualização de saldo da PC**, o saldo fica congelado na data e hora do bloqueio e o cálculo das receitas previstas passa a usar esse valor. Ao **Desbloquear**, o saldo volta a ser atualizado. Se alguma prioridade for impactada pela atualização, o campo **valor** dessa prioridade precisa ser revisado.

### 3. Prioridades

Nesta aba são registrados os bens, materiais e serviços que a Associação pretende adquirir ou contratar com os recursos previstos.

**Resumo dos recursos:** no topo da aba, o quadro de resumo compara, por recurso e tipo de aplicação, o valor previsto, o valor já destinado às prioridades e o saldo restante.

**Adicionar prioridade:** o botão **Adicionar prioridade** abre o formulário com os campos:

- **Prioridade:** indica se o item é prioritário (Sim/Não).
- **Recurso:** PTRF, PDDE, Recursos Próprios ou Outros Recursos.
- **Ação** (para PTRF) ou **Programa** e **Ação** (para PDDE).
- **Tipo de aplicação:** Custeio ou Capital.
- **Tipo de despesa** e **Especificação do bem, material ou serviço**.
- **Valor total**.

**Outras ações disponíveis:**

- **Duplicar** uma prioridade existente para agilizar o cadastro. O saldo inicializa sem valor informado.
- **Editar** e **Excluir** prioridades. Também é possível selecionar várias e excluí-las em lote. A exclusão não pode ser desfeita.
- **Importar PAA anterior:** copia para o PAA atual as prioridades marcadas como prioritárias em um PAA anterior. Ao importar:
    - o PAA de origem precisa estar **gerado**;
    - o mesmo PAA não pode ser importado duas vezes;
    - se outro PAA já tiver sido importado, as prioridades dele são substituídas pelas do novo PAA escolhido, após confirmação;
    - a opção só aparece com o PAA em elaboração. Em retificação não é possível importar prioridades.

> O sistema avisa quando *"Existem prioridades sem Ação PTRF informada."* ou quando há valores zerados. Prioridades incompletas impedem a geração do documento final.

### 4. Relatórios

A aba **Relatórios** reúne as seções que compõem o documento Plano Anual:

| Seção | Conteúdo |
|---|---|
| **I. Introdução** | Texto padrão da SME, que pode ser complementado pela unidade. |
| **II. Objetivos** | Objetivos do PAA. É obrigatório informar pelo menos um. |
| **III. Componentes** | **Plano de Aplicação** (prioridades por recurso), **Plano Orçamentário** (valores de custeio, capital e livre aplicação) e **Atividades Previstas**(Separada em uma nova Seção sob flag "paa-receitas-previstas"). |
| **IV. Atividades Previstas** | **Atividades estatutárias** (reuniões ordinárias e extraordinárias, com descrição e data prevista) e **Recursos próprios**. |
| **Conclusão** | Texto de conclusão do PAA. |

Os componentes podem ser abertos em tela própria. Nela há atalhos para voltar ao ponto de origem, como *Voltar ao Plano de Aplicação*.

> Lembre-se de preencher as **datas das Atividades Previstas** antes de gerar o documento.

## **Geração do documento Plano Anual**

Na seção **Documentos** da aba Relatórios ficam os botões de geração do **Plano Anual**. O status da geração é exibido ao lado, e o arquivo pode ser baixado quando a geração terminar.

### Prévia

A **prévia** permite conferir o documento antes da versão final. Ela pode ser gerada quantas vezes for necessário enquanto o PAA estiver em elaboração.

### Versão final

Ao gerar a **versão final**, o sistema verifica se o PAA está completo. Se houver pendências, elas são listadas e o documento não é gerado:

| Pendência | Como resolver |
|---|---|
| *Prioridades – há recurso com saldo.* | Distribua todo o valor previsto nas prioridades até zerar o saldo de cada recurso no resumo. |
| *Prioridades sem ação e/ou valor total.* | Complete as prioridades sem ação ou sem valor. |
| *É necessário inserir o texto de introdução* | Preencha a seção Introdução. |
| *É necessário indicar pelo menos um objetivo no PAA* | Cadastre ao menos um objetivo. |
| *É necessário inserir o texto de conclusão* | Preencha a seção Conclusão. |

**Regras importantes:**

- A versão final não pode ser gerada enquanto houver uma prévia em processamento.
- A versão final só pode ser gerada **uma vez**. Depois disso, o PAA passa para **Gerado parcialmente** e não aceita mais alterações.
- Quando a SME exige que o PAA do período anterior esteja concluído, o documento não é gerado se essa condição não for atendida. Exemplos de mensagem: *"...o PAA anterior ainda não foi concluído"* ou *"...existe retificação em andamento do PAA anterior"*. (Detalhe técnico: Consultar constante `STATUS_PAA_ANTERIOR_EXIGIDOS_PARA_GERAR_DOCUMENTOS` para confirmar qual a regra de negócio atual. Em 30/11/2026, não há nenhuma exigência quanto ao status do PAA anterior para que o PAA subsequente possa realiza a geração dos documentos).
- Ao concluir a geração da versão final, o usuário é direcionado para **PAA vigente e anteriores**, onde é possível visualizar, editar e gerar a ata.

## **PAA vigente e anteriores**

Esta tela reúne os PAAs da Associação, com os documentos e as atas:

| Seção | Conteúdo |
|---|---|
| **Próxima Vigência** | PAA do próximo período. Só aparece quando o período da próxima vigência já foi cadastrado. |
| **Plano Vigente** | PAA do período vigente. |
| **Planos Anteriores** | PAAs de períodos anteriores(não considera período de carência). |

Em cada PAA é possível **visualizar** e **baixar** o documento Plano Anual e a ata, além de consultar as **retificações anteriores**.

## **Ata de Apresentação do PAA**

A ata registra a reunião em que o PAA foi apresentado à comunidade.

### Edição da ata

Pela opção de edição da ata, informe:

- **Informações da reunião:** tipo de reunião (Ordinária ou Extraordinária), data, local e abertura da reunião.
- **Participantes:** os membros da Associação presentes, carregados de acordo com a composição vigente na data da reunião. Também é possível incluir outros participantes. Se a unidade precisar, informe também o **Professor Orientador do Grêmio**.
- **Posicionamento dos presentes:** se o PAA apresentado foi **Aprovado** ou **Rejeitado**. Em caso de rejeição, informe o motivo.
- **Manifestações, comentários e justificativas** ocorridos durante a reunião.

> Ao alterar a data da reunião, os participantes dos cargos são atualizados se acordo com a data selecionada.

### Gerar ata

O botão **Gerar ata** fica em **PAA vigente e anteriores** e só é habilitado quando:

- o documento final do Plano Anual já foi gerado;
- todos os dados da edição da ata estão preenchidos;
- o usuário tem permissão de edição.

Enquanto alguma condição não for atendida, o botão fica desabilitado e uma dica(ao passar o mouse sobre o botão) explica o motivo (por exemplo: *"Quando todos os dados estiverem preenchidos, a opção fica habilitada."*). A ata de apresentação é gerada uma única vez. Depois da geração, o PAA passa para o status **Gerado**.

## **Retificação do PAA**

A retificação permite alterar um PAA já concluído, registrando a justificativa e gerando novos documentos.

### Quando é possível retificar

- O PAA deve estar com status **Gerado** (plano e ata gerados).
- Quando a SME exigir, o PAA do período anterior deve estar concluído.
- O usuário precisa ter permissão de edição.

### Como retificar

1. Em **PAA vigente e anteriores**, clique em **Retificar o PAA**.
2. Informe a **justificativa** da retificação. O preenchimento é obrigatório.
3. Faça as alterações necessárias nas abas **Receitas previstas**, **Prioridades** e **Relatórios**. A aba Levantamento de Prioridades não é exibida.
4. Gere a **prévia de retificação**, se quiser conferir, e depois o **documento final de retificação**. É preciso ter feito alguma alteração. Caso contrário, aparece a mensagem *"Nenhuma alteração encontrada."*.
5. Preencha e gere a **Ata de Retificação do PAA**.

Ao final, o PAA passa para o status **Retificado**. As versões anteriores continuam disponíveis em **Retificações anteriores**.

Enquanto a retificação estiver em andamento, o botão muda para **Continuar Retificação**. Depois que a ata de retificação é gerada, é possível iniciar uma nova retificação.

### Cancelar a retificação

Enquanto a retificação estiver em andamento, o botão **Cancelar retificação** desfaz todas as alterações feitas e devolve o PAA à situação anterior à retificação. **As alterações da retificação são apagadas e não podem ser recuperadas.**

## **Dúvidas**

**Não consigo clicar em "Elaborar novo PAA".**
Passe o mouse sobre o botão ou leia a mensagem exibida. Os motivos mais comuns são:

- o mês/ano de elaboração ainda não foi atingido;
- o usuário não tem permissão de edição;
- o PAA do período já foi elaborado;
- o PAA vigente ainda não está na situação exigida para a próxima vigência.

**Preciso corrigir algo depois de gerar o Plano Anual.**
Se a ata ainda não foi gerada, não é possível editar o plano. Gere a ata e, em seguida, utilize a **retificação**.

**O período terminou e meu PAA não foi concluído.**
Dentro da carência (até o último dia do mês seguinte ao encerramento), o PAA pode ser continuado normalmente. Após a carência, procure a SME para regularizar.

**O botão "Gerar ata" está desabilitado.**
Verifique se o documento final do Plano Anual foi gerado e se todos os campos da edição da ata estão preenchidos.
