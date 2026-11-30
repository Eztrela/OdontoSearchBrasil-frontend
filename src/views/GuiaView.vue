<template>
  <div class="guia-layout">

    <!-- ── Sidebar ── -->
    <nav class="guia-sidebar">
      <div class="sidebar-inner">
        <button
          v-for="s in secoes"
          :key="s.id"
          class="sidebar-item"
          :class="{ 'sidebar-item--active': activeSecao === s.id }"
          @click="scrollTo(s.id)"
        >
          <span class="sidebar-badge" :class="{ 'sidebar-badge--active': activeSecao === s.id }">
            {{ s.num }}
          </span>
          <span class="sidebar-label">{{ s.titulo }}</span>
          <v-icon size="14" class="sidebar-arrow">mdi-chevron-right</v-icon>
        </button>
      </div>
    </nav>

    <!-- ── Main ── -->
    <main class="guia-main">

      <div class="guia-header mb-5">
        <h1 class="text-h5 font-weight-bold d-flex align-center" style="gap: 8px">
          <v-icon color="primary" size="24">mdi-book-open-outline</v-icon>
          Guia do Usuário
        </h1>
        <p class="text-body-2 text-medium-emphasis mt-2">
          Este guia apresenta o passo a passo para utilizar o OdontoPeritus e calcular a frequência
          de padrões odontológicos com base nos dados do <strong>SB Brasil 2023</strong>.
        </p>
      </div>

      <v-alert type="info" variant="tonal" icon="mdi-information-outline" rounded="lg" class="mb-6">
        <strong>LEMBRETE IMPORTANTE:</strong> Preencha todos os dentes e todos os espaços com a condição correspondente.
        Isso garante maior precisão no cálculo da frequência do perfil odontológico.
      </v-alert>

      <!-- ─────────────── 1. Primeiros passos ─────────────── -->
      <section id="secao-1" class="guia-section">
        <div class="secao-head">
          <span class="secao-num">1</span>
          <h2 class="secao-titulo">Primeiros passos</h2>
        </div>
        <p class="secao-desc text-body-2 text-medium-emphasis">Conheça a plataforma e seus principais recursos.</p>

        <v-row class="mt-4">
          <v-col v-for="f in feat1" :key="f.titulo" cols="12" sm="6">
            <v-card variant="outlined" rounded="lg" class="h-100">
              <v-card-text class="d-flex align-start pa-4" style="gap: 12px">
                <v-icon color="primary" size="22" class="mt-1 flex-shrink-0">{{ f.icon }}</v-icon>
                <div>
                  <div class="text-body-2 font-weight-bold mb-1">{{ f.titulo }}</div>
                  <div class="text-caption text-medium-emphasis">{{ f.desc }}</div>
                </div>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>
      </section>

      <!-- ─────────────── 2. Nova busca ─────────────── -->
      <section id="secao-2" class="guia-section">
        <div class="secao-head">
          <span class="secao-num">2</span>
          <h2 class="secao-titulo">Nova busca</h2>
        </div>
        <p class="secao-desc text-body-2 text-medium-emphasis">Preencha as informações administrativas da pesquisa e aplique os filtros desejados.</p>

        <div inert class="mock-grid-2 mt-4">
          <!-- Form mockup -->
          <v-card variant="outlined" rounded="lg">
            <v-card-text class="pa-4">
              <div class="mock-field-label mb-3">Dados da Busca</div>
              <div class="d-flex align-center mb-4" style="gap: 8px">
                <v-select
                  :items="anos"
                  model-value="2026"
                  label="Ano"
                  density="compact"
                  variant="outlined"
                  hide-details
                  readonly
                  style="max-width: 120px; flex-shrink: 0"
                />
                <span class="text-h6 font-weight-bold text-medium-emphasis">/</span>
                <v-text-field
                  model-value="1010"
                  label="Número"
                  density="compact"
                  variant="outlined"
                  hide-details
                  readonly
                />
              </div>
              <div class="mock-field-label mb-3">Filtros opcionais</div>
              <v-select
                :items="['Ambos', 'Masculino', 'Feminino']"
                model-value="Ambos"
                label="Sexo"
                density="compact"
                variant="outlined"
                hide-details
                readonly
                class="mb-3"
              />
              <div class="fake-outlined-field mb-4">
                <span class="fake-label">Faixas etárias</span>
                <div class="fake-inner">
                  <v-chip size="small" variant="tonal" color="primary" closable>35–44 anos</v-chip>
                </div>
              </div>
              <v-btn color="primary" block prepend-icon="mdi-calculator-variant-outline" class="font-weight-bold">
                CALCULAR FREQUÊNCIA
              </v-btn>
            </v-card-text>
          </v-card>

          <!-- Right side -->
          <div style="display:flex; flex-direction:column; gap:12px">
            <v-card variant="outlined" rounded="lg">
              <v-card-text class="pa-4">
                <div class="text-subtitle-1 font-weight-bold mb-3 c-primary">Exemplo preenchido</div>
                <div class="text-body-2 mb-1"><strong>Ano:</strong> 2026</div>
                <div class="text-body-2 mb-1"><strong>Número:</strong> 1010</div>
                <div class="text-body-2 mb-1"><strong>Sexo:</strong> Ambos</div>
                <div class="text-body-2"><strong>Faixa etária:</strong> 35–44 anos</div>
              </v-card-text>
            </v-card>
            <v-card variant="tonal" color="primary" rounded="lg">
              <v-card-text class="pa-4 d-flex align-start" style="gap: 12px">
                <v-icon color="primary" size="18" class="flex-shrink-0">mdi-lightbulb-outline</v-icon>
                <div>
                  <div class="text-caption font-weight-medium c-primary">Dica</div>
                  <div class="text-caption text-medium-emphasis mt-1">Os filtros permitem refinar a busca conforme o perfil do indivíduo examinado, tornando o resultado ainda mais preciso.</div>
                </div>
              </v-card-text>
            </v-card>
          </div>
        </div>

        <!-- Idade estimada fora das faixas do SB Brasil -->
        <v-card id="idade-fora-das-faixas" variant="outlined" rounded="lg" class="mt-4">
          <v-card-text class="pa-4 text-body-2">
            <div class="d-flex align-center text-subtitle-1 font-weight-bold mb-2" style="gap: 8px">
              <v-icon color="primary" size="20">mdi-account-question-outline</v-icon>
              Idade estimada fora das faixas etárias
            </div>
            <p class="text-medium-emphasis mb-3">
              O SB Brasil 2023 examinou apenas quatro faixas etárias: 12, 15–19, 35–44 e 65–74 anos. Se a idade
              estimada do indivíduo não estiver em nenhuma delas, marque a faixa imediatamente abaixo e a
              imediatamente acima.
            </p>
            <div class="faixa-fora-grid">
              <template v-for="f in faixasForaDoEscopo" :key="f.idade">
                <span class="text-caption font-weight-medium faixa-fora-cell">Idade estimada: {{ f.idade }}</span>
                <span class="text-caption faixa-fora-cell">
                  Marque:
                  <v-chip v-for="m in f.marcar" :key="m" size="x-small" variant="tonal" color="primary" class="ml-1">{{ m }}</v-chip>
                </span>
              </template>
            </div>
          </v-card-text>
        </v-card>
      </section>

      <!-- ─────────────── 3. Como preencher o odontograma ─────────────── -->
      <section id="secao-3" class="guia-section">
        <div class="secao-head">
          <span class="secao-num">3</span>
          <h2 class="secao-titulo">Como preencher o odontograma</h2>
        </div>
        <p class="secao-desc text-body-2 text-medium-emphasis">Clique em cada dente no diagrama e selecione a condição correspondente. Repita o processo para todos os dentes conhecidos.</p>

        <div inert class="mock-grid-2 mt-4">
          <v-card variant="outlined" rounded="lg">
            <v-card-text class="pa-3">
              <div class="d-flex justify-center mb-3" style="gap: 8px">
                <v-btn color="primary" variant="tonal" size="small" prepend-icon="mdi-checkbox-multiple-marked-outline">Arcada Superior</v-btn>
                <v-btn color="primary" variant="tonal" size="small" prepend-icon="mdi-checkbox-multiple-marked-outline">Arcada Inferior</v-btn>
              </div>
              <Odontogram mode="readonly" :dentes="dentes3" />
            </v-card-text>
          </v-card>

          <div>
            <v-card variant="outlined" rounded="lg">
              <v-card-text class="pa-4">
                <div class="text-subtitle-1 font-weight-bold mb-4 c-primary">Exemplo de preenchimento</div>
                <div v-for="item in contagem3" :key="item.label" class="d-flex align-center mb-3" style="gap: 10px">
                  <span class="g-dot" :style="{ background: item.color }" />
                  <span class="text-body-2">{{ item.count }} {{ item.label }}</span>
                </div>
              </v-card-text>
            </v-card>
          </div>
        </div>

        <div class="dica-bar mt-4">
          <v-icon size="18" color="primary">mdi-lightbulb-outline</v-icon>
          <span class="text-body-2 ml-2"><strong>Dica</strong> &nbsp; Use os botões "Arcada Superior" e "Arcada Inferior" para selecionar todos os dentes de uma arcada de uma vez.</span>
        </div>

        <div class="dica-bar mt-3" style="flex-wrap: nowrap">
          <v-icon size="18" color="primary" class="flex-shrink-0">mdi-information-outline</v-icon>
          <span class="text-body-2 ml-2" style="flex: 1; min-width: 0"><strong>Dentes ignorados</strong> &nbsp; Dentes marcados como Ignorar (/) não entram no cálculo. Informe a condição de pelo menos um dente: se todos estiverem ignorados, o botão Calcular fica desabilitado.</span>
        </div>

        <!-- Terceiros molares: redução de escopo -->
        <v-card id="terceiros-molares" variant="outlined" rounded="lg" class="mt-4">
          <v-card-text class="pa-4 text-body-2">
            <div class="d-flex align-center text-subtitle-1 font-weight-bold mb-2" style="gap: 8px">
              <v-icon color="warning" size="20">mdi-alert-outline</v-icon>
              Terceiros molares (18, 28, 38 e 48)
            </div>
            <p class="text-medium-emphasis mb-3">
              Os terceiros molares podem ser incluídos no padrão, mas reduzem o escopo do banco usado no cálculo.
              No SB Brasil 2023, esses dentes têm registro válido para menos da metade dos participantes; dentes não
              erupcionados, por exemplo, não entram no cálculo.
            </p>

            <div class="tm-grid mb-3">
              <div>
                <div class="text-caption font-weight-bold mb-1">Registros válidos por dente</div>
                <div v-for="d in terceirosMolares" :key="d.dente" class="d-flex justify-space-between text-caption py-1 tm-row">
                  <span>Dente {{ d.dente }}</span>
                  <span>{{ d.n }} de {{ totalFmt }} ({{ d.pct }})</span>
                </div>
                <div class="d-flex justify-space-between text-caption py-1 tm-row">
                  <span>Os quatro ao mesmo tempo</span>
                  <span>13.099 de {{ totalFmt }} (39,1%)</span>
                </div>
              </div>
              <div>
                <div class="text-caption font-weight-bold mb-1">Por faixa etária (dente 18)</div>
                <div v-for="f in terceirosPorFaixa" :key="f.faixa" class="d-flex justify-space-between text-caption py-1 tm-row">
                  <span>{{ f.faixa }}</span>
                  <span>{{ f.texto }}</span>
                </div>
              </div>
            </div>

            <p class="mb-2">
              <strong>Por que isso importa:</strong> participantes sem registro válido nesses dentes não podem
              corresponder ao padrão, mas continuam no total da população. Por isso a frequência tende a ficar
              subestimada, resultando em uma POPD mais baixa e um potencial individualizador mais alto do que o real.
              Com o filtro de 12 anos, nenhum participante pode
              corresponder a um padrão que inclua terceiros molares.
            </p>
            <p class="mb-0">
              <strong>Recomendação:</strong> inclua os terceiros molares apenas quando a condição deles for relevante
              para a identificação; caso contrário, marque-os como Ignorar (/). Ao calcular um padrão com terceiros
              molares, a plataforma pede uma confirmação.
            </p>
          </v-card-text>
        </v-card>
      </section>

      <!-- ─────────────── 4. Significado das cores ─────────────── -->
      <section id="secao-4" class="guia-section">
        <div class="secao-head">
          <span class="secao-num">4</span>
          <h2 class="secao-titulo">Significado das cores</h2>
        </div>
        <p class="secao-desc text-body-2 text-medium-emphasis">Cada cor representa uma condição dentária específica.</p>

        <v-card variant="outlined" rounded="lg" class="mt-4">
          <v-card-text class="pa-4">
            <div class="cores-row mb-4">
              <div v-for="c in cores" :key="c.key" class="cor-item">
                <span class="cor-swatch" :style="{ background: c.color }" />
                <span class="cor-nome">{{ c.label }}</span>
              </div>
            </div>
            <v-divider class="mb-4" />
            <div style="overflow-x:auto">
              <v-table density="compact">
                <thead>
                  <tr>
                    <th style="width:44px">Cor</th>
                    <th>Condição</th>
                    <th>Descrição</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="c in cores" :key="c.key">
                    <td><span class="g-dot" :style="{ background: c.color }" /></td>
                    <td class="text-body-2">{{ c.label }}</td>
                    <td class="text-caption text-medium-emphasis">{{ c.desc }}</td>
                  </tr>
                </tbody>
              </v-table>
            </div>
          </v-card-text>
        </v-card>
      </section>

      <!-- ─────────────── 5. Como interpretar os resultados ─────────────── -->
      <section id="secao-5" class="guia-section">
        <div class="secao-head">
          <span class="secao-num">5</span>
          <h2 class="secao-titulo">Como interpretar os resultados</h2>
        </div>
        <p class="secao-desc text-body-2 text-medium-emphasis">Após calcular, o sistema apresentará a frequência estimada do padrão odontológico na população brasileira.</p>

        <div inert class="mock-grid-2 mt-4">
          <!-- Result card mockup -->
          <v-card variant="outlined" rounded="lg">
            <v-card-text class="pa-4">
              <div class="d-flex align-start justify-space-between mb-3">
                <div>
                  <div class="text-subtitle-1 font-weight-bold">Resultado da análise</div>
                  <div class="text-caption text-medium-emphasis">Identificação por padrão dentário</div>
                </div>
                <div class="d-flex flex-column align-end ml-2 flex-shrink-0">
                  <v-chip size="small" variant="flat" color="blue-grey" class="font-weight-bold">POPD Muito Alta</v-chip>
                  <span class="text-caption text-medium-emphasis mt-1">Potencial individualizador: Muito baixo</span>
                </div>
              </div>
              <div class="text-body-2 mb-1 d-flex align-center" style="gap:6px"><v-icon size="14">mdi-account-outline</v-icon> Examinador: <strong>Pesquisador</strong></div>
              <div class="text-body-2 mb-1 d-flex align-center" style="gap:6px"><v-icon size="14">mdi-file-document-outline</v-icon> Número do exame (NIC): <strong>2026/1010</strong></div>
              <div class="text-body-2 mb-1 d-flex align-center" style="gap:6px"><v-icon size="14">mdi-badge-account-outline</v-icon> Matrícula: <strong>0004</strong></div>
              <div class="text-body-2 mb-3 d-flex align-center" style="gap:6px"><v-icon size="14">mdi-domain</v-icon> Instituição: <strong>Numol/IPC – João Pessoa</strong></div>
              <div class="text-caption text-medium-emphasis mb-2">Filtros aplicados na base de comparação</div>
              <div class="d-flex flex-wrap mb-4" style="gap:6px">
                <v-chip size="small" variant="tonal" color="primary">Sexo: Ambos</v-chip>
                <v-chip size="small" variant="tonal" color="primary">Faixa etária: 35–44 anos</v-chip>
              </div>
              <v-divider class="mb-4" />
              <div class="d-flex mb-4" style="gap:24px">
                <div>
                  <div class="text-h5 font-weight-bold c-primary">94,5207%</div>
                  <div class="text-caption text-medium-emphasis">Frequência na população</div>
                </div>
                <div>
                  <div class="text-h5 font-weight-bold">8.463</div>
                  <div class="text-caption text-medium-emphasis">Correspondências<br>de 9.019</div>
                </div>
                <div>
                  <div class="text-h5 font-weight-bold">1</div>
                  <div class="text-caption text-medium-emphasis">Dentes avaliados</div>
                </div>
              </div>
              <div class="text-body-2 font-weight-medium mb-2">Dentes analisados</div>
              <div style="overflow-x:auto">
                <v-table density="compact">
                  <tbody>
                    <tr>
                      <td class="text-body-2">31</td>
                      <td class="text-body-2">Incisivo central inferior esquerdo</td>
                      <td><v-chip color="success" size="x-small">Hígido</v-chip></td>
                    </tr>
                  </tbody>
                </v-table>
              </div>
            </v-card-text>
          </v-card>

          <!-- Interpretation panel -->
          <div style="display:flex; flex-direction:column; gap:12px">
            <v-card variant="outlined" rounded="lg">
              <v-card-text class="pa-4">
                <div class="text-subtitle-1 font-weight-bold mb-2">Interpretação</div>
                <p class="text-body-2 text-medium-emphasis">A frequência representa o quanto um padrão semelhante ocorre na população.</p>
                <p class="text-body-2 text-medium-emphasis mt-2">Quanto menor a frequência, menor a POPD e maior o potencial individualizador do padrão dentário.</p>
                <p class="text-body-2 text-medium-emphasis mt-2">Abaixo da categoria POPD, o resultado mostra o potencial individualizador associado a ela.</p>
                <div class="text-subtitle-1 font-weight-bold mt-4 mb-3 c-primary">Classificação da Probabilidade de Ocorrência do Padrão Dentário (POPD)</div>
                <div class="popd-table mt-2">
                  <span class="popd-head" />
                  <span class="popd-head">Categoria POPD</span>
                  <span class="popd-head">Frequência ponderada</span>
                  <span class="popd-head">Potencial individualizador</span>
                  <template v-for="r in raridades" :key="r.nome">
                    <span class="popd-cell"><span class="g-dot" :style="{ background: r.color }" /></span>
                    <span class="popd-cell text-caption font-weight-medium">{{ r.nome }}</span>
                    <span class="popd-cell text-caption text-medium-emphasis">{{ r.faixa }}</span>
                    <span class="popd-cell text-caption text-medium-emphasis">{{ r.potencial }}</span>
                  </template>
                </div>
              </v-card-text>
            </v-card>
            <v-alert type="warning" variant="tonal" rounded="lg" icon="mdi-alert-outline" density="compact">
              <div class="text-caption">O resultado deve ser interpretado em conjunto com outros elementos periciais e não substitui os métodos primários de identificação humana.</div>
            </v-alert>
          </div>
        </div>

        <div inert class="dica-bar mt-4">
          <v-icon size="18" color="primary">mdi-lightbulb-outline</v-icon>
          <span class="text-body-2 ml-2"><strong>Dica</strong> &nbsp; Use o botão "Exportar PDF" para salvar o relatório completo</span>
          <v-spacer />
          <v-btn size="small" color="primary" variant="tonal" prepend-icon="mdi-file-pdf-box" class="ml-4 flex-shrink-0">EXPORTAR PDF</v-btn>
        </div>
      </section>

      <!-- ─────────────── 6. Histórico de buscas ─────────────── -->
      <section id="secao-6" class="guia-section">
        <div class="secao-head">
          <span class="secao-num">6</span>
          <h2 class="secao-titulo">Histórico de buscas</h2>
        </div>
        <p class="secao-desc text-body-2 text-medium-emphasis">
          Acesse todas as pesquisas realizadas anteriormente na aba <strong>Histórico</strong>.
          É possível visualizar os detalhes, revisar os dados informados e replicar buscas, se necessário.
        </p>

        <v-card inert variant="outlined" rounded="lg" class="mt-4">
          <v-card-text class="pa-4">
            <div class="d-flex align-center mb-4">
              <v-icon size="20" class="mr-2">mdi-history</v-icon>
              <span class="text-subtitle-1 font-weight-bold">Histórico de Buscas</span>
              <v-spacer />
              <v-btn size="small" variant="outlined" prepend-icon="mdi-refresh">ATUALIZAR</v-btn>
            </div>
            <div style="overflow-x:auto">
              <v-table density="compact">
                <thead>
                  <tr>
                    <th>NIC</th>
                    <th>Examinador</th>
                    <th>Data</th>
                    <th>Frequência</th>
                    <th>POPD *</th>
                    <th>Corresp. / Total</th>
                    <th></th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="row in historico" :key="row.nic">
                    <td class="text-body-2">{{ row.nic }}</td>
                    <td class="text-body-2">{{ row.examinador }}</td>
                    <td class="text-body-2 text-medium-emphasis">{{ row.data }}</td>
                    <td class="text-body-2">{{ row.freq }}</td>
                    <td><v-chip :color="row.cor" size="x-small" class="font-weight-bold">{{ row.raridade }}</v-chip></td>
                    <td class="text-body-2 text-medium-emphasis">{{ row.corresp }}</td>
                    <td><v-icon size="18" color="grey-darken-1">mdi-chevron-right</v-icon></td>
                  </tr>
                </tbody>
              </v-table>
            </div>
            <p class="text-caption text-medium-emphasis mt-3 mb-1 ml-1">
              * POPD: Probabilidade de Ocorrência do Padrão Dentário
            </p>
            <div class="d-flex align-center justify-end mt-2" style="gap:8px">
              <span class="text-caption text-medium-emphasis">Items per page:</span>
              <v-select :items="['10']" model-value="10" density="compact" variant="outlined" hide-details readonly style="max-width:70px" />
              <span class="text-caption text-medium-emphasis">1–3 of 3</span>
              <v-icon size="20" color="grey">mdi-page-first</v-icon>
              <v-icon size="20" color="grey">mdi-chevron-left</v-icon>
              <v-icon size="20" color="grey">mdi-chevron-right</v-icon>
              <v-icon size="20" color="grey">mdi-page-last</v-icon>
            </div>
          </v-card-text>
        </v-card>
      </section>

      <!-- ─────────────── 7. Boas práticas ─────────────── -->
      <section id="secao-7" class="guia-section">
        <div class="secao-head">
          <span class="secao-num">7</span>
          <h2 class="secao-titulo">Boas práticas</h2>
        </div>
        <p class="secao-desc text-body-2 text-medium-emphasis">Siga estas recomendações para obter resultados mais precisos e confiáveis.</p>

        <div inert class="boas-grid mt-4">
          <!-- Checkmarks -->
          <div>
            <div v-for="item in boasPraticas" :key="item" class="d-flex align-start mb-3" style="gap:10px">
              <v-icon color="success" size="20" class="flex-shrink-0" style="margin-top:2px">mdi-checkbox-marked</v-icon>
              <span class="text-body-2">{{ item }}</span>
            </div>
          </div>

          <!-- Good example -->
          <v-card variant="outlined" rounded="lg">
            <v-card-text class="pa-3">
              <div class="text-caption font-weight-medium text-center mb-2 c-primary">Exemplo de uso recomendado</div>
              <div class="d-flex justify-center mb-2" style="gap:4px">
                <v-btn color="primary" variant="tonal" size="x-small" prepend-icon="mdi-checkbox-multiple-marked-outline">ARCADA SUPERIOR</v-btn>
                <v-btn color="primary" variant="tonal" size="x-small" prepend-icon="mdi-checkbox-multiple-marked-outline">ARCADA INFERIOR</v-btn>
              </div>
              <Odontogram mode="readonly" :dentes="dentesBom" />
            </v-card-text>
          </v-card>

          <!-- Bad example -->
          <v-card variant="outlined" rounded="lg" class="bad-card">
            <v-card-text class="pa-3">
              <div class="text-caption font-weight-medium text-center mb-1" style="color:#F44336">Exemplo NÃO recomendado</div>
              <div class="text-caption text-center text-medium-emphasis mb-2">Registro incompleto ou impreciso</div>
              <div class="d-flex justify-center mb-2" style="gap:4px">
                <v-btn color="primary" variant="tonal" size="x-small" prepend-icon="mdi-checkbox-multiple-marked-outline">ARCADA SUPERIOR</v-btn>
                <v-btn color="primary" variant="tonal" size="x-small" prepend-icon="mdi-checkbox-multiple-marked-outline">ARCADA INFERIOR</v-btn>
              </div>
              <Odontogram mode="readonly" :dentes="dentesRuim" />
              <div class="mt-3">
                <div v-for="neg in negativas" :key="neg" class="d-flex align-start mb-1" style="gap:6px">
                  <v-icon color="error" size="16" class="flex-shrink-0" style="margin-top:2px">mdi-close-circle</v-icon>
                  <span class="text-caption text-medium-emphasis">{{ neg }}</span>
                </div>
              </div>
            </v-card-text>
          </v-card>
        </div>

        <!-- Contact bar -->
        <div class="contato-bar mt-6">
          <v-icon size="20" color="primary">mdi-lightbulb-outline</v-icon>
          <span class="text-body-2 ml-2">Em caso de dúvidas ou dificuldades no uso do sistema, entre em contato com a equipe de suporte:</span>
          <v-spacer />
          <a href="mailto:contato@odontoperitus.com.br" class="contato-email">
            <v-icon size="16" class="mr-1">mdi-email-outline</v-icon>
            contato@odontoperitus.com.br
          </a>
        </div>
      </section>

    </main>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, nextTick } from 'vue'
