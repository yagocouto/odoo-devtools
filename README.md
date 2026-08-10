# Odoo 19 DevTools — Extensão Chrome

Extensão Manifest V3, **somente leitura**, para inspeção, produtividade e
diagnóstico em instâncias Odoo 19 Enterprise. Voltada para desenvolvedores,
analistas de sistemas, suporte técnico, consultores funcionais e key users.

<img width="380" height="444" alt="Painel Odoo 19 DevTools em dark mode" src="https://github.com/user-attachments/assets/574cf597-81c9-4254-9816-728537745965" />

## Instalação (modo desenvolvedor)

1. Acesse `chrome://extensions`.
2. Ative o **Modo do desenvolvedor** (canto superior direito).
3. Clique em **Carregar sem compactação** (Load unpacked).
4. Selecione a pasta raiz deste projeto (`odoo-devtools/`).
5. Abra qualquer instância Odoo 19 — o botão flutuante ⚙ aparecerá no
   canto inferior direito da tela.

## Funcionalidades

O painel flutuante é dividido em abas. Clique no ⚙ para abrir/fechar; o
painel pode ser arrastado, redimensionado e recolhido.

### Debug

Ativa ou remove o modo de depuração (`?debug=1`) e o modo de depuração com
assets, direto pela URL — sem precisar navegar até Configurações Técnicas.

<img width="380" height="444" alt="Aba Debug" src="https://github.com/user-attachments/assets/d0b6471f-92b4-4be3-bb86-69d996171906" />

### View

Inspeciona a view atualmente renderizada: View ID, XML ID, módulo, tipo,
modelo e a lista completa de views que herdam/estendem a mesma view (com
prioridade de cada herança). Cada informação pode ser copiada com um clique.

<img width="380" height="444" alt="Aba View" src="https://github.com/user-attachments/assets/9e84608c-d41a-404e-b074-0013faf47892" />

### Registro

Mostra os metadados completos do registro atual: modelo, ID, display name,
XML ID, usuário e data de criação/edição, contexto ativo (`context`) e as
**record rules** que se aplicam ao modelo — útil para entender por que um
registro está (ou não está) visível para um usuário.

<img width="380" height="444" alt="Aba Registro" src="https://github.com/user-attachments/assets/0ab4c13e-e2ce-47c7-8b00-7dc724d29b1f" />

### Network

Captura automaticamente as chamadas RPC (`call_kw`) feitas pela página,
com status, tempo de resposta, URL, payload e response formatados —
equivalente a um DevTools de rede filtrado só para o essencial do Odoo.

<img width="380" height="444" alt="Aba Network" src="https://github.com/user-attachments/assets/bc4e95eb-7296-4939-b516-356da07b1eb1" />

### Performance

Resume o tempo de carregamento da página, quantidade de requests, tempo
total e médio de RPC, e identifica a requisição mais lenta e mais rápida
do carregamento atual.

<img width="380" height="444" alt="Aba Performance" src="https://github.com/user-attachments/assets/8608b0b7-5c47-459c-91eb-8d57b60de8a3" />

### Favoritos

Salva views, modelos, menus e registros para acesso rápido depois —
persistido localmente, sobrevive a reload de página e navegação.

<img width="380" height="444" alt="Aba Favoritos" src="https://github.com/user-attachments/assets/93a55da7-b892-4ea4-9705-4961acb33f18" />

### Ferramentas

Gerador de seletor XPath por tipo de elemento (basta escolher o tipo e
clicar na tela) e exportador da tela atual em JSON, TXT ou Markdown.

<img width="380" height="444" alt="Aba Ferramentas" src="https://github.com/user-attachments/assets/4d9122c3-9bab-48f8-ad0e-90b044a0f305" />

### Config

Tema (claro/escuro), limite de requests mantidos no histórico de rede,
auto-limpeza de histórico e referência ao atalho de teclado disponível.

<img width="380" height="444" alt="Aba Config" src="https://github.com/user-attachments/assets/de6cb8d4-dfa2-4f5a-8a2c-bad684989295" />

### Inspeção de campo (Alt+clique)

Com o painel aberto, segure **Alt** e clique em qualquer campo da tela
para ver seu detalhamento técnico completo: nome técnico, modelo, tipo,
widget, campo relacionado, se é computado, readonly, required, se tem
`store`, domínio e contexto — com botão de cópia rápida para cada valor.

<img width="330" height="376" alt="Popup de inspeção de campo com Alt+clique" src="https://github.com/user-attachments/assets/4bd4bcdb-9395-4d53-aa5c-7eca99c59cad" />

> **Importante:** para que o Alt+clique traga o nome técnico e os demais
> detalhes do campo, primeiro abra o painel, vá até a aba **View** e
> clique em **Inspecionar View Atual** uma vez. Isso carrega o contexto
> do modelo ativo; sem esse passo, o popup aparece com
> "(campo sem nome técnico)" e não consegue identificar o modelo.

## Arquitetura

