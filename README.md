# Capacitação .NET e SQL Server (turma PSG 2022-09)

Projetos e exercícios que desenvolvi na capacitação prática em desenvolvimento web (set/2022 a mai/2023): **APIs em C#/.NET**, camadas de serviço e acesso a dados, **Entity Framework**, front-ends em HTML/JavaScript/Bootstrap e **115 scripts SQL Server**, com modelagem, procedures e cursores. O trabalho foi feito em equipe com Scrum (sprints, dailies e reviews).

## Projetos

| Pasta | O que é | Destaques |
|---|---|---|
| [`ProjetoAvaliar`](ProjetoAvaliar) | Projeto Avaliar: API em C# com front-end próprio | API REST em .NET, front em HTML + JavaScript + jQuery + Bootstrap, SQL Server |
| [`ProjetoLibTec`](ProjetoLibTec) | API de biblioteca (LibTec): itens, autores, usuários, empréstimos e reservas | Camadas separadas: Domain com Entity Framework, POCO, Mapping, Service e API |
| [`ProjetoTecnoShop`](ProjetoTecnoShop) | Loja virtual (TecnoShop) | API em C# e 14 scripts SQL de criação e carga do banco |
| [`ProjetoViajeFacil`](ProjetoViajeFacil) | Sistema de rotas e viagens (ViajeFácil) | Modelagem de regiões, estados, cidades, endereços e rotas; carga de dados via CSV |
| [`CSharp/ClinicaSolucao`](CSharp/ClinicaSolucao) | API de clínica odontológica: pacientes, agenda e procedimentos | API REST em .NET com SQL Server |
| [`CSharp/EstoqueSolucao`](CSharp/EstoqueSolucao) | Controle de estoque (Atacado) | Entity Framework (DbContext), API e várias camadas, 14 projetos .csproj |
| [`CSharp/RevisaoProva`](CSharp/RevisaoProva) · [`ExamePOO`](CSharp/ExamePOO) | Exercícios de revisão | Programação Orientada a Objetos em C# |
| [`SQL`](SQL) | Scripts SQL organizados por encontro | `CREATE`/`ALTER`/`DROP`, inserções em lote, exclusão lógica, procedures com validação (cadastrar/cancelar reserva), cursores e listas de desafios |

## Tecnologias

C# · .NET (Web API) · Entity Framework · SQL Server · HTML · CSS · JavaScript · jQuery · Bootstrap · Scrum

## Como executar uma das APIs

1. Abra a solução (`.sln`) no Visual Studio.
2. Em `appsettings.json`, troque `SEU_SERVIDOR`, `SEU_USUARIO` e `SUA_SENHA` pela conexão do seu SQL Server.
3. Crie o banco com os scripts da pasta do projeto ou da pasta `SQL` e execute a API.

> As strings de conexão originais apontavam para o servidor interno da capacitação e foram substituídas por valores de exemplo.

---

Desenvolvido por [Marlon Victor](https://github.com/MarlonVictorr) · [Portfólio](https://portfolio-chi-dusky-63.vercel.app)
