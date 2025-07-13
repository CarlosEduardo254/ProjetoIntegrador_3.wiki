#Lista de riscos

# **Riscos Externos e de Dependência**

**Indisponibilidade ou Mudança nas APIs Externas:**
>Descrição: O projeto depende criticamente do funcionamento contínuo das APIs Photon (geocodificação) e OSRM (roteamento). Essas APIs podem ser descontinuadas, apresentar instabilidade, mudar seus termos de serviço ou impor limites de uso mais restritos que inviabilizem a aplicação.

**Qualidade dos Dados das APIs:**
>Descrição: A precisão da geocodificação (Photon) e a qualidade das rotas geradas (OSRM) podem não ser ótimas para todas as regiões ou tipos de endereço, levando a rotas incorretas ou ineficientes no modo prático.

# **Riscos Técnicos**

**Complexidade da Implementação do Algoritmo:**
>Descrição: O algoritmo de Christofides possui etapas complexas (como o emparelhamento perfeito de peso mínimo), e sua implementação correta e eficiente pode ser mais demorada e difícil do que o previsto.

**Complexidade da Visualização Interativa:**
>Descrição: Transformar cada etapa do algoritmo (AGM, emparelhamento, ciclo Euleriano, etc.) em uma visualização gráfica que seja clara, correta e interativa é um desafio técnico significativo. Pode ser difícil representar as transformações de forma intuitiva para o usuário.

**Desempenho da Aplicação:**
>Descrição: O cálculo e a exibição de rotas com muitos pontos (endereços) podem causar lentidão na aplicação.

# **Riscos de Projeto e Gerenciamento**

**Cronograma Apertado:**
>Descrição: Pode ser que o tempo estimado não seja suficiente para testar e implantar uma ferramenta com a complexidade descrita (dois modos, algoritmo, integrações com APIs, interface interativa). Há um alto risco de atraso ou de entrega de um produto com funcionalidades incompletas.

**Adequação da Solução para o "Mundo Real":**
>Descrição: A premissa de que a aproximação de Christofides é "satisfatória" pode não ser verdadeira para todos os usuários práticos. Transportadoras podem considerar a margem de erro do algoritmo inaceitável para suas operações, preferindo soluções exatas mais rápidas, mesmo que menos precisas.

# **Riscos de Usabilidade e Adoção**

*Validação de Entradas do Usuário:
>Descrição: O projeto assume que os usuários fornecerão entradas válidas. Na prática, usuários cometerão erros (matrizes de adjacência mal formatadas, endereços ambíguos ou inexistentes). A falta de um tratamento de erro robusto e de feedback claro pode frustrar o usuário e tornar a ferramenta inutilizável.
