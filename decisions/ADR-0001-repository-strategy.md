# ADR-0001: Estratégia de repositórios

**Status:** Aceita · **Data:** 24/12/2026

**Contexto:** Projeto de longo prazo, duas pessoas (dono e Claude).  
**Problema:** Como separar fisicamente o código?  
**Decisão:** Multirepo com cinco repositórios.  
**Alternativas:** A) Monorepo: refatoração atômica e uma CI; limites só por ferramenta. B) Multirepo: limites físicos, versões e open source por parte; PRs em sequência. C) Híbrido: monorepo e extração depois.  
**Justificativa:** Decisão do dono. A recomendação técnica do Claude para uma dupla seria C; B é viável porque há poucos repositórios, alinhados a contratos reais.  
**Consequências:** Motor reutilizável e publicável isoladamente.  
**Custos:** Tags, `go.work`, contexto de agentes repartido.  
**Trade-offs:** Isolamento contra velocidade de mudança. Revisar se a maioria das mudanças tocar três repositórios.
