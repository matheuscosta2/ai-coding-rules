# AI Coding Rules

Este repositório contém regras e diretrizes de desenvolvimento para APIs .NET, incluindo padrões de arquitetura, boas práticas de segurança, testes e gerenciamento de pacotes NuGet.

## 📁 Estrutura do Repositório

```
├── prompts/                    # Prompts para análise de código
│   ├── code-analysis/         # Análise de código de APIs Web
│   └── task-manager/          # Gerenciamento de tarefas e PRDs
├── rules/                     # Regras de desenvolvimento
│   └── dotnet/               # Específicas para .NET
│       ├── api/              # APIs Web .NET
│       └── modern/           # Padrões modernos (.NET 6+)
```

## 🎯 Objetivo

Fornecer um conjunto abrangente de diretrizes e regras para desenvolvimento de APIs .NET de alta qualidade, seguindo padrões de Clean Architecture e boas práticas de segurança.

## 🛠️ Tecnologias

- **.NET 8.0** - Framework principal
- **ASP.NET Core** - Para APIs Web
- **Entity Framework Core** - ORM
- **MediatR** - Padrão CQRS
- **FluentValidation** - Validação de dados
- **Serilog** - Logging estruturado
- **xUnit** - Testes unitários

## 📚 Principais Regras

### Arquitetura
- Clean Architecture
- CQRS com MediatR
- Dependency Injection
- Repository Pattern

### Segurança
- Autenticação JWT
- Autorização baseada em políticas
- Validação de entrada
- Proteção de dados sensíveis

### Testes
- Testes unitários com xUnit
- Testes de integração
- Testes de performance
- Mocking com Moq

### Performance
- Caching com Redis
- Compressão de resposta
- Otimização de queries
- Monitoramento com Application Insights

## 🚀 Como Usar

1. Clone este repositório
2. Use as regras como referência para seus projetos
3. Adapte conforme necessário para sua organização
4. Mantenha as diretrizes atualizadas

## 📝 Contribuição

1. Fork o repositório
2. Crie uma branch para sua feature
3. Faça commit das alterações
4. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 🤝 Suporte

Para dúvidas ou sugestões, abra uma [issue](https://github.com/seu-usuario/ai-coding-rules/issues) neste repositório.