import Odontogram from '@/components/Odontogram.vue'
import type { DenteResult } from '@/types'
import { TERCEIROS_MOLARES_VALIDOS, TOTAL_PARTICIPANTES } from '@/types'

// ── Idade fora das faixas (seção 2) ───────────────────────────────────────────
// Faixa imediatamente abaixo + imediatamente acima (sempre vizinhas na lista,
// o que o filtro de idade calcula corretamente como um intervalo contínuo).
const faixasForaDoEscopo = [
  { idade: '13 a 14 anos',    marcar: ['12 anos', '15–19 anos'] },
  { idade: '20 a 34 anos',    marcar: ['15–19 anos', '35–44 anos'] },
  { idade: '45 a 64 anos',    marcar: ['35–44 anos', '65–74 anos'] },
  { idade: 'acima de 74 anos', marcar: ['65–74 anos'] },
]

// ── Terceiros molares (seção 3) ───────────────────────────────────────────────

const fmtPct = (n: number, total: number) =>
  `${(100 * n / total).toLocaleString('pt-BR', { minimumFractionDigits: 1, maximumFractionDigits: 1 })}%`

const totalFmt = TOTAL_PARTICIPANTES.toLocaleString('pt-BR')

const terceirosMolares = Object.entries(TERCEIROS_MOLARES_VALIDOS).map(([dente, n]) => ({
  dente,
  n: n.toLocaleString('pt-BR'),
  pct: fmtPct(n, TOTAL_PARTICIPANTES),
}))

