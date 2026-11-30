<template>
  <v-dialog :model-value="modelValue" max-width="560" persistent @update:model-value="emit('update:modelValue', $event)">
    <v-card>
      <v-card-title class="d-flex align-center pa-4 pb-2">
        <v-icon color="warning" class="mr-2">mdi-alert-outline</v-icon>
        Terceiros molares no padrão
      </v-card-title>

      <v-card-text class="text-body-2">
        <p class="mb-3">
          Você informou a condição de {{ dentes.length === 1 ? 'um terceiro molar' : 'terceiros molares' }}
          (<strong>{{ dentesLabel }}</strong>). Isso reduz o escopo do banco usado no cálculo.
        </p>

        <p class="mb-2">
          No SB Brasil 2023, os terceiros molares têm registro válido para menos da metade dos participantes
          (por exemplo, dentes não erupcionados não entram no cálculo):
        </p>
        <ul class="ml-5 mb-3">
          <li v-for="d in dentes" :key="d">
            Dente {{ d }}: {{ fmt(TERCEIROS_MOLARES_VALIDOS[d]) }} de {{ fmt(TOTAL_PARTICIPANTES) }}
            participantes ({{ pct(TERCEIROS_MOLARES_VALIDOS[d]) }})
          </li>
        </ul>

        <v-alert v-if="somenteDozeAnos" type="error" variant="tonal" density="compact" class="mb-3">
          Com o filtro de 12 anos, nenhum participante pode corresponder ao padrão: não há registro válido de
          terceiros molares nessa idade. O resultado seria 0 correspondências, sem valor pericial.
        </v-alert>
        <p v-else-if="incluiDozeAnos" class="mb-3">
          Aos 12 anos não há nenhum registro válido desses dentes, e na faixa de 15 a 19 anos eles são poucos.
        </p>

        <p class="mb-3">
          Participantes sem registro válido nesses dentes <strong>não podem corresponder</strong> ao padrão, mas
          continuam no total da população. Por isso a frequência tende a ficar menor e o padrão pode parecer
          <strong>mais raro do que realmente é</strong>.
        </p>

        <p class="mb-0 text-medium-emphasis">
          Se a condição desses dentes não for essencial, marque-os como Ignorar (/).
        </p>
        <p class="mt-3 mb-0 font-weight-medium">Deseja calcular assim mesmo?</p>
      </v-card-text>

      <v-card-actions class="pa-3 pt-0">
        <v-spacer />
        <v-btn variant="text" @click="emit('update:modelValue', false)">Revisar padrão</v-btn>
        <v-btn color="warning" variant="flat" @click="confirmar">Calcular assim mesmo</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { TERCEIROS_MOLARES_VALIDOS, TOTAL_PARTICIPANTES } from '@/types'

const props = defineProps<{
  modelValue: boolean
  /** Terceiros molares com condição informada (não ignorados). */
  dentes: number[]
  /** Faixas etárias selecionadas ('12', '15-19', ...). Vazio = todas. */
  faixas: string[]
}>()

const emit = defineEmits<{
  'update:modelValue': [value: boolean]
  confirmar: []
}>()

const dentesLabel = computed(() => {
  if (props.dentes.length <= 1) return props.dentes.join('')
  return `${props.dentes.slice(0, -1).join(', ')} e ${props.dentes[props.dentes.length - 1]}`
})

const somenteDozeAnos = computed(() => props.faixas.length === 1 && props.faixas[0] === '12')
const incluiDozeAnos = computed(() => props.faixas.length === 0 || props.faixas.includes('12'))

const fmt = (n: number) => n.toLocaleString('pt-BR')
const pct = (n: number) =>
  `${(100 * n / TOTAL_PARTICIPANTES).toLocaleString('pt-BR', { minimumFractionDigits: 1, maximumFractionDigits: 1 })}%`

function confirmar() {
  emit('update:modelValue', false)
  emit('confirmar')
}
</script>
