<template>
  <div>
    <div :class="$uiClass('title')" v-text="$t('enter_details_to_continue')" />
    <div class="f-bank-desc" v-text="$t('bank_desc', { name: info.name })" />
    <f-container>
      <f-fields-bank :fields="info.form?.fields" />
      <f-fields-customer />
      <f-fields-custom />
      <f-fields-user />
      <f-offer />
      <f-agree-to-data-processing-terms :has-fields="hasFields" />
      <f-button-pay />
      <f-button-cancel-wrapper />
    </f-container>
  </div>
</template>

<script>
import FContainer from '@/components/base/container'
import FFieldsBank from '@/components/fields/bank'
import FFieldsCustomer from '@/components/fields/customer'
import FFieldsCustom from '@/components/fields/custom'
import FFieldsUser from '@/components/fields/user'
import FOffer from '@/components/offer'
import FAgreeToDataProcessingTerms from '@/components/agree-to-data-processing-terms'
import FButtonPay from '@/components/button/button-pay'
import FButtonCancelWrapper from '@/components/button/button-cancel-wrapper'
import { mapState } from '@/utils/store'
import { makeProp } from '@/utils/props'
import { PROP_TYPE_STRING } from '@/constants/props'
import { errorHandler } from '@/utils/helpers'

export default {
  components: {
    FContainer,
    FFieldsBank,
    FFieldsCustomer,
    FFieldsCustom,
    FFieldsUser,
    FOffer,
    FAgreeToDataProcessingTerms,
    FButtonPay,
    FButtonCancelWrapper,
  },
  inject: ['formRequest'],
  props: {
    method: makeProp(PROP_TYPE_STRING),
    system: makeProp(PROP_TYPE_STRING),
  },
  computed: {
    ...mapState(['tabs']),
    info() {
      return this.tabs[this.method][this.system]
    },
    hasFields() {
      return !!this.info.form?.fields.length
    },
  },
  created() {
    this.autoSubmit()
  },
  methods: {
    autoSubmit() {
      if (!this.store.isAutoSubmitAllowedByMethod(this.info)) return

      this.formRequest(this.store.formParams()).catch(errorHandler)
    },
  },
}
</script>

<style lang="scss" module>
.title {
  font-size: px-to-rem(20px);
  line-height: px-to-rem(29px);
  font-weight: 500;
  margin-bottom: px-to-rem(8px);
}

.title_light {
  color: #3d3d3d;
}

.title_dark {
  color: #fff;
}
</style>
