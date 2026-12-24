# ADR-0007: Saves

**Status:** Proposta · **Data:** 24/12/2026

**Contexto:** Carreiras duram anos.  
**Problema:** Como não perder save?  
**Decisão:** Migrações só para a frente, cópia antes, pacote copiado, três autosaves.  
**Alternativas:** Recriar do pacote; event sourcing.  
**Justificativa:** O save é autossuficiente.  
**Consequências:** Atualizar o jogo não altera o mundo.  
**Custos:** Arquivos maiores.  
**Trade-offs:** Correções de dados não chegam a saves antigos.
