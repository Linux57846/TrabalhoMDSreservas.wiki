# Especificação dos Casos de Uso

Cada descrição textual aqui é composta por:

* **Identificador e Nome:** Código e designação da funcionalidade, idênticos aos do diagrama de Use Cases e da tabela de funcionalidades.
* **Ator Principal:** O perfil ou utilizador que inicia o caso de uso para atingir o seu objetivo.
* **Atores Secundários:** Outros utilizadores ou sistemas externos que intervêm na execução do caso de uso (quando aplicável).
* **Pré-condições:** Requisitos ou estados que têm de ser verdadeiros antes de o caso de uso poder ser iniciado.
* **Cenário Principal de Sucesso:** Sequência numerada de passos que descreve o fluxo normal de interação entre o ator e o sistema até à conclusão com sucesso.
* **Extensões:** Fluxos alternativos, opções ou tratamento de erros, identificados pelo número do passo do cenário principal onde ocorrem (ex.: 2a.), a condição que os ativa e o respetivo resultado.

---

## UC01 — Controlo de Acesso (Autenticar)

**Ator Principal:** Sistema (invocado via `<<include>>` por UC03, UC04, UC07, UC08, UC09, UC10, UC11, UC12, UC13, UC14, UC15 e UC17)  
**Atores Secundários:** Utilizador, Administrador  
**Pré-condições:** O utilizador ou administrador possui uma conta registada e ativa no sistema.

**Cenário Principal de Sucesso:**
1. O sistema solicita as credenciais de acesso ao utilizador (email institucional e palavra-passe).
2. O utilizador submete os dados de autenticação.
3. O sistema valida as credenciais, identifica o perfil associado (Aluno, Docente, Funcionário, Gestor de Departamento ou Administrador) e concede acesso à operação solicitada.

**Extensões:**
* **1a. O utilizador (Aluno, Docente ou Funcionário) ainda não tem conta:**
  1. O utilizador opta por registar-se e indica o nome, o email institucional, o perfil e a palavra-passe.
  2. O sistema valida o email institucional e verifica que ainda não está registado.
  3. O sistema cria a conta e regressa ao passo 1.
* **1b. Email não institucional ou já registado:**
  O sistema recusa o registo, indica o motivo e regressa ao passo 1a.
* **3a. Credenciais inválidas ou conta inexistente:**
  O sistema apresenta uma mensagem de erro de autenticação, impede o prosseguimento da operação e volta ao passo 1.
* **3b. Utilizador sem permissões para o perfil exigido pela funcionalidade:**
  O sistema informa que o acesso foi negado por falta de privilégios e termina o caso de uso.

---

## UC02 — Pesquisar Espaços e Equipamentos Disponíveis

**Ator Principal:** Utilizador (Aluno, Docente, Funcionário ou Gestor de Departamento)  
**Atores Secundários:** —  
**Pré-condições:** Existem espaços ou equipamentos ativos registados no sistema.

**Cenário Principal de Sucesso:**
1. O utilizador acede à funcionalidade de pesquisa de recursos disponíveis.
2. O utilizador seleciona o tipo de recurso pretendido (espaço ou equipamento), a data e o intervalo horário.
3. O utilizador aplica filtros opcionais (edifício, tipo de espaço, lotação mínima, equipamento fixo existente, ou categoria e departamento no caso de equipamentos).
4. O sistema apresenta a lista de espaços ativos ou de tipos de equipamento disponíveis para o período e critérios indicados, mostrando as respetivas características e quantidades livres.

**Extensões:**
* **4a. Não existem espaços ou equipamentos disponíveis para os critérios selecionados:**
  O sistema informa que não foram encontrados resultados disponíveis e permite alterar os filtros, regressando ao passo 2.

---

## UC03 — Reservar Espaço

**Ator Principal:** Utilizador (Aluno, Docente, Funcionário ou Gestor de Departamento)  
**Atores Secundários:** —  
**Pré-condições:** O utilizador encontra-se registado no sistema, não possui bloqueio ativo de reservas por não comparências e o espaço pretendido está ativo (não removido nem em manutenção/obras).

