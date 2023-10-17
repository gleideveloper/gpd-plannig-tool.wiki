# Definir um padrão de nome para branches no GitHub

É uma prática importante para manter o controle e a organização do desenvolvimento do seu projeto. Abaixo, você encontrará um padrão de nome para branches com base nos termos mencionados:

## **Épico**:
   - Padrão de nome: `epico/nome-do-epico`
   - Exemplo: `epico/melhorias-na-colaboracao`

## **User Story**:
- Padrão de nome: `user-story/nome-da-user-story`
- Exemplo: `user-story/login-com-conta-do-google`

### **Feature**:
- Padrão de nome: `feature/nome-da-feature`
- Exemplo: `feature/carrinho-de-compras`

### **Task**:
- Padrão de nome backend: `task/BE-nome-da-task`
- Padrão de nome frontend: `task/FE-nome-da-task`
- Exemplo: `task/FE-configurar-servidor-oauth`

### **Bug**:
- Padrão de nome backend: `bug/BE-nome-do-bug`
- Padrão de nome frontend: `bug/FE-nome-do-bug`
- Exemplo: `bug/BE-mensagens-offline`

### **Pull Request**:
- Padrão de nome backend: `pr/BE-nome-do-bug`
- Padrão de nome frontend: `pr/FE-nome-do-bug`
- Exemplo: `pr/BE-mensagens-offline`

## **Release**:
   - Padrão de nome: `release/nome-da-release`
   - Exemplo: `release/2.0`

## **Sprint**:
   - Padrão de nome: `sprint/nome-da-sprint`
   - Exemplo: `sprint/sprint-2`

Este padrão de nome ajuda a identificar o tipo de branch e a associá-lo diretamente a um termo específico do projeto, tornando o controle de versões e a colaboração mais organizados no GitHub. Certifique-se de adaptar o padrão de nome de acordo com as convenções de nomenclatura específicas do seu projeto e equipe, se aplicável.


# Glosário dos Termos usando no Board do Projeto
É uma ótima prática para manter a clareza e a consistência na comunicação em projetos de desenvolvimento de software, especialmente ao usar o GitHub Projects. Aqui estão os padrões comuns para as quatro categorias que você mencionou:

Claro, vou adicionar as informações sobre Épico, Release e Sprint aos termos já existentes:

1. **Épico**:
   - **Definição:** Um Épico é uma unidade de trabalho de nível superior que representa uma grande funcionalidade ou objetivo no projeto. Geralmente, ele é dividido em várias User Stories ou Features menores.
   - **Características:**
     - Amplo escopo.
     - Pode abranger múltiplas sprints.
     - Serve para organizar e planejar funcionalidades de alto nível.
   - **Exemplo:** Em um sistema de gerenciamento de projetos, um Épico poderia ser "Melhorias na Colaboração", incluindo funcionalidades como comentários em tempo real, compartilhamento de arquivos e notificações.

2. **User Story (História do Usuário):**
   - **Definição:** Uma descrição curta e centrada no usuário do que deve ser realizado para atender a uma necessidade ou desejo do usuário final.
   - **Características:**
     - Deve começar com "Como um [tipo de usuário], eu quero [uma ação] para que [um benefício ou objetivo]". Isso segue o formato "Como um [quem], eu quero [o quê] para [por quê]".
     - Deve ser uma declaração de alto nível que descreve a funcionalidade desejada do ponto de vista do usuário.
     - Aceitação: Incluir critérios de aceitação específicos que definem quando uma história do usuário é considerada completa.
     - Priorização: As histórias do usuário geralmente são priorizadas para determinar a ordem em que serão implementadas.
   - **Exemplo:** "Como um usuário, eu quero poder fazer login na minha conta para acessar meus dados pessoais."

3. **Feature (Funcionalidade):**
   - **Definição:** Uma funcionalidade específica ou um conjunto de funcionalidades que atendem a uma ou várias histórias do usuário.
   - **Características:**
     - Deve ser uma descrição mais detalhada da funcionalidade que será implementada.
     - Deve ser vinculada a uma ou várias histórias do usuário, mostrando como a funcionalidade está relacionada aos requisitos do usuário.
     - Proprietário: Designar um membro da equipe responsável pela implementação da funcionalidade.
     - Relacionamentos: Mostrar como a funcionalidade se relaciona com outras funcionalidades ou histórias do usuário.
   - **Exemplo:** "Funcionalidade de Registro de Usuário: Isso inclui a criação de um formulário de registro, validação de dados e armazenamento seguro de informações do usuário."

4. **Task (Tarefa):**
   - **Definição:** Uma unidade de trabalho que precisa ser concluída para implementar uma história do usuário, uma funcionalidade ou um Épico.
   - **Características:**
     - Deve ser uma tarefa específica e concreta que um membro da equipe pode concluir.
     - Pode ser atribuída a um membro da equipe com responsabilidade clara.
     - Estimativa de Tempo: Incluir uma estimativa de quanto tempo a tarefa levará para ser concluída.
     - Dependências: Identificar qualquer dependência em outras tarefas ou recursos necessários para concluir a tarefa.
   - **Exemplo:** "Criar a página de registro de usuário", "Implementar a lógica de validação de formulário de registro."

5. **Bug (Erro):**
   - **Definição:** Um problema ou comportamento indesejado que impede o sistema de funcionar corretamente.
   - **Características:**
     - Deve incluir informações detalhadas sobre o bug, como passos para reproduzir, comportamento esperado e comportamento real.
     - Pode ser atribuído a um membro da equipe para correção.
     - Severidade: Classificar a severidade do bug, como "crítico", "grave" ou "menor", para ajudar na priorização.
     - Status: Manter um controle do status do bug, como "aberto", "atribuído", "em progresso" e "resolvido".
   - **Exemplo:** Usuários não conseguem fazer login após atualização do sistema. 
   Passos para reproduzir: 
     1. Acesse a página de login;
     2. Insira credenciais;
     3. Erro é exibido.


6. **Release (Entrega):**
   - **Definição:** Uma Release é uma versão do software que está pronta para ser implantada ou entregue aos usuários. Ela pode incluir várias User Stories, Features, tarefas e correções de Bugs.
   - **Características:**
     - Define um ponto de entrega ou implantação do software.
     - Pode ser numerada e datada para rastreabilidade.
   - **Exemplo:** "Release 2.0" incluiu as Features "Chat em Grupo" e "Chamadas de Vídeo" juntamente com correções de diversos Bugs.

7. **Sprint:**
   - **Definição:** Uma Sprint é um período de tempo definido em que a equipe de desenvolvimento trabalha em um conjunto específico de User Stories, Features, tarefas e Épicos. As Sprints são um componente do desenvolvimento ágil.
   - **Características:**
     - Normalmente têm uma duração fixa (por exemplo, 2 semanas).
     - Durante a Sprint, a equipe se concentra em entregar o que foi planejado.
   - **Exemplo:** Em uma Sprint de 2 semanas, a equipe se compromete a concluir as User Stories "Notificações em Tempo Real" e "Integração com Redes Sociais" como parte do Épico "Melhorias na Colaboração."

Essas informações fornecem definições e exemplos claros para cada termo e evitam duplicações de informações.
Além disso, ao criar um glosário, é importante garantir que toda a equipe tenha acesso a ele e o utilize consistentemente. Isso ajuda a evitar mal-entendidos e a manter todos os membros da equipe alinhados com a terminologia e os processos do projeto. Certifique-se de atualizar o glosário conforme o projeto evolui e novas informações ou padrões emergem.