// Registros válidos do dente 18 por faixa etária (SB Brasil 2023)
const terceirosPorFaixa = [
  { faixa: '12 anos',    validos: 0,    total: 6703 },
  { faixa: '15–19 anos', validos: 1867, total: 8053 },
  { faixa: '35–44 anos', validos: 6146, total: 9019 },
  { faixa: '65–74 anos', validos: 8373, total: 9736 },
].map((f) => ({
  faixa: f.faixa,
  texto: `${f.validos.toLocaleString('pt-BR')} de ${f.total.toLocaleString('pt-BR')} (${fmtPct(f.validos, f.total)})`,
}))

// ── Sections ──────────────────────────────────────────────────────────────────

const secoes = [
  { id: 'secao-1', num: 1, titulo: 'Primeiros passos' },
  { id: 'secao-2', num: 2, titulo: 'Nova busca' },
  { id: 'secao-3', num: 3, titulo: 'Como preencher o odontograma' },
  { id: 'secao-4', num: 4, titulo: 'Significado das cores' },
  { id: 'secao-5', num: 5, titulo: 'Como interpretar os resultados' },
  { id: 'secao-6', num: 6, titulo: 'Histórico de buscas' },
  { id: 'secao-7', num: 7, titulo: 'Boas práticas' },
]