**Cenário Principal de Sucesso:**
1. O sistema executa UC01 — Controlo de Acesso (Autenticar).
2. O utilizador indica o espaço pretendido, a data, o horário (início e fim), o número previsto de participantes e a finalidade da reserva.
3. O sistema valida que o horário está dentro do horário de funcionamento do espaço, que não existe período de indisponibilidade, que o espaço está livre (sem reserva aprovada sobreposta) e que o número de participantes não ultrapassa a lotação máxima.
4. O sistema determina o estado inicial da reserva: **Aprovada** automaticamente se o utilizador for Docente, Funcionário ou Gestor e o espaço for uma sala de reuniões disponível, ou se for um Gestor a reservar um espaço do seu próprio departamento.
5. O sistema regista a reserva com o estado Aprovada, bloqueia o horário e apresenta o comprovativo da reserva.

**Extensões:**
* **1a. Utilizador com bloqueio ativo por não comparências:**
  O sistema informa o utilizador do bloqueio e da data em que volta a poder efetuar reservas, terminando o caso de uso.
* **2a. O utilizador pretende agendar uma reserva recorrente:**
  1. O utilizador opta por definir recorrência, invocando UC05 — Configurar Recorrência Semestral.
  2. O sistema valida a disponibilidade de cada ocorrência e regressa ao passo 3.
* **2b. O utilizador pretende requisitar equipamento associado à reserva:**
  O utilizador indica o equipamento pretendido e o sistema executa UC09 — Requisitar Equipamento associado a esta reserva.
* **3a. Lotação máxima excedida, horário fora do funcionamento, período de indisponibilidade ou horário já ocupado por uma reserva aprovada:**
  O sistema rejeita o pedido, indica o motivo ao utilizador e regressa ao passo 2 para correção dos dados.
* **4a. O utilizador tem perfil de Aluno:**
  1. O sistema valida se o espaço permite reservas por alunos e se o utilizador não excede o limite de horas semanais (caso contrário, recusa o pedido e termina o caso de uso).
  2. O sistema regista a reserva com o estado Pendente (aguardando aprovação do gestor) e informa o utilizador.
* **4b. Docente, Funcionário ou Gestor reserva um espaço que não é sala de reuniões (e, no caso do Gestor, que não pertence ao seu departamento):**
  O sistema regista a reserva com o estado Pendente (aguardando aprovação do gestor responsável pelo espaço) e informa o utilizador.
* **4c. Existem outros pedidos Pendentes para o mesmo espaço e horário:**
  O sistema aceita o pedido, que fica Pendente. Quando o gestor aprovar um dos pedidos, os restantes pedidos pendentes sobrepostos são rejeitados (UC10).

---

## UC04 — Reservar Atividade Letiva

**Ator Principal:** Docente  
**Atores Secundários:** —  
**Pré-condições:** Especializa UC03 — Reservar Espaço. O utilizador possui perfil de Docente autenticado, não tem bloqueio ativo de reservas e o espaço encontra-se ativo no sistema.

**Cenário Principal de Sucesso:**
1. O sistema executa UC01 — Controlo de Acesso (Autenticar) e valida o perfil de Docente.
2. O docente indica o espaço pretendido, a data, o horário, o número de participantes, a unidade curricular e assinala a reserva como Atividade Letiva.
3. O sistema valida a lotação máxima do espaço, o horário de funcionamento e que não existem outras atividades letivas aprovadas no mesmo horário.
4. O sistema regista a reserva letiva com o estado Pendente (aguardando aprovação do gestor responsável pelo espaço) e apresenta o comprovativo. Após a aprovação (UC10), a reserva letiva tem prioridade sobre as reservas não letivas.

**Extensões:**
* **2a. O docente pretende agendar aulas recorrentes ao longo do semestre:**
  1. O docente aciona a extensão UC05 — Configurar Recorrência Semestral.
  2. O sistema valida cada ocorrência até à data limite e regressa ao passo 3.
* **2b. O docente assinala a reserva como Exame:**
  O sistema regista a reserva com o tipo Exame. No período de fim de semestre, as reservas de exame prevalecem sobre as restantes reservas e sobre as ocorrências recorrentes, aplicando-se UC06 após a aprovação.
* **3a. Existe conflito com outra atividade letiva já aprovada:**
  O sistema informa que prevalece a atividade letiva registada anteriormente, rejeita o pedido e volta ao passo 2.
