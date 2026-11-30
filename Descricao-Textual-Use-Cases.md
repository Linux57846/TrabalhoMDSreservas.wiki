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
* **4a. Pelo menos uma das datas da recorrência colide com uma