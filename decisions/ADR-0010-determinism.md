# ADR-0010: Determinismo

**Status:** Proposta · **Data:** 24/12/2026

**Contexto:** Bugs precisam ser reproduzidos.  
**Problema:** Como controlar o acaso?  
**Decisão:** Semente, gerador próprio, ordem fixa.  
**Alternativas:** `math/rand` livre.  
**Justificativa:** Reprodução na mesma versão.  
**Consequências:** Depuração.  
**Custos:** Cuidado com `map` e goroutines.  
**Trade-offs:** Mudar o motor muda resultados.
