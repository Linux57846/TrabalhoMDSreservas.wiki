## Especificação dos Casos de Uso

### UC03 — Reservar Espaço
* **Ator Principal:** Utilizador (Aluno, Docente, Funcionário ou Gestor de Departamento)
* **Atores Secundários:** —
* **Trigger:** O utilizador seleciona a opção de reservar um espaço (diretamente ou após pesquisar disponibilidade).
* **Pré-condições:** 
  * O utilizador está registado no sistema e não se encontra suspenso por excesso de não comparências injustificadas.
  * O espaço existe no sistema e encontra-se ativo (não removido logicamente nem marcado como indisponível por obras/manutenção).
* **Garantias de Sucesso:** A reserva fica registada no sistema (com estado *Aprovada* ou *Pendente*, consoante o perfil e o espaço) e o horário fica bloqueado caso seja aprovada automaticamente.
* **Garantias Mínimas:** Nenhuma alteração é efetuada no estado das reservas existentes caso o pedido falhe ou seja cancelado.

**Cenário Principal de Sucesso:**
1. O sistema executa o caso de uso <u>UC01 — Controlo de Acesso (Autenticar)</u> para validar a identidade e o perfil do utilizador.
2. O utilizador indica o espaço pretendido, a data, o horário (início e fim), o número de participantes e a finalidade da reserva.
3. O sistema valida que o espaço está disponível no período indicado e que o número de participantes não excede a lotação máxima do espaço.
4. O sistema verifica as regras de aprovação aplicáveis ao perfil do utilizador (Docente ou Funcionário a reservar sala de reunião ou espaço do próprio departamento).
5. O sistema regista a reserva com o estado **Aprovada** e apresenta o comprovativo da reserva ao utilizador.

**Extensões:**
* **1a. Utilizador encontra-se suspenso por não comparências:**
  1. O sistema informa o utilizador do bloqueio ativo e da data em que volta a poder efetuar reservas, terminando o caso de uso.
* **2a. O utilizador pretende uma reserva periódica:**
  1. O utilizador opta por definir uma periodicidade, invocando a extensão <u>UC05 — Configurar Recorrência Semestral</u>.
  2. O sistema valida todas as datas da recorrência até ao limite do semestre e regressa ao passo 3.
* **3a. Lotação excedida ou conflito de horário com reserva já aprovada:**
  1. O sistema avisa o utilizador da indisponibilidade ou excesso de lotação e volta ao passo 2 para alteração dos dados.
* **4a. O utilizador é Aluno:**
  1. O sistema verifica se o espaço permite reservas por alunos e se o utilizador não ultrapassa o limite máximo de 8 horas anuais (caso contrário, informa e termina o caso de uso).
  2. O sistema regista a reserva com o estado **Pendente** (aguardando aprovação do gestor do departamento) e notifica o utilizador.
* **4b. Docente ou Funcionário reserva espaço fora do seu departamento (não sendo sala de reunião):**
  1. O sistema regista a reserva com o estado **Pendente** (aguardando aprovação do gestor responsável pelo espaço) e informa o utilizador.