const activeSecao = ref('secao-1')

function scrollTo(id: string) {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

let cleanupScroll: (() => void) | null = null

onMounted(() => {
  const OFFSET = 88 // app bar (~64px) + breathing room

  const update = () => {
    let current = secoes[0].id
    for (const s of secoes) {
      const el = document.getElementById(s.id)
      if (el && el.getBoundingClientRect().top <= OFFSET) current = s.id
    }
    activeSecao.value = current
  }

  window.addEventListener('scroll', update, { passive: true })
  update()

  // Abre direto num trecho do guia quando a URL traz uma âncora (ex.: /guia#terceiros-molares)
  // (espera o layout terminar: os odontogramas acima mudam a altura da página)
  if (window.location.hash) {
    const alvo = window.location.hash.slice(1)
    nextTick(() => setTimeout(() => document.getElementById(alvo)?.scrollIntoView({ block: 'start' }), 300))
  }
  cleanupScroll = () => window.removeEventListener('scroll', update)
})

onUnmounted(() => cleanupScroll?.())

// ── Section 1 ─────────────────────────────────────────────────────────────────

const feat1 = [
  { icon: 'mdi-database-search-outline', titulo: 'Dados da Busca',         desc: 'Informe os dados administrativos do exame e aplique filtros, se necessário.' },
  { icon: 'mdi-tooth-outline',           titulo: 'Diagrama Odontológico',  desc: 'Registre a condição de cada dente observado no odontograma interativo.' },
  { icon: 'mdi-palette-outline',         titulo: 'Legendas das condições', desc: 'Cores que representam cada condição odontológica disponível no sistema.' },
  { icon: 'mdi-chart-bar',              titulo: 'Cálculo de frequência',   desc: 'O sistema calcula a frequência do padrão informado com base nos dados do SB Brasil 2023.' },
]

// ── Section 2 ─────────────────────────────────────────────────────────────────

const anos = Array.from({ length: 5 }, (_, i) => String(new Date().getFullYear() - i))

// ── Section 3 ─────────────────────────────────────────────────────────────────

const dentes3: DenteResult[] = [
  { id: 0, numeroIso: 11, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 12, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 21, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 22, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 31, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 37, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 47, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 23, statusInformado: 1, ignorar: false },
  { id: 0, numeroIso: 24, statusInformado: 1, ignorar: false },
  { id: 0, numeroIso: 35, statusInformado: 1, ignorar: false },
  { id: 0, numeroIso: 14, statusInformado: 2, ignorar: false },
  { id: 0, numeroIso: 26, statusInformado: 2, ignorar: false },
  { id: 0, numeroIso: 16, statusInformado: 3, ignorar: false },
  { id: 0, numeroIso: 25, statusInformado: 3, ignorar: false },
  { id: 0, numeroIso: 41, statusInformado: 3, ignorar: false },
  { id: 0, numeroIso: 46, statusInformado: 3, ignorar: false },
  { id: 0, numeroIso: 36, statusInformado: 4, ignorar: false },
  { id: 0, numeroIso: 45, statusInformado: 4, ignorar: false },
  { id: 0, numeroIso: 17, statusInformado: null, ignorar: true },
]

const contagem3 = [
  { color: '#4CAF50', count: 7,  label: 'dentes hígidos' },
  { color: '#F44336', count: 3,  label: 'dentes cariados' },
  { color: '#FF9800', count: 2,  label: 'restaurados c/ cárie' },
  { color: '#2196F3', count: 4,  label: 'restaurados s/ cárie' },
  { color: '#212121', count: 2,  label: 'ausentes' },
  { color: '#FFC107', count: 1,  label: 'ignorado' },
  { color: '#E0E0E0', count: 13, label: 'não informados' },
]

// ── Section 4 ─────────────────────────────────────────────────────────────────

const cores = [
  { key: 'null',    color: '#E0E0E0', label: 'Não informado',       desc: 'Não foi possível avaliar ou a informação não está disponível.' },
  { key: '0',       color: '#4CAF50', label: 'Hígido',              desc: 'Dente sem cárie, sem restauração e sem alteração visível.' },
  { key: '1',       color: '#F44336', label: 'Cariado',             desc: 'Dente com lesão de cárie ativa.' },
  { key: '2',       color: '#FF9800', label: 'Restaurado c/ cárie', desc: 'Dente restaurado que apresenta cárie secundária.' },
  { key: '3',       color: '#2196F3', label: 'Restaurado s/ cárie', desc: 'Dente restaurado sem presença de cárie.' },
  { key: '4',       color: '#212121', label: 'Ausente',             desc: 'Dente perdido por cárie ou por outras razões.' },
  { key: 'ignorar', color: '#FFC107', label: 'Ignorar (/)',         desc: 'Condição do dente não deve ser considerada no cálculo.' },
]

// ── Section 5 ─────────────────────────────────────────────────────────────────

const raridades = [
  //   (espaço inseparável) mantém o símbolo junto do valor ao quebrar a linha
  { color: '#F44336', faixa: 'Sem correspondência ou ≤ 0,01%', nome: 'POPD Muito Baixa', potencial: 'Muito alto' },
  { color: '#FF5722', faixa: '> 0,01% e ≤ 0,1%',          nome: 'POPD Baixa',       potencial: 'Alto' },
  { color: '#FB8C00', faixa: '> 0,1% e ≤ 1%',             nome: 'POPD Moderada',    potencial: 'Moderado' },
  { color: '#4CAF50', faixa: '> 1% e ≤ 10%',              nome: 'POPD Alta',        potencial: 'Baixo' },
  { color: '#607D8B', faixa: '> 10%',                           nome: 'POPD Muito Alta',  potencial: 'Muito baixo' },
]

// ── Section 6 ─────────────────────────────────────────────────────────────────

const historico = [
  { nic: '2026/1212', examinador: 'Pesquisador', data: '19/08/2026, 19:21', freq: '94.5207%', raridade: 'POPD Muito Alta',  cor: 'blue-grey', corresp: '8.463 / 9.019' },
  { nic: '2026/1010', examinador: 'Pesquisador', data: '14/08/2026, 13:45', freq: '0.0000%',  raridade: 'POPD Muito Baixa', cor: 'error',     corresp: '0 / 9.019' },
  { nic: '2026/0123', examinador: 'Pesquisador', data: '14/08/2026, 13:42', freq: '0.0000%',  raridade: 'POPD Muito Baixa', cor: 'error',     corresp: '0 / 6.143' },
]

// ── Section 7 ─────────────────────────────────────────────────────────────────

const dentesBom: DenteResult[] = [
  { id: 0, numeroIso: 11, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 12, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 13, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 14, statusInformado: 3, ignorar: false },
  { id: 0, numeroIso: 15, statusInformado: 3, ignorar: false },
  { id: 0, numeroIso: 16, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 17, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 21, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 22, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 23, statusInformado: 4, ignorar: false },
  { id: 0, numeroIso: 24, statusInformado: 1, ignorar: false },
  { id: 0, numeroIso: 25, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 26, statusInformado: 3, ignorar: false },
  { id: 0, numeroIso: 27, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 31, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 32, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 33, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 34, statusInformado: 3, ignorar: false },
  { id: 0, numeroIso: 35, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 36, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 37, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 41, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 42, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 43, statusInformado: 3, ignorar: false },
  { id: 0, numeroIso: 44, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 45, statusInformado: 2, ignorar: false },
  { id: 0, numeroIso: 46, statusInformado: 0, ignorar: false },
  { id: 0, numeroIso: 47, statusInformado: 0, ignorar: false },
]

const dentesRuim: DenteResult[] = [
  { id: 0, numeroIso: 27, statusInformado: 1, ignorar: false },
]

const boasPraticas = [
  'Informe apenas condições observadas com segurança no exame.',
  'Utilize "Ignorar (/)" quando a condição do dente não puder ser determinada. Dentes ignorados não entram no cálculo, por isso informe a condição de pelo menos um dente.',
  'Preencha todos os dentes e todos os espaços com a condição correspondente.',
  'Revise o diagrama odontológico antes de calcular a frequência.',
  'Quanto maior o número de dentes corretamente registrados, maior a precisão da frequência estimada.',
]

const negativas = [
  'Dentes não avaliados ignorados sem necessidade',
  'Menos informações para o cálculo',
  'Frequência pode não refletir o perfil real',
  'Menor potencial individualizador',
]
</script>

<style scoped>
/* ── Layout ── */
.guia-layout {
  display: flex;
  align-items: flex-start;
  gap: 28px;
}

/* ── Sidebar ── */
.guia-sidebar {
  width: 210px;
  flex-shrink: 0;
  position: sticky;
  top: 76px;
  max-height: calc(100vh - 96px);
  overflow-y: auto;
}

.sidebar-inner {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.sidebar-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 8px;
  border-radius: 10px;
  border: none;
  background: transparent;
  cursor: pointer;
  text-align: left;
  width: 100%;
  transition: background 0.15s;
  color: inherit;
  font-family: inherit;
}

.sidebar-item:hover { background: rgba(0, 0, 0, 0.04); }
.sidebar-item--active { background: rgba(var(--v-theme-primary), 0.08); }

.sidebar-badge {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  border: 1.5px solid #9E9E9E;
  font-size: 12px;
  font-weight: 600;
  flex-shrink: 0;
  color: #757575;
  line-height: 1;
  transition: background 0.15s, border-color 0.15s, color 0.15s;
}

.sidebar-badge--active {
  background: rgb(var(--v-theme-primary));
  border-color: rgb(var(--v-theme-primary));
  color: #fff;
}

.sidebar-label {
  font-size: 13px;
  font-weight: 400;
  flex: 1;
  min-width: 0;
  line-height: 1.3;
}

.sidebar-item--active .sidebar-label {
  font-weight: 600;
  color: rgb(var(--v-theme-primary));
}

.sidebar-arrow { color: #9E9E9E; flex-shrink: 0; }
.sidebar-item--active .sidebar-arrow { color: rgb(var(--v-theme-primary)); }

/* ── Main ── */
.guia-main { flex: 1; min-width: 0; }

/* ── Sections ── */
.guia-section {
  padding-top: 8px;
  padding-bottom: 44px;
  border-bottom: 1px solid rgba(0, 0, 0, 0.07);
  margin-bottom: 8px;
  scroll-margin-top: 80px;
}

.guia-section:last-child { border-bottom: none; }

.secao-head {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 8px;
}

.secao-num {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: rgb(var(--v-theme-primary));
  color: #fff;
  font-size: 13px;
  font-weight: 700;
  flex-shrink: 0;
  line-height: 1;
}

.secao-titulo {
  font-size: 1.15rem;
  font-weight: 700;
  color: rgb(var(--v-theme-primary));
  line-height: 1.2;
  margin: 0;
}

.secao-desc {
  margin: 0;
}

/* ── 2-col grid ── */
.mock-grid-2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  align-items: start;
}

/* ── 3-col grid (section 7) ── */
.boas-grid {
  display: grid;
  grid-template-columns: 1fr 1.3fr 1.3fr;
  gap: 16px;
  align-items: start;
}

/* ── Dica bar ── */
.dica-bar {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 4px;
  background: rgba(26, 92, 106, 0.05);
  border: 1px solid rgba(26, 92, 106, 0.15);
  border-radius: 10px;
  padding: 12px 16px;
}

/* ── Contato bar ── */
.contato-bar {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  background: rgba(26, 92, 106, 0.04);
  border: 1px solid rgba(26, 92, 106, 0.12);
  border-radius: 10px;
  padding: 14px 16px;
}

.contato-email {
  display: flex;
  align-items: center;
  color: #1A5C6A;
  font-size: 0.875rem;
  font-weight: 500;
  text-decoration: none;
}

.contato-email:hover { text-decoration: underline; }

/* ── Colors ── */
.cores-row {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  justify-content: center;
}

.cor-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
  min-width: 60px;
}

