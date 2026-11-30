<template>
  <v-dialog :model-value="modelValue" max-width="460" persistent @update:model-value="emit('update:modelValue', $event)">
    <v-card>
      <v-card-title class="d-flex align-center pa-4 pb-2">
        <v-icon color="warning" class="mr-2">mdi-alert-outline</v-icon>
        Terceiros molares no padrão
      </v-card-title>

      <v-card-text class="text-body-2">
        <p class="mb-3">
          {{ dentes.length === 1 ? 'O terceiro molar' : 'Os terceiros molares' }} (<strong>{{ dentesLabel }}</strong>)
          {{ dentes.length === 1 ? 'tem' : 'têm' }} registro válido para menos da metade dos participantes do
          SB Brasil 2023, e nenhum aos 12 anos. Por isso, a frequência pode ficar subestimada, resultando em
          uma POPD mais baixa e um potencial individualizador mais alto do que o real.
        </p>

        <v-alert v-if="somenteDozeAnos" type="error" variant="tonal" density="compact" class="mb-3">
          Com o filtro de 12 anos, nenhum participante pode corresponder a este padrão.
        </v-alert>

        <a href="/guia#terceiros-molares" target="_blank" rel="noopener" class="text-primary">
          Entenda melhor no Guia
          <v-icon size="14">mdi-open-in-new</v-icon>
        </a>

        <p class="mt-4 mb-0 font-weight-medium">Deseja calcular assim mesmo?</p>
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

function confirmar() {
  emit('update:modelValue', false)
  emit('confirmar')
}
</script>
