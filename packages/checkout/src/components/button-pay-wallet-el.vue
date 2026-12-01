<template>
  <div />
</template>

<script>
import ButtonPayWalletList from '@/components/button-pay-wallet-list'
import { mapState, mapStateGetSet } from '@/utils/store'
import { makeProp } from '@/utils/props'
import { PROP_TYPE_BOOLEAN } from '@/constants/props'

export default {
  inject: ['formRequest', '$_veeObserver'],
  inheritAttrs: false,
  props: {
    noAppend: makeProp(PROP_TYPE_BOOLEAN, false),
  },
  computed: {
    ...mapStateGetSet(['vm_wallets']),
    ...mapState('options', [
      'disable_request',
      'wallet_methods_enabled',
      'methods_disabled',
    ]),
    show() {
      return (
        !this.disable_request &&
        this.wallet_methods_enabled.length &&
        !this.methods_disabled.includes('wallets')
      )
    },
  },
  watch: {
    noAppend: 'append',
  },
  created() {
    this.init()
  },
  mounted() {
    this.append()
  },
  methods: {
    init() {
      if (!this.show) return
      if (this.vm_wallets) return

      this.vm_wallets = new ButtonPayWalletList({
        store: this.store,
        provide() {
          return { formRequest: this.formRequest }
        },
        parent: this.$_veeObserver,
        propsData: this.$attrs,
      }).$mount()
    },
    append() {
      if (!this.show) return

      if (this.noAppend) {
        if (this.vm_wallets.$el.parentNode === this.$el) {
          this.vm_wallets.$el.remove()
        }
      } else {
        this.vm_wallets.className = this.$attrs.classname
        this.vm_wallets.load = false
        this.$el.appendChild(this.vm_wallets.$el)
      }
    },
  },
}
</script>