.cor-swatch {
  width: 36px;
  height: 36px;
  border-radius: 7px;
  border: 1px solid rgba(0, 0, 0, 0.14);
  display: block;
}

.cor-nome {
  font-size: 10px;
  text-align: center;
  line-height: 1.2;
  color: rgba(0, 0, 0, 0.6);
  max-width: 68px;
}

/* ── POPD table ── */
.popd-table {
  display: grid;
  grid-template-columns: 13px auto 1fr auto;
  column-gap: 10px;
}
.popd-head {
  font-size: 0.7rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.03em;
  color: rgba(0, 0, 0, 0.55);
  padding-bottom: 6px;
  border-bottom: 1px solid rgba(0, 0, 0, 0.12);
  align-self: end;
}
.popd-cell {
  display: flex;
  align-items: center;
  padding: 7px 0;
  border-bottom: 1px solid rgba(0, 0, 0, 0.06);
}

/* ── Dot ── */
.g-dot {
  width: 13px;
  height: 13px;
  border-radius: 3px;
  border: 1px solid rgba(0, 0, 0, 0.14);
  flex-shrink: 0;
  display: inline-block;
}

/* ── Primary color ── */
.c-primary { color: rgb(var(--v-theme-primary)); }

/* ── Faixas field mockup ── */
.fake-outlined-field {
  border: 1px solid rgba(0, 0, 0, 0.38);
  border-radius: 4px;
  padding: 8px 12px;
  position: relative;
}

