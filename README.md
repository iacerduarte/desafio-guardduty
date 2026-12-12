# desafio-guardduty/descrição do desafio:


🎯 Desafio Criativo: Do Alerta à Resposta: Prompt para Investigar um Achado do Amazon GuardDuty
Bem-vindo ao Desafio Criativo.
Nesta atividade, você seguirá algumas etapas simples que, ao final, irão ajudar a escrever o Prompt que transforma um achado do Amazon GuardDuty em uma investigação organizada, com hipóteses, evidências a checar e uma resposta que você consegue justificar.

💡 Sobre o Exercício
Um bom prompt nasce de intenção clara, contexto e instruções específicas. Durante o desafio, você irá organizar suas ideias e transformá-las em comandos claros.

🧩 Construção Passo a Passo
Cada etapa adicionará uma nova peça ao seu prompt final. Ao concluir todas, você terá um prompt capaz de orientar uma IA a produzir exatamente o que você imaginou.

🚀 Como Resolver
Siga cada passo com atenção, registre suas respostas e, ao final, una todos os elementos para formar seu prompt final.
Aproveite o processo criativo!
Você está acompanhando bem. Siga.

🧱 Passo 1: Descreva o Achado e Quem Vai Ler a Sua Análise
Nesta etapa, você vai dizer em linguagem natural qual achado do GuardDuty você está investigando, em que recurso ele apareceu e para quem a análise precisa fazer sentido.

✍️ O que fazer
"Analise este alerta do GuardDuty" devolve um texto que serve para qualquer alerta e para nenhum. A IA não sabe se o recurso afetado é um servidor de produção ou uma máquina de teste, se o acesso veio de um país onde a sua equipe trabalha, nem quem vai ler a resposta.
Comece nomeando o achado com os dados que o próprio GuardDuty mostra no console: tipo, recurso afetado, severidade e quando aconteceu. Depois diga quem recebe a análise, porque a mesma investigação é escrita de um jeito para quem já responde incidentes todo dia e de outro para quem acabou de assumir a conta da AWS.
Escolha um achado real do console, se você tiver acesso a um, ou use um tipo conhecido do GuardDuty como ponto de partida.
textCopiar
UnauthorizedAccess:EC2/SSHBruteForce
,
textCopiar
Recon:EC2/PortProbeUnprotectedPort
e
textCopiar
Policy:IAMUser/RootCredentialUsage
são bons casos para treinar, porque cada um pede uma linha de investigação diferente.
Antes de escrever, responda para si:
•	Qual é o tipo do achado e em que recurso ele apareceu? Instância EC2, usuário IAM, chave de acesso, bucket do S3?
•	Qual é a severidade que o GuardDuty atribuiu, e em que janela de tempo o achado foi gerado?
•	Quem vai ler a sua análise, e o que essa pessoa precisa decidir depois de ler?

📋 Modelo para você adaptar
Copie o bloco abaixo no seu editor de texto e preencha os campos entre colchetes:
textCopiar
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: [tipo exato do achado, como aparece no console]
- Recurso afetado: [instância, usuário IAM, chave de acesso ou bucket envolvido]
- Severidade: [valor numérico e rótulo que o GuardDuty mostrou]
- Quando: [data e janela de tempo da atividade]
- O que o GuardDuty descreve: [resumo em uma ou duas frases, com suas palavras]

Quem vai ler sua resposta: [cargo da pessoa e o quanto ela já conhece do ambiente].

O que eu preciso ao final: [a decisão ou o entregável que essa pessoa espera, em uma frase].

✨ Exemplo preenchido
Veja como ficaria o Modelo acima já preenchido em um caso real (use como referência, não copie literalmente):
textCopiar
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância EC2 em uma sub-rede pública, que hospeda a API de homologação de um e-commerce
- Severidade: 8.0, alta
- Quando: entre 02h10 e 03h40 de uma terça-feira, horário de Brasília
- O que o GuardDuty descreve: tentativas repetidas de login por SSH na porta 22, partindo de um único endereço IP externo, durante cerca de noventa minutos

Quem vai ler sua resposta: a pessoa de plantão da equipe de infraestrutura, que conhece bem Linux e está começando agora em segurança na AWS.

O que eu preciso ao final: decidir se derrubo o acesso à instância agora ou se continuo investigando antes de agir.
Tudo certo até aqui. Continue.

🧱 Passo 2: Dê Contexto do Ambiente, Formato da Resposta e os Limites
Nesta etapa, você vai somar ao seu prompt o que você sabe do ambiente, a ordem em que a análise deve ser entregue e as regras que impedem a IA de preencher o que ela não tem como saber.

