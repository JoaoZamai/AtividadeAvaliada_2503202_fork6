![1](https://github.com/user-attachments/assets/587daa70-9f1a-4938-acd0-1f6a739e0614)# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno: *João Vitor Zamai*  
RA: *25000783*  
Data: *25-03-2025*  

---

# 1. Definição do MVP
Descreva aqui **qual parte do sistema** foi incluída no seu MVP.  
Explique claramente:

- O que está **dentro** do MVP :
    Meu MVP possui o básico de venda de produtos de forma segura, garantido que tudo seja rastreado e documentado, assim como garantir que nenhuma ação mal intencioada seja realizada, com alterações ou transações fraudulentas.
    Usei de base um sistema que já uso no trabalho diariamente, chamado CLINICORP (feito para clínicas), caso esteja interessado, verificará que algumas funções que coloquei aqui se assemelham muito com a do sistema mencionado, dentre elas: histórico do paciente, verificação do CPF, estoque, etc.

- O que está **fora** do MVP :
    Optei por não colocar funções para fornecedores, contas a pagar, nenhum motivo específico

Exemplo de início:  
> “Meu MVP cobre o processo de venda desde a identificação/cadastro do cliente até a emissão do comprovante, incluindo tratamento de estoque insuficiente.”

---

# 2. Regras de Negócio (mínimo: 5)
Liste e descreva **cada RN** de forma clara.

**RN01 — Modificações de Usuários e Contas:**
    **O sistema só deve permitir a modificação de cadastros com um login administrativo**  

**RN02 — Modificações de Medicamentos e Itens:** 
    **Assim como os cadastros, o sistema só irá permitir o registro e remoção/modificação de itens com um login adminstrativo**  

**RN03 — Notificação de Pagamentos Pendentes:**
    **O sistema deve avisar a equipe sobre pagamentos e Dívidas pendentes**

**RN04 — Recusar compras com dívidas**
    **Deve-se recusar automaticamente tentativa de compra realizado por alguém que tenha uma dívida maior que o valor total da compra**

**RN05 — Histórico:**
    **Deve se registrar todo o fluxo de medicamentos de uma pessoa, tanto comprados quanto receitados, e aqueles que forem declarados como alérgicos para tal, evitando assim uma prescrição problemática, levando a entrar em contato com o gerador da receita (Médico)**


(Adicione mais se quiser.)

---

# 3. Requisitos Funcionais (mínimo: 8)
Liste os requisitos funcionais do seu MVP.

**RF01 — Credibilidade: O sistema deve verificar se a receita foi realizada por um profissional da saúde verdadeiro com uma licença válida**

**RF02 — Pendências: O Sistema sempre deve informar aos superiores de dívidas pendentes**  

**RF03 — Notas Fiscais: o sistema sempre deve gerar uma nota fiscal para cada compra realizada, junto da comprovação que o comprador recebeu a nota fiscal, resolvendo dois problemas:**
    **1: Terá certeza de que a nota fiscal foi gerada e recebida pelo cliente. 2: Quando questionado sobre devoluções de medicamentos ou outros produtos, baseado no primeiro item, terá de ser mostrado a nota fiscal**

**RF04 — Permissão de Compra: quando um cliente tentar realizar a compra de um produto, caso tenha registro, o sistema informará se ele tem dívidas pendentes ou não**

**RF05 — Verificação do Serasa: ao cadastrar um cliente, o sistema fará a busca de seus dados na plataforma serasa para checar sua credibilidade e seu score, caso for muito baixo, fará um asterisco para tentativas de compras à prazo**  

**RF06 — Relatórios: O sistema poderá gerar relatórios de vendas do mês ou de um período customizado, junto das informações da venda: produtos, vendedor, cliente, valor, data**  

**RF07 — Estoque vazio: O sistema deve dar alertas/indicações de um produto sem estoque, e não poderá realizar a venda do mesmo caso não tenha nenhum disponível**  

**RF08 —Documentação: deverá ter toda a documentação de uso dentro do software, de forma objetiva e detalhada, caso o usuário enfrente alguma confusão**  

(Adicione mais se quiser.)

---

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

**RNF01 — Responsável: O sistema deve registrar o responsável por qualquer venda de medicamentos**  
**RNF02 — Atualização de Estoque: O sistema deve subtrair automaticamente do estoque o item inserido em qualquer compra realizada**  
**RNF03 — Faturamento: O sistema deve faturar todas as compras automaticamente**  
**RNF04 —Identificação: Para realizar qualquer compra, o sistema deve exigir o CPF do comprador**  

(Adicione mais se quiser.)

---

# 5. Casos de Uso (mínimo: 10)
### Inserir **diagrama de casos de uso geral**, demonstrando claramente:
- os 10 casos
- relação entre eles e atores
- pelo menos 3 includes
- pelo menos 3 extends

---

# 6. Documentação dos Casos de Uso
Para **cada caso de uso**, utilize o template abaixo:
---

## **UC01 -- Login**
**Ator(es):Usuário**  
**Descrição:O usuário que irá utilizar o sitema poderá realizar seu login**  
**Pré-condições: ter um login válido**  
**Pós-condições:Sessão iniciada**  

### Fluxo Principal
1. O sistema pede as credenciais
2. O usuário insere suas credenciais   
3. O Sistema verifica se são válidas
4. Login realizado 

### Fluxos Alternativos / Exceções
- FA01 —  Tentativas erradas em excesso:
    1- o sistema avisa que os dados estão errados
    2- caso o numero de tentativas seja excedido (5) o login será bloqueado
- FA02 —  Alteração de senha pelo administrador ou login direto.
    1- poderá ser realizado o login direto caso o administrador dê permissão
    2- o administrador poderá alterar os dados.

### Relacionamentos
- **Include:** (listar quando aplicável)  X
- **Extend:** (listar quando aplicável)  X

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
<img width="774" height="573" alt="1" src="https://github.com/user-attachments/assets/6e27d3d5-1976-4e7d-a579-7a50631e3d6a" />


---
---

## **UC02 -- Validação de receita**
**Ator(es):Usuário, Financeiro ou Administração**  
**Descrição:Ao realizar uma compra, o nome do responsável na receita deve ter seu documento validado**  
**Pré-condições: Ter uma receita médica**  
**Pós-condições:Verificar se o Autor da receita é válido ou não**  

### Fluxo Principal
1. O sistema pede os dados inseridos na receita médica
2. O sistema valida esses dados
3. O Sistema autoriza a medicação

### Fluxos Alternativos / Exceções
- FA01 —  Médico inexistente/falso
    1- caso o médico/profissional na receita não existir, deverá ser notificado;
    2- A compra deverá ser cancelada

- FA02 - A receita deverá ser validada com a equipe médica antes de ser aprovada
    1 - Receita não é validada
    2- compra é cancelada

### Relacionamentos
- **Include:** (RF01)

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
<img width="827" height="451" alt="2" src="https://github.com/user-attachments/assets/5017f3cb-98b4-4d60-a751-f54f503a16f8" />

---
---

## **UC03 -- Pendências**
**Ator(es):Financeiro**  
**Descrição: Pendências são notificadas**  
**Pré-condições: deve exitir alguma pendência financeira**  
**Pós-condições: Notificação será feita, e existirá até que seja quitada**  

### Fluxo Principal
1. Uma pendência financeira deve existir
2. Seu prazo está se aproximando
3. A notificação é realizada
4. Existirá até que a dívida/pendência seja quitada

### Fluxos Alternativos / Exceções
- FA01 —  Dívida Já paga
    1- Deverá ser inserido que esta divida já foi paga


### Relacionamentos
- **Include:** (RF02)

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
<img width="927" height="438" alt="3" src="https://github.com/user-attachments/assets/550f9d2d-fd3c-4dc8-9bea-2d799aebf836" />

---
---

## **UC04 -- Notas fiscais**
**Ator(es):Atendente**  
**Descrição: Ao finalizar uma compra, uma nota fiscal deverá ser gerada**  
**Pré-condições: Comprador deverá ter um CPF válido**  
**Pós-condições: Nota fiscal é gerada**  

### Fluxo Principal
1. O sistema pede as credenciais (cpf)
2. O atendente insere as credenciais
3. O Sistema verifica se são válidas
4. A nota fiscal é gerada
5. É validado se cliente recebeu a nota fiscal ou não

### Fluxos Alternativos / Exceções
- FA01 —  CPF INVÁLIDO
    1- o sistema avisa que os dados estão errados
    2- A compra não será autorizada até que um cpf válido seja inserido


### Relacionamentos
- **Include:** (RF03)

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
<img width="351" height="669" alt="4" src="https://github.com/user-attachments/assets/22bb424f-b146-4d2f-b792-2cd3042bce96" />

---
---

## **UC05 -- Compras Inválidas**
**Ator(es):Atendente**  
**Descrição: O cliente quer realizar uma compra, caso em seu registro constar uma dívida não paga, será notificado**  
**Pré-condições: ter um login válido**  
**Pós-condições: Notificar se tem dívidas ou não**  

### Fluxo Principal
1. O sistema verifica o login cliente na hora da compra
2. O sistema busca por dívidas pendetes   
3. Caso não tenha dívidas, a compra segue
 

### Fluxos Alternativos / Exceções
- FA01 —  Uma dívida é identificada
    1- o sistema notifica da dívida
    2- se a dívida for real e maior que o valor da compra, a mesma será cancelada

### Relacionamentos
- **Include:** (RF04)  
- **Extend:** (RN04)

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
<img width="683" height="455" alt="5" src="https://github.com/user-attachments/assets/eb19e4b3-54c1-48d0-872d-76c40bf82266" />

---
---

## **UC06 -- Serasa e dívidas maiores**
**Ator(es):Atendente, financeiro**  
**Descrição: Os dados são puxados no sistema do serasa para a verificação de dívidas maiores**  
**Pré-condições: ter um CPF válido**  
**Pós-condições: Notifica o score atual**  

### Fluxo Principal
1. O sistema busca registros no CPF do cliente
2. Esse documento é verificado no sistema do SERASA
3. Ele mostra o SCORE do cliente no seu registro

### Fluxos Alternativos / Exceções
- FA01 — O cliente tem muitas dívidas
    1- Compras a prazo deverão ser recusadas

### Relacionamentos
- **Include:** (RF05)
- **Extend:** (RN04, RN03)

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
<img width="481" height="375" alt="6" src="https://github.com/user-attachments/assets/db92671e-166a-47fb-8950-ec59550eea25" />

---
---

## **UC07 -- Relatórios de Vendas**
**Ator(es):Financeiro, Administrativo**  
**Descrição: A equipe quer gerar um relatório com as vendas realizadas em um período específico**  
**Pré-condições: ter vendas realizadas em algum período**  
**Pós-condições: a venda será exibida de acordo com as condições**  

### Fluxo Principal
1. O autor do relatório insere as condicionais do relatório
2. O relatório é gerado   

### Fluxos Alternativos / Exceções
- FA01 —  Nenhuma venda foi feita no período selecionado
    1- Será exibido "nenhuma venda neste período"

### Relacionamentos
- **Include:** (RF06)

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
<img width="584" height="321" alt="7" src="https://github.com/user-attachments/assets/c41a67ad-bc35-490a-919d-2ed8d6cb3f88" />

---
---

## **UC08 -- Sem produtos no estoque**
**Ator(es):Atendente, administrativo**  
**Descrição: caso um produto não tenha unidades restantes, deverá ser notificado, e vendas com o mesmo não serão autorizadas, pois não há unidades**
**Pré-condições: Ter algum produto registrado no estoque**  
**Pós-condições: Se cabar, será notificado a falta dele**  

### Fluxo Principal
1. As unidades deste produto se esgotaram
2. O sistema notifica
3. se uma compra for realizada com o produto em questão, no periodo que ele não tinha unidades disponiveis, não será válida

### Fluxos Alternativos / Exceções
- Não há exceções para essa situação, ou há, ou não há.

### Relacionamentos
- **Include:** (RF07)

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
<img width="607" height="333" alt="8" src="https://github.com/user-attachments/assets/4ff8b32a-a74c-404b-8bf9-f4e46090b0c6" />

---
---

## **UC09 -- Documentação**
**Ator(es):Todos**  
**Descrição: qualquer usuário poderá acessar a documentação do sistema para saber como utilizar das features**  
**Pré-condições: ter um login**  
**Pós-condições: O usuário conseguirá ler sobre as funções do sistema**  

### Fluxo Principal
1. Surge uma dúvida sobre algum funcionamento
2. O usuário em questão acessa a documentação
3. ele busca o assunto em específico

### Fluxos Alternativos / Exceções
- FA01 —  O assunto procurado não está na documentação
    1- o uusário poderá entrar em contato com o suporte

### Relacionamentos
- **Include:** (RF08)

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
<img width="574" height="375" alt="9" src="https://github.com/user-attachments/assets/97ecbeea-37de-431b-90d5-7dd02a00892e" />

---
---

## **UC10 -- Registros de medicamentos**
**Ator(es):Atendentes**  
**Descrição: O Atendente poderá ver todo o registro de medicações que com eles foram comprados de um paciente em específico, assim como alergias existentes, previnindo possíveis vendas erradas**  
**Pré-condições: O paciente deve ter um login e um histórico de compras**  
**Pós-condições: No histórico, será exibido todas as medicações já receitadas**  

### Fluxo Principal
1. O atendente acessa o perfil do paciente
2. Acessa o histórico de medicações
3. nele será exibido tudo que foi consumido pelo mesmo
4. poderá ser acessado, caso aplicavel, medicações no qual o paciente tem alguma contraindicação

### Fluxos Alternativos / Exceções
- FA01 - O paciente não tem registro
    1- Caso ele não tem registro de nenhum medicamento comprado, não será exibido nada.

### Relacionamentos

### Inserir o <img width="639" height="468" alt="10" src="https://github.com/user-attachments/assets/4aab5f93-06d0-4691-bf8e-5a9231a2d1d7" />
diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.

---
