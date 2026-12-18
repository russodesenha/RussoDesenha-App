# RussoDesenha

Aplicação desktop open-source para apoiar trabalho estratégico em **branding, gestão de marcas, comunicação, marketing e produção multimédia**.

> **Estado atual: Alpha 0.1.0 — scaffold inicial.** Esta versão ainda não é um produto de produção nem um instalador Windows validado.

## Visão

Construir um ambiente de trabalho com agentes especializados e arquitetura híbrida: modelos locais através do Ollama e integração opcional futura com fornecedores externos de IA.

## Plataforma e tecnologias

- Windows 10/11 x64
- Electron, React, TypeScript e Vite
- Ollama para modelos locais
- Ligação à Internet para pesquisa, transferências e atualizações

## Áreas de trabalho previstas

- Estratégia e identidade de marca
- Gestão de marca
- Comunicação e conteúdo
- Marketing
- Direção criativa e produção multimédia
- Base de conhecimento e projetos

## Desenvolvimento

Consulte `docs/ARCHITECTURE.md` para a arquitetura proposta. Os comandos e dependências podem mudar durante a fase Alpha.

## Limitações conhecidas

A publicação Alpha é um ponto de partida técnico. Integrações completas com fornecedores externos, persistência de projetos, agentes especialistas completos, ingestão de documentos, pesquisa web com citações, ferramentas multimédia, atualizações assinadas e testes automatizados ainda precisam de implementação e validação.

## Segurança

A aplicação deve manter isolamento de contexto no Electron e não deve solicitar credenciais do router ou controlar a rede local. A ligação à Internet é utilizada apenas como ligação normal do utilizador.

## Licença

MIT. Consulte `LICENSE`.