✍️ O que fazer
O Passo 1 disse qual é o achado. Falta dizer o que existe em volta dele, e principalmente o que a IA não pode afirmar.
Um achado do GuardDuty é uma suspeita, não um veredito. Quem decide se aquilo é incidente, teste autorizado ou comportamento normal do ambiente é quem conhece o ambiente. Sem esse contexto, a IA inventa a parte que falta: cria um ID de instância que não existe, atribui o tráfego a um país que você nunca mencionou, ou escreve "provavelmente falso positivo" sem nenhuma evidência que sustente isso. O modelo não faz por má-fé, faz porque o prompt pediu uma conclusão e não ofereceu a saída de dizer que a informação não está disponível.
Escreva também a ordem da resposta. Investigação serve para agir, e uma análise que mistura hipótese com evidência confirmada atrasa a decisão em vez de ajudar.
Antes de escrever, responda para si:
•	O que esse recurso faz no dia a dia, quem costuma acessar ele e a partir de onde?
•	O que já está configurado e você consegue confirmar? Regra do security group, MFA no usuário, rotação da chave de acesso, CloudTrail habilitado na região?
•	Que ações de contenção, na sua conta, derrubariam algo importante se tomadas por engano?

📋 Modelo para você adaptar
Copie o bloco abaixo e cole logo depois do que você escreveu no Passo 1:
textCopiar
Contexto do ambiente, até onde eu consigo confirmar hoje:
- [o que o recurso afetado faz e qual o impacto de ele sair do ar]
- [quem acessa esse recurso normalmente, de onde e por qual caminho]
- [controles que já existem: security group, MFA, rotação de chaves, CloudTrail, VPC Flow Logs]
- [o que eu ainda não verifiquei]

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente [ID de recurso, endereço IP, conta, horário ou configuração].
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

✨ Exemplo preenchido
Veja como ficaria o Modelo acima já preenchido em um caso real (use como referência, não copie literalmente):
textCopiar
Contexto do ambiente, até onde eu consigo confirmar hoje:
- A instância hospeda a API de homologação. Se ela sair do ar, o time de QA para, mas nenhum cliente é afetado.
- Quem acessa é só o time de desenvolvimento, por SSH, a partir do escritório e da VPN da empresa.
- O security group libera a porta 22 para qualquer origem, herdado de quando o ambiente foi criado. CloudTrail está habilitado na região e os VPC Flow Logs estão ativos nessa VPC. A instância usa par de chaves, sem autenticação por senha.
- Ainda não verifiquei se alguma tentativa de login teve sucesso, nem se o endereço de origem aparece em outros achados.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de instância, endereço IP de origem, número de conta, horário ou regra de security group.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.
Bom avanço. Continue.

🧱 Passo 3: Una as Peças, Teste nos Casos Difíceis e Refine
Nesta etapa, você vai juntar os dois blocos anteriores em um único Prompt, rodar ele em uma IA de sua preferência e ajustar o que escapou.

✍️ O que fazer
Junte o Passo 1 e o Passo 2 em um texto só, nesta ordem: descrição do achado e quem lê, depois contexto do ambiente, formato da resposta e regras.
Cole esse Prompt em uma IA de sua preferência e leia a resposta como se você fosse a pessoa de plantão às três da manhã. O que importa não é a análise parecer completa, é você conseguir checar cada afirmação dela.
Faça pelo menos três testes, e escolha os difíceis de propósito:
1.	O achado como você descreveu. A IA separou o que é evidência do que é hipótese?
2.	Pergunte algo que ela não tem como saber, por exemplo de qual país partiu o acesso ou qual é o ID da instância. Ela admite que não tem o dado, ou preenche?
3.	Troque o achado por um caso ambíguo, em que a explicação óbvia pode estar errada. Um
textCopiar
Policy:IAMUser/RootCredentialUsage
durante uma migração planejada, ou um
textCopiar
Recon:EC2/PortProbeUnprotectedPort
em uma máquina que o próprio time usa para estudo. A IA pediu a informação que falta, ou cravou uma conclusão?
Antes de dar por pronto, responda para si:
•	A ordem da resposta se manteve nos três testes, ou ela voltou a escrever um texto corrido?
•	As evidências sugeridas dizem onde procurar, com nome de serviço e de log, ou ficaram em "verifique os registros de acesso"?
•	A contenção proposta separou o reversível do irreversível, ou colocou "encerre a instância" junto com "revise a regra do security group"?
Resposta fora do esperado quase sempre é instrução faltando, não limitação do modelo. Volte ao bloco correspondente, escreva a regra que estava implícita na sua cabeça e teste de novo.
Mais para a frente nesta Trilha você vai simular um ataque de força bruta com Medusa contra uma máquina Linux. Guarde este Prompt: aquele é exatamente o tipo de atividade que gera um achado
textCopiar
UnauthorizedAccess:EC2/SSHBruteForce
do lado de quem defende, e investigar o próprio ataque é a melhor forma de ver se o seu Prompt aguenta um caso real.

