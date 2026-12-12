# Especificação dos Casos de Uso

Cada descrição textual aqui é composta por:

* **Identificador e Nome:** Código e designação da funcionalidade, idênticos aos do diagrama de Use Cases e da tabela de funcionalidades.
* **Ator Principal:** O perfil ou utilizador que inicia o caso de uso para atingir o seu objetivo.
* **Atores Secundários:** Outros utilizadores ou sistemas externos que intervêm na execução do caso de uso (quando aplicável).
* **Pré-condições:** Requisitos ou estados que têm de ser verdadeiros antes de o caso de uso poder ser iniciado.
* **Cenário Principal de Sucesso:** Sequência numerada de passos que descreve o fluxo normal de interação entre o ator e o sistema até à conclusão com sucesso.
* **Extensões:** Fluxos alternativos, opções ou tratamento de erros, identificados pelo número do passo do cenário principal onde ocorrem (ex.: `2a.`), a condição que os ativa e o respetivo resultado.

---

### UC01 — Controlo de Acesso (Autenticar)
* **Ator Principal:** Sistema (invocado via `<<include>>` por `UC03`, `UC04`, `UC09`, `UC10`, `UC11` e `UC15`)
* **Atores Secundários:** Utilizador, Administrador
* **Pré-condições:** O utilizador ou administrador possui uma conta registada e ativa no sistema.

**Cenário Principal de Sucesso:**
1. O sistema solicita as credenciais de acesso ao utilizador (identificador institucional e palavra-passe).
2. O utilizador submete os dados de autenticação.
3. O sistema valida as credenciais, identifica o perfil associado (Aluno, Docente, Funcionário, Gestor de Departamento ou Administrador) e concede acesso à operação solicitada.

**Extensões:**
* **3a. Credenciais inválidas ou conta inexistente:**
  1. O sistema apresenta uma mensagem de erro de autenticação, impede o prosseguimento da operação e volta ao passo 1.
* **3b. Utilizador sem permissões para o perfil exigido pela funcionalidade:**
  1. O sistema informa que o acesso foi negado por falta de privilégios e termina o caso de uso.

---

### UC02 — Pesquisar Espaços e Equipamentos Disponíveis
* **Ator Principal:** Utilizador (Aluno, Docente, Funcionário ou Gestor de Departamento)
* **Atores Secundários:** —
* **Pré-condições:** Existem espaços ou equipamentos ativos registados no sistema.

**Cenário Principal de Sucesso:**
1. O utilizador acede à funcionalidade de pesquisa de recursos disponíveis.
2. O utilizador seleciona o tipo de recurso pretendido (espaço ou equipamento), a data e o intervalo horário.
3. O utilizador aplica filtros opcionais (edifício, tipo de espaço, lotação mínima, equipamento existente ou departamento).
4. O sistema apresenta a lista de espaços ou equipamentos disponíveis para o período e critérios indicados, mostrando as respetivas características e quantidades livres.

**Extensões:**
* **4a. Não existem espaços ou equipamentos disponíveis para os critérios selecionados:**
  1. O sistema informa que não foram encontrados resultados disponíveis e permite alterar os filtros, regressando ao passo 2.

---

### UC03 — Reservar Espaço
* **Ator Principal:** Utilizador (Aluno, Docente, Funcionário ou Gestor de Departamento)
* **Atores Secundários:** —
* **Pré-condições:** O utilizador encontra-se registado no sistema, não possui bloqueios ativos por não comparências e o espaço pretendido está ativo (não removido nem em manutenção/obras).

**Cenário Principal de Sucesso:**
1. O sistema executa <u>UC01 — Controlo de Acesso (Autenticar)</u>.
2. O utilizador indica o espaço pretendido, a data, o horário (início e fim), o número de participantes e a finalidade da reserva.
3. O sistema valida que o espaço está livre no horário indicado e que o número de participantes não ultrapassa a lotação máxima do espaço.
4. O sistema verifica que o utilizador é Docente, Funcionário ou Gestor a reservar uma sala de reunião ou um espaço afeto ao seu próprio departamento.
5. O sistema regista a reserva com o estado **Aprovada**, bloqueia o horário e apresenta o comprovativo da reserva.

**Extensões:**
* **1a. Utilizador suspenso por excesso de não comparências:**
  1. O sistema informa o utilizador do bloqueio ativo e da data em que volta a poder efetuar reservas, terminando o caso de uso.
