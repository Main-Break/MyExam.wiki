# MyExam, sistema de gestão para clínicas e hospitais (versão 2, escopo reduzido)

Documento de planejamento de arquitetura, camadas, padrões de projeto e modelagem do domínio. Esta é a segunda versão do planejamento, com escopo reduzido porque o projeto é para uma apresentação de faculdade, não para uso real. Nada aqui foi implementado ainda, é só o plano. A versão anterior, mais completa, continua em `planejamento-arquitetura.md` como referência.

O que mudou em relação à versão 1:

- Removida a entidade `Recepcionista` (sobra só `Medico` e `Paciente` como tipos de `Usuario`).
- Removida a tabela `Especialidade`, agora é só um campo de texto dentro de `Medico`.
- Removida a entidade `Prontuario`.
- Decorator passa a ter só 1 decorador de exemplo, em vez de 2.
- Facade passa a coordenar só 2 serviços, em vez de 3.
- Plano de implementação caiu de 8 fases para 4.

---

## 1. Por que organizar o código em camadas

Imagine um restaurante. O cliente nunca entra na cozinha para pedir o prato direto ao cozinheiro, e o cozinheiro nunca sai da cozinha para anotar o pedido na mesa. Existe um garçom no meio, que sabe conversar com o cliente e também sabe conversar com a cozinha, mas não cozinha nada. E a cozinha, por sua vez, não sabe nada sobre como o cliente pediu, ela só recebe uma comanda já organizada.

Isso existe por um motivo prático: se um dia o restaurante trocar o cardápio, só a cozinha muda. Se trocar o jeito de atender, só a parte do garçom muda. Ninguém precisa reescrever o restaurante inteiro.

No MyExam, as camadas serão:

| Camada | Papel no restaurante | Papel no sistema |
|---|---|---|
| View (Menu/Console) | O cliente conversando com o garçom | Mostra o menu e lê o que o usuário digita |
| Controller | O garçom anotando o pedido | Recebe a ação escolhida e chama o service certo |
| Service | O chef decidindo como preparar o prato | Aplica as regras de negócio e validações |
| Repository | A despensa, de onde vêm os ingredientes | Busca e salva dados no banco |
| Model | A ficha técnica do prato | Representa os dados (Médico, Paciente, Consulta) |
| Database/Migration | O estoque sendo organizado antes do restaurante abrir | Garante que o banco tem as tabelas certas antes do sistema rodar |

---

## 2. Diagrama de camadas

```mermaid
flowchart TD
    A[View / Console] --> B[Controller]
    B --> C[Service]
    C --> D[Repository]
    D --> E[(Banco SQLite)]
    C -. usa .-> F[Model]
    D -. usa .-> F
    B -. usa .-> F
```

Regra de ouro, uma camada só pode falar com a camada imediatamente abaixo dela. A View nunca chama o Repository direto, e o Repository nunca sabe que existe um Menu.

---

## 3. Explicando cada camada, sem pressa

### 3.1 Model

Representação de uma coisa do mundo real dentro do código. `Medico` é uma classe com atributos (`nome`, `crm`, `especialidade`), sem lógica de negócio e sem SQL dentro dela.

### 3.2 Repository

Única camada autorizada a falar com o banco. `MedicoRepository` e `PacienteRepository` escrevem SQL na mão, usando `PreparedStatement`, nunca concatenando texto em uma query, porque isso abre brecha para SQL Injection.

### 3.3 Service

Onde moram as regras do negócio. Exemplos:

- Um médico não pode ter dois agendamentos no mesmo horário.
- Um paciente não pode ser cadastrado com CPF duplicado.

O Service pergunta ao Repository os dados que precisa, aplica essas regras, e decide se a operação pode continuar.

### 3.4 Controller

Elo entre "o usuário escolheu a opção 3 no menu" e "chame o `ConsultaService.agendar(...)`". Não tem regra de negócio, só roteamento.

### 3.5 View / Console

Único lugar que faz `System.out.println` e lê o `Scanner`.

### 3.6 Database / Migration

Antes do menu aparecer, o sistema confere se o banco está na versão de schema esperada (tabela de controle `schema_version`) e aplica automaticamente o que estiver faltando. Isso elimina a necessidade de rodar manualmente um script `update.sql` no servidor.

---

## 4. Diagrama de sequência, cadastrar um médico

