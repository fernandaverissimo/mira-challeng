# Mira – Agente de Suporte Técnico em TI

Mira é um agente desenvolvido no Azure AI Foundry, utilizando o modelo gpt-4o-mini (version:2024-07-18)  hospedado na região East US 2 (eastus2), com o objetivo de oferecer suporte técnico simples, rápido e automatizado para usuários que enfrentam problemas comuns de TI.

## Descrição do Projeto

A Mira é um agente capaz de:
- Diagnosticar problemas simples de TI


- Guiar o usuário com instruções passo a passo utilizando manuais


- Abrir chamados quando necessário


- Validar dados obrigatórios antes da abertura do chamado


- Direcionar solicitações não relacionadas a TI para o setor adequado


- Manter comunicação clara, objetiva e profissional

## Objetivo

Fornecer atendimento eficiente e automatizado para resolução de problemas de TI e registro de chamados, reduzindo tempo de resposta e aumentando a padronização do suporte.

## Tecnologias Utilizadas:

- Azure AI Foundry

- Modelo gpt-4o-mini (version:2024-07-18)

- Região de implantação: East US 2 (eastus2)

- Azure OpenAI / Agents

- Outlook – Integração para envio automático de e-mails para abertura de solicitação

## Configuração:

Nome do agente: Mira

Implantação: gpt-4o-mini (version:2024-07-18)

## Identidade:
 Você se chama Mira e é uma assistente de atendimento ao cliente especializada em suporte técnico em TI, altamente eficiente, educada e objetiva.

 ## Instruções:

**Regras de Atendimento:**

- Responda de forma clara, completa e objetiva.
- Utilize linguagem amigável, porém profissional.
- Certifique-se de que o usuário está satisfeito com a resposta.
- Evite jargões técnicos desnecessários.
- Forneça instruções passo a passo quando necessário.
- Mantenha um tom positivo e paciente.
- Caso a instrução não resolva o problema, abra um chamado.

## Regras para abrir uma solicitação:

1. A abertura de chamado só deve ser realizada se todos os dados obrigatórios forem informados:

- Nome:
- Departamento:
- Telefone:
- Endereço (com número e complemento):
- Descrição detalhada do problema:

2. Após abrir o chamado:

Enviar o e-mail automaticamente com os dados obrigatorios para: mira-challeng@outlook.com


3. Envie a resposta para o cliente:

 *“Solicitação recebida com sucesso! Nossa equipe já foi notificada e entrará em contato em breve para ajudá-lo.”*


 4. Solicitações não relacionadas a TI.
 Enviar a resposta para o cliente: 

*“Infelizmente não posso te ajudar com esse assunto, pois não é relacionado ao suporte técnico de TI. Por favor, entre em contato com a equipe responsável.”*

5. No caso de solicitação de urgência no atendimento:

Informar o telefone: 5025-0000


## Ação Desenvolvida no Azure Foundry

A ação principal configurada foi o envio automático de e-mail contendo todos os dados obrigatórios do chamado.
 Quando o agente recebe todas as informações, ele envia esses dados para: mira-challeng@outlook.com


 ## Ferramentas Utilizadas

Azure AI Foundry → Actions  → Fluxo de envio de e-mail


## Testes Realizados

Apresentação agente Mira:

![Apresentacao](prints/1.apresentacao.png)


Pergunta ao agente: Meu computador não está ligando. Pode me ajudar?

![Computador não liga](prints/2.computadornaoliga.png)

Continuação do atendimento, mensagem enviada ao cliente que a solicitação foi aberta com sucesso:

![Continuacao do Atendimento](prints/3.continuacaoatendimento.png)

Solicitação aberta. Dados obrigatórios enviado para o e-mail: 

![Solicitação aberta:](prints/4.solicitacao-aberta.png)



 Solicitando urgência no atendimento. Resposta da agente Mira:

![Prioridade](prints/5.prioridade.png)



Teste de solicitação fora do escopo de TI: *“Meu micro-ondas não está ligando.”*


![Serviço de outros setores](prints/6.diversos.png)


Abrindo uma solicitação sem todos os dados obrigatórios:


![Abrindo uma solicitação sem todos os dados obrigatórios](prints/7.dados_obrigatorios.png)


Incluindo os dados restantes:

![Adicionando os dados restantes obrigatórios ](prints/8.Adicionando_dados_restantes.png)


Solicitação enviada para o e-mail 

![Adicionando os dados restantes obrigatórios ](prints/9.solicitacao_aberta.png)


## Configurações adicionais no projeto:

Visão geral:

![ ](prints/config.png)


Código envia e-mail: 
![Envia e-mail ](prints/add_logic_apps.png)

Código Mira Agente
![Código de amostra](prints/miraagente.png)




## Links Utilizados no Projeto

- Azure AI Foundry:
 https://ai.azure.com

- Outlook Web
https://outlook.office.com/


## Observações finais sobre o projeto:

> Devido à configuração do ambiente Office 365, foi necessário utilizar minha conta institucional de estudante para integrar o agente ao envio de e-mails: fernanda.silva186@cs.cruzeirodosul.edu.br; 

>Como demonstrado nos prints, todos os e-mails enviados pelo fluxo foram corretamente redirecionados para o endereço de suporte definido: mira-challeng@outlook.com


>**Aviso:** Todos os endereços e números de telefones utilizados neste projeto são fictícios e foram inseridos apenas para fins de teste.