.fake-label {
  position: absolute;
  top: -9px;
  left: 8px;
  background: white;
  padding: 0 4px;
  font-size: 11.5px;
  color: rgba(0, 0, 0, 0.6);
  line-height: 1;
}

.fake-inner {
  min-height: 26px;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 4px;
}

/* ── Mock field label ── */
.mock-field-label {
  font-size: 11px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: rgba(0, 0, 0, 0.55);
}

/* ── Bad example card ── */
.bad-card { border-color: #F44336 !important; }

/* ── Mockup: bloqueia toda interação ── */
[inert], [inert] * {
  pointer-events: none !important;
  cursor: default !important;
  user-select: none !important;
}

/* ── Idade fora das faixas ── */
#idade-fora-das-faixas { scroll-margin-top: 80px; }
.faixa-fora-grid {
  display: grid;
  grid-template-columns: auto 1fr;
  column-gap: 24px;
}
.faixa-fora-cell {
  display: flex;
  align-items: center;
  padding: 6px 0;
  border-bottom: 1px solid rgba(0, 0, 0, 0.06);
}

/* ── Terceiros molares ── */
#terceiros-molares { scroll-margin-top: 80px; }
.tm-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
}
.tm-row { border-bottom: 1px solid rgba(0, 0, 0, 0.06); }

/* ── Responsive ── */
@media (max-width: 1100px) {
  .boas-grid { grid-template-columns: 1fr 1fr; }
  .boas-grid > div:first-child { grid-column: 1 / -1; }
}

@media (max-width: 860px) {
  .guia-sidebar { display: none; }
  .mock-grid-2  { grid-template-columns: 1fr; }
  .boas-grid    { grid-template-columns: 1fr; }
  .tm-grid      { grid-template-columns: 1fr; }
}
</style>
