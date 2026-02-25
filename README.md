# RUpay

## Descrição
RUpay: Carteira digital e controle de acesso para Restaurantes Universitários (Laravel/React). Integra pagamentos via Asaas (PIX/Cartão) e sincroniza dados acadêmicos (GIZ). A liberação física ocorre por comunicação direta da API com catracas biométricas.

## Arquitetura e Tecnologias

O sistema é dividido em duas aplicações principais e integrações com serviços externos e hardware local:

* **Frontend (React):** Single Page Application (SPA) para a interface do discente, permitindo consulta de saldo, histórico de consumo e compra de fichas.
* **Backend (Laravel):** API RESTful central responsável por todas as regras de negócio, autorização, transações financeiras e comunicação com hardware.
* **Banco de Dados:** Gerenciamento de usuários, saldo da carteira, histórico de transações e controle de estado e uso das fichas.
* **Gateway de Pagamento (Asaas):** Integração via API para geração de cobranças (PIX e Cartão de Crédito) e processamento assíncrono de status via Webhooks.
* **Sincronização Acadêmica (GIZ):** Rotinas em background (Laravel Task Scheduling) para importação (upsert) de alunos matriculados ativos a partir do banco de dados legado da instituição.
* **Documentação da API:** Gerada de forma automatizada através do pacote Scramble para Laravel, fornecendo uma interface OpenAPI (Swagger) sempre atualizada a partir da leitura do código das rotas.

## Fluxo de Funcionamento (Controle de Acesso)

A validação no momento da refeição ocorre sem a necessidade do uso do celular na fila, garantindo fluidez:

1. **Identificação Física:** O aluno utiliza a biometria ou digita a matrícula no hardware da catraca do Restaurante Universitário.
2. **Comunicação IoT:** A catraca (via middleware) envia o identificador do aluno via requisição HTTP `POST` para a API do RUpay.
3. **Validação de Regras:** O backend (Laravel) intercepta a requisição e valida rigorosamente:
    * Existência do aluno e status ativo.
    * Horário de acesso (validação de turnos como almoço ou jantar).
    * Disponibilidade de fichas no saldo do usuário.
    * Prevenção de duplicidade (bloqueio de segundo acesso no mesmo turno).
4. **Liberação:** Estando todas as condições satisfeitas, o sistema debita a ficha de forma atômica e retorna HTTP 200, acionando o relé da catraca.

## Licença

Copyright (c) 2026 - RUpay

Todos os direitos reservados. 

O código-fonte deste repositório é disponibilizado publicamente apenas para fins de visualização e auditoria. Nenhuma parte deste software, código-fonte ou documentação associada pode ser copiada, compilada, reproduzida, modificada, distribuída ou utilizada (comercialmente ou não comercialmente) sob nenhuma circunstância sem a permissão prévia, expressa e por escrito do detentor dos direitos autorais. Consulte o arquivo `LICENSE` para mais detalhes.
