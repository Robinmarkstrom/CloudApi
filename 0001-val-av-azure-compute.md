# 0001-val-av-azure-compute.md

## Architecture Decision Record: Val av Azure Compute

### Context (Kontext)
Vi ska flytta ett äldre system till Azure. I samband med detta ska systemet delas upp i tre mikrotjänster.
Systemet har ojämn trafik, med hög belastning runt löning och nästan ingen trafik på helgerna.

Därför behöver vi välja en Azure-plattform som:

- stödjer mikrotjänster
- kan skala upp snabbt vid toppar
- kan skala ned vid låg belastning
- minimerar kostnader när tjänsterna inte används
- fungerar bra med DevOps‑flöden och containerbaserad utveckling

### Decision (Beslut)
**Vi väljer Azure Container Apps som compute-plattform.**

**Motivering:**
- Container Apps stödjer **scale-to-zero**, vilket gör att tjänsterna inte kostar något när de inte används.
- Plattformen är byggd för **mikrotjänster**, inklusive Dapr‑integration, revisionshantering och isolerade containerinstanser.
- Den hanterar **kraftiga trafiktoppar** automatiskt via KEDA‑baserad autoskalning (t.ex. CPU, kölängd, HTTP‑trafik).
- Den kräver ingen serveradministration och är enklare än Kubernetes men kraftfullare än App Service för containerbaserade arbetslaster.
- Passar perfekt när teamet redan arbetar med Docker och DevOps‑pipelines.

Azure App Service valdes bort eftersom:
- App Service **kan inte skala till noll**, vilket innebär onödiga kostnader under helger och lågtrafik.
- Autoskalningen är mer begränsad och inte lika händelsedriven som i Container Apps.
- Mindre flexibel för mikrotjänster som körs som fristående containrar.

### Consequences (Konsekvenser)

**Positiva konsekvenser:**
- Betydande kostnadsbesparingar tack vare **scale-to-zero**.
- Tjänsterna kan hantera trafiktoppar utan manuell skalning.
- Modern, containerbaserad arkitektur som passar DevOps‑teamets arbetssätt.
- Enklare än att drifta Kubernetes men tillräckligt kraftfullt för mikrotjänster.

**Negativa konsekvenser:**
- Teamet behöver **Docker‑kunskap** och förstå containerbaserade arbetsflöden.
- Lokala utvecklingsmiljöer behöver stöd för containerkörning (Docker Desktop eller motsvarande).
- Viss inlärningskurva kring KEDA‑skalning och Container Apps‑konfiguration.