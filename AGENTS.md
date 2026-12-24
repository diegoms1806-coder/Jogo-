# Orientações para agentes de desenvolvimento

Este repositório contém um jogo 3D de limpeza de banheiro, publicado pelo GitHub Pages.

## Objetivo
Manter o jogo abrindo em navegadores modernos e celulares modestos, preservando o visual colorido, os materiais, as texturas e a decoração.

## Regras obrigatórias
- Antes de editar, leia o código atual e identifique a causa concreta do problema.
- Não remova objetos, texturas ou funcionalidades para obter desempenho sem antes testar otimizações de renderização.
- Priorize compatibilidade, carregamento resiliente do Three.js, controle de memória, redução de draw calls e qualidade adaptativa.
- Teste a página em Chromium mobile e desktop, verificando erros JavaScript, carregamento de dependências, criação do canvas e início da partida.
- Faça mudanças pequenas e documente o motivo, o impacto esperado e os testes executados.
- Nunca publique uma alteração que não passou pelos testes. Abra uma issue ou pull request com diagnóstico quando não puder corrigir com segurança.
- Não faça alterações automáticas destrutivas nem substitua o jogo por uma versão simplificada.