* **3b. Existe conflito com uma ou mais reservas não letivas:**
  O sistema aceita o pedido, que fica Pendente. Quando o gestor aprovar a reserva letiva (UC10), o sistema invoca a extensão UC06 — Cancelar Reservas Conflituantes para libertar o horário.

---

## UC05 — Configurar Recorrência Semestral

**Ator Principal:** Utilizador (via UC03 ou UC04)  
**Atores Secundários:** —  
**Pré-condições:** Estende UC03 — Reservar Espaço (e por herança UC04 — Reservar Atividade Letiva). O utilizador iniciou o preenchimento de um pedido de reserva.

**Cenário Principal de Sucesso:**
1. O utilizador ativa a opção de reserva recorrente.
2. O utilizador indica a data limite da recorrência (a periodicidade é semanal, no mesmo dia da semana e hora).
3. O sistema gera uma ocorrência por cada semana até à data limite e verifica que o intervalo não ultrapassa o limite máximo de um semestre letivo.
4. O sistema valida cada ocorrência, cria uma reserva individual por cada ocorrência livre e devolve a série ao caso de uso base.

**Extensões:**
* **3a. A data limite indicada ultrapassa o limite de um semestre:**
  O sistema alerta o utilizador para o limite semestral e solicita o ajuste da data limite, voltando ao passo 2.
* **4a. Uma ou mais ocorrências colidem com uma reserva já existente:**
  O sistema rejeita apenas as ocorrências em conflito, cria as restantes e indica ao utilizador as datas rejeitadas.
* **4b. Uma ocorrência coincide com uma reserva de exame em fim de semestre:**
  O sistema rejeita essa ocorrência, prevalecendo o exame, e indica a data ao utilizador.
* **4c. Todas as ocorrências estão em conflito:**
  O sistema não cria nenhuma reserva, indica as datas em conflito e regressa ao passo 2.

---

## UC06 — Cancelar Reservas Conflituantes

**Ator Principal:** Sistema (acionado via `<<extend>>` após aprovação em UC10)  
**Atores Secundários:** —  
**Pré-condições:** Estende UC10 — Aprovar / Rejeitar Pedidos. Uma reserva de atividade letiva ou de exame (em período de fim de semestre) foi aprovada pelo gestor para um espaço e horário ocupados por reservas de menor prioridade.

**Cenário Principal de Sucesso:**
1. O sistema identifica todas as reservas conflituantes de menor prioridade sobrepostas ao horário aprovado (reservas não letivas no caso de atividade letiva; restantes reservas e ocorrências recorrentes no caso de exame em fim de semestre).
2. O sistema altera automaticamente o estado dessas reservas para Cancelada, registando o motivo ("Prioridade letiva" ou "Prioridade de exame").
3. O sistema executa UC16 — Enviar Notificação para informar os utilizadores afetados.
4. O sistema liberta o espaço para a reserva aprovada e devolve o controlo ao caso de uso base.

**Extensões:**
* — (Fluxo automático interno, acionado apenas quando se verifica colisão).

---

## UC07 — Confirmar Reserva (Check-in)

**Ator Principal:** Utilizador (Aluno, Docente, Funcionário ou Gestor de Departamento)  
**Atores Secundários:** —  
**Pré-condições:** O utilizador possui uma reserva com estado Aprovada agendada para o próprio dia.

**Cenário Principal de Sucesso:**
1. O sistema executa UC01 — Controlo de Acesso (Autenticar).
2. O utilizador acede às suas reservas aprovadas e seleciona a opção de confirmar presença (check-in).
3. O sistema verifica que o pedido é efetuado dentro da janela de confirmação (entre 45 minutos antes e a hora de início da reserva).
4. O sistema altera o estado da reserva para Confirmada, mantém o espaço alocado ao utilizador e apresenta a confirmação no ecrã.

**Extensões:**
* **3a. O pedido é efetuado antes da abertura da janela (mais de 45 minutos antes do início):**
  O sistema informa a hora a partir da qual pode confirmar e termina o caso de uso.
* **3b. O utilizador não efetua a confirmação até à hora de início da reserva:**
  1. O sistema liberta automaticamente o espaço para outros utilizadores, altera o estado da reserva para Não comparência e regista-a no histórico do utilizador.
  2. Se o utilizador atingir 2 não comparências consecutivas não justificadas, o sistema bloqueia novas reservas durante 30 dias (duplicando o período de bloqueio por cada nova reincidência).