* **2a. O utilizador pretende agendar uma reserva periódica:**
  1. O utilizador opta por definir recorrência, invocando <u>UC05 — Configurar Recorrência Semestral</u>.
  2. O sistema valida a disponibilidade de todas as datas do período e regressa ao passo 3.
* **3a. Lotação máxima excedida ou horário já ocupado por uma reserva aprovada:**
  1. O sistema notifica o utilizador do impedimento e regressa ao passo 2 para correção dos dados.
* **4a. O utilizador tem perfil de Aluno:**
  1. O sistema valida se o espaço permite reservas por alunos e se o utilizador não excede o limite de 8 horas anuais (caso contrário, recusa o pedido e termina o caso de uso).
  2. O sistema regista a reserva com o estado **Pendente** (aguardando validação do gestor) e informa o utilizador.
* **4b. Docente ou Funcionário reserva espaço fora do seu departamento (exceto salas de reunião):**
  1. O sistema regista a reserva com o estado **Pendente** (aguardando aprovação do gestor responsável pelo espaço) e informa o utilizador.

---

### UC04 — Reservar Atividade Letiva
* **Ator Principal:** Docente
* **Atores Secundários:** —
* **Pré-condições:** Especializa `UC03 — Reservar Espaço`. O utilizador possui perfil de Docente autenticado e o espaço encontra-se ativo no sistema.

**Cenário Principal de Sucesso:**
1. O sistema executa <u>UC01 — Controlo de Acesso (Autenticar)</u> e valida o perfil de Docente.
2. O docente indica o espaço pretendido, a data, o horário, o número de participantes, a unidade curricular e assinala a reserva como **Atividade Letiva**.
3. O sistema valida a lotação máxima do espaço e verifica que não existem outras atividades letivas aprovadas no mesmo horário.
4. O sistema regista a reserva letiva (com aprovação automática se for no departamento do docente, ou pendente de aprovação do gestor responsável) e apresenta o comprovativo.

**Extensões:**
* **2a. O docente pretende agendar aulas recorrentes ao longo do semestre:**
  1. O docente aciona a extensão <u>UC05 — Configurar Recorrência Semestral</u>.
  2. O sistema valida todas as ocorrências até ao final do semestre e regressa ao passo 3.
* **3a. Existe conflito com outra atividade letiva já aprovada:**
  1. O sistema informa que prevalece a atividade letiva registada anteriormente e volta ao passo 2.
* **3b. Existe conflito com uma ou mais reservas não letivas:**
  1. O sistema invoca a extensão condicional <u>UC06 — Cancelar Reservas Não Letivas Conflituantes</u> para libertar o horário e prossegue para o passo 4.

---

### UC05 — Configurar Recorrência Semestral
* **Ator Principal:** Utilizador (via `UC03` ou `UC04`)
* **Atores Secundários:** —
* **Pré-condições:** Estende `UC03 — Reservar Espaço` (e por herança `UC04 — Reservar Atividade Letiva`). O utilizador iniciou o preenchimento de um pedido de reserva.

**Cenário Principal de Sucesso:**
1. O utilizador ativa a opção de reserva recorrente.
2. O utilizador seleciona a periodicidade pretendida (semanal ou quinzenal) e a data de término dentro do semestre letivo em curso.
3. O sistema gera todas as ocorrências correspondentes e verifica que o intervalo não ultrapassa o limite máximo de um semestre letivo.
4. O sistema confirma que não existem conflitos em nenhuma das datas geradas e devolve a série de datas ao caso de uso base.

**Extensões:**
* **3a. A data final indicada ultrapassa o limite de um semestre:**
  1. O sistema alerta o utilizador para o limite semestral e solicita o ajuste da data final, voltando ao passo 2.
* **4a. Pelo menos uma das datas da recorrência colide com uma reserva já existente:**
  1. O sistema rejeita o pedido recorrente na totalidade, indica as datas em conflito e regressa ao passo 2.

---

### UC06 — Cancelar Reservas Não Letivas Conflituantes
* **Ator Principal:** Docente (acionado automaticamente pelo sistema durante `UC04`)
* **Atores Secundários:** —
* **Pré-condições:** Estende `UC04 — Reservar Atividade Letiva`. Foi submetida e aprovada uma reserva de atividade letiva para um espaço e horário ocupados por reservas não letivas.

**Cenário Principal de Sucesso:**
1. O sistema identifica todas as reservas não letivas (pendentes ou aprovadas) sobrepostas ao horário da atividade letiva.
2. O sistema altera automaticamente o estado dessas reservas para **Cancelada**, registando a justificação *"Prioridade letiva"*.
3. O sistema liberta o espaço para a atividade letiva e devolve o controlo ao caso de uso base.

