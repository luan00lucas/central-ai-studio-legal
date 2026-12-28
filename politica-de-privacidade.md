---
title: Política de Privacidade — Central AI Studio
permalink: /politica-de-privacidade.html
---

# Política de Privacidade — Central AI Studio

> **Rascunho para revisão.** Este documento ainda não está publicado nem deve ser tratado como política vigente. Antes de enviar o app OAuth ao Google para verificação, o responsável precisa revisar as práticas descritas, publicar este texto em uma URL pública e confirmar os dados de contato e o domínio.

**Última revisão:** 28 de dezembro de 2026  
**Responsável pelo Central AI Studio:** Luan Lucas Pimentel  
**Contato de privacidade e suporte:** luanlucaspimentel@gmail.com

## 1. Escopo

Esta política descreve o tratamento de dados pelo Central AI Studio, um aplicativo local de criação e organização de conteúdo e conexão opcional com canais do YouTube. Ela cobre a versão do projeto examinada para este rascunho. Funções, provedores e fluxos podem mudar; mudanças relevantes exigem atualização desta política.

O Central AI Studio é operado localmente pelo responsável. A aplicação local não funciona como um serviço de hospedagem multiusuário.

## 2. Dados tratados

Conforme os recursos usados, o Central AI Studio pode tratar:

- ideias, roteiros, títulos, configurações de canal e estado de tarefas;
- imagens e áudios escolhidos pelo usuário, além de arquivos de vídeo gerados;
- ao conectar o YouTube: identificador e nome público do canal, credenciais OAuth e token de atualização concedidos pelo Google;
- informações técnicas necessárias para executar tarefas e diagnosticar falhas.

A base SQLite local pode guardar identificador da tarefa, canal, ideia e estado. Arquivos de entrada e renderizações são processados no computador e em pastas temporárias locais. Alguns arquivos enviados para tarefas locais temporárias são removidos automaticamente após uma hora; o usuário deve baixar o resultado que quiser conservar. Os dados que permanecerem no computador podem ser removidos pelo próprio usuário apagando os arquivos correspondentes, inclusive a base local.

## 3. Acesso ao YouTube e uso dos dados do Google

A conexão pede autorização para consultar informações básicas do canal autenticado e, quando o usuário usa recursos compatíveis, enviar vídeos ao YouTube. O app verifica se a conta autorizada corresponde ao canal escolhido. A autorização não dá acesso à senha da Conta Google.

Na conexão local, o arquivo JSON do cliente OAuth é processado no computador. O token de atualização e os dados de cliente necessários à conexão são guardados como segredo do repositório privado do GitHub para uso pelos fluxos da Central. O GitHub e seus recursos de Actions tratam esses segredos e os artefatos dos fluxos conforme suas próprias políticas e configurações de retenção. Os fluxos atuais configuram retenção de prévias de 2 ou 14 dias, conforme o fluxo.

Os dados da API do YouTube são usados somente para identificar e operar o canal que autorizou a conexão e para ações solicitadas ou configuradas pelo proprietário. Não vendemos dados da API do YouTube nem os usamos para publicidade. O app não solicita acesso a e-mail, contatos ou senha da Conta Google.

O usuário pode remover o segredo OAuth do repositório e revogar o acesso do app na Conta Google. A revogação impede novos acessos, mas não apaga cópias ou artefatos que já estejam armazenados pelo GitHub; estes precisam ser removidos separadamente.

## 4. Serviços de terceiros

O funcionamento da conexão com o YouTube envolve Google/YouTube. A automação em nuvem usa GitHub Actions e GitHub Secrets. Se o usuário executar uma função que integra um provedor de IA, armazenamento ou notificações, os dados necessários para aquela função podem ser enviados ao respectivo provedor. Isso pode incluir prompts, roteiros, mídias selecionadas ou mensagens de notificação. Cada provedor trata esses dados conforme seus próprios termos e políticas.

O usuário deve conferir a configuração ativa do fluxo antes de enviar material confidencial. A Central não vende dados pessoais.

## 5. Finalidades e bases de tratamento

Os dados são usados para executar as funções escolhidas, confirmar o canal autorizado, produzir e baixar conteúdo, manter o estado local das tarefas, operar fluxos configurados pelo proprietário e corrigir falhas. O tratamento ocorre conforme a relação com o usuário, sua autorização e as bases legais aplicáveis, inclusive a Lei Geral de Proteção de Dados Pessoais (LGPD).

## 6. Retenção e exclusão

Os dados permanecem apenas pelo tempo necessário à finalidade ou enquanto o usuário mantiver os arquivos e segredos configurados. Para excluir:

1. apague os arquivos locais e a base SQLite da instalação;
2. remova os segredos `YOUTUBE_OAUTH_*` e artefatos relevantes nas configurações de Actions do repositório;
3. revogue o acesso do Central AI Studio nas configurações de segurança da Conta Google;
4. para pedir ajuda sobre dados pessoais, escreva para o contato indicado no início.

A exclusão local não apaga automaticamente dados mantidos por Google, GitHub ou outros provedores; o usuário deve usar os controles e canais desses serviços.

## 7. Segurança

O projeto usa armazenamento de segredos do GitHub para credenciais OAuth e mantém o fluxo de reconexão local no computador do proprietário. O usuário deve proteger o computador, a conta Google e a conta GitHub, limitar quem tem acesso ao repositório e não compartilhar arquivos OAuth ou tokens. Nenhum método de transmissão ou armazenamento é totalmente livre de risco.

## 8. Direitos do titular

Nos termos da LGPD, o titular pode solicitar confirmação e acesso aos dados pessoais, correção, informação sobre compartilhamento, anonimização ou eliminação quando cabível, e revogar autorizações quando o tratamento depender delas. Faça solicitações pelo contato de privacidade acima. A resposta dependerá dos dados que o responsável controla e dos limites legais aplicáveis.

## 9. Crianças e adolescentes

O Central AI Studio é uma ferramenta para o proprietário/operador de canais e não foi projetado como serviço destinado diretamente a crianças. O fato de o usuário produzir conteúdo infantil não muda esse público-alvo do software. O operador do canal continua responsável por cumprir as regras aplicáveis ao conteúdo infantil.

## 10. Atualizações

Esta política será atualizada quando mudarem os dados tratados, finalidades, integrações ou retenção. A versão vigente deve mostrar sua data de revisão e ser publicada na URL informada na tela de consentimento OAuth.

## 11. Referências

- [Política de Privacidade do Google](https://policies.google.com/privacy)
- [Termos de Serviço do YouTube](https://www.youtube.com/t/terms)
- [Políticas para desenvolvedores dos serviços da API do YouTube](https://developers.google.com/youtube/terms/developer-policies?hl=pt-br)
- [Lei Geral de Proteção de Dados — texto compilado](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