```
manifest.json
popup/            → UI do popup da barra de ferramentas (ações rápidas)
background/        → service worker (histórico RPC, atalhos de teclado)
content/
  inject.js         → roda no MAIN WORLD da página (hook de fetch/XHR,
                       leitura de window.odoo)
  content.js         → roda no ISOLATED WORLD (monta o painel flutuante)
  panel.css
modules/            → uma responsabilidade por arquivo (debug, fields,
                       network, rpc, views, models, performance,
                       favorites, clipboard)
utils/              → storage, dom, notifications, helpers (sem lógica
                       de negócio do Odoo)
icons/
```

Todo o código é **JavaScript puro**, sem frameworks e sem bundler — os
arquivos são concatenados pelo próprio Chrome na ordem declarada em
`manifest.json → content_scripts`.

## Segurança (somente leitura)

- `modules/rpc.js` mantém uma **whitelist rígida** de métodos RPC
  permitidos (`read`, `search_read`, `fields_get`, `get_views`,
  `get_metadata`, etc.). Qualquer método fora da lista (`write`,
  `create`, `unlink`, execução de SQL) é bloqueado antes mesmo de a
  requisição ser montada.
- O hook de `fetch`/`XMLHttpRequest` em `content/inject.js` apenas
  **observa** as chamadas já feitas pelo próprio Odoo — nunca as
  modifica, bloqueia ou reenvia.
- Não há nenhuma chamada de escrita em nenhum módulo do projeto.

## Atalhos de teclado

| Atalho         | Ação                                   |
|----------------|-----------------------------------------|
| `Alt+clique`   | Inspecionar campo em tela (ver seção acima) |

## Limitações conhecidas

- **Alt+clique sem contexto de view**: o nome técnico e os detalhes do
  campo só ficam disponíveis depois que a aba **View** roda
  "Inspecionar View Atual" pelo menos uma vez na página atual (ver nota
  na seção de funcionalidades acima).
- **Registro atual / OWL**: o Odoo não expõe uma API pública estável
  para "o registro em tela". `content/inject.js` usa heurísticas sobre
  `odoo.__WOWL_DEBUG__` (disponível apenas com `?debug=1` ativo) que
  podem parar de funcionar em builds futuras do Odoo 19 caso a
  estrutura interna do OWL mude. Quando a heurística falha, a extensão
  informa "nenhum registro identificado" em vez de travar.
- **XML completo do campo**: obtido via regex sobre o `arch` retornado
  por `get_views` — funciona bem para campos declarados diretamente na
  view principal, mas pode não capturar campos vindos de heranças
  complexas.
- **Detecção de tipo de view**: feita por classes CSS conhecidas
  (`.o_form_view`, `.o_list_view`, etc.). Views totalmente customizadas
  por módulos de terceiros podem não ser detectadas corretamente.

## Troubleshooting

- **`Uncaught RangeError: Maximum call stack size exceeded` em
  `content/inject.js`**:
  A extensão agora evita inicialização dupla do script injetado e protege
  o hook de rede para não recapturar/encadear wrappers de `fetch` e
  `XMLHttpRequest`.
- **`kQuotaBytes quota exceeded` ao salvar histórico RPC**:
  As entradas persistidas no `chrome.storage.local` são compactadas
  (truncamento de payloads grandes) e há fallback para reduzir volume do
  histórico quando necessário.
- Após atualizar arquivos da extensão, sempre recarregue em
  `chrome://extensions` e depois recarregue a aba do Odoo.

## Funcionalidades implementadas

1. Ativar/remover Debug e Debug Assets via URL
2. Inspeção de campo com ALT + clique (nome técnico, modelo, tipo,
   widget, relacionado, computado, readonly, required, store) + cópia
   rápida (nome, modelo, XML, XPath, JSON)
3. Inspeção de View (ID, XML ID, módulo, tipo, modelo, views relacionadas)
4. Informações do Registro atual (model, id, display name, auditoria,
   context, record rules)
5. Monitor de Network (captura automática dos endpoints RPC do escopo)
6. Histórico RPC (até N requests configurável, com filtros)
7. Identificação de erros (traceback, tipo de exceção)
8. Painel de Performance (tempo de página, tempo RPC, médias, extremos)
9. Favoritos (views, modelos, menus, registros)
10. Detalhamento técnico completo do campo
11. Gerador de XPath por tipo de elemento
12. Exportador de tela (JSON/TXT/Markdown)
13. Copiadores rápidos
14. Painel flutuante recolhível, arrastável e redimensionável
15. Atalhos de teclado
16. Configurações persistentes (tema, idioma, limite de histórico,
    auto-limpeza)
17. Segurança somente-leitura (whitelist de métodos RPC)
18. Interface dark/light inspirada em DevTools/VSCode/GitHub

## Mudanças recentes

- Removida a aba **Sessão** do painel.
- Na aba **Configurações**, removida a listagem de atalhos fixos e
  mantida apenas a referência ao uso de `Alt+clique`.
