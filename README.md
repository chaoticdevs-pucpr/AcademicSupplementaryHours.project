# Academic Supplementary Hours (ASH)

Repositório do projeto estendido desenvolvido na PUCPR para gestão e validação de horas complementares universitárias.

## Sobre o Projeto

O **Academic Supplementary Hours (A.S.H.)** é um sistema integrado criado para centralizar as informações e os fluxos necessários para tornar mais eficiente o processo de validação de horas complementares nas universidades.

Atualmente, o sistema adota como referência as regras da PUCPR e inclui como diferencial o cálculo automático de horas com base no manual vigente de cada curso. A implementação principal foi desenvolvida em PHP, HTML, CSS e JavaScript, com banco de dados relacional definido em SQL e execução validada via XAMPP.

> [!NOTE]
> O projeto está em evolução contínua ao longo do curso, podendo passar por ajustes estruturais conforme novas etapas são concluídas.

## Arquitetura do Repositório

```text
.
+-- ash/                        # Aplicação principal do sistema A.S.H. (PHP, HTML, CSS/JS e SQL)
|   +-- pages/
|   |   +-- admin/              # Gestão de coordenadores e estudantes
|   |   +-- coordenador/        # Configuração de manuais de HC, validadores e turmas
|   |   +-- estudante/          # Resumo de horas e envio de solicitações
|   |   +-- inc/                # Regras compartilhadas de cálculo de horas complementares
|   |   +-- professor/          # Avaliação de solicitações por turma
|   +-- z_login/                # Autenticação e encerramento de sessão
|   +-- z_php/                  # Conexão com banco de dados e validação de sessão
|   +-- banco.sql               # Script de criação e carga inicial do banco de dados
+-- docs/
|   +-- artifacts/              # Especificações, diagramas, referências, testes e exemplos
+-- experiments/
|   +-- poo-crud-arquivos/      # Implementação alternativa em JavaFX com persistência em arquivos
|   +-- pooCrudPadroes/         # Evolução em JavaFX com padrões de projeto (Design de Software)
|   +-- pooCrudSingleton/       # Massa de dados serializada (.dat) de testes anteriores
|   +-- projeto-jpa/            # Experimento de persistência com JPA, EclipseLink e Maven
|   +-- robotTestes/            # Suítes de testes automatizados em Robot Framework
+-- tests/
    +-- projeto-jpa/            # Projeto isolado de validação de JPA com Maven
```

### Diretórios Principais

| Diretório | Finalidade | Conteúdo principal |
| --- | --- | --- |
| `ash/` | Aplicação principal em produção/desenvolvimento | Interface web, endpoints PHP por perfil de usuário, lógica de cálculo (`pages/inc/hc_calculos.php`), autenticação e script `banco.sql`. |
| `docs/artifacts/` | Documentação técnica e acadêmica | Especificação do projeto, manual de referência, diagramas (banco de dados, atividades, casos de uso, classes, componentes, estados e sequência), planilha de cenários de teste e exemplos de referência. |
| `experiments/` | Implementações alternativas e provas de conceito | Versões em JavaFX (`poo-crud-arquivos/`, `pooCrudPadroes/`), dados de apoio (`pooCrudSingleton/`), protótipo com JPA (`projeto-jpa/`) e testes end-to-end em Robot Framework (`robotTestes/`). |
| `tests/` | Testes técnicos isolados | Módulo `projeto-jpa/` configurado com Maven (`pom.xml`) para validação de mapeamento e operações CRUD com JPA. |

### Detalhamento de `experiments/`

- **`experiments/poo-crud-arquivos/`**: implementação alternativa em JavaFX com persistência em arquivos, desenvolvida para a disciplina de Programação Orientada a Objetos.
- **`experiments/pooCrudPadroes/`**: evolução da versão JavaFX aplicando os padrões Singleton, Factory Method, Observer e Strategy para a disciplina de Design de Software.
- **`experiments/pooCrudSingleton/`**: arquivos `.dat` gerados em testes de serialização da versão anterior.
- **`experiments/projeto-jpa/`**: experimento de mapeamento objeto-relacional com Jakarta Persistence, EclipseLink e MySQL gerenciados via Maven (`pom.xml`).
- **`experiments/robotTestes/`**: scripts `.robot` e arquivos de apoio para testes automatizados de interface com Robot Framework e Selenium.

## Como Executar a Aplicação Principal (`ash/`)

### Pré-requisitos

- [XAMPP](https://www.apachefriends.org/) com Apache e MySQL ativos.

### Passo a passo

1. Copie ou mova a pasta `ash/` para dentro do diretório `htdocs` do XAMPP.
2. Inicie os serviços **Apache** e **MySQL** no painel do XAMPP.
3. Acesse o phpMyAdmin e importe o script [`ash/banco.sql`](ash/banco.sql).
4. Verifique as credenciais de conexão em [`ash/z_php/conexao.php`](ash/z_php/conexao.php).
5. Abra o navegador e acesse `http://localhost/ash/`.

### Credenciais de Teste

| Perfil | Login | Senha |
| --- | --- | --- |
| Admin | `admin@ash.com` | `1234` |
| Estudante | `estudante1@ash.com` | `1234` |
| Professor | `prof1@ash.com` | `1234` |
| Coordenador | `coord1@ash.com` | `1234` |

## Contribuidores

| Nome | GitHub |
| --- | --- |
| Bruno da Costa Mattos Bonacordi | [@Brun0oo7](https://github.com/Brun0oo7) |
| Daniel de Castro Felix | [@danielschmetterling](https://github.com/danielschmetterling) |
| Gabriel Teodoro da Silva | [@GTeodoroS](https://github.com/GTeodoroS) |
| Mateus Canatto Campos | [@mateus-canatto](https://github.com/mateus-canatto) |
| Murilo Caxambu Monteiro | [@Murilo-Caxambu](https://github.com/Murilo-Caxambu) |

## Ex-Contribuidores

| Nome | GitHub |
| --- | --- |
| Gianluca Capote | [@DevGianluca](https://github.com/DevGianluca) |
