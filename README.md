# OdontoPeritus — Frontend

Interface web do OdontoPeritus, ferramenta que calcula a frequência de um padrão dentário na população brasileira com base no **SB Brasil 2023**. O pesquisador preenche o odontograma, aplica filtros de sexo e faixa etária e recebe a frequência ponderada, a categoria POPD e o potencial individualizador.

API: repositório `OdontoSearchBrasil`.

## Stack

Vue 3, TypeScript, Vuetify 3, Pinia, Vue Router, Axios e Vite.

## Como rodar

```bash
npm install
cp .env.example .env     # ajuste VITE_API_URL
npm run dev              # http://localhost:5173
```

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Checagem de tipos (`vue-tsc`) e build de produção em `dist/` |
| `npm run preview` | Serve o build localmente |

### Variáveis de ambiente

| Variável | Descrição |
|---|---|
| `VITE_API_URL` | URL da API (padrão `http://localhost:8080`) |
| `VITE_GOOGLE_CLIENT_ID` | Habilita o login com Google (opcional) |

## Telas

| Tela | Função |
|---|---|
| Início, Guia do Usuário | Páginas públicas; o Guia explica o uso e a interpretação dos resultados |
| Login, Cadastro, verificação de e-mail, recuperação de senha | Autenticação |
| Nova busca | NIC, filtros de sexo e faixa etária, odontograma e cálculo |
| Resultado / Relatório | Frequência, correspondências, categoria POPD e exportação em PDF |
| Histórico, Detalhe da busca | Consulta, edição, recálculo e cancelamento de buscas |

## Regras de interface

- **Dentes ignorados** (Ignorar, código "/") não entram no cálculo. O botão Calcular só habilita com ao menos um dente de condição informada.
- **Terceiros molares** (18, 28, 38, 48): ao calcular um padrão que os inclua, uma janela avisa que esses dentes têm registro válido para menos da metade dos participantes e pede confirmação. A explicação completa está no Guia (`/guia#terceiros-molares`) e as contagens ficam em `src/types/index.ts`.
- **Faixas etárias:** o filtro é enviado à API como um único intervalo (menor mínimo ao maior máximo). Selecione faixas vizinhas; se a idade estimada estiver fora das faixas do SB Brasil, marque a faixa imediatamente abaixo e a imediatamente acima (orientação no Guia).
- **Categoria POPD:** os rótulos, as cores e o potencial individualizador de cada categoria ficam em `RARIDADE_LABELS`, `RARIDADE_COLORS` e `RARIDADE_POTENCIAL`, em `src/types/index.ts`. Quanto menor a frequência, menor a POPD e maior o potencial individualizador.

## Deploy

O Vercel publica a cada push na `main`. O `vercel.json` redireciona todas as rotas para `index.html` (SPA). Defina `VITE_API_URL` nas variáveis de ambiente do projeto no Vercel. Depois de um deploy, navegadores com a aba aberta mantêm a versão antiga até recarregar (Ctrl + Shift + R).
