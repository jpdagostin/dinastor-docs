# ADR-0004: Banco

**Status:** Proposta · **Data:** 24/12/2026

**Contexto:** Saves offline.  
**Problema:** Onde persistir?  
**Decisão:** SQLite por carreira; estado ativo em memória.  
**Alternativas:** PostgreSQL; arquivos JSON.  
**Justificativa:** Sem instalação, transacional.  
**Consequências:** Backup é copiar.  
**Custos:** Migrações.  
**Trade-offs:** Memória contra velocidade.
