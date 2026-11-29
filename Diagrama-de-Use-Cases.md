# Diagrama de Use Cases

O diagrama de Use Cases representa as principais funcionalidade do sistema reservas@UÉvora e a interaçao dos diferentes atores com o sistema. Foram identificados cinco atrores principais: Aluno, Docente, Funcionario, Gestor e Administrador.

O diagrama apresenta as funcionalidades disponiveis para cada perfil, incluindo a pesquisa e reserva de espaços, requisição de equipamentos, gestao de recursos, aprovação de pedidos e administração do sistema.

<img width="610" height="2039" alt="use cases" src="https://github.com/user-attachments/assets/9f4ed964-0fb3-4437-b167-e70fef357c38" />

## Descricao dos atores

Os atores representam os diferentes tipos de utilizadores que interagem com o sistema. Cada ator tem permissoes e responsabilidades especificas.
| Ator | Descrição |
|---|---|
| Utilizador Autenticado | Utilizador com sessão iniciada que pode pesquisar espaços e equipamentos, efetuar reservas, requisitar equipamentos e consultar os seus pedidos. |
| Aluno | Pode utilizar as funcionalidades gerais, respeitando as restrições de acesso aos espaços e o limite semanal de horas. |
| Docente | Pode efetuar reservas e requisitar equipamentos. As reservas de salas de reunião são aprovadas automaticamente, se estiverem disponíveis. Também pode identificar reservas como atividades letivas. |
| Funcionário | Pode utilizar as funcionalidades gerais e reservar salas de reunião com aprovação automática, se estiverem disponíveis. |
| Gestor | Pode utilizar as funcionalidades gerais e gerir os espaços e equipamentos sob a sua responsabilidade, incluindo a aprovação e rejeição de pedidos. |
| Administrador | Pode gerir departamentos e serviços, registar gestores e associá-los aos respetivos departamentos ou serviços. |