---

## UC08 — Cancelar Reserva ou Requisição

**Ator Principal:** Utilizador (Aluno, Docente, Funcionário ou Gestor de Departamento)  
**Atores Secundários:** —  
**Pré-condições:** O utilizador possui uma reserva ou requisição de equipamento ativa (nos estados Pendente ou Aprovada) cujo início ainda não ocorreu.

**Cenário Principal de Sucesso:**
1. O sistema executa UC01 — Controlo de Acesso (Autenticar).
2. O utilizador consulta a lista das suas reservas e requisições ativas e seleciona a que pretende anular.
3. O sistema valida que faltam pelo menos 24 horas para a hora de início.
4. O utilizador confirma a intenção de cancelar.
5. O sistema atualiza o estado para Cancelada, liberta o horário do espaço (ou as unidades de equipamento) e apresenta a confirmação do cancelamento.

**Extensões:**
* **3a. Faltam menos de 24 horas para o início:**
  O sistema informa que a antecedência mínima de 24 horas foi ultrapassada, impede o cancelamento e termina o caso de uso.

---

## UC09 — Requisitar Equipamento

**Ator Principal:** Utilizador (Aluno, Docente, Funcionário ou Gestor de Departamento)  
**Atores Secundários:** —  
**Pré-condições:** O utilizador não possui bloqueio ativo de requisições por atraso na devolução e existem unidades operacionais disponíveis do equipamento pretendido.

**Cenário Principal de Sucesso:**
1. O sistema executa UC01 — Controlo de Acesso (Autenticar).
2. O utilizador seleciona o tipo de equipamento pretendido, a quantidade e o período de requisição (data/hora de levantamento e devolução), de forma isolada ou associada a uma reserva de espaço.
3. O sistema verifica que o utilizador tem perfil de Docente, Funcionário ou Gestor (podendo requisitar de forma isolada ou associada) e confirma que existe stock operacional suficiente no período (excluindo unidades danificadas ou em manutenção).
4. O sistema regista o pedido e define o estado: **Pendente** se a requisição for isolada (aguardando aprovação do gestor do departamento proprietário do equipamento); **Aprovada** automaticamente se estiver associada a uma reserva aprovada automaticamente e existirem unidades disponíveis; se estiver associada a uma reserva Pendente, acompanha o estado dessa reserva.

**Extensões:**
* **1a. Utilizador bloqueado por atraso na devolução de equipamento:**
  O sistema informa o utilizador do impedimento ativo e da data de término do bloqueio, terminando o caso de uso.
* **3a. O utilizador tem perfil de Aluno:**
  1. O sistema exige que o aluno associe o pedido a uma reserva de espaço ativa em seu nome (caso não exista, recusa o pedido e termina o caso de uso).
  2. O sistema regista a requisição com o estado Pendente e informa o aluno.
* **3b. Quantidade operacional insuficiente para o período solicitado:**
  O sistema informa a quantidade máxima disponível nesse horário e regressa ao passo 2. Se o equipamento estava associado a uma reserva aprovada automaticamente, a reserva mantém-se e o equipamento é recusado, com notificação ao utilizador.

---

## UC10 — Aprovar / Rejeitar Pedidos

**Ator Principal:** Gestor de Departamento  
**Atores Secundários:** —  
**Pré-condições:** Existem pedidos de reserva de espaço ou requisição de equipamento no estado Pendente associados ao departamento gerido pelo gestor.

**Cenário Principal de Sucesso:**
1. O sistema executa UC01 — Controlo de Acesso (Autenticar).
2. O gestor consulta a lista de pedidos pendentes do seu departamento.
3. O gestor seleciona um pedido e opta por Aprovar.
4. O sistema verifica que não existe reserva Aprovada sobreposta, atualiza o estado do pedido para Aprovada, altera para Rejeitada o estado dos restantes pedidos pendentes sobrepostos para o mesmo recurso e horário, e sincroniza o estado das requisições de equipamento associadas.
5. Se o pedido aprovado for uma Atividade Letiva ou um Exame em fim de semestre com sobreposição de reservas de menor prioridade, o sistema aciona a extensão UC06 — Cancelar Reservas Conflituantes.
6. O sistema executa UC16 — Enviar Notificação para informar o requerente da aprovação e os restantes utilizadores da rejeição.

