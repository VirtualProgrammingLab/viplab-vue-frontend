<template>
  <div class="checkbox-component" :key="checkbox.identifier">
    <div class="item-name">{{ checkbox.metadata.name }}:</div>
    <VField v-for="(check, index) in checkbox.options"
            :name="checkbox.identifier"
            type="checkbox"
            :value="check.value"
            :key="index"
            v-model="vModel"
            :rules="`${onlyone ? 'checkboxOneOf|required' : (minone ? 'checkboxMinOne|required' : '')}`"
            v-slot="{ field, errors}">
      <div
        class="checkbox form-check custom-control custom-checkbox"
      >
        <input
          type="checkbox"
          class="form-check-input custom-control-input"
          :id="checkbox.identifier + '-' + index"
          :value="check.value"
          v-bind="field"
        />
        <label class="form-check-label custom-control-label" :for="checkbox.identifier + '-' + index">
          {{ check.text || check.value }}
        </label>
      </div>
      <span class="error">{{ errors[0] }}</span>
    </VField>
  </div>
</template>

<script>
import { Field, defineRule } from 'vee-validate';
import { required } from '@vee-validate/rules';

defineRule(
  'required',
  (value) => (required(value) ? true : 'This field is required'),
);

defineRule('checkboxOneOf', (value) => {
  // console.log("checkbox oneof " + value);
  if (value.length > 0 && value.length === 1) {
    return true;
  }
  return 'Only choose one!';
});

defineRule('checkboxMinOne', (value) => {
  if (value.length >= 1) {
    return true;
  }
  return 'Choose one or more!';
});

export default {
  name: 'CheckBox',
  components: {
    VField: Field,
  },
  props: {
    item: Object,
    parent_index: Number,
  },
  computed: {
    vModel: {
      get() {
        return this.item.selected;
      },
      set(val) {
        this.item.selected = val;
        this.$forceUpdate();
        return this.vModel;
      },
    },
    onlyone() {
      return this.checkbox.validation === 'onlyone';
    },
    minone() {
      return this.checkbox.validation === 'minone';
    },
  },
  data() {
    return {
      checkbox: this.item,
    };
  },
};
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
.error{
  color: red;
}
</style>
