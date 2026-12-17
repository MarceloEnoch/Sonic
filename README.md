# Sonic Barber

## 1. Visão geral

O **Sonic Barber** é uma plataforma web para gerenciamento de agendamentos, clientes e serviços de barbearia.

O projeto tem como objetivo automatizar o processo de agendamento, facilitar a experiência dos clientes, reduzir o trabalho administrativo do barbeiro e disponibilizar informações gerenciais sobre atendimentos e receitas.

A plataforma deverá oferecer autenticação simplificada, integração com o Google Agenda, gerenciamento de disponibilidade e acompanhamento financeiro.

### 1.1. Contexto atual

Atualmente, Sonic utiliza a plataforma Avec para disponibilizar seus serviços e receber agendamentos.

O estabelecimento está identificado como **SB VISAGE STUDIO**, localizado em Brasília, Distrito Federal.

O sistema atual apresenta:

- Catálogo de serviços individuais.
- Catálogo de combos.
- Preços dos serviços.
- Informações do estabelecimento.
- Horários de funcionamento.
- Identificação do profissional.
- Funcionalidade de agendamento.

Foram identificados inicialmente 44 serviços e combos, distribuídos em duas categorias:

- Sonic 21: 21 serviços.
- Combos Sonic 23: 23 serviços e combos.

O catálogo atual deverá servir como referência para o desenvolvimento do Sonic Barber.

A duração dos serviços, as regras operacionais e os dados históricos de agendamento ainda precisam ser levantados.

A substituição da plataforma atual deverá ser planejada para evitar interrupções nos atendimentos e conflitos entre agendas.

## 2. Público-alvo

### 2.1. Clientes

Pessoas interessadas em consultar serviços, verificar horários disponíveis e realizar agendamentos de maneira rápida e intuitiva.

O sistema deverá atender tanto clientes antigos quanto novos clientes.

### 2.2. Administrador

**Sonic**, profissional responsável pela prestação dos serviços, gerenciamento dos horários, administração dos agendamentos e acompanhamento dos resultados do negócio.

## 3. Objetivos do projeto

- Simplificar o agendamento de serviços.
- Eliminar a necessidade de criar e memorizar senhas.
- Centralizar o gerenciamento de horários e compromissos.
- Evitar conflitos e sobreposições de agendamentos.
- Integrar os agendamentos ao Google Agenda do Sonic.
- Aproveitar a base histórica de aproximadamente 3.000 clientes.
- Permitir o gerenciamento de serviços individuais e combos.
- Facilitar o acompanhamento de receitas previstas e realizadas.
- Disponibilizar indicadores para apoiar decisões comerciais.
- Oferecer uma experiência moderna e intuitiva em dispositivos móveis.
- Permitir a evolução gradual da plataforma.

## 4. Funcionalidades

### 4.1. Área do cliente

- Autenticação com Google ou Microsoft.
- Cadastro automático no primeiro acesso.
- Consulta aos serviços oferecidos.
- Visualização de preços e durações.
- Consulta exclusiva aos horários disponíveis.
- Agendamento de serviços.
- Consulta e cancelamento de agendamentos.
- Visualização da localização da barbearia.
- Visualização do portfólio de trabalhos realizados.
- Registro de preferências e sugestões para o atendimento.

### 4.2. Área administrativa

- Gerenciamento de clientes.
- Importação de clientes por planilha Excel.
- Cadastro e gerenciamento de serviços individuais.
- Cadastro e gerenciamento de combos.
- Definição de preços e durações.
- Configuração de dias e horários de funcionamento.
- Cadastro de folgas, férias e bloqueios.
- Gerenciamento de agendamentos.
- Integração com Google Agenda.
- Monitoramento de atendimentos realizados.
- Acompanhamento de receitas previstas e realizadas.
- Painel interativo de indicadores gerenciais.
- Análise de frequência, faturamento e comportamento dos clientes.

## 5. Regras de negócio

### RN001: Cadastro e autenticação

1. Qualquer pessoa poderá acessar a plataforma e solicitar agendamentos.
2. A autenticação será realizada por meio de contas Google ou Microsoft.
3. Não será necessário criar uma senha específica para o Sonic Barber.
4. No primeiro acesso, o sistema deverá identificar ou cadastrar automaticamente o cliente.
5. Uma planilha Excel contendo aproximadamente 3.000 clientes será importada para formar a base histórica.
6. A planilha deverá conter, inicialmente, nome, telefone e e-mail.
7. Quando o e-mail autenticado corresponder a um cadastro importado, o sistema poderá associar a identidade ao cliente existente.
8. A associação automática exigirá que o provedor tenha confirmado o endereço de e-mail.
9. Quando não existir correspondência, um novo cadastro será criado.
10. E-mails duplicados, divergentes ou não verificados deverão receber tratamento específico para evitar associações incorretas.
11. A identificação como cliente antigo não será obrigatória para utilizar a plataforma.
12. O sistema deverá distinguir clientes e administradores, garantindo permissões adequadas a cada perfil.