**Extensões:**
* **3a. O gestor opta por Rejeitar o pedido:**
  1. O gestor introduz o motivo da rejeição (obrigatório).
  2. O sistema altera o estado do pedido para Rejeitada, executa UC16 — Enviar Notificação para informar o requerente e termina o caso de uso.
* **4a. Entretanto surgiu uma reserva Aprovada sobreposta:**
  O sistema impede a aprovação, informa o gestor do conflito e regressa ao passo 2.

---

## UC11 — Gerir Espaços e Equipamentos

**Ator Principal:** Gestor de Departamento  
**Atores Secundários:** —  
**Pré-condições:** O departamento associado ao gestor encontra-se criado no sistema.

**Cenário Principal de Sucesso:**
1. O sistema executa UC01 — Controlo de Acesso (Autenticar).
2. O gestor acede ao painel de recursos do seu departamento e escolhe criar ou editar um espaço (nome, edifício, tipo, lotação máxima, equipamento fixo, horário de funcionamento, permissão de reserva por alunos) ou um tipo de equipamento (designação, categoria, quantidade total e estado operacional de cada unidade).
3. O gestor preenche ou altera os dados pretendidos e submete as alterações.
4. O sistema valida os dados, atualiza o inventário e o stock disponível (excluindo unidades marcadas como danificadas ou em manutenção) e apresenta a confirmação.

**Extensões:**
* **2a. O gestor solicita a remoção de um espaço ou equipamento:**
  1. O sistema verifica se existem reservas ou requisições futuras (pendentes ou aprovadas) associadas ao recurso.
  2. Caso não existam, o sistema efetua uma remoção lógica (marca o recurso como inativo, retirando-o das pesquisas mas preservando todo o histórico) e termina o caso de uso.
  3. Caso existam, o sistema impede a remoção e informa o gestor de que deve tratá-las previamente.
* **2b. O gestor regista a reparação de unidades danificadas:**
  O sistema repõe essas unidades na quantidade disponível do tipo de equipamento.

---

## UC12 — Marcar Indisponibilidade (Manutenção / Obras)

**Ator Principal:** Gestor de Departamento  
**Atores Secundários:** —  
**Pré-condições:** O espaço ou equipamento pertence a um departamento gerido pelo gestor.

**Cenário Principal de Sucesso:**
1. O sistema executa UC01 — Controlo de Acesso (Autenticar).
2. O gestor seleciona um espaço ou equipamento do seu departamento e escolhe a opção de marcar indisponibilidade.
3. O gestor define o período de início e fim da indisponibilidade e indica o motivo (ex.: obras, reparação ou manutenção).
4. O sistema bloqueia o recurso para novas reservas ou requisições durante o intervalo definido.
5. O sistema altera para Cancelada, com o motivo "indisponibilidade", todas as reservas ou requisições existentes nesse período e executa UC16 — Enviar Notificação para alertar os utilizadores afetados, com indicação para submeterem um novo pedido.

**Extensões:**
* **5a. Não existem reservas ou requisições afetadas no período definido:**
  O sistema apenas regista o período de indisponibilidade e apresenta a confirmação ao gestor.

---

## UC13 — Registar Levantamento e Devolução

**Ator Principal:** Gestor de Departamento  
**Atores Secundários:** —  
**Pré-condições:** Existe uma requisição de equipamento com estado Aprovada pertencente a um departamento gerido pelo gestor.

**Cenário Principal de Sucesso:**
1. O sistema executa UC01 — Controlo de Acesso (Autenticar).
2. O gestor localiza a requisição aprovada do utilizador e regista o levantamento do equipamento (data e hora efetivas e unidades entregues). O estado passa a Levantado.
3. Aquando da devolução do material pelo utilizador, o gestor regista a devolução (data e hora efetivas), verifica o estado de conservação de cada unidade e confirma que se encontram operacionais.
4. O sistema altera o estado da requisição para Devolvido e repõe as unidades na quantidade disponível do departamento.

**Extensões:**
* **3a. O equipamento é devolvido danificado:**
  1. O gestor regista o dano nas unidades afetadas.
  2. O sistema retira automaticamente essas unidades da quantidade disponível (stock) até que a reparação seja registada em UC11.
