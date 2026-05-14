# Caderno Temático - IAM com NotebookLM

## Objetivo
Este projeto tem como objetivo estudar os conceitos de IAM utilizando IA como ferramenta de apoio no aprendizado.

---

## Fontes Utilizadas

1. https://learn.microsoft.com/pt-br/entra/fundamentals/identity-fundamental-concepts?utm_source=chatgpt.com
2. https://learn.microsoft.com/en-us/entra/?utm_source=chatgpt.com
3. https://www.sailpoint.com/identity-library?utm_source=chatgpt.com
4. https://www.oracle.com/security/identity-management/
5. https://www.reddit.com/r/iam/?utm_source=chatgpt.com
6. https://www.reddit.com/r/IdentityManagement/?utm_source=chatgpt.com

---

## Prompts Utilizados

### Prompt 1
"Explique RBAC de forma simples"

O RBAC (Role-Based Access Control), ou Controle de Acesso Baseado em Funções, é um método de gerenciamento de acesso que define o que um usuário pode fazer em um sistema com base no seu cargo ou papel dentro da organização
Em vez de atribuir permissões individualmente para cada pessoa, o administrador cria funções (como "Gerente", "Editor" ou "Analista") e atribui as permissões a essas funções
Depois, basta associar cada usuário à função correspondente para que ele receba automaticamente todos os acessos necessários
A Analogia do Hotel
Para entender de forma simples, imagine o sistema de chaves de um hotel:
Função "Hóspede": Quando você se hospeda, recebe a função de "Patrono do hotel"
O seu cartão permite abrir a porta do seu quarto e da academia, mas nega acesso aos quartos de outras pessoas
Função "Serviço de Quarto": Um funcionário da limpeza tem uma função diferente
O cartão dele permite abrir todos os quartos de hóspedes (geralmente em horários específicos), além da lavanderia e dos armários de suprimentos
Por que usar o RBAC?
Segurança (Menor Privilégio): Ele garante que os usuários tenham apenas o nível exato de acesso necessário para realizar seu trabalho, o que protege os recursos da empresa.
Eficiência na Gestão: Em vez de configurar centenas de acessos manualmente para cada novo contratado, o RH ou TI apenas atribui uma função pré-definida.
Exemplos Comuns: Em sistemas de software, é muito frequente encontrar as funções de administrador (acesso total), editor (pode alterar conteúdos) e visualizador (apenas leitura).

---

### Prompt 2
"Quais são os principais pilares de IAM?"

O Gerenciamento de Identidade e Acesso (IAM) fundamenta-se em garantir que as pessoas, computadores e componentes de software certos acessem os recursos corretos no momento adequado
Para atingir esse objetivo, o sistema baseia-se em quatro pilares fundamentais, frequentemente complementados pela governança e auditoria:
1. Identidade (Quem é a entidade?)
A identidade digital é o ponto de partida e consiste em uma coleção de atributos exclusivos (como e-mail, nome de usuário ou endereço IP) que representam uma entidade no sistema
As identidades não são limitadas apenas a pessoas; as fontes classificam-nas em três tipos principais:
Identidades humanas: Funcionários, parceiros e clientes
Identidades de carga de trabalho: Aplicativos, serviços, scripts ou contêineres
Identidades de dispositivo: Computadores, celulares e sensores de IoT

2. Autenticação (Provando a identidade)
Muitas vezes abreviada como AuthN, é o processo de desafiar a entidade a apresentar credenciais para provar que ela é quem afirma ser
Exemplos comuns incluem:
MFA (Autenticação Multifator): Exige mais de uma evidência, como algo que você sabe (senha), algo que você tem (token) ou algo que você é (biometria)
SSO (Logon Único): Permite que o usuário se autentique uma vez e acesse vários recursos sem novas solicitações de senha