### RN002: Disponibilidade e agendamento

1. O cliente deverá selecionar um serviço antes de consultar os horários disponíveis.
2. O sistema exibirá exclusivamente horários disponíveis para o serviço selecionado.
3. A disponibilidade deverá considerar:
   - Dias e horários de trabalho definidos pelo Sonic.
   - Folgas, férias e bloqueios.
   - Compromissos existentes no Google Agenda.
   - Duração do serviço selecionado.
   - Agendamentos registrados na plataforma.
4. Cada horário oferecido deverá comportar integralmente a duração do serviço.
5. Horários ocupados, bloqueados ou incompatíveis não poderão ser apresentados.
6. A disponibilidade deverá ser verificada novamente no momento da confirmação.
7. O sistema deverá impedir agendamentos simultâneos ou sobrepostos.
8. Agendamentos confirmados deverão ser registrados na plataforma e sincronizados com o Google Agenda.
9. Alterações realizadas diretamente no Google Agenda deverão ser consideradas na disponibilidade.
10. Falhas de sincronização deverão ser tratadas para evitar reservas conflitantes.
11. O cliente deverá receber uma confirmação somente quando o agendamento estiver efetivamente garantido.
12. A plataforma deverá considerar o fuso horário de Brasília na apresentação e no processamento dos agendamentos.

### RN003: Gerenciamento de serviços

1. Sonic poderá cadastrar, editar e desativar serviços.
2. Cada serviço deverá possuir, no mínimo:
   - Nome.
   - Descrição.
   - Preço.
   - Duração estimada.
   - Situação de disponibilidade.
3. Apenas serviços ativos poderão receber novos agendamentos.
4. O preço e a duração do serviço deverão ser considerados no momento do agendamento.
5. Alterações posteriores nos serviços não deverão modificar automaticamente os valores e durações dos agendamentos existentes.
6. O sistema deverá permitir organizar os serviços em categorias.
7. O sistema deverá permitir cadastrar combos com preços e durações próprios.
8. Os serviços e combos deverão poder ser administrados sem alterações no código da aplicação.
9. O catálogo atual da Avec será utilizado como referência inicial, sujeito à validação do Sonic.

### RN004: Cancelamento de agendamentos

1. O cliente poderá consultar seus agendamentos.
2. O cliente poderá solicitar o cancelamento de agendamentos futuros.
3. Agendamentos cancelados não deverão permanecer como compromissos ativos.
4. O cancelamento deverá ser refletido no Google Agenda.
5. O horário liberado poderá voltar a ser disponibilizado para outros clientes.
6. As informações dos agendamentos cancelados deverão permanecer registradas para fins históricos.
7. Falhas na sincronização de cancelamentos deverão ser identificadas e tratadas antes da liberação definitiva do horário.

### RN005: Monitoramento financeiro

1. O sistema deverá calcular a receita prevista com base nos serviços agendados e respectivos valores.
2. A receita realizada deverá considerar os atendimentos efetivamente concluídos e os valores registrados.
3. Agendamentos cancelados não deverão compor a receita prevista ativa.
4. O sistema deverá permitir acompanhar a quantidade de serviços realizados.
5. O painel gerencial deverá apresentar indicadores de desempenho.
6. As análises poderão considerar:
   - Receita prevista.
   - Receita realizada.
   - Quantidade de atendimentos.
   - Ticket médio.
   - Serviços mais procurados.
   - Frequência de clientes.
   - Clientes com maior faturamento acumulado.
   - Cancelamentos e horários ociosos.
7. Os indicadores deverão permitir análises por períodos.
8. As informações financeiras deverão distinguir valores previstos de valores efetivamente recebidos.

### RN006: Integração e transição do sistema atual

1. O catálogo existente na Avec deverá ser utilizado como referência para o cadastro inicial de serviços.
2. A importação dos serviços dependerá da confirmação de nomes, preços e durações.
3. Os serviços existentes deverão ser identificados individualmente para evitar duplicidades.
4. O sistema deverá permitir atualizar os preços e as durações sem comprometer o histórico de agendamentos.
5. A possibilidade de exportação de dados da Avec deverá ser investigada antes da definição de qualquer processo automatizado.
6. A integração com Google Agenda deverá considerar compromissos existentes e novos agendamentos.
7. A transição entre plataformas deverá evitar que o mesmo horário seja reservado em sistemas diferentes.
8. A descontinuação da plataforma atual somente deverá ocorrer após a validação do funcionamento do novo sistema.

## 6. Produto Mínimo Viável (MVP)

A primeira versão deverá concentrar-se na funcionalidade principal:

**Permitir que clientes agendem serviços com segurança, sem conflitos de horários e com integração ao Google Agenda do Sonic.**

### 6.1. Funcionalidades incluídas

