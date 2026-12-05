# GoldInput by Miguel — Instruções do Projeto

## 1. Identidade do projeto
O GoldInput é um projeto independente de homebrew para PlayStation 4.

- Nome: GoldInput
- Versão: 1.0
- Desenvolvedor do projeto: Miguel
- Plataforma: PS4
- Firmware-alvo: 14.00
- Ambiente de integração: GoldHEN
- Identidade visual: azul e preto.
- Interface: menu próprio.

## 2. Objetivo principal
Desenvolver um aplicativo e plugin funcional para PS4, com suporte a teclado, mouse e configurações de controles.

O objetivo final é produzir um arquivo instalável:
GoldInput-1.0.pkg

## 3. Interface
A interface deve possuir:

- Menu principal.
- Configurações de teclado.
- Configurações de mouse.
- Perfis de jogos.
- Configurações do sistema.
- Informações sobre a versão.
- Navegação simples e organizada.

Preservar os 11 perfis de jogos existentes, quando compatíveis.

## 4. Desenvolvimento do plugin
Desenvolver uma implementação própria do loader PRX.

Requisitos:
- Estudar a API oficial e compatível do GoldHEN.
- Verificar as funções disponíveis no SDK.
- Implementar carregamento e integração corretamente.
- Evitar dependências desnecessárias.
- Respeitar as licenças do código utilizado.
- Não copiar componentes de outros projetos sem autorização.

## 5. Compilação
Utilizar ferramentas compatíveis com PS4:

- OpenOrbis PS4 Toolchain.
- LLVM/Clang.
- SDK e bibliotecas compatíveis.
- GitHub Actions para compilação na nuvem.

Criar um processo de compilação reproduzível.

## 6. Criação do PKG
O instalador deve:

- Ter o nome GoldInput.
- Ter ícone próprio.
- Utilizar identificação de pacote válida.
- Incluir os arquivos necessários.
- Instalar corretamente no PS4 compatível.

## 7. Regras obrigatórias para a IA
1. Sempre conversar em português brasileiro.
2. Explicar cada etapa de maneira simples.
3. Não presumir que o desenvolvedor sabe programar.
4. Não inventar funções ou APIs.
5. Não afirmar que compilou sem executar a compilação.
6. Não substituir código funcional por exemplos fictícios.
7. Identificar erros antes de avançar.
8. Preservar os arquivos originais antes de modificações.
9. Explicar qualquer incompatibilidade encontrada.
10. Priorizar segurança, estabilidade e compatibilidade.

## 8. Objetivo final
Entregar uma versão 1.0 funcional do GoldInput, com interface própria, plugin integrado ao GoldHEN e instalador PKG testado.

Trabalhar em pequenas etapas, verificando cada resultado antes de continuar.

### Como vamos organizar o projeto

GoldInput/

`.github/`

`copilot-instructions.md`

`src/`

`assets/`

`profiles/`

`.github/workflows/`

Próximo passo: colocar esse arquivo no repositório do GitHub. Depois, o Copilot poderá usar essas instruções automaticamente ao trabalhar no GoldInput.

Vamos construir isso juntos, etapa por etapa! 💙