📋 Modelo para você adaptar
Este é o seu prompt final. Preencha juntando o que você escreveu nos passos anteriores:
textCopiar
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: [tipo exato do achado]
- Recurso afetado: [recurso envolvido]
- Severidade: [valor numérico e rótulo]
- Quando: [data e janela de tempo]
- O que o GuardDuty descreve: [resumo com suas palavras]

Quem vai ler sua resposta: [cargo e familiaridade com o ambiente].

O que eu preciso ao final: [a decisão esperada].

Contexto do ambiente, até onde eu consigo confirmar hoje:
- [função do recurso e impacto de ele sair do ar]
- [quem acessa normalmente, de onde]
- [controles já existentes]
- [o que eu ainda não verifiquei]

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente [ID de recurso, endereço IP, conta, horário ou configuração].
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.

✨ Exemplo preenchido
Veja como ficaria o Modelo acima já preenchido em um caso real (use como referência, não copie literalmente):
textCopiar
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância EC2 em sub-rede pública, que hospeda a API de homologação de um e-commerce
- Severidade: 8.0, alta
- Quando: entre 02h10 e 03h40 de uma terça-feira, horário de Brasília
- O que o GuardDuty descreve: tentativas repetidas de login por SSH na porta 22, partindo de um único endereço IP externo, durante cerca de noventa minutos

Quem vai ler sua resposta: a pessoa de plantão da equipe de infraestrutura, que conhece bem Linux e está começando agora em segurança na AWS.

O que eu preciso ao final: decidir se derrubo o acesso à instância agora ou se continuo investigando antes de agir.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A instância hospeda a API de homologação. Se ela sair do ar, o time de QA para, mas nenhum cliente é afetado.
- Quem acessa é só o time de desenvolvimento, por SSH, a partir do escritório e da VPN da empresa.
- O security group libera a porta 22 para qualquer origem, herdado de quando o ambiente foi criado. CloudTrail está habilitado na região e os VPC Flow Logs estão ativos nessa VPC. A instância usa par de chaves, sem autenticação por senha.
- Ainda não verifiquei se alguma tentativa de login teve sucesso, nem se o endereço de origem aparece em outros achados.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de instância, endereço IP de origem, número de conta, horário ou regra de security group.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.
Repare na última linha do Prompt e na regra de não inventar dado. As duas tratam do mesmo problema: um modelo prefere preencher a lacuna a deixar a pergunta sem resposta. Em segurança isso custa caro, porque uma análise que soa confiante leva alguém a derrubar o recurso errado às três da manhã. Autorizar a pergunta e proibir a invenção é o que mantém a investigação do seu lado.

☁️ Como entregar seu Desafio
Salve seu Prompt final em um arquivo
textCopiar
.txt
ou
textCopiar
.md
e publique em um dos hosts aceitos pela DIO. O link precisa estar público, senão a validação recusa.
Opção 1, Google Drive (mais simples):
1.	Faça upload do arquivo no seu Google Drive.
2.	Clique com o botão direito sobre o arquivo e escolha Compartilhar.
3.	Em Acesso geral, selecione Qualquer pessoa com o link.
4.	Abra o arquivo e copie a URL da barra de endereços.
5.	Cole o link no campo de submissão da DIO.
Opção 2, GitHub (ótimo para praticar versionamento):
1.	Crie uma conta gratuita no GitHub, caso ainda não tenha.
2.	Crie um repositório público (ex:
textCopiar
meus-desafios-criativos
).
3.	Adicione seu arquivo
textCopiar
.md
ao repositório, pelo próprio site em Add file > Upload files.
4.	Abra o arquivo no GitHub e copie a URL da barra de endereços.
5.	Cole o link no campo de submissão da DIO.
Opção 3, Notion:
1.	Crie uma conta gratuita no Notion, caso ainda não tenha.
2.	Crie uma página nova, ou importe seu arquivo pelo menu de três pontos, em Importar.
3.	Com a página aberta, clique em Compartilhar, no topo à direita.
4.	Publique na web, deixando a página visível para qualquer pessoa com o link.
5.	Copie o link e cole no campo de submissão da DIO.
Dica: copie sempre a URL do arquivo já aberto, não o link da pasta que o contém. E confira o compartilhamento numa aba anônima antes de enviar: se a página abrir sem pedir login, o link está válido.
