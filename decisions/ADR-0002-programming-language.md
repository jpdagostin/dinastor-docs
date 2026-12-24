# ADR-0002: Linguagens

**Status:** Aceita · **Data:** 24/12/2026

**Contexto:** Motores pesados e interface rica.  
**Problema:** Quais linguagens?  
**Decisão:** Go nos motores, React e TypeScript nas telas.  
**Alternativas:** Rust; C#; TypeScript em tudo.  
**Justificativa:** Escolha do dono; Go atende desempenho com curva menor.  
**Consequências:** Um binário, testes simples.  
**Custos:** Ponte Go–TS.  
**Trade-offs:** Menos controle de memória que Rust.
