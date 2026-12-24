# ADR-0005: Comunicação

**Status:** Proposta · **Data:** 24/12/2026

**Contexto:** Operações afetam vários domínios.  
**Problema:** Como conversar sem fluxo oculto?  
**Decisão:** Chamada direta para o que é imediato; eventos como valores para o resto.  
**Alternativas:** Barramento; sagas; event sourcing.  
**Justificativa:** Rastreável pelo código.  
**Consequências:** Depuração simples.  
**Custos:** `world` conhece as reações.  
**Trade-offs:** Menos extensível que um barramento.
