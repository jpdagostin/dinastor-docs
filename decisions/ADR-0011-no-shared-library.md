# ADR-0011: Sem biblioteca compartilhada

**Status:** Proposta · **Data:** 24/12/2026

**Contexto:** Multirepo convida a criar `common`.  
**Problema:** Onde ficam os tipos comuns?  
**Decisão:** Cada contrato mora com quem o implementa; o motor não depende de nada.  
**Alternativas:** `shared-contracts`; `domain-primitives`; `money`.  
**Justificativa:** Só haveria um consumidor real para quase tudo.  
**Consequências:** Menos versões.  
**Custos:** O gerador aleatório tem duas cópias pequenas.  
**Trade-offs:** Duplicação mínima contra acoplamento.