**Extensões:**
* — *(Fluxo automático interno acionado apenas quando se verifica colisão).*

---

### UC07 — Confirmar Reserva (Check-in)
* **Ator Principal:** Utilizador (Aluno, Docente, Funcionário ou Gestor de Departamento)
* **Atores Secundários:** —
* **Pré-condições:** O utilizador possui uma reserva com estado *Aprovada* agendada para o próprio dia.

**Cenário Principal de Sucesso:**
1. O utilizador acede às suas reservas aprovadas e seleciona a opção de confirmar presença (*check-in*).
2. O sistema verifica que o pedido é efetuado dentro da janela permitida (até 45 minutos antes da hora de início da reserva).
3. O sistema regista a confirmação da reserva, mantém o espaço alocado ao utilizador e apresenta a confirmação no ecrã.

**Extensões:**
* **2a. O utilizador não efetua a confirmação até 45 minutos antes do início da reserva:**
  1. O sistema liberta automaticamente o espaço para outros utilizadores e regista uma **não comparência** no histórico do utilizador.
  2. Se o utilizador atingir 2 não comparências consecutivas não justificadas, o sistema bloqueia novas reservas durante 30 dias (duplicando o período de bloqueio por cada nova reincidência).

---

### UC08 — Cancelar Reserva
* **Ator Principal:** Utilizador (Aluno, Docente, Funcionário ou Gestor de Departamento)
* **Atores Secundários:** —
* **Pré-condições:** O utilizador possui uma reserva ativa (nos estados *Pendente* ou *Aprovada*) cujo início ainda não ocorreu.

**Cenário Principal de Sucesso:**
1. O utilizador consulta a lista das suas reservas ativas e seleciona a reserva que pretende anular.
2. O sistema valida que faltam pelo menos 24 horas para a hora de início da reserva.
3. O utilizador confirma a intenção de cancelar.
4. O sistema atualiza o estado da reserva para **Cancelada**, liberta o horário do espaço e apresenta a confirmação do cancelamento.

**Extensões:**
* **2a. Faltam menos de 24 horas para o início da reserva:**
  1. O sistema informa que a antecedência mínima de 24 horas foi ultrapassada, impede o cancelamento e termina o caso de uso.

---

### UC09 — Requisitar Equipamento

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
  O sistema informa a quantidade máxima disponível nesse horário e regressa ao passo 2.

---

### UC10 — Aprovar / Rejeitar Pedidos
* **Ator Principal:** Gestor de Departamento
* **Atores Secundários:** —
* **Pré-condições:** Existem pedidos de reserva de espaço ou requisição de equipamento no estado *Pendente* associados ao departamento gerido pelo gestor.

**Cenário Principal de Sucesso:**
1. O sistema executa <u>UC01 — Controlo de Acesso (Autenticar)</u>.
2. O gestor consulta a lista de pedidos pendentes do seu departamento.
3. O gestor seleciona um pedido e opta por **Aprovar**.
4. O sistema atualiza o estado do pedido para **Aprovado**, identifica eventuais pedidos pendentes sobrepostos para o mesmo recurso/horário e altera o estado desses pedidos para **Rejeitado**.
5. O sistema executa <u>UC16 — Enviar Notificação</u> para informar o requerente da aprovação e os restantes utilizadores da rejeição.

**Extensões:**
* **3a. O gestor opta por Rejeitar o pedido:**
  1. O gestor introduz o motivo da rejeição.
  2. O sistema altera o estado do pedido para **Rejeitado**, executa <u>UC16 — Enviar Notificação</u> para informar o requerente e termina o caso de uso.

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

### UC12 — Marcar Indisponibilidade (Manutenção / Obras)
* **Ator Principal:** Gestor de Departamento
* **Atores Secundários:** —
* **Pré-condições:** O gestor encontra-se autenticado e o espaço ou equipamento pertence ao seu departamento.

**Cenário Principal de Sucesso:**
1. O gestor seleciona um espaço ou equipamento do seu departamento e escolhe a opção de marcar indisponibilidade.
2. O gestor define o período de início e fim da indisponibilidade e indica o motivo (ex.: obras, reparação ou manutenção).
3. O sistema bloqueia o recurso para novas reservas ou requisições durante o intervalo definido.
4. O sistema cancela automaticamente todas as reservas ou requisições futuras existentes nesse período e executa <u>UC16 — Enviar Notificação</u> para alertar os utilizadores afetados com sugestão para submeterem um novo pedido.

