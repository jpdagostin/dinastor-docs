# ADR-0008: Testes

**Status:** Proposta · **Data:** 24/12/2026

**Contexto:** Simulação erra de forma estatística.  
**Problema:** O que testar?  
**Decisão:** Testes pela interface, arquitetura na CI e lote diário.  
**Alternativas:** Só unitários.  
**Justificativa:** Cobre regra e equilíbrio.  
**Consequências:** Refatorar sem reescrever testes.  
**Custos:** Lote consome minutos.  
**Trade-offs:** Faixas estatísticas exigem calibração.
