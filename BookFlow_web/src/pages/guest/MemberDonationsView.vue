<script setup lang="ts">
import { computed, ref } from 'vue'

const suggestedAmounts = [5, 10, 20, 50]
const selectedAmount = ref<number | 'custom'>(10)
const customAmount = ref<number | null>(null)
const feedback = ref('')
const amountError = ref('')

const donationAmount = computed(() =>
  selectedAmount.value === 'custom' ? customAmount.value : selectedAmount.value
)

function chooseAmount(amount: number | 'custom') {
  selectedAmount.value = amount
  feedback.value = ''
  amountError.value = ''
}

function simulateDonation() {
  amountError.value = ''
  feedback.value = ''

  if (!donationAmount.value || donationAmount.value <= 0) {
    amountError.value = 'Inserisci un importo maggiore di zero.'
    return
  }

  const formattedAmount = new Intl.NumberFormat('it-IT', {
    style: 'currency',
    currency: 'EUR',
  }).format(donationAmount.value)

  feedback.value = `Grazie per la tua generosità! Hai scelto di donare ${formattedAmount}. Il pagamento online non è ancora attivo.`
}
</script>

<template>
  <div class="min-h-full bg-[#f5f1e8] text-[#242820]">
    <main class="mx-auto max-w-6xl px-5 pb-12 pt-10 sm:px-8 sm:pb-16">
      <div class="mb-8 flex flex-wrap items-center justify-between gap-4">
        <p
          class="flex items-center gap-3 text-xs font-bold uppercase tracking-[0.2em] text-[#64704a]"
        >
          <span class="size-2 bg-[#d45b3e]"></span>
          Donazione
        </p>
        <RouterLink
          to="/dashboard"
          class="border border-[#242820]/30 px-4 py-2 text-sm font-bold transition-colors hover:border-[#d45b3e] hover:text-[#d45b3e]"
        >
          ← Torna alla Dashboard
        </RouterLink>
      </div>

      <section aria-labelledby="donation-title">
        <div class="grid gap-8 lg:grid-cols-[1.15fr_0.85fr] lg:items-end">
          <div>
            <p class="mb-4 text-xs font-bold uppercase tracking-[0.16em] text-[#64704a]">
              Una biblioteca viva, grazie a te
            </p>
            <h1
              id="donation-title"
              class="max-w-3xl text-5xl font-black leading-[0.98] tracking-[-0.06em] sm:text-6xl lg:text-7xl"
            >
              Le storie più belle
              <span class="font-serif font-normal italic text-[#d45b3e]">si condividono.</span>
            </h1>
            <p class="mt-6 max-w-2xl text-base leading-7 text-[#65675e] sm:text-lg">
              Con il tuo contributo aiuti la nostra associazione a far circolare libri, idee e
              occasioni d’incontro. Ogni donazione, piccola o grande, fa spazio a una nuova storia.
            </p>
          </div>

          <div
            class="relative overflow-hidden border border-[#242820]/20 bg-[#64704a] p-6 text-[#f5f1e8] sm:p-8"
          >
            <div>
              <p class="text-xs font-bold uppercase tracking-[0.18em] text-[#f5f1e8]/70 mb-5">
                Il valore del tuo gesto
              </p>
              <p class="max-w-sm font-serif text-3xl italic leading-tight sm:text-4xl">
                Un piccolo gesto può aprire moltissime pagine.
              </p>
              <p class="mt-5 text-sm leading-6 text-[#f5f1e8]/75">
                Il tuo sostegno ci aiuta a prenderci cura della biblioteca e della nostra comunità.
              </p>
            </div>
          </div>
        </div>

        <div class="mt-10 grid gap-8 border-t border-[#242820]/20 pt-8 lg:grid-cols-[1fr_0.85fr] pt-5">
          <div>
            <div class="mb-5 flex items-center justify-between gap-4">
              <h2 class="text-xl font-black tracking-tight sm:text-2xl">
                Scegli il tuo contributo
              </h2>
              <span class="text-xs font-bold uppercase tracking-[0.12em] text-[#64704a]"
                >Ogni gesto conta</span
              >
            </div>

            <div class="grid grid-cols-2 gap-3 sm:grid-cols-4">
              <button
                v-for="amount in suggestedAmounts"
                :key="amount"
                type="button"
                class="border px-4 py-4 text-left transition-colors cursor-pointer"
                :class="
                  selectedAmount === amount
                    ? 'border-[#d45b3e] bg-[#d45b3e]/10'
                    : 'border-[#242820]/25 bg-[#ede7da] hover:border-[#d45b3e]'
                "
                :aria-pressed="selectedAmount === amount"
                @click="chooseAmount(amount)"
              >
                <span class="block text-xs font-bold uppercase tracking-[0.12em] text-[#65675e]"
                  >Dona</span
                >
                <span class="mt-1 block font-serif text-3xl italic text-[#d45b3e]">
                  {{ amount }}€
                </span>
              </button>
            </div>

            <div
              class="mt-3 flex flex-col gap-3 border border-[#242820]/25 bg-[#ede7da] p-4 sm:flex-row sm:items-center sm:justify-between"
              :class="selectedAmount === 'custom' ? 'border-[#d45b3e]' : ''"
            >
              <label for="custom-amount" class="flex items-center gap-3">
                <input
                  id="custom-amount"
                  type="radio"
                  name="donation-amount"
                  class="accent-[#d45b3e]"
                  :checked="selectedAmount === 'custom'"
                  @change="chooseAmount('custom')"
                />
                <span class="text-sm font-bold">Un importo a tua scelta</span>
              </label>
              <label
                for="custom-amount-value"
                class="flex items-center gap-2 text-sm font-bold text-[#65675e]"
              >
                €
                <input
                  id="custom-amount-value"
                  v-model.number="customAmount"
                  type="number"
                  min="1"
                  step="0.01"
                  placeholder="Importo"
                  class="w-32 border border-[#242820]/25 bg-[#f5f1e8] px-3 py-2 text-[#242820] outline-none focus:border-[#d45b3e]"
                  :aria-invalid="Boolean(amountError)"
                  @focus="chooseAmount('custom')"
                />
              </label>
            </div>

            <p v-if="amountError" role="alert" class="mt-3 text-sm font-semibold text-[#a33c2c]">
              {{ amountError }}
            </p>

            <button
              type="button"
              class="mt-5 flex w-full items-center justify-between bg-[#d45b3e] px-5 py-4 text-left font-bold text-[#f5f1e8] transition-colors hover:bg-[#b84b33] sm:w-auto sm:min-w-64"
              @click="simulateDonation"
            >
              Sostieni la nostra associazione
              <span aria-hidden="true" class="ml-4 text-xl">→</span>
            </button>

            <p
              v-if="feedback"
              role="status"
              class="mt-4 border border-[#64704a]/30 bg-[#64704a]/10 p-4 text-sm leading-6 text-[#39422c]"
            >
              {{ feedback }}
            </p>
            <p class="mt-4 text-xs leading-5 text-[#65675e]">
              Questa è una simulazione: non verrà effettuato alcun pagamento.
            </p>
          </div>

          <aside class="border border-[#242820]/25 bg-[#e8dfcd] p-5 sm:p-6">
            <div class="mb-5 flex items-center justify-between border-b border-[#242820]/25 pb-4">
              <h2 class="text-xs font-bold uppercase tracking-[0.18em]">Il tuo aiuto in pratica</h2>
              <span class="text-xs font-bold text-[#64704a]">BookFlow / Insieme</span>
            </div>
            <div class="space-y-5">
              <div class="flex gap-4">
                <span
                  class="grid size-10 shrink-0 place-items-center bg-[#f5f1e8] font-serif text-xl italic text-[#d45b3e]"
                  >01</span
                >
                <div>
                  <h3 class="font-bold">Nuove letture</h3>
                  <p class="mt-1 text-sm leading-6 text-[#65675e]">
                    Più titoli e nuove voci da scoprire insieme.
                  </p>
                </div>
              </div>
              <div class="flex gap-4">
                <span
                  class="grid size-10 shrink-0 place-items-center bg-[#f5f1e8] font-serif text-xl italic text-[#d45b3e]"
                  >02</span
                >
                <div>
                  <h3 class="font-bold">Incontri per tutti</h3>
                  <p class="mt-1 text-sm leading-6 text-[#65675e]">
                    Occasioni per conoscersi attraverso le storie.
                  </p>
                </div>
              </div>
              <div class="flex gap-4">
                <span
                  class="grid size-10 shrink-0 place-items-center bg-[#f5f1e8] font-serif text-xl italic text-[#d45b3e]"
                  >03</span
                >
                <div>
                  <h3 class="font-bold">Una biblioteca condivisa</h3>
                  <p class="mt-1 text-sm leading-6 text-[#65675e]">
                    Un luogo aperto, curato e costruito dalla comunità.
                  </p>
                </div>
              </div>
            </div>
          </aside>
        </div>
      </section>
    </main>
  </div>
</template>
