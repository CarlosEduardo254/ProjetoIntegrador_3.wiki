## Arquitetura Geral do Sistema
O sistema é dividido em camadas principais:

1. Front-end:

Tecnologias: React com TypeScript, Tailwind CSS, Leaflet.js (para mapas), SVG (para visualização de grafos)

Responsabilidades:
>* Interface de usuário responsiva e interativa.
>* Consumo das APIs fornecidas
>* Gerenciamento de estado local.
>* Rotas e navegação.

2. Back-end:

>*Não aplicável (aplicação client-side).

3. Negócio: 
>*API Photon (Geocodificação e Sugestões de Endereços) 
>*API OSRM (Roteamento e Matriz de Distâncias)  