# Rumo ao 70.3 Floripa

Painel de treino para o IRONMAN 70.3 Florianópolis (24/10/2027): temporada de 45 semanas por fase, semana com treinos previstos, registro de treinos, análises de ritmo, mix de esportes, consistência, risco de não completar a prova e exportação (PDF, CSV, agenda .ics e backup JSON).

## Como abrir

Publicado com GitHub Pages: abra o endereço `https://felixfabiano.github.io/rumo703/` no celular ou no computador. Também funciona abrindo o `index.html` direto no navegador.

## Onde ficam os dados

Esta é a versão independente, sem servidor:

- Os treinos ficam salvos no navegador (localStorage) de cada aparelho.
- Para levar os treinos sincronizados (Apple Health, Zwift) da versão no Claude para cá, use **Exportar > Backup JSON** lá e **Importar backup** aqui.
- O código não contém nenhum dado pessoal; o repositório pode ser público.

## Diferenças para a versão no Claude

| Recurso | Claude | GitHub Pages |
|---|---|---|
| Sincronização automática com AthleteData | sim | não (via backup) |
| Registros compartilhados entre aparelhos | sim | não (um navegador por vez) |
| Gráficos, análises, risco, exportação | sim | sim |
