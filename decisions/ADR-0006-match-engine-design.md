# ADR-0006: Motor de partida

**Status:** Proposta · **Data:** 24/12/2026

**Contexto:** Precisa rodar na tela, em testes e em lote.  
**Problema:** Como isolar?  
**Decisão:** Biblioteca pura: ficha e semente entram, resultado sai.  
**Alternativas:** Motor que consulta repositórios.  
**Justificativa:** Testável e paralelo.  
**Consequências:** Replay e benchmark fáceis.  
**Custos:** Montar a ficha.  
**Trade-offs:** Cópia de dados a cada jogo.