* **3b. O prazo de devolução termina sem que o equipamento tenha sido devolvido (ou a devolução é registada fora do prazo):**
  O sistema deteta o atraso, regista o incumprimento e bloqueia o utilizador de efetuar novas requisições de equipamento durante 30 dias, sem restringir a realização de reservas de espaços.

---

## UC14 — Consultar Histórico e Taxa de Ocupação

**Ator Principal:** Gestor de Departamento  
**Atores Secundários:** —  
**Pré-condições:** Existem registos associados aos recursos de um departamento gerido pelo gestor.

**Cenário Principal de Sucesso:**
1. O sistema executa UC01 — Controlo de Acesso (Autenticar).
2. O gestor acede à área de consulta e estatísticas do seu departamento.
3. O gestor seleciona o espaço, o período e, opcionalmente, filtros por estado e data.
4. O sistema apresenta a lista das reservas (ativas e históricas) dos espaços sob a sua responsabilidade, o histórico de utilização e a taxa de ocupação por dia útil, calculada pela razão entre as horas reservadas (reservas Aprovadas e Confirmadas, excluindo Canceladas e Não comparência) e o total de horas disponíveis no horário de funcionamento (08h00 às 20h00), deduzidos os períodos de indisponibilidade.

**Extensões:**
* **4a. Não existem registos de utilização no intervalo selecionado:**
  O sistema apresenta o histórico vazio e indica uma taxa de ocupação de 0%.

---

## UC15 — Gerir Departamentos e Gestores

**Ator Principal:** Administrador  
**Atores Secundários:** —  
**Pré-condições:** —

**Cenário Principal de Sucesso:**
1. O sistema executa UC01 — Controlo de Acesso (Autenticar) e valida o perfil de Administrador.
2. O administrador acede à gestão organizacional e cria ou edita um departamento ou serviço.
3. O administrador regista um novo gestor de departamento (ou seleciona um existente) e associa-o a um ou mais departamentos ou serviços.
4. O sistema guarda a estrutura organizacional, atualiza as permissões do gestor e apresenta a confirmação.

**Extensões:**
* **2a. O nome ou código do departamento já se encontra registado:**
  O sistema alerta o administrador para a duplicação e solicita novos dados, regressando ao passo 2.

---

## UC16 — Enviar Notificação

**Ator Principal:** Sistema (invocado via `<<include>>` por UC06, UC10 e UC12)  
**Atores Secundários:** Serviço de E-mail  
**Pré-condições:** Ocorreu um evento relevante numa reserva ou requisição (aprovação, rejeição, cancelamento por prioridade letiva/exame ou cancelamento por indisponibilidade/manutenção).

**Cenário Principal de Sucesso:**
1. O sistema gera uma notificação interna contendo o destinatário, o conteúdo da mensagem, a data/hora de emissão e o estado Não lida.
2. O sistema disponibiliza a notificação para consulta interna na plataforma.
3. O sistema estabelece comunicação com o ator secundário Serviço de E-mail e envia uma cópia da notificação para o endereço institucional do destinatário.

**Extensões:**
* **3a. Falha temporária na comunicação com o Serviço de E-mail:**
  O sistema garante a gravação da notificação interna na plataforma e agenda uma nova tentativa de envio por correio eletrónico, sem reverter a operação principal.

---

## UC17 — Consultar Reservas, Histórico e Notificações

**Ator Principal:** Utilizador (Aluno, Docente, Funcionário ou Gestor de Departamento)  
**Atores Secundários:** —  
**Pré-condições:** O utilizador possui uma conta ativa no sistema.

**Cenário Principal de Sucesso:**
1. O sistema executa UC01 — Controlo de Acesso (Autenticar).
2. O utilizador acede à sua área pessoal para consultar as suas reservas, requisições de equipamento ou notificações.
3. O sistema apresenta a lista das reservas e requisições (ativas e históricas) com o respetivo estado atual, bem como as notificações internas recebidas (com indicação de lida/não lida).
4. O utilizador seleciona uma notificação para leitura e o sistema atualiza o respetivo estado para Lida.

**Extensões:**
* **3a. O utilizador ainda não possui reservas, requisições ou notificações registadas:**
  O sistema apresenta a respetiva lista vazia e termina o caso de uso.