3. Autorização (O que pode ser feito?)
Abreviada como AuthZ, ocorre após a autenticação bem-sucedida e determina a quais recursos específicos o usuário tem permissão para acessar e qual o seu nível de acesso
Como discutimos anteriormente, uma das formas mais eficientes de gerenciar isso é através do RBAC (Controle de Acesso Baseado em Funções), onde permissões são agrupadas em funções como "Hóspede" ou "Serviço de Quarto"

4. Gerenciamento do Ciclo de Vida (JML)
Este pilar foca no processo contínuo de Provisionamento e Desprovisionamento, conhecido pela sigla JML (Joiner, Mover, Leaver):
Joiner (Entrada): Criação da conta e atribuição de acessos iniciais ao entrar na organização.
Mover (Mudança): Ajuste de permissões quando o usuário muda de cargo ou departamento
Leaver (Saída): Desativação imediata do acesso para evitar "contas órfãs" que representam riscos de segurança.

5.Governança e Monitoramento
Além desses pilares operacionais, sistemas modernos incluem Relatórios e Monitoramento para garantir a conformidade e avaliar riscos.
Isso envolve auditorias para verificar quem acessou o quê e quando, garantindo que o princípio do menor privilégio esteja sendo seguido
Atualmente, o conceito de Identidade Adaptativa está surgindo como um novo pilar central, permitindo autorizações em tempo real baseadas no contexto e no risco para alcançar uma arquitetura de Zero Trust (Confiança Zero)

---

## Mini Guia de Estudos

### O que é IAM?
O IAM (Gerenciamento de Identidade e Acesso) é uma estrutura de segurança que garante que as entidades certas (sejam pessoas, computadores ou componentes de software) acessem os recursos corretos no momento adequado
Ele opera através de dois processos fundamentais:
Autenticação (AuthN): É o "porteiro" que verifica se você é realmente quem afirma ser, utilizando credenciais como senhas, biometria ou tokens (MFA)
Autorização (AuthZ): É a "proteção" que determina o seu nível de acesso e o que você tem permissão para fazer após entrar no sistema
Além disso, o IAM gerencia identidades de três tipos: humanas (funcionários e parceiros), de carga de trabalho (aplicativos e scripts) e de dispositivo (celulares e sensores IoT)
O sistema também é responsável por todo o ciclo de vida dessas contas, desde a criação (provisionamento) até a desativação (desprovisionamento)


### Como aplicar uma política de grupo para vários usuários dentro da plataforma SailPoint?
Na plataforma SailPoint, a aplicação de "políticas de grupo" para múltiplos usuários é feita principalmente através do gerenciamento de Roles (Funções) e do Modelagem de Acesso.
Para aplicar uma política a vários usuários simultaneamente, você pode seguir estes mecanismos:
Dynamic Access Roles (Funções de Acesso Dinâmico): Permitem que você modele o acesso usando "dimensões" ou atributos do usuário.
O sistema atribui a função automaticamente a todos os usuários que atendem a critérios específicos (como departamento ou localização), garantindo o provisionamento por direito nato (birthright provisioning).
Access Modeling (Modelagem de Acesso): Você define e agrupa permissões em funções que refletem as necessidades de negócio.
Ferramentas de IA dentro do SailPoint podem ajudar a simplificar esse design, identificando padrões de acesso comuns entre grupos de usuários.
Workflows Automatizados: Através de fluxos de Joiner, Mover e Leaver (JML), a plataforma garante que, quando um grupo de usuários entra ou muda de cargo, as funções e políticas corretas sejam aplicadas ou removidas automaticamente via provisionamento.

### Conceitos importantes
- Provisionamento
- MFA
- SSO
- Governança de acessos

---

## Glossário

| RBAC | Controle de acesso baseado em função |
| MFA | Autenticação multifator |
| SSO | Login único |

---

## Prompts Reutilizáveis

- Explique IAM para iniciantes
- Crie um fluxo de provisionamento
- <img width="3429" height="5336" alt="NotebookLM Mind Map" src="https://github.com/user-attachments/assets/b50cfc86-591b-4c92-8ef7-77f8adefbc0d" />