**Extensões:**
* **4a. Não existem reservas ou requisições afetadas no período definido:**
  1. O sistema apenas regista o bloqueio de indisponibilidade e apresenta a confirmação ao gestor.

---

## UC13 — Registar Levantamento e Devolução

**Ator Principal:** Gestor de Departamento
**Atores Secundários:** —
**Pré-condições:** Existe uma requisição de equipamento com estado Aprovada pertencente ao departamento do gestor.

**Cenário Principal de Sucesso:**
1. O gestor localiza a requisição aprovada do utilizador e regista o levantamento do equipamento (data e hora efetivas e unidades entregues). O estado passa a Levantado.
2. Aquando da devolução do material pelo utilizador, o gestor regista a devolução (data e hora efetivas), verifica o estado de conservação de cada unidade e confirma que se encontram operacionais.
3. O sistema altera o estado da requisição para Devolvido e repõe as unidades na quantidade disponível do departamento.

**Extensões:**
* **2a. O equipamento é devolvido danificado:**
  1. O gestor regista o dano nas unidades afetadas.
  2. O sistema retira automaticamente essas unidades da quantidade disponível (stock) até que a reparação seja registada em UC11.
* **2b. O prazo de devolução termina sem que o equipamento tenha sido devolvido (ou a devolução é registada fora do prazo):**
  O sistema deteta o atraso, regista o incumprimento e bloqueia o utilizador de efetuar novas requisições de equipamento durante 30 dias, sem restringir a realização de reservas de espaços.

---

### UC14 — Consultar Histórico e Taxa de Ocupação
* **Ator Principal:** Gestor de Departamento
* **Atores Secundários:** —
* **Pré-condições:** O gestor encontra-se autenticado e existem registos associados aos recursos do seu departamento.

**Cenário Principal de Sucesso:**
1. O gestor acede à área de relatórios e estatísticas do seu departamento.
2. O gestor seleciona o espaço ou período pretendido para consulta.
3. O sistema apresenta o histórico de reservas e requisições, as regras de utilização ativas e a taxa de ocupação por dia útil, calculada pela razão entre as horas efetivamente reservadas (excluindo cancelamentos e não comparências) e o total de horas disponíveis no horário de funcionamento (08h00 às 20h00).

**Extensões:**
* **3a. Não existem registos de utilização no intervalo selecionado:**
  1. O sistema apresenta o histórico vazio e indica uma taxa de ocupação de 0%.

---

### UC15 — Gerir Departamentos e Gestores
* **Ator Principal:** Administrador
* **Atores Secundários:** —
* **Pré-condições:** —

**Cenário Principal de Sucesso:**
1. O sistema executa <u>UC01 — Controlo de Acesso (Autenticar)</u> e valida o perfil de Administrador.
2. O administrador acede à gestão organizacional e cria ou edita um departamento ou serviço.
3. O administrador regista um novo gestor de departamento (ou seleciona um existente) e associa-o ao respetivo departamento ou serviço.
4. O sistema guarda a estrutura organizacional, atualiza as permissões do gestor e apresenta a confirmação.

**Extensões:**
* **2a. O nome ou código do departamento já se encontra registado:**
  1. O sistema alerta o administrador para a duplicação e solicita novos dados, regressando ao passo 2.

---

### UC16 — Enviar Notificação
* **Ator Principal:** Sistema (invocado via `<<include>>` por `UC10` e `UC12`)
* **Atores Secundários:** Serviço de E-mail (Google Mail)
* **Pré-condições:** Ocorreu um evento relevante numa reserva ou requisição (aprovação, rejeição ou cancelamento por indisponibilidade/manutenção).

**Cenário Principal de Sucesso:**
1. O sistema gera uma notificação interna contendo o destinatário, o conteúdo da mensagem, a data/hora de emissão e o estado *Não lida*.
2. O sistema disponibiliza a notificação para consulta interna na plataforma.
3. O sistema estabelece comunicação com o ator secundário **Serviço de E-mail (Google Mail)** e envia uma cópia da notificação para o endereço institucional do destinatário.

**Extensões:**
* **3a. Falha temporária na comunicação com o Serviço de E-mail (Google Mail):**
  1. O sistema garante a gravação da notificação interna na plataforma e agenda uma nova tentativa de envio por correio eletrónico.