# PENDÊNCIAS — Estudo-SOLID-Principio-Segregacao-Interface-Java

Este documento rastreia o status de validação, o backlog técnico e os requisitos de compilação do projeto comparativo sobre o Princípio da Segregação de Interfaces (ISP).

---

## 1. ✅ Escopo Validado e Concluído
- **Comparativo Arquitetural Completo:**
  - Módulo `before`: Demonstração da violação do ISP com uma interface monolítica `PedidoRepository` (contendo `salvar`, `buscarPorId`, `listar`, `excluir`, `exportarCsv`). Clientes que precisam apenas de leitura ou relatório acabam acoplados a operações destrutivas de escrita, gerando fakes gigantescos em testes e violação de LSP em réplicas de leitura.
  - Módulo `after`: Aplicação do ISP dividindo contratos em interfaces granulares e focadas por papel do cliente (`SalvaPedido`, `BuscaPedido`, `ListaPedidos`, `ExcluiPedido`, `ExportaPedidos`). O repositório real implementa todas as interfaces, mas os clientes consomem apenas a fatia necessária via injeção de dependências.
- **Testes de Aceitação & Equivalência:**
  - Suíte `acceptance-test` com **13 testes parametrizados** comparando o comportamento de negócio entre *before* e *after*.
- **Suíte Total de Testes:** **25/25 testes aprovados** no JUnit 5 (5 no *before*, 7 no *after* e 13 no *acceptance-test*).
- **Compatibilidade Multi-JDK:** Configurado o plugin compilador com `<release>${maven.compiler.release}</release>` (Java 17), garantindo compilação limpa em JDK 17 e JDK 21.
- **Esteira de CI/CD Completa:** Workflow do GitHub Actions configurado (`.github/workflows/ci.yml`) validando o build e todos os testes a cada push.

---

## 2. 📋 Backlog de Engenharia (Próximas Melhorias Opcionais)
- [ ] Implementar adaptador reativo assíncrono para os contratos de leitura (`BuscaPedido`).

---

## 3. ⚙️ Infraestrutura e Dependências Externas (Requer Ação do Desenvolvedor)
- **Compilador e Ferramental:** JDK 17 ou superior e Apache Maven 3.9+ configurados no ambiente.