```mermaid
sequenceDiagram
    actor Usuario
    participant View as Menu (View)
    participant Ctrl as MedicoController
    participant Srv as MedicoService
    participant Repo as MedicoRepository
    participant DB as Banco SQLite

    Usuario->>View: Escolhe "Cadastrar médico"
    View->>Ctrl: cadastrar(dadosDigitados)
    Ctrl->>Srv: cadastrarMedico(medico)
    Srv->>Repo: existeCrm(medico.crm)
    Repo->>DB: SELECT ... WHERE crm = ?
    DB-->>Repo: resultado
    Repo-->>Srv: false (não existe)
    Srv->>Repo: salvar(medico)
    Repo->>DB: INSERT INTO medico (...)
    DB-->>Repo: ok
    Repo-->>Srv: medico salvo
    Srv-->>Ctrl: sucesso
    Ctrl-->>View: "Médico cadastrado com sucesso"
    View-->>Usuario: mostra mensagem
```

---

## 5. Princípios SOLID, em uma frase cada

- **S**: cada classe faz uma coisa só (`MedicoRepository` só lida com SQL de médico).
- **O**: o sistema cresce adicionando código novo, sem alterar o que já funciona.
- **L**: qualquer lugar que espera um `Usuario` aceita um `Medico` ou `Paciente` sem se comportar de forma estranha.
- **I**: interfaces pequenas e específicas (`MedicoRepository` não tem métodos sobre `Consulta`).
- **D**: o `Service` depende de uma interface (`MedicoRepository`), não de uma implementação concreta.

---

## 6. Padrões de projeto (GoF) escolhidos

### 6.1 A regra da disciplina e como ela foi contornada

A regra do trabalho exige 6 padrões no total, 2 Criacionais, 2 Estruturais, 2 Comportamentais, com no mínimo 1 e no máximo 2 dos padrões ensinados pelo professor.

Estratégia adotada: usar **apenas 1** padrão ensinado no projeto inteiro, **Factory Method**. Evitar Singleton (já usado em outro projeto do grupo), Observer e Strategy/Prototype, mesmo que algum encaixasse bem. Isso deixa margem de segurança caso o professor confirme Strategy ou Prototype como quarto padrão da disciplina.

### 6.2 Os 6 padrões escolhidos e onde se aplicam

| Categoria | Padrão | Ensinado pelo professor? | Onde se aplica no MyExam |
|---|---|---|---|
| Criacional | Factory Method | Sim (1 de no máximo 2 permitidos) | Criar o tipo certo de usuário (Médico ou Paciente) a partir de um cadastro genérico |
| Criacional | Builder | Não | Montar uma `Consulta` com campos opcionais (observações, exame anexado) sem um construtor gigante |
| Estrutural | Facade | Não | Simplificar a operação de agendar consulta, que por trás envolve checar agenda do médico e validar paciente |
| Estrutural | Decorator | Não | Adicionar um "extra" a uma consulta (exame anexo) sem criar subclasse |
| Comportamental | Template Method | Não | Definir o roteiro fixo de um atendimento (triagem, anamnese, diagnóstico, prescrição), deixando cada especialidade ajustar os passos que mudam |
| Comportamental | Chain of Responsibility | Não | Fluxo de triagem de prioridade, recepção, enfermagem e médico decidem em cadeia quem resolve o caso |

### 6.3 Diagramas dos padrões aplicados ao domínio

**Factory Method**

```mermaid
classDiagram
    class UsuarioFactory {
        +criar(tipo, dados) Usuario
    }
    class Usuario {
        <<abstract>>
        +nome
        +cpf
    }
    class Medico {
        +crm
        +especialidade
    }
    class Paciente {
        +dataNascimento
        +convenio
    }
    UsuarioFactory --> Usuario
    Usuario <|-- Medico
    Usuario <|-- Paciente
```

**Builder**

```mermaid
classDiagram
    class ConsultaBuilder {
        +comPaciente(Paciente)
        +comMedico(Medico)
        +comDataHora(data)
        +comObservacoes(texto)
        +construir() Consulta
    }
    class Consulta {
        +paciente
        +medico
        +dataHora
        +observacoes
    }
    ConsultaBuilder --> Consulta : constrói
```

**Facade**

```mermaid
classDiagram
    class AgendamentoFacade {
        +agendarConsulta(paciente, medico, data)
    }
    class AgendaService
    class PacienteService
    AgendamentoFacade --> AgendaService
    AgendamentoFacade --> PacienteService
```

**Decorator**

```mermaid
classDiagram
    class Consulta {
        <<interface>>
        +descricao() String
    }
    class ConsultaBase
    class ConsultaComExame
    Consulta <|.. ConsultaBase
    Consulta <|.. ConsultaComExame
    ConsultaComExame --> Consulta
```

**Template Method**

```mermaid
classDiagram
    class AtendimentoTemplate {
        <<abstract>>
        +realizarAtendimento()
        +triagem()
        +anamnese()
        #diagnostico()
        #prescricao()
    }
    class AtendimentoPediatrico
    class AtendimentoCardiologico
    AtendimentoTemplate <|-- AtendimentoPediatrico
    AtendimentoTemplate <|-- AtendimentoCardiologico
```