- [ ] Autenticação com Google.
- [ ] Autenticação com Microsoft.
- [ ] Cadastro automático de clientes.
- [ ] Cadastro de serviços, preços e durações.
- [ ] Cadastro de combos.
- [ ] Configuração de horários de trabalho.
- [ ] Cadastro de períodos indisponíveis.
- [ ] Consulta de horários disponíveis.
- [ ] Agendamento de serviços.
- [ ] Prevenção de conflitos de horários.
- [ ] Consulta de agendamentos.
- [ ] Cancelamento de agendamentos.
- [ ] Integração com Google Agenda.
- [ ] Área administrativa básica.
- [ ] Validação do fluxo completo de agendamento.

### 6.2. Funcionalidades previstas para versões posteriores

- [ ] Importação da base histórica de clientes.
- [ ] Painel de Business Intelligence.
- [ ] Indicadores financeiros avançados.
- [ ] Análises de comportamento dos clientes.
- [ ] Portfólio de trabalhos realizados.
- [ ] Registro de preferências e sugestões de cortes.
- [ ] Funcionalidades adicionais de relacionamento com clientes.

## 7. Requisitos não funcionais

- **Segurança:** proteger dados pessoais e impedir acessos não autorizados.
- **Privacidade:** tratar dados pessoais conforme a LGPD.
- **Usabilidade:** oferecer uma experiência simples, especialmente em dispositivos móveis.
- **Confiabilidade:** evitar perda, duplicação e sobreposição de agendamentos.
- **Disponibilidade:** permitir consultas e agendamentos durante os períodos de funcionamento da plataforma.
- **Manutenibilidade:** organizar o software para facilitar correções e evolução.
- **Integração:** tratar adequadamente falhas e limitações dos serviços externos.
- **Desempenho:** oferecer respostas rápidas nas consultas de serviços e horários.
- **Consistência:** preservar a integridade das informações durante operações simultâneas.
- **Rastreabilidade:** permitir identificar alterações relevantes em agendamentos e cadastros.

## 8. Tecnologias e arquitetura

As tecnologias serão definidas após a análise dos requisitos e o mapeamento dos fluxos principais.

As decisões deverão considerar:

- Simplicidade de implementação.
- Facilidade de manutenção.
- Segurança.
- Custos de infraestrutura.
- Integração com serviços externos.
- Necessidades reais de crescimento.
- Facilidade de implantação.
- Capacidade de evolução.

A arquitetura deverá priorizar a separação de responsabilidades e evitar complexidade desnecessária.

Não serão adotados padrões arquiteturais exclusivamente por preferência tecnológica.

Cada decisão deverá ser justificada pelas necessidades concretas do projeto.

## 9. Referências do sistema atual

### 9.1. Plataforma

- **Sistema:** Avec.
- **Endereço:** https://www.avec.app/
- **Plataforma de agendamentos:** agendamento.avec.beauty.
- **Estabelecimento:** SB VISAGE STUDIO.
- **Profissional:** Sonic.

### 9.2. Catálogo

O levantamento inicial identificou:

- 21 serviços individuais.
- 23 serviços e combos.
- 44 entradas no catálogo.

Os valores e descrições foram registrados a partir das informações apresentadas na plataforma atual.

A duração dos serviços ainda deverá ser confirmada.

### 9.3. Informações pendentes

- [ ] Confirmar preços e descrições dos serviços.
- [ ] Confirmar serviços duplicados.
- [ ] Levantar a duração de cada serviço.
- [ ] Confirmar horários de funcionamento.
- [ ] Verificar possibilidades de exportação de dados da Avec.
- [ ] Identificar compromissos existentes que deverão ser considerados na transição.
- [ ] Confirmar a utilização atual do Google Agenda pelo Sonic.

## 10. Status do projeto

**Fase atual:** planejamento e definição de requisitos.

### Etapas do desenvolvimento

- [x] Definição do objetivo.
- [x] Identificação do público-alvo.
- [x] Levantamento inicial das funcionalidades.
- [x] Definição das regras de negócio iniciais.
- [x] Delimitação do MVP.
- [x] Levantamento inicial do sistema atual.
- [x] Identificação do catálogo de serviços existente.
- [ ] Mapeamento dos fluxos de utilização.
- [ ] Modelagem do domínio.
- [ ] Definição da arquitetura.
- [ ] Escolha das tecnologias.
- [ ] Modelagem do banco de dados.
- [ ] Implementação do MVP.
- [ ] Testes e validação.
- [ ] Publicação.

## 11. Próxima etapa

### Mapeamento do fluxo principal de agendamento

Documentar o processo completo, considerando:

1. Acesso do cliente à plataforma.
2. Autenticação com Google ou Microsoft.
3. Identificação ou cadastro automático do cliente.
4. Seleção do serviço desejado.
5. Consulta aos horários disponíveis.
6. Seleção da data e do horário.
7. Validação da disponibilidade.
8. Registro do agendamento.
9. Sincronização com Google Agenda.
10. Confirmação ao cliente.

O fluxo deverá contemplar também situações excepcionais, como indisponibilidade de horários, conflitos de agendamento e falhas de integração.

Esse mapeamento servirá como referência para a modelagem do domínio e a definição da arquitetura.