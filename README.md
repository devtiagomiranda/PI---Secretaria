<div align="center">

<b>CENTRO PAULA SOUZA</b><br>
<b>FACULDADE DE TECNOLOGIA DE JAHU</b><br>
<b>CURSO DE TECNOLOGIA EM DESENVOLVIMENTO DE SOFTWARE MULTIPLATAFORMA</b>

<br><br><br>

<b>DOCUMENTO DA APLICAÇÃO WEB</b>

<br><br><br>

<b><u>Auxílio aos Problemas da Secretaria</u></b>

Daniel Augusto Melo<br>
Daniel Borges De Oliveira<br>
Michel Moraes Luz da Silva<br>
Tiago Miranda dos Santos

<br><br><br>

<b>Jahu, SP</b><br>
<b>1º semestre/2026</b>

</div>

---

## Sumário

1. [Resumo da Aplicação Web](#1-resumo-da-aplicação-web)
2. [Objetivos](#2-objetivos)
3. [Métodos da Pesquisa](#3-métodos-da-pesquisa)
4. [Documento de Requisitos](#4-documento-de-requisitos)
5. [Regras de Negócio](#5-regras-de-negócio)
6. [Estudo de Viabilidade](#6-estudo-de-viabilidade)
7. [Design](#7-design)
8. [Protótipo](#8-protótipo)
9. [Aplicação](#9-aplicação)
10. [Considerações Finais](#10-considerações-finais)
11. [Referências Bibliográficas](#referências-bibliográficas)

---

## 1. Resumo da Aplicação Web

Atualmente, a rotina da secretaria da Fatec Jahu enfrenta desafios operacionais devido à descentralização de informações e pedidos. As solicitações dos alunos chegam de forma fragmentada por meio de formulários (Forms), WhatsApp, sistema SIGA e e-mails, o que gera perda de tempo, dificuldades de rastreio e sobrecarga de trabalho. O projeto consiste no desenvolvimento de um sistema web centralizado para automatizar e organizar esse fluxo. A aplicação visa substituir os processos manuais e dispersos por uma plataforma integrada, unificando a comunicação entre os alunos e a secretaria e garantindo mais agilidade, transparência e eficiência no dia a dia acadêmico.

## 2. Objetivos

O objetivo principal deste projeto é desenvolver e implementar uma solução digital estruturada que facilite de forma prática a solicitação e a emissão de documentos pela secretaria da Fatec Jahu. A plataforma busca modernizar os processos internos, otimizar o tempo de atendimento e estreitar a comunicação entre a comunidade acadêmica e o setor administrativo, garantindo respostas mais rápidas e organizadas para os alunos.

## 3. Métodos da Pesquisa

Para o desenvolvimento deste projeto, adotamos metodologias ágeis de gestão para organizar o fluxo de trabalho e o acompanhamento das tarefas da equipe. Utilizamos o **Scrum** (método baseado em ciclos curtos de entregas e reuniões periódicas) e o **Kanban** (sistema visual de gestão de tarefas por quadros de status). Na organização e no design da interface, empregamos o **Trello** para a gestão das atividades e o **Figma** para a prototipagem das telas da aplicação.

A construção técnica do sistema web é realizada através das linguagens de programação **HTML** (responsável pela estrutura e marcação das páginas) e **CSS** (utilizado para a estilização visual e design). Todo o código-fonte da aplicação é desenvolvido e integrado utilizando o **VS Code** como ambiente de desenvolvimento principal.

## 4. Documento de Requisitos

Quando se fala em requisitos de um sistema, automaticamente o que vem à mente é o processo de estabelecer as funções e restrições que o sistema deve possuir, com base na solicitação do cliente.

Então a documentação de requisitos se trata das descrições, detalhes do projeto, deixando claro o que será implantado.

### 4.1 Requisitos Funcionais

O sistema de secretaria deve permitir que o aluno registre demandas, acesse a plataforma informando seu CPF e visualize o andamento do atendimento em tempo real por meio de status (como 'em andamento' ou 'finalizado'), garantindo um canal direto de comunicação entre o aluno e a secretaria.

#### 4.1.1 Interface do Sistema para os Alunos

- **RF 1 - Autenticar por CPF:** O sistema deve permitir que o aluno acesse a plataforma informando exclusivamente o seu número de CPF.
- **RF 2 - Exibir Menu de Solicitações:** O sistema deve exibir um menu digital interativo substituindo os formulários antigos por botões de requisição direta, com atributos: emissão certificados, emissão atestado, etc.
- **RF 3 - Emitir Alerta de Solicitações Externas:** O sistema deve exibir uma mensagem de aviso e um link de redirecionamento para a plataforma SIGA quando o aluno tentar solicitar um documento específico que não seja gerido pela secretaria.

#### 4.1.2 Interface do Sistema da Secretaria

- **RF 4 - Expor painel de gestão de ocorrências:** O sistema deve disponibilizar uma tela para a secretaria gerenciar os protocolos através de filtros de status (*A resolver*, *Em andamento*, *Resolvidos*).
- **RF 5 - Atualizar status:** A secretaria deve ser capaz de alterar o status das ocorrências dos alunos.
- **RF 6 - Armazenar links de certificação:** O sistema deve permitir que a secretaria cadastre e armazene links de certificação digital atrelados aos documentos gerados.

### 4.2 Requisitos Não Funcionais

Os requisitos não funcionais focam na qualidade do nosso sistema, ou seja, o desempenho, segurança, responsividade e usabilidade.

#### 4.2.1 Requisitos de Produto

- **RNF 1 - Responsividade (Aluno):** A interface do aluno deve ser totalmente responsiva, adaptando-se a dispositivos móveis e desktops.
- **RNF 2 - Otimização Desktop (Secretaria):** A interface da secretaria deve ser otimizada para telas desktop, priorizando a visualização de painéis e tabelas de protocolos.
- **RNF 3 - Usabilidade e Simplicidade:** O sistema deve substituir os antigos formulários (*Forms*) por um fluxo dinâmico, permitindo a abertura de uma solicitação com no máximo 3 cliques.

#### 4.2.2 Requisitos de Organização

- **RNF 4 - Entrega e Validação Incremental:** A interface do aluno deve ser prototipada, testada e homologada antes da liberação final do módulo de atendimento da secretaria.

#### 4.2.3 Requisitos de Confiabilidade

- **RNF 5 - Preservação de Dados (Backup):** O armazenamento dos links de certificação digital e o histórico de status dos protocolos devem possuir rotinas automatizadas de backup diário para evitar a perda de informações.

#### 4.2.4 Requisitos de Implementação

- **RNF 6 - Tecnologia Web:** O sistema deve ser desenvolvido utilizando tecnologias web modernas que permitam a execução direta no navegador, sem a necessidade de instalação de softwares locais nas máquinas da secretaria.
- **RNF 7 - Arquitetura Leve:** A aplicação deve ser implementada de modo a consumir o mínimo de banda de internet.

#### 4.2.5 Requisitos de Padrões

- **RNF 8 - Padrão de Acesso Simplificado:** O acesso do aluno deve seguir estritamente o padrão de identificação única via campo de **CPF**, sem a exigência de criação de senhas complexas nesta primeira fase.
- **RNF 9 - Conformidade com a LGPD:** O tratamento do CPF e dos dados de ocorrências dos alunos deve seguir rigorosamente os padrões legais da Lei Geral de Proteção de Dados (Lei nº 13.709).
- **RNF 10 - Identidade Visual:** O sistema deve seguir o padrão visual e de cores.

<p align="center"><img src="imagens/identidade-visual.png" alt="Identidade visual e padronização de cores" width="80%"></p>

#### 4.2.6 Requisitos de Interoperabilidade

- **RNF 13 - Redirecionamento para o SIGA:** O sistema deve ser capaz de identificar solicitações restritas e realizar o direcionamento externo (links/avisos) de forma integrada e funcional para a plataforma SIGA.
- **RNF 14 - Integração de Certificação Digital:** O campo de armazenamento da secretaria deve ser compatível com links gerados por plataformas externas de certificação digital reconhecidas.

## 5. Regras de Negócio

Para nossa regra de negócios utilizamos o **Business Model Canvas**, que é uma ferramenta de gestão estratégica que permite esboçar e estruturar o modelo de funcionamento de um projeto através de 9 blocos fundamentais. No contexto deste projeto, estabelece as diretrizes operacionais para transformar a gestão manual da secretaria em um fluxo digital.

<p align="center"><img src="imagens/business-model-canvas.png" alt="Business Model Canvas" width="80%"></p>

Para melhor entendimento dos blocos da imagem, está um resumo de como cada um desses 9 blocos se encaixa no nosso sistema da secretaria:

### 1. Segmento de Mercado

Define os diferentes grupos de pessoas ou organizações que a aplicação visa atender e gerar valor.

No nosso projeto ele concentra-se nos Alunos da Fatec Jahu, que necessitam de um canal ágil para solicitar documentos e acompanhar prazos, e na Equipe da Secretaria, que demanda um painel gerencial para monitorar solicitações através de atualizações de status (não respondido, em atendimento e finalizado).

### 2. Proposta de Valor

O conjunto de produtos, serviços e diferenciais que criam valor para um segmento de cliente específico, resolvendo um problema ou satisfazendo uma necessidade.

Projetamos para que oferecesse transparência total aos estudantes por meio do acompanhamento em tempo real das solicitações via CPF, além de promover agilidade operacional ao substituir formulários estáticos e fragmentados por um fluxo de atendimento dinâmico resolvido em até 3 cliques.

### 3. Canais

Descreve como a aplicação se comunica e alcança seus segmentos de clientes para entregar sua proposta de valor.

Centralizado em um Portal Web institucional, com interface totalmente responsiva adaptada para celulares e computadores, operando também como um indexador de avisos e links de redirecionamento integrado para a plataforma oficial SIGA.

### 4. Relacionamento com o Cliente

Estabelece o tipo de relação e as estratégias de interação que a aplicação mantém com cada segmento de cliente.

Baseia-se no autoatendimento simples, rápido e intuitivo, proporcionando clareza informativa com o uso de filtros de status públicos ("A resolver", "Em andamento", "Resolvido") e garantindo a privacidade dos dados sob estrita conformidade com a LGPD.

### 5. Fontes de Renda

Representa a forma como o projeto gera valor, receita ou retornos justificáveis para a organização que o mantém.

Para esse sistema o retorno imaterial, focado na otimização do tempo de atendimento e no aumento da produtividade acadêmica, gerando uma significativa economia institucional pela redução drástica do retrabalho manual com e-mails e planilhas.

### 6. Recursos Chave

Os ativos e meios mais importantes exigidos para fazer o modelo de negócios funcionar e viabilizar a proposta de valor.

No nosso sistema consiste na infraestrutura física de rede e computadores dos laboratórios da Fatec Jahu e na força de trabalho da equipe de desenvolvedores, ou seja, os alunos do curso de DSM.

### 7. Atividades Chave

As ações e rotinas mais cruciais que a equipe e o sistema devem executar frequentemente para manter a operação ativa.

O sistema contempla os processos de autenticação simplificada e segura através do CPF, a triagem automatizada para o encaminhamento interno de chamados, o cadastro e armazenamento de links de certificação digital e a execução de backups diários automáticos.

### 8. Parceiros Chave

A rede de fornecedores, aliados e agentes externos que contribuem para a otimização, redução de riscos ou expansão dos recursos do projeto.

Nesse caso envolve o Sistema Acadêmico SIGA (essencial para o redirecionamento de requisições específicas), o suporte consultivo do corpo docente e professores orientadores da instituição, e as plataformas externas de certificação digital integradas.

### 9. Estrutura de Custos

Descreve todos os custos operacionais, financeiros e de recursos direcionados para a construção e manutenção do modelo de negócios.

Neste caso configura-se com custo monetário nulo, em decorrência do aproveitamento de tecnologias open source e da infraestrutura computacional já existente na Fatec, somado ao investimento de horas através da alocação do tempo letivo dos alunos desenvolvedores.

## 6. Estudo de Viabilidade

### 6.1 Viabilidade Técnica

A viabilidade técnica é sustentada pelas competências práticas desenvolvidas nas disciplinas de Engenharia de Software, Desenvolvimento Web e Design Digital. Tecnicamente, o desafio consiste em centralizar os fluxos fragmentados (atualmente distribuídos em Microsoft Forms, WhatsApp, SIGA e e-mail) em uma única plataforma. O sistema utilizará tecnologia web acessível para implementar o mecanismo de autenticação por CPF, o upload de anexos e o motor de atualização de status em tempo real ('em andamento' ou 'finalizado'). A infraestrutura física e de rede necessária para o desenvolvimento é integralmente fornecida pelos laboratórios da Fatec.

### 6.2 Viabilidade Financeira

O projeto apresenta custo financeiro direto nulo, visto que toda a infraestrutura de hardware, conectividade e ferramentas de desenvolvimento já estão disponíveis na instituição. A substituição das ferramentas gratuitas e descentralizadas (como Forms e e-mails manuais) por um sistema web customizado não gerará custos de licenciamento. O investimento resume-se à mão de obra de nós alunos, cujo cronograma está dimensionado para o período letivo. O retorno financeiro indireto se dará pela redução do tempo de atendimento e otimização da força de trabalho da secretaria, além do ganho de produtividade acadêmica para os alunos, gerando valor imaterial para a instituição.

### 6.3 Viabilidade de Mercado

Por se tratar de um software sob medida para uso interno, a viabilidade de mercado avalia o impacto da solução frente às alternativas atuais. O sistema proposto valida-se ao solucionar a ineficiência da pulverização de canais, unificando as interações em um ambiente digital estruturado. O mercado-alvo (composto pelo corpo discente e pela equipe administrativa da Fatec) apresenta alta receptividade, pois a solução elimina processos manuais e resolve diretamente a dificuldade dos alunos no acompanhamento de prazos e na solicitação de documentos, estabelecendo um padrão de modernização institucional.

### 6.4 Viabilidade Operacional

A viabilidade operacional é alta, pois o sistema foi desenhado com base em um método de pesquisa que avaliou a rotina real da secretaria e as dores dos alunos. A transição para o novo sistema será natural, pois a secretaria passará a gerir todas as demandas em uma única tela de controle, facilitando o envio de respostas. Para os alunos, a usabilidade baseada em Design Digital garantirá que o ato de solicitar documentos, anexar arquivos e consultar prazos seja simples e intuitivo. O apoio consultivo dos professores garante a qualidade do deploy, e a facilidade operacional do software assegura que ele será plenamente adotado no dia a dia da secretaria.

## 7. Design

O design do sistema web foi concebido com foco na experiência do usuário (UX) e na interface (UI), visando proporcionar uma navegação intuitiva, limpa e altamente acessível tanto para os alunos quanto para a equipe da secretaria da Fatec Jahu. A estruturação visual da plataforma compreende os seguintes elementos:

### Paleta de cores

A identidade visual emprega tons institucionais sóbrios — predominando o azul escuro, o branco e o cinza claro —, que transmitem profissionalismo, clareza e confiabilidade. Cores de destaque (como o vermelho institucional para botões de ação e tons de verde, amarelo e vermelho para status e alertas) são aplicadas de forma estratégica para orientar visualmente o usuário durante as interações.

### Tipografia

Foi selecionada uma fonte sem serifa limpa e moderna, garantindo alta legibilidade em diferentes dispositivos. Isso facilita a leitura rápida de informações essenciais, como dados acadêmicos, prazos, status de solicitações e campos de formulários.

### Logo

A interface incorpora a marca oficial do Centro Paula Souza e da Fatec Jahu no cabeçalho de todas as páginas, reforçando a autenticidade e o vínculo institucional do portal acadêmico.

### Wireframe

O planejamento estrutural das telas prioriza a simplicidade e a organização em cartões (cards) e blocos modulares.

- Na **Home do Aluno**, o layout destaca serviços rápidos (Requerimentos, Certificados e Fale Conosco) e o histórico de solicitações recentes com indicadores de status claros (em análise, disponível).
- Nos **Formulários de Solicitação**, a estrutura é dividida em etapas numeradas (ex: 1° Dados do aluno e 2° Detalhes da solicitação), reduzindo a carga cognitiva e prevenindo erros de preenchimento.
- No **Painel Administrativo da Secretaria**, as informações são organizadas em colunas kanban/status e barras de busca por RA ou nome.
- Na seção de **Suporte e FAQs**, o design utiliza listas expansíveis (accordion) e caixas informativas destacadas para orientar o aluno sobre o direcionamento correto de documentos ao SIGA.

<p align="center"><img src="imagens/wireframe-status.png" alt="Painel com status das solicitações" width="80%"></p>

### Modelo de Navegação

A navegação é estruturada de forma hierárquica, fluida e baseada em contexto. A partir da página inicial, o aluno pode autenticar-se via CPF ou acessar a área restrita administrativa com login institucional. O sistema conta com menus de retorno rápido (Voltar para a página inicial), abas de alternância intuitivas e rodapés informativos, permitindo que o usuário transite entre o envio de requerimentos, a consulta de certificados e os canais de atendimento com o mínimo de cliques.

## 8. Protótipo

Para o nosso protótipo utilizamos o Figma, uma ferramenta de design que nos permitiu esboçar quais seriam os botões, páginas de acesso e como seriam as telas.

🔗 [Site para secretaria — Figma Make](https://www.figma.com/make/PAdYsR1hWBXxTEBc9xzr7E/Site-para-secretaria?p=f&t=OOAiz756lOXztfui-0&fullscreen=1)

## 9. Aplicação

**Tela Home page do protótipo:**

<p align="center"><img src="imagens/home-prototipo.png" alt="Home page do protótipo" width="80%"></p>

**Tela Home page do projeto:**

<p align="center"><img src="imagens/home-projeto.png" alt="Home page do projeto" width="80%"></p>

## 10. Considerações Finais

Apesar das dificuldades, os desafios nos permitiram ganhar conhecimento e experiência, pois hoje apresentamos uma documentação acadêmica, amanhã pode ser uma documentação empresarial, nos apresentando uma solução que vai haver lucro. Estamos expressamente gratos por todo apoio docente, coordenadoria e a secretaria da Fatec por contribuir com toda parte do projeto e permitir desenvolver essa solução para um trabalho mais automatizado e sincronizado com os alunos e os requisitantes de documentos.

## Referências Bibliográficas

- <https://www.cps.sp.gov.br/asscom/manuais-assessoria-de-comunicacao/>
- [HTML Tutorial](https://www.w3schools.com/html/)
- <https://canvas-apps.pr.sebrae.com.br/canvas?id=1655216>
- [GitHub - devtiagomiranda/PI---Secretaria](https://github.com/devtiagomiranda/PI---Secretaria)
- [Requisitos funcionais e não funcionais: guia completo](https://blog.casadodesenvolvedor.com.br/requisitos-funcionais-e-nao-funcionais/)