**Chain of Responsibility**

```mermaid
classDiagram
    class Atendente {
        <<abstract>>
        -proximo
        +atender(caso)
    }
    class Recepcao
    class Enfermagem
    class MedicoAtendente
    Atendente <|-- Recepcao
    Atendente <|-- Enfermagem
    Atendente <|-- MedicoAtendente
    Recepcao --> Enfermagem : passa o caso
    Enfermagem --> MedicoAtendente : passa o caso
```

---

## 7. Modelagem do domínio

```mermaid
erDiagram
    USUARIO {
        int id
        string nome
        string cpf
        string email
        string senha
        string tipo
    }
    MEDICO {
        int id
        string crm
        string especialidade
    }
    PACIENTE {
        int id
        date data_nascimento
        string convenio
    }
    CONSULTA {
        int id
        int paciente_id
        int medico_id
        datetime data_hora
        string status
        string observacoes
    }

    USUARIO ||--o| MEDICO : "é um"
    USUARIO ||--o| PACIENTE : "é um"
    PACIENTE ||--o{ CONSULTA : "agenda"
    MEDICO ||--o{ CONSULTA : "atende"
```

Observação sobre `USUARIO`, `MEDICO` e `PACIENTE`, no banco, a herança é representada com uma tabela `usuario` (dados comuns) e tabelas `medico` e `paciente` com chave estrangeira para `usuario.id`, guardando só os campos específicos de cada tipo. `especialidade` virou um campo texto simples dentro de `medico`, em vez de uma tabela própria.

---

## 8. Estrutura de pastas planejada

```
src/main/java/com/mainbreak/myexam/
├── Main.java
├── app/
│   └── Application.java
├── config/
│   └── DatabaseConfig.java
├── database/
│   └── SchemaMigrator.java
├── model/
│   ├── Usuario.java
│   ├── Medico.java
│   ├── Paciente.java
│   └── Consulta.java
├── factory/
│   └── UsuarioFactory.java
├── builder/
│   └── ConsultaBuilder.java
├── facade/
│   └── AgendamentoFacade.java
├── decorator/
│   ├── Consulta.java            (interface)
│   ├── ConsultaBase.java
│   └── ConsultaComExame.java
├── template/
│   ├── AtendimentoTemplate.java
│   ├── AtendimentoPediatrico.java
│   └── AtendimentoCardiologico.java
├── chain/
│   ├── Atendente.java
│   ├── Recepcao.java
│   ├── Enfermagem.java
│   └── MedicoAtendente.java
├── repository/
│   ├── MedicoRepository.java
│   ├── PacienteRepository.java
│   └── ConsultaRepository.java
├── service/
│   ├── MedicoService.java
│   ├── PacienteService.java
│   └── ConsultaService.java
├── controller/
│   ├── MedicoController.java
│   ├── PacienteController.java
│   └── ConsultaController.java
├── view/
│   ├── Menu.java
│   └── ConsoleIO.java
└── exception/
    ├── ValidationException.java
    └── NotFoundException.java

src/main/resources/
└── database.sql
```

---

## 9. Plano de implementação por fases

| Fase | Entregável | Detalhe |
|---|---|---|
| 0 | Setup e dados base | Estrutura de pastas, `pom.xml` com driver SQLite, `database.sql`, `SchemaMigrator` funcionando, `Usuario`/`Medico`/`Paciente` com CRUD testado no console |
| 1 | Regras de negócio | `Service` com validações (CPF/CRM duplicado), `UsuarioFactory` (Factory Method) |
| 2 | Agendamento | `Consulta`, `ConsultaBuilder` (Builder), `AgendamentoFacade` (Facade), `ConsultaComExame` (Decorator), checagem de conflito de horário |
| 3 | Fluxo clínico e interface | Template Method para o roteiro de atendimento, Chain of Responsibility para triagem, `Menu`/`ConsoleIO`/`Controller`s ligando tudo, revisão para a defesa |

---

## 10. Checklist para a apresentação

- [ ] Saber explicar, sem olhar o código, o que cada camada faz e por que ela existe
- [ ] Saber apontar no código onde cada um dos 6 padrões está implementado
- [ ] Ter pronta a justificativa de por que só 1 padrão ensinado foi usado (Factory Method)
- [ ] Ter o diagrama de entidades (seção 7) pronto para mostrar o modelo de dados
- [ ] Testar o fluxo completo, cadastrar médico, cadastrar paciente, agendar consulta
- [ ] Confirmar com o professor qual será o quarto padrão ensinado antes da entrega final
