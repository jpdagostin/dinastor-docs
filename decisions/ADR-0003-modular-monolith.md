# ADR-0003: Monólito modular

**Status:** Proposta · **Data:** 24/12/2026

**Contexto:** Jogo local.  
**Problema:** Serviços ou um processo?  
**Decisão:** Um processo com módulos encapsulados.  
**Alternativas:** Microsserviços; motor como processo separado.  
**Justificativa:** Não há rede nem escala independente.  
**Consequências:** Transações simples.  
**Custos:** Disciplina de fronteiras.  
**Trade-offs:** Sem isolamento de falha entre módulos